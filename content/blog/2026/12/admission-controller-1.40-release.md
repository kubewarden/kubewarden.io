---
title: "Admission Controller 1.40 Release"
authors:
  - José Guilherme Vanz
  - Víctor Cuadrado Juan
date: 2026-12-21
components:
  - Admission Controller
types:
  - release
---

The year is almost over, and Admission Controller v1.40 is the last release of
2026, ready to enjoy festivities with you all. For this release we have a
security advisory fix among general fixes. Also, Admission Controller has its
eyes already on the New Year's resolutions, so we are announcing deprecations
for you to plan ahead with.

## Advisory: `http://` and `https://` policies now disabled by default (CVSS 7.1)

From the beginning, `kwctl` and `policy-server` supported pulling
policies through `http://` and `https://` protocols, in addition to
interacting with OCI registries.

Now, OCI registries are ubiquitous. Since the start of the project we have bet
on shipping policies as OCI artifacts, and every player in the space has
converged on the same approach. It's easier, more featureful, and more secure
to just use an OCI registry: they provide authentication and authorization,
nice artifact schemes, and an extensive ecosystem.

Therefore, we are declaring the deprecation of pulling policies via
`http://` and `https://` protocols. They are now disabled by default, behind a
feature flag, and their support will be removed in Admission Controller v1.41. 

