---
title: Kubewarden 2026 Wrapped
authors:
  - Flavio Castelli
date: 2026-12-23
components:
  - Admission Controller
  - SBOM Scanner
  - Runtime Enforcer
  - Network Enforcer
types:
  - community
---

In [last year's wrap](/blog/2026/01/end-year-2025/), we welcomed SBOMscanner.
The Kubewarden family grew again in 2026 with two new projects. The ones already
at the table grew up a little, too. Admission Controller got easier to run, and
SBOMscanner can now tell you more about what is running in your cluster.

## Your workload got in. Now what?

Admission Controller decides what gets into the cluster. Once a container
starts, admission policies have no say in which programs it runs or which
services it talks to.
In November, [Runtime Enforcer and Network Enforcer joined Kubewarden](/blog/2026/11/runtime-enforcer-network-enforcer-join-kubewarden/).
The two projects give you control over what happens after admission.

[Runtime Enforcer](/component/runtime-enforcer/) limits which programs a
container can run. It can learn what a running workload does, or you can
[draft a policy from its image with `wpgen`](/blog/2026/11/runtime-enforcer-0.11-release/)
without starting a cluster.

[Network Enforcer](/component/network-enforcer/) learns which connections your
workloads use and drafts policies that let you block unnecessary traffic. It
leaves enforcement to the network layer you already run: a CNI such as Calico
or Cilium, or Istio Ambient.
In Learn mode, Network Enforcer observes traffic and proposes policies. In
Monitor mode, it reports violations without blocking traffic. In Protect mode,
it still reports violations while your network layer blocks the traffic.

## SBOMscanner looked beyond container workloads

SBOMscanner learned to [find and scan images from live workloads](/blog/2026/03/sbomscanner-0.10-release/).
That means you can focus on what you
actually run instead of scanning every tag anyone ever pushed on a Friday.

A Friday push does not have to turn into a weekend vulnerability scramble. The
[Image CVE policy](https://artifacthub.io/packages/kubewarden/kubewarden-policy-library/image-cve-policy)
lets Admission Controller block an image based on the vulnerabilities
SBOMscanner reports.

2026 was the year of AI, so we tried something too: SBOMscanner got
[an MCP server that connects AI assistants to scan results](/blog/2026/05/sbomscanner-0-11-0-release/).
You can ask, “Which workloads in production run an image with a critical
vulnerability?” Your assistant can pull together the answer from SBOMscanner.
No need to join the results of several `kubectl` commands in your head.

And yes, [SBOMscanner can scan the nodes themselves](/blog/2026/07/sbomscanner-0.12-release/).
An image scan cannot tell you that the node's operating system has a vulnerable
package. Now you can see what's vulnerable in your registries, what's actually
running, and what's on the machines that run it.

We already used OpenTelemetry in Admission Controller, and this year we brought
[the same standard to SBOMscanner](/blog/2026/09/sbomscanner-0.13-release/).
You can see how many scans failed and where slow scans spent their time, down
to a registry call or a database query. The example Grafana dashboard takes you
from a slow data point to the trace for that scan in one click.

## Admission Controller got easier to run and extend

### Less work for your GitOps setup

In July, we [replaced three Helm charts with one](/blog/2026/07/admission-controller-1.37-release/).
That means one chart to manage in Git.

With version 1.39, we [made Argo CD installs simpler](/blog/2026/11/admission-controller-1.39-release/#argo-cd-install-simplified)
by putting the controller in charge of certificates and webhooks.
Argo CD no longer needs special sync rules for those resources.

### Fewer repositories, more room for new projects

We [brought the Admission Controller code together](/blog/2026/02/kubewarden-1.32-release/)
in the repository we now call [`adm-controller`](/blog/2026/05/admission-controller-1.36-release/#repository-and-container-image-rename).
The controller, PolicyServer, Audit Scanner, and `kwctl` now share a release
process. Contributors can test changes across those pieces in one local setup.

We also [put all our maintained policies in one repository](/blog/2026/11/admission-controller-1.39-release/#one-policy-monorepo-for-the-future).
They share build and test automation, and contributors have one place to find
the policy they want to improve. Less time spent keeping repositories in sync
means more time for the new projects.

### New tricks for policy authors

We added an experimental way to [compile Kubernetes CEL policies to WebAssembly](/blog/2026/11/admission-controller-1.39-release/#run-cel-policies-directly-by-compiling-cel-to-wasm)
with `kwctl`. You can take an existing Kubernetes `ValidatingAdmissionPolicy`
and run it directly in a Kubewarden PolicyServer.

Policies that read Kubernetes resources can now
[ask for just the fields they need](/blog/2026/03/adm-controller-1.33-release/#field-mask-filtering-for-kubernetes-context-aware-calls).
The Image CVE policy uses that feature to cut memory use when it reads large
vulnerability reports.

### A common language for policy reports

The Audit Scanner [made OpenReports the default](/blog/2026/03/adm-controller-1.33-release/)
in March. As we wrote [when we joined the initiative](/blog/2025/04/openreport/),
we help the Kubernetes community build a common way for tools to publish and
read policy reports. It feels good to ship a standard we helped shape.

## A fresh look for the site, blog, and docs

We redesigned [the homepage](/) and [the blog](/blog/) to make it easier to find
your way around as Kubewarden grows. Each component has its own page, and the
blog lets you browse by component or by post type.

We [moved our docs to Antora](/blog/2026/05/admission-controller-1.36-release/#documentation-moves-to-antora)
so each project can maintain its own pages and readers can still find them all
on one site.

We sorted the blog archive into categories, each with its own RSS feed. You can
browse [tutorials](/types/tutorial/) separately from [releases](/types/release/)
and [security advisories](/types/security-advisory/). There is also a
[tutorials RSS feed](/types/tutorial/index.xml) for hands-on guides. While you
are there, take a look at this year's tutorials, from
[setting CPU and memory limits](/blog/2026/08/constraining-container-resources-with-kubewarden/)
to [keeping containers' process lists separate](/blog/2026/09/prevent-sharing-pid-namespace/).

## The CVEs kept coming, so we tightened the guardrails

The industry had a steady stream of vulnerability disclosures and supply chain
incidents this year. We kept dependencies current, [tightened our build workflows](/blog/2026/04/kubewarden-1.34-release/),
and [simplified our dependency update automation](/blog/2026/11/admission-controller-1.39-release/#other-improvements-and-bug-fixes).

When researchers reported issues to us, we worked with them to get fixes out
quickly. The [1.37.2 patch release](/blog/2026/08/admission-controller-1.37.2-release/)
was one example.

We gave operators more control over
[which functions namespaced policies can call](/blog/2026/04/adm-controller-1.35-release/)
and [which Kubernetes resources they can act on](/blog/2026/09/admission-controller-1.38-release/).

You can also use Kubewarden to limit the impact of vulnerabilities elsewhere in
your stack. We showed how to use monitor mode and the Audit Scanner to
[try a mitigation for a Kubernetes API server vulnerability](/blog/2026/12/kubernetes-apiserver-vuln-mitigation/)
before enforcing it. In our [PHP2Shell write-up](/blog/2026/11/php2shell-mitigation/#connecting-a-policy-to-a-workload),
we showed how Runtime Enforcer can stop a compromised PHP container from
launching programs it does not need.

## See you in 2027!

Next year, we will keep working on Runtime Enforcer and Network Enforcer and
move both projects toward graduation to stable. Feedback from a test cluster
is especially welcome while both projects are still taking shape.

Thanks to everyone who sent a patch, reported a bug, disclosed a security issue,
or tried an upgrade and told us where the docs fell short. You made Kubewarden
better this year.

What did you try in 2026? Happy New Year, and may your next Helm upgrade be boring.
