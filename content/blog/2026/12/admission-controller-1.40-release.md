---
title: "Admission Controller 1.40 Release"
authors:
  - José Guilherme Vanz
date: 2026-12-21
components:
  - Admission Controller
types:
  - release
---

The year is almost over, and Admission Controller 1.40 is the last release of
2026. In this release, we close a gap in the policy store, we fix problems in
the Audit Scanner, and we replace an old date and time library. We also
announce four removals in 1.42, so that you have time to plan.

Two changes in this release can break an existing setup. Read the first two
sections before you upgrade.

## Breaking: `http://` and `https://` policies need a flag

Before, `kwctl` and policy-server downloaded policies from `http://` and
`https://` URLs. Now, they reject these URLs by default. The reason is the
local policy store. The store uses only the path of the URL as the key for a
policy. Two URLs that differ only in the query string, for example
`policy.wasm?v=1` and `policy.wasm?v=2`, get the same store entry. Thus, one
policy can load the Wasm module of a different policy. This change does not
apply to `registry://` and `file://` URLs, or to the `insecure_sources`
configuration.

To allow `http(s)://` policies in `kwctl`, add the global flag
`--enable-http-policies`, for example
`kwctl --enable-http-policies pull <uri>`. Without the flag, commands such as
`pull`, `run`, `inspect`, and `push` fail for an `http(s)://` URI, and
`kwctl policies` does not show the store entries of these URLs. If you use
the air-gap scripts, pass the flag to both scripts.

To allow `http(s)://` policies in policy-server, set the environment variable
`KUBEWARDEN_ENABLE_HTTP_POLICIES` to `"true"` in `spec.env` of the
PolicyServer. For the default PolicyServer of the Helm chart, add the
variable to `policyServer.env`, and keep the default entries of that list.
Without the variable, policy-server does not start when the `module` of a
policy is an `http(s)://` URL. The controller still accepts such a policy,
but it returns a warning when you create or update the policy.

> ⚠️ **Warning** ⚠️
>
> The `--enable-http-policies` flag and the
> `KUBEWARDEN_ENABLE_HTTP_POLICIES` variable are deprecated. We plan to
> remove them, and the support for `http(s)://` policies, in 1.42. Move your
> policies to an OCI registry before then. You can use `kwctl` to copy each
> policy:
>
> ```console
> kwctl --enable-http-policies pull https://example.com/policy.wasm
> kwctl --enable-http-policies push https://example.com/policy.wasm \
>   registry://registry.example.com/policies/my-policy:v1.0.0
> ```

## Breaking: an empty `namespacedPoliciesCapabilities` now denies all

`namespacedPoliciesCapabilities` is a field of the PolicyServer. It lists the
host capabilities that namespaced policies can use. A host capability is a
call from a policy to the host, for example to read a Kubernetes resource.

Before, the Helm value `policyServer.namespacedPoliciesCapabilities: []`
added no field to the default PolicyServer. The PolicyServer then allowed all
host capabilities to namespaced policies. A Go client that sent an empty
`spec.namespacedPoliciesCapabilities` got the same result. Thus, namespaced
policies got more access than the configuration permitted. This behavior also
did not agree with the CRD documentation.

Now, the values have these meanings:

- `[]` denies all host capabilities to namespaced policies.
- `null` allows all host capabilities, as before.
- `["*"]` also allows all host capabilities.

## Planned removals in 1.42

We plan to remove these features in Admission Controller 1.42. We announce
them now, so that you have time to prepare:

- The support for `http://` and `https://` policies, and the
  `--enable-http-policies` flag. See the first section of this post.
- The policy-reporter subchart. A subchart is a Helm chart that our chart
  installs. You turn it on with the `auditScanner.policyReporter` Helm value.
  If you use it, install
  [Policy Reporter](https://github.com/kyverno/policy-reporter) with its own
  Helm chart before 1.42.
- The `wgpolicyk8s.io` PolicyReport resources in the Audit Scanner. The Audit
  Scanner will write its results only as OpenReports. OpenReports is already
  the default value of `auditScanner.reportCRDsKind`. If you set
  `policyreport`, or if the value is empty, change it to `openreports`.
- The pre-upgrade hook that 1.39 added for the new certificate management.
  The hook prepares the certificate objects of older charts for the
  controller. If you run 1.38 or older, upgrade to 1.39, 1.40, or 1.41 first.
  Then upgrade to 1.42.

## Deprecation: legacy Cosign (v1) signatures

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

In this release, the Audit Scanner reports its failures more clearly. If it
cannot list the namespaces, the Job now fails with an error. Before, it
stopped with a nil pointer error. If the scan of the cluster-wide resources
fails, the scan of the namespaces now continues, and the run shows all errors
at the end. We also fixed a data race that sometimes lost an error when two
namespace scans failed at the same time.

The output of the Audit Scanner is also better. The `--output-scan` flag
prints the reports again. After the move to OpenReports, it printed empty
objects. Command errors are now JSON, error logs go to stderr, and all other
logs go to stdout. An incorrect log level and a namespace scan that cannot
start now give clear error messages.

## Other improvements and bug fixes

- Nobody maintains the `chrono` Rust crate now, so we removed it from our
  Rust code. It is still an indirect dependency, through the `cel` crate.
- Burrego, our Rego engine, now uses the
  [`jiff`](https://github.com/BurntSushi/jiff) crate for the `time.*`
  built-ins of Rego policies. We kept the old behavior, for example the
  formats that `time.parse_rfc3339_ns` accepts and the handling of leap
  seconds. There is one exception: `time.date` now accepts time zone names
  in uppercase and lowercase, so `"us/pacific"` works. If a Rego policy gives
  a different time result after the upgrade, open an issue.
- The host callback for certificate verification now uses the `time` crate
  to read `not_after`. `not_after` is an optional field of the request. It
  gives the time at which the certificate must be valid. If this time is
  before 1970, the callback now returns the error "Timestamp not_after is
  before the Unix epoch". Before, the callback changed this time into a wrong
  date far in the future. It then reported the certificate as expired. The
  parser is also more strict. It rejects the U+2212 minus sign in time zone
  offsets.
- In sidecar mode, the controller now sends its telemetry to the
  OpenTelemetry Collector sidecar at `http://localhost:4317`. Before, the
  Helm chart set `https://localhost:4317`.
- We added a [Trivy](https://trivy.dev) scan to our CI. It looks for known
  vulnerabilities in the Go and Rust dependencies. It runs on each pull
  request, on each push to the main branch, and one time each day.
- The repository now has
  [migration guides](https://github.com/kubewarden/adm-controller/tree/main/docs/migration-guides).
  Pull requests with a breaking change add an entry there. Thus, all the
  upgrade steps are in one place.
- As usual, we updated many dependencies.

## Getting in touch

Join the conversation on
[Slack](https://kubernetes.slack.com/?redir=%2Fmessages%2Fkubewarden) or
[GitHub discussions](https://github.com/orgs/kubewarden/discussions), and tell
us what you think of Kubewarden 1.40!

Happy holidays, and see you in 2027!