This is motivated by the security advisory
[GHSA-67rg-x5hg-wfxq](https://github.com/kubewarden/adm-controller/security/advisories/GHSA-67rg-x5hg-wfxq)
(CVSS 7.1), reported by Shiran Guez ([`sguez`](sguez) on GitHub). We thank
them for the responsible disclosure.

As explained in the advisory, there may be policy cache collisions between
policies obtained via http(s). For example, the following 2 policies have
the same local store destination:
```
https://policies.example/policy.wasm?tenant=attacker
https://policies.example/policy.wasm?tenant=victim

<store>/https/policies.example/policy.wasm
```

We could have sanitized the URL for `?k=v` queries (part of the HTTP(s)
protocol) and `#frag` fragments (not part of the protocol) and continue
supporting http(s), but for the reasons stated above, we are declaring http(s)
as insecure and disabling it as default.

How to migrate: move the policies to an OCI registry

```console
kwctl --enable-http-policies pull https://example.com/policy.wasm
kwctl --enable-http-policies push https://example.com/policy.wasm \
  registry://registry.example.com/policies/my-policy:v1.0.0
```


### `kwctl`

Now, the following fails for policies with an `http(s)://` policy: kwctl's
`pull`, `run`, `bench`, `scaffold manifest`, `inspect`, `push`,
`save`, and `rm`. The `kwctl policies` command hides these `http(s)://`
policies in the store and emits a warning.

To keep the deprecated behavior, use the global flag `--enable-http-policies`,
for example `kwctl --enable-http-policies pull <uri>`.

### Policy Servers

Now, the `policy-server` binary does not start when a policy module is an
`http(s)://` URL.

To keep the deprecated behavior, configure the PolicyServer CR by set the
following env var in the PolicyServer spec:

```yaml
apiVersion: policies.kubewarden.io/v1
kind: PolicyServer
metadata:
  name: my-policyserver
spec:
  env:
    - name: KUBEWARDEN_ENABLE_HTTP_POLICIES
      value: "true"
```

For the default PolicyServer of the Helm chart, add the variable to
`policyServer.env` values, and keep the default entries of that list. With
that configuration, the controller accepts `http(s)` policies, but will
return a warning when you create or update a policy with `kubectl`.

## Breaking: `namespacedPoliciesCapabilities: []` now denies all

The PolicyServer field `spec.namespacedPoliciesCapabilities` lists the host
capabilities that namespaced policies can use. A host capability is a call from
a policy to the host, for example, to read a Kubernetes resource.

Before, setting the PolicyServer `spec.namespacedPoliciesCapabilities: []`
either to a PolicyServer CR or to the default PolicyServer in the Helm values,
did not add a field to the default PolicyServer. This introduced a bug where
PolicyServer allowed all host capabilities to namespaced policies. Thus,
namespaced policies got more access than the configuration permitted. This
behavior also did not agree with the CRD documentation.

Now, `spec.namespacedPoliciesCapabilities: []` denies all host capabilities to
namespaced policies. Setting `null` or `["*"]`, as before, allows all host
capabilities.

How to migrate:
Configure your PolicyServers with `spec.namespacedPoliciesCapabilities` as needed,
and configure the default PolicyServer in the Helm chart with
`policyServer.namespacedPoliciesCapabilities`.

Note: if you are setting this value in the Helm chart for the default
PolicyServer, don't use `--set` as Helm will simplify the empty list away,
use `--set-json 'policyServer.namespacedPoliciesCapabilities=[]'` or pass it
with a `-f values.yml`.

## Deprecating support for `http://` and `https://` policies

See the first section of this post. We intend for this support to be removed two
releases from now in `v1.42`.

## Deprecating the policy-reporter subchart

For some time, we bundle [Policy
Reporter](https://kyverno.github.io/policy-reporter-docs/) as a subchart of the
adm-controller chart, and it can be enabled by setting the
`auditScanner.policyReporter` Helm value.

We find that the inmense majority of reported CVEs for our chart come from this
policy-reporter subchart, for which we are not the maintainers and have no
control over.

Therefore, we are declaring it as deprecated, and we intent to stop bundling it
in our chart two releases from now in `v1.42`.

We will still support Policy Reporter along with Kubewarden's Admission Controller,
just not carrying as a subchart, since we are drivers of https://openreports.io
and our Audit Scanner produces OpenReports CRs that the Policy Reporter can
consume.

How to migrate: install the Policy Reporter chart on your own, no need for
change of its Values configuration.

## Deprecating `wgpolicyk8s.io` PolicyReport CRs

For some time, the Audit Scanner writes its results as
[OpenReports](https://openreports.io) CRs or `wgpolicyk8s` PolicyReports
CRs. OpenReports are already the default, set in `auditScanner.reportCRDsKind`. 

We are declaring the second option, `wgpolicyk8s` PolicyReports CRs deprecated,
and we intend to remove its support two releases from now in `v1.42`.

How to migrate:
If you set the Value `auditScanner.reportCRDsKind` to `policyreport`, change it
to `openreports` or leave it empty.
  
## Deprecating the pre-upgrade Helm hook (v1.38 to v1.39 upgrade)
  
With `v1.39`, we added a pre-upgrade Helm hook that took care of cleaning up
old certificates from `v1.38` and triggering a certificate rotation in
`v1.39`. It is configurable in the Helm values `preDeleteHook`, which was
used as a temporary alias.

This pre-upgrade hook is only useful for updates from `v1.38` to `v1.39`, and
is not needed afterwards.

We are declaring it deprecated and we intend to remove it two releases from now
in `v1.42`.

## Deprecating legacy Cosign (v1) signatures

We are deprecating support for verifying Kubewarden policies and container
images signed with the legacy Cosign (v1) format. In a future release,
Kubewarden will verify only signatures in the Sigstore protobuf bundle format
(v2), stored through OCI 1.1 referrers.

This follows changes in Sigstore. [Cosign v3](https://blog.sigstore.dev/cosign-3-0-available/)
uses the new bundle format by default and deprecates legacy detached signatures.
The planned [Cosign v4 release](https://github.com/sigstore/cosign/issues/5278)
will remove support for legacy signatures.

To check an artifact for a v2 signature, use Cosign v3.0 or later. Cosign v3
uses this format by default. With Cosign v2.6 or later, add
`--new-bundle-format=true`. Include your usual key or keyless identity flags:

```bash
cosign verify --new-bundle-format=true \
  <YOUR_KEY_OR_IDENTITY_FLAGS> \
  <REGISTRY>/<ARTIFACT>@sha256:<DIGEST>
```

If verification with the v2 format finds no matching bundle, but verification
with `--new-bundle-format=false` succeeds, the artifact has only a legacy v1
signature.

You can add a v2 signature to the existing digest. You do not need to rebuild
the policy or image. Use Cosign v3.0 or later. With Cosign v2.6 or later,
add `--new-bundle-format=true` to the command. This adds a v2 signature
alongside any existing v1 signature:

```bash
cosign sign <YOUR_SIGNING_FLAGS> \
  <REGISTRY>/<ARTIFACT>@sha256:<DIGEST>
```

## A more reliable Audit Scanner

Audit Scanner continuously informs on the compliance state of the cluster. For
that, it must continue gracefully on errors, so no Resource is left unscanned.
Users can consume its output via OpenReports CRs, or by feeding its
instrumentalization and logs into a separate tracing and logging tool.

In some cases, the Audit Scanner stopped processing further if it errored when
querying for namespace lists and cluster-wide resources. Now, the scans
continue and the run shows all errors at the end. We have also fixed a
regression on the Audit Scanner structured logs in JSON, all error logs are now
JSON and go to stderr, and all other logs go to stdout. This simplifies
consuming the Audit Scanner by other tools.

Happy holidays, and see you in 2027!
