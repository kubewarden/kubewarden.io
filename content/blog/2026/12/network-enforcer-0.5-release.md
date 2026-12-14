---
title: "Network Enforcer 0.5 Release"
authors:
  - Alessio Biancalana
date: 2026-12-10
components:
  - Network Enforcer
types:
  - release
---

We're happy to announce the release of
[Network Enforcer v0.5.0](https://github.com/kubewarden/network-enforcer/releases/tag/v0.5.0)!

We've spent a good part of this release cycle revisiting how Network Enforcer
collects network traffic information from Istio ambient. This resulted in a
fairly substantial change to our architecture and a new component in the
project: the Network Enforcer Agent.

Alongside that, we've made it possible to configure which namespaces Network
Enforcer learns from and aligned our Helm chart with the conventions used by
the other Kubewarden projects.

Let's go through what's changed and why.

## Revisiting our Istio architecture

If you've been following Network Enforcer's development, you might remember
that our Istio integration relied on Fluent Bit to collect connection logs
from ztunnel.

We deployed Fluent Bit as a DaemonSet, parsed the logs using Lua scripts and
forwarded the resulting events to the Network Enforcer controller over the
OpenTelemetry Protocol.

This worked reasonably well with a single controller replica. Things got
a bit more complicated when we started running multiple replicas.

Network Enforcer uses leader election to make sure only one controller
instance is responsible for processing network events. However, the Kubernetes
Service receiving events from Fluent Bit had no knowledge of which controller
was currently the leader.

Fluent Bit could end up sending events to a replica that wasn't accepting
them, retry the connection and end up talking to yet another follower.

Adding controller replicas could therefore make event collection less
reliable, which is pretty much the opposite of what we wanted to achieve.

We considered a few ways of addressing this problem, including keeping the
Service endpoints in sync with the elected leader. Eventually, we decided
to invert the architecture and have the controller request events instead.

### Meet the Network Enforcer Agent

Starting with v0.5.0, we deploy our own agent on each node when using the
Istio provider. Fluent Bit is no longer part of the deployment.

The agent is written in Go and has a relatively small set of responsibilities:
reading ztunnel logs, parsing them and keeping the resulting events in memory
until the controller comes to collect them.

The data flow now looks roughly like this:

```mermaid
flowchart TB
    subgraph NodeA["Node A"]
        ztunnelA["ztunnel"]
        agentA["Agent<br>[Event buffer]"]
        ztunnelA --> agentA
    end
    subgraph NodeB["Node B"]
        ztunnelB["ztunnel"]
        agentB["Agent<br>[Event buffer]"]
        ztunnelB --> agentB
    end
    controller["Controller (leader)"]
    k8s["Kubernetes API"]
    otel["OpenTelemetry"]

    controller -- "gRPC / mTLS scrape" --> agentA
    controller -- "gRPC / mTLS scrape" --> agentB
    controller --> k8s
    controller --> otel
```

The elected controller discovers the agents and periodically scrapes their
event buffers over gRPC. Each agent is collected independently, so an
unavailable agent doesn't prevent the controller from collecting events
from the other nodes.

An interesting aspect of this architecture is how little the agent needs
to know about Kubernetes. It doesn't have a Kubernetes client, a ServiceAccount
token or any RBAC permissions.

All the work that requires knowledge of the cluster, such as resolving
addresses to workloads, associating events with policies and updating their
status, still happens in the controller. We already have informer caches
there, and we didn't want to replicate them on every node.

Those of you familiar with
[Runtime Enforcer](https://github.com/kubewarden/runtime-enforcer)
will probably recognize parts of this design. We borrowed the same
ring buffer approach and adopted a similar way of collecting events from
node-local agents.

The new architecture also brings Istio a little closer to our other
providers. With Calico and Cilium, the controller was already responsible
for establishing connections to the respective sources of network events.

### What happens when something goes wrong?

Each agent can hold up to 10,000 events in memory. Once the buffer is full,
new events replace older ones.

When the controller scrapes an agent, the agent empties its buffer and
returns the collected events. If the controller changes leader, the new
leader can start collecting whatever is still available in the agents'
buffers.

There are some limitations worth pointing out.

Events aren't persisted to disk. If an agent restarts, its buffered events
are lost. Similarly, if a scrape response gets lost after the agent has
emptied its buffer, those events can't be recovered.

For the time being, we've chosen to keep this mechanism simple and accept
best-effort delivery. Network Enforcer isn't intended to be a durable
storage system for network flow logs.

It's also important to remember that Istio is still responsible for
enforcing the policies. Losing a violation report doesn't mean that a
connection denied by an Istio `AuthorizationPolicy` is suddenly allowed.

We've extended our end-to-end test suite considerably to exercise the new
architecture. Among other things, we now test violation counts with three
controller replicas, changes in leadership, agent replacement and
certificate rotation.

If you're interested in the reasoning behind these decisions, including
some of the alternatives we considered, have a look at
[RFC 0006](https://github.com/kubewarden/network-enforcer/blob/v0.5.0/docs/rfc/0006-istio-agent.md).

### A few words about log collection

Replacing Fluent Bit also meant taking ownership of log tailing and
parsing, something that turned out to be a project of its own.

We evaluated several approaches before building our log reader on the
OpenTelemetry Collector's `fileconsumer` library, which handles file tailing
and rotation, plus our own checkpoint persistence. We also ported the existing
Lua parser to Go and used parity tests to check that it matched the previous
implementation.

The agent mounts the node's `/var/log/pods` directory read-only and
restricts the files it processes to the expected ztunnel log files.

Communication between the controller and the agents uses mutual TLS
by default, with certificates provisioned through cert-manager and its
CSI driver.

Since the agent needs access to host logs and runs as root, its deployment
isn't compatible with the Baseline or Restricted Pod Security Standards.
That was already the case before, when Fluent Bit was scraping the same
directory. Bear this in mind when choosing the namespace in which to install
Network Enforcer.

For deployment and security requirements, read our
[Production deployments](https://docs.kubewarden.io/network-enforcer/0.5/en/howtos/production-deployments.html)
guidelines. For the requirements of each component, read the
[Compatibility](https://docs.kubewarden.io/network-enforcer/0.5/en/reference/compatibility.html)
page.

## Choosing which namespaces to learn from

Until version 0.5, Network Enforcer would learn from all workloads throughout
the cluster.

While this is a convenient default when getting started, you might want
to introduce Network Enforcer gradually, starting with a handful of
applications or namespaces that you manage.

You can now configure a namespace selector in the Helm chart. Pick any labels
that fit your cluster. The example below selects namespaces that carry the
label `network-enforcer-learning: enabled`:

```yaml
learning:
  namespaceSelector:
    matchLabels:
      network-enforcer-learning: enabled
```

You can then enable learning for a namespace by adding the corresponding
label:

```shell
kubectl label namespace my-namespace \
  network-enforcer-learning=enabled
```

By default, learning is still enabled across all namespaces, so existing
users don't need to change anything to retain the previous behavior.

If you want to turn off learning altogether, you can do so with:

```yaml
learning:
  namespaceSelector: null
```

This only affects the learning process. You can still use Network Enforcer
to monitor and enforce existing `WorkloadNetworkPolicy` resources without
generating new proposals.

## Changes to the Helm chart

We've also adopted the shared Helm values contract used by Runtime
Enforcer and SBOMscanner.

If you're deploying several Kubewarden components, you can now configure
settings such as image registries, pull secrets, scheduling constraints
and additional environment variables in a more consistent way across
the different charts.

Settings can be defined at the `global` level, shared between workloads
through `common`, or specified for individual components.

There are some breaking changes in the chart, so take a look at the new
values and at the
[upgrade path](https://docs.kubewarden.io/network-enforcer/0.5/en/reference/upgrade-path.html)
documentation before upgrading. In particular:

- Fluent Bit and its configuration have been removed. The new agent is
  configured under `controller.provider.istio.agent`.
- `controller.pdb` has been replaced by
  `controller.podDisruptionBudget`.
- Image registry and repository settings are now separate.
- The chart no longer deploys its own OpenTelemetry collector.

If you want to export policy violation events, you can point Network
Enforcer to your existing OpenTelemetry collector:

```yaml
global:
  otel:
    endpoint: https://otel-collector.observability.svc.cluster.local:4317
```

If you don't configure a collector, you can still inspect violations
via the status of your `WorkloadNetworkPolicy` resources.

The complete set of options is available in the
[chart's values.yaml](https://github.com/kubewarden/network-enforcer/blob/v0.5.0/charts/network-enforcer/values.yaml).

## Other improvements

We've made some changes to how the controller processes learning events
coming from Istio.

It's quite common to observe the same connection pattern repeatedly
within a short period of time. Previously, this could result in the
controller performing the same workload lookups over and over again.

We now aggregate repeated learning observations over a short time window
and avoid some of those redundant lookups.

We've also updated our dependencies, extended the release pipeline to
build and publish the new agent image, and continued working on our
release artifact provenance.

As usual, you can find the complete list of changes in the
[GitHub release notes](https://github.com/kubewarden/network-enforcer/releases/tag/v0.5.0).

## Before upgrading

Since this release changes both the Istio event collection architecture
and the Helm values, we recommend reviewing your existing configuration
before upgrading.

Make sure you're using a chart that includes
`controller.provider.istio.agent` and that both the controller and the
agent are running the corresponding release images.

If you're using Istio, make sure ztunnel is configured to produce JSON
logs and authorization decision logs, as required by the new agent.

Don't forget to review the Pod Security requirements for the agent and,
if you're exporting violation events, configure your OpenTelemetry
collector.

Network Enforcer is still under active development, and we appreciate
everyone who has been trying it out and sharing their experiences with us.

In particular, we're curious to hear how the new Istio architecture behaves
in clusters with different sizes and traffic patterns.

Give it a try, and let us know how it goes!
