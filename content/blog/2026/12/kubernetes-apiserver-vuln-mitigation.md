---
title: "Mitigating CVE-2026-124275 Without Breaking Your Cluster"
authors:
  - Dan Čermák
date: 2026-12-16
components:
  - Admission Controller
types:
  - tutorial
---

[CVE-2026-124275](https://github.com/kubernetes/kubernetes/issues/144789) is a
vulnerability in the Kubernetes API Server that can potentially lead to remote
code execution and was disclosed on December 8, 2026, followed by immediate
bugfix releases (v1.37.4, v1.36.8 and v1.35.12). At the heart of it sits a
relatively simple bug, namely concurrent mutation of shared state when showing
additional columns in `CustomResourceDefinition`s.

The buggy code path can only be reached when processing a table request for a
`CustomResourceDefinition` with an `additionalPrinterColumns` containing a
`jsonPath` with a `range` expression. The server-side code that evaluated
`range` expressions was mutating the shared state of the request and was not
safe against concurrent access, which could lead to crashes and even remote code
execution.

Before reading the rest of the article, run the following test against your
cluster:
```bash
kubectl get crd -o json | jq -r '.items[] | select(any(.spec.versions[].additionalPrinterColumns[]?; .jsonPath | test("range"))) | .metadata.name'
```

If you get any CRDs back, double check whether they contain a vulnerable `range`
expression and did not just match the substring `range`. If the `range`
expression is exploitable, remove or edit the respective
`additionalPrinterColumns` entry immediately.

Even if you got no CRDs back in the above command, apply the policy from the
[upstream
issue](https://github.com/kubernetes/kubernetes/issues/144789#:~:text=How%20do%20I%20mitigate%20this%20vulnerability%3F)
or the Kubewarden policy from below, and upgrade your cluster as soon as
possible!


## The Upstream Mitigation

The Kubernetes project published a `ValidatingAdmissionPolicy` and the
corresponding binding in the [security
advisory](https://github.com/kubernetes/kubernetes/issues/144789) that blocks
the creation of CRDs with any mention of `range` in the `jsonPath` of
`additionalPrinterColumns`:

```yaml
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: disallow-crd-printer-column-range
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups:   ["apiextensions.k8s.io"]
      apiVersions: ["v1"]
      operations:  ["CREATE", "UPDATE"]
      resources:   ["customresourcedefinitions"]
  validations:
  - expression: >-
      object.spec.versions.all(v,
        !has(v.additionalPrinterColumns) ||
        v.additionalPrinterColumns.all(c,
          !c.jsonPath.contains('range')
        )
      )
    message: "additionalPrinterColumns[].jsonPath must not contain 'range'"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: disallow-crd-printer-column-range
spec:
  policyName: disallow-crd-printer-column-range
  validationActions: ["Deny"]
```

This policy contains a CEL expression checking for the presence of `range` and
denying such a request. And request is the crucial part here, because Kubernetes
policies only apply when a request comes in matching the `resourceRules`. In
this case, the policy is only applied on incoming requests to `CREATE` and
`UPDATE` a CRD. That also implies that **existing** CRDs are unaffected by the
policy and a different mechanism must be used to identify already present
offenders.

This is where Kubewarden comes in. The Kubewarden Audit Scanner can find
existing offenders and help you remove or disable
them. [`kwctl`](https://docs.kubewarden.io/admission-controller/latest/en/reference/kwctl-cli.html),
the Kubewarden CLI, allows you to evaluate the policy before deployment, to test
whether it actually works, so that you don't accidentally break production. And
`kwctl` also allows you to compile policies using CEL expressions to
WebAssembly, for reduced size and improved performance.


## Adapting the Policy

The following steps assume you have a Kubernetes cluster with Kubewarden
(including Audit Scanner) installed, as well as `kubectl`, `kwctl`, and `jq`
available locally.

Kubewarden's CLI `kwctl` allows us to quickly convert the upstream mitigating
policy into a Kubewarden-native policy. Save the `ValidatingAdmissionPolicy`
into `vap.yaml`:
```yaml
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: disallow-crd-printer-column-range
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups:   ["apiextensions.k8s.io"]
      apiVersions: ["v1"]
      operations:  ["CREATE", "UPDATE"]
      resources:   ["customresourcedefinitions"]
  validations:
  - expression: >-
      object.spec.versions.all(v,
        !has(v.additionalPrinterColumns) ||
        v.additionalPrinterColumns.all(c,
          !c.jsonPath.contains('range')
        )
      )
    message: "additionalPrinterColumns[].jsonPath must not contain 'range'"
```

and the `ValidatingAdmissionPolicyBinding` into `binding.yaml`:
```yaml
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: disallow-crd-printer-column-range
spec:
  policyName: disallow-crd-printer-column-range
  validationActions: ["Deny"]
```

Now create the Kubewarden native `ClusterAdmissionPolicy` using `kwctl` via
`kwctl scaffold vap --policy vap.yaml --binding binding.yaml > policy.yaml`
yielding the following `ClusterAdmissionPolicy`:

```yaml
apiVersion: policies.kubewarden.io/v1
kind: ClusterAdmissionPolicy
metadata:
  name: disallow-crd-printer-column-range
spec:
  module: ghcr.io/kubewarden/policies/cel-policy:latest
  settings:
    failurePolicy: Fail
    validations:
    - expression: |-
        object.spec.versions.all(v,
          !has(v.additionalPrinterColumns) ||
          v.additionalPrinterColumns.all(c,
            !c.jsonPath.contains('range')
          )
        )
      message: additionalPrinterColumns[].jsonPath must not contain 'range'
  rules:
  - apiGroups:
    - apiextensions.k8s.io
    apiVersions:
    - v1
    resources:
    - customresourcedefinitions
    operations:
    - CREATE
    - UPDATE
  mutating: false
  mode: protect
```

We could immediately deploy it, or we can use this opportunity to explore how
`kwctl` allows us to first test the policy locally.


## Setting up a CustomResourceDefinition

To actually exercise the vulnerable code path, we would need a
CustomResourceDefinition that contains a valid `range` expression in
the `jsonPath` entry. That is (fortunately) not easily achievable. The
`jsonPath` entry in an `additionalPrinterColumns` only allows for "a simple JSON
path (i.e. with array notation)" (quoted from the [upstream
documentation](https://kubernetes.io/docs/reference/kubernetes-api/apiextensions/custom-resource-definition-v1/#CustomResourceColumnDefinition))
and thus sneaking in a real `range` expression in a template will be rejected by
the API server's validator. E.g. if we tried to deploy a CRD with the following
`additionalPrinterColumns`:
```yaml
      additionalPrinterColumns:
        - name: Ports
          type: string
          jsonPath: '{range .spec.ports[*]}{.}{" "}{end}'
```
then the API server rejects it with an error message:
```ShellSession
❯ kubectl apply -f crd.yaml
The CustomResourceDefinition "test" is invalid: spec.additionalPrinterColumns[0].JSONPath: Invalid value: "{range .spec.ports[*]}{.}{\" \"}{end}": must be a simple json path starting with .
```

For the purpose of this tutorial, we will therefore fall back to a CRD that is a
deliberate false positive matching the mitigating policy. Recall the CEL
expression from the mitigating policy:

```CEL
object.spec.versions.all(v,
  !has(v.additionalPrinterColumns) ||
  v.additionalPrinterColumns.all(c,
    !c.jsonPath.contains('range')
  )
)
```

The check is a rather crude substring match for the word `range`. Thus, we can
trigger a policy violation by including a legitimate field called `range` in
the `jsonPath`. For that, we conjure up the following CRD representing a
database:

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.demo.kubewarden
spec:
  group: demo.kubewarden
  scope: Namespaced
  names:
    plural: databases
    singular: database
    kind: Database
    shortNames: [db]
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                engine:
                  type: string
                primary:
                  type: string
                replicas:
                  type: array
                  items:
                    type: string
                network:
                  type: object
                  properties:
                    range:
                      type: string
      additionalPrinterColumns:
        - name: Engine
          type: string
          jsonPath: .spec.engine
        - name: Primary
          type: string
          jsonPath: .spec.primary
        - name: Network
          type: string
          jsonPath: .spec.network.range
```

Save the CRD in `db-crd.yaml`. Additionally we need a second CRD that will pass
the policy. We create it by renaming the `range` property to `span`:

```bash
sed 's|range|span|' db-crd.yaml > db-crd-pass.yaml
```


## Testing the Policy Locally

It is generally advisable to test a policy before deploying it in production,
especially for cluster-wide policies. `kwctl` allows us to test exactly that,
first by creating requests that we wish to test and then evaluating these
requests using a policy locally.

The event that we care about is the creation of the CRD violating the policy. We
create it using `kwctl`:
```bash
kwctl scaffold admission-request \
    --operation CREATE \
    --object db-crd.yaml > create-db.json
```
And we construct the create event for the CRD that should pass the policy
accordingly:
```bash
kwctl scaffold admission-request \
    --operation CREATE \
    --object db-crd-pass.yaml > create-db-pass.json
```

Note, `kwctl` connects to your live cluster to create the correct payload. If
your cluster is not reachable or none has been configured, then `kwctl` will
have to replace certain values with placeholders.

With the request payload in place, we can test the previously created
`policy.yaml` against the payloads. First, test the violating CRD CREATE
request, which is correctly rejected:

```ShellSession
❯ kwctl run --request-path create-db.json policy.yaml | jq
  Successfully pulled policy from ghcr.io/kubewarden/policies/cel-policy:latest
{
  "uid": "705ab4f5-6393-11e8-b7cc-42010a800002",
  "allowed": false,
  "status": {
    "message": "additionalPrinterColumns[].jsonPath must not contain 'range'",
    "code": 400
  },
  "auditAnnotations": null,
  "warnings": null
}
```

Then test that the CREATE request for the CRD with the renamed fields passes:
```ShellSession
❯ kwctl run --request-path create-db-pass.json policy.yaml | jq
  Successfully pulled policy from ghcr.io/kubewarden/policies/cel-policy:latest
{
  "uid": "705ab4f5-6393-11e8-b7cc-42010a800002",
  "allowed": true,
  "auditAnnotations": null,
  "warnings": null
}
```

Thereby, we have successfully tested the policy before deploying it.


## Finding What Breaks Before Breaking It

Testing a policy locally with `kwctl` is a great helper, but as we have seen, it
is limited to checking individual requests. That also implies that to fully
assess the impact on an existing cluster, we'd have to collect all relevant
requests against it, which is infeasible in practice.

Fortunately, we don't have to. Kubewarden allows us to deploy policies in
monitor mode first; violations are only reported, not
blocked. [Audit Scanner](https://docs.kubewarden.io/admission-controller/latest/en/howtos/audit-scanner.html)
collects these violations and allows us to tweak policies or resources
accordingly. Once we are satisfied with the policy, we switch it to protect
mode, at which point violating requests are blocked.

We can try this in practice by deploying our database CRD with the `range`
keyword **before** applying any policies:
```bash
kubectl apply -f db-crd.yaml
```

Then, we deploy the `ClusterAdmissionPolicy` in monitor mode. For that, we
modify the spec of the policy. We set `mode` to `monitor` and add the property
`backgroundAudit` set to `true`:

```yaml
---
apiVersion: policies.kubewarden.io/v1
kind: ClusterAdmissionPolicy
metadata:
  name: disallow-crd-printer-column-range
spec:
  module: ghcr.io/kubewarden/policies/cel-policy:latest
  settings:
    failurePolicy: Fail
    validations:
    - expression: |-
        object.spec.versions.all(v,
          !has(v.additionalPrinterColumns) ||
          v.additionalPrinterColumns.all(c,
            !c.jsonPath.contains('range')
          )
        )
      message: additionalPrinterColumns[].jsonPath must not contain 'range'
  rules:
  - apiGroups:
    - apiextensions.k8s.io
    apiVersions:
    - v1
    resources:
    - customresourcedefinitions
    operations:
    - CREATE
    - UPDATE
  mutating: false
  # monitor instead of protect
  mode: monitor
  # enable audit-scanner
  backgroundAudit: true
```

Deploy the policy using `kubectl apply -f policy.yaml`.

Next, we will trigger a manual Audit Scanner job, but first we must verify
whether the `audit-scanner` `ServiceAccount` has the necessary permission to
list CRDs so it can audit them:

```ShellSession
❯ kubectl auth can-i list crds \
      --as="system:serviceaccount:kubewarden:audit-scanner"
Warning: resource 'customresourcedefinitions' is not namespace scoped in group 'apiextensions.k8s.io'

no
```

If you got a `yes`, then skip the following step. If the output was `no`, like
in the output above, then we need to grant the `audit-scanner` `ServiceAccount`
permission to read CRDs. We achieve that by creating a `ClusterRole` and a
`ClusterRoleBinding`.

```yaml
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kubewarden-audit-crd-reader
rules:
  - apiGroups: ["apiextensions.k8s.io"]
    resources: ["customresourcedefinitions"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: kubewarden-audit-crd-reader
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: kubewarden-audit-crd-reader
subjects:
  - kind: ServiceAccount
    name: audit-scanner
    namespace: kubewarden
```

Save the role and the binding in `audit-scanner-rbac.yaml` and apply it via
`kubectl apply -f audit-scanner-rbac.yaml`. The `kubectl auth can-i` command
that we tried previously should now print `yes`.

Next, we trigger a manual Audit Scanner job from its CronJob and wait for it to
complete:

```ShellSession
❯ JOB=manual-scan
❯ kubectl -n kubewarden create job \
  --from=cronjob/audit-scanner "$JOB"
job.batch/manual-scan created

❯ kubectl -n kubewarden wait \
  --for=condition=complete job/"$JOB" \
  --timeout=120s
job.batch/manual-scan condition met
```

Once the job has finished, we can query the created `ClusterReport`:
```ShellSession
❯ kubectl get clusterreports -o wide
NAME                                   KIND                       NAME                                                  PASS   FAIL   WARN   ERROR   SKIP   AGE
030edd04-9c32-4e42-8072-9a3c0a21e242   CustomResourceDefinition   apiauths.hub.traefik.io                               1      0      0      0       0      1m
07ca81bd-fd02-488f-b25e-14644480d854   CustomResourceDefinition   addons.k3s.cattle.io                                  1      0      0      0       0      1m
08505435-eadd-480a-8043-c7585fe77503   CustomResourceDefinition   tlsoptions.traefik.io                                 1      0      0      0       0      1m
13cecd13-3f41-4ffe-b49f-eae44ed72d00   CustomResourceDefinition   serverstransports.traefik.io                          1      0      0      0       0      1m
# and a lot more
```

As the number of reports is quite large, we help ourselves find the ones that
failed (i.e. that show policy violations) using a harmless `range`
expression to obtain the CRD and the report's name:
```ShellSession
❯ kubectl get clusterreports \
      -o jsonpath='{range .items[?(@.summary.fail>0)]}{"CRD: "}{.scope.name}{", name: "}{.metadata.name}{"\n"}{end}'
CRD: databases.demo.kubewarden, name: c41b080c-91c7-453a-8b40-29bf6af98456
```

Inspecting the only report by its name reveals the reason for the failure:

```ShellSession
❯ kubectl get clusterreports c41b080c-91c7-453a-8b40-29bf6af98456 -o yaml
apiVersion: openreports.io/v1alpha1
kind: ClusterReport
metadata:
  creationTimestamp: "2026-12-15T14:08:33Z"
  generation: 1
  labels:
    app.kubernetes.io/managed-by: kubewarden
    kubewarden.io/audit-scanner-run-uid: 67885672-444e-472f-bd46-6149c68f9554
    kubewarden.io/policyreport-version: v2
  name: c41b080c-91c7-453a-8b40-29bf6af98456
  ownerReferences:
  - apiVersion: apiextensions.k8s.io/v1
    kind: CustomResourceDefinition
    name: databases.demo.kubewarden
    uid: c41b080c-91c7-453a-8b40-29bf6af98456
  resourceVersion: "184627"
  uid: 5f9ff96e-7eb5-4c19-bafe-3ad350ced8ac
results:
- message: additionalPrinterColumns[].jsonPath must not contain 'range'
  policy: kw.cap.disallow-crd-printer-column-range
  properties:
    policy-name: disallow-crd-printer-column-range
    policy-resource-version: "161649"
    policy-uid: 81a913b5-3b58-43bf-81f9-a12b18e2ca23
    validating: "true"
  resourceSelector: {}
  result: fail
  scored: true
  severity: info
  source: kubewarden
  timestamp:
    nanos: 0
    seconds: 1797343713
scope:
  apiVersion: apiextensions.k8s.io/v1
  kind: CustomResourceDefinition
  name: databases.demo.kubewarden
  resourceVersion: "157526"
  uid: c41b080c-91c7-453a-8b40-29bf6af98456
source: ""
summary:
  error: 0
  fail: 1
  pass: 0
  skip: 0
  warn: 0
```

We see that the `CustomResourceDefinition` with the name
`databases.demo.kubewarden` caused a violation of the policy
`disallow-crd-printer-column-range`. This is the expected failure that we
reproduced locally beforehand. However, nothing was blocked yet, as the policy
is in monitor mode.

The more important information is that this is the only report with a failure
count. We already verified the violation beforehand. But we couldn't verify
that it would be **the only violation**. With Audit Scanner, we have verified
that it is the only CRD causing a policy violation, without changing or
**breaking** anything.


## Enforcing the Policy and Next Steps

We have successfully deployed the mitigation policy for CVE-2026-124275 with
Kubewarden and verified that it does not break the cluster. Before switching to
protect mode, clean up the demo CRD and the manual Audit Scanner job so they are
not left behind:
```bash
kubectl delete -f db-crd.yaml
kubectl -n kubewarden delete job manual-scan
```

The last important step is to switch the policy into protect mode:
```bash
kubectl patch clusteradmissionpolicy \
  disallow-crd-printer-column-range \
  --type=merge \
  -p '{"spec":{"mode":"protect"}}'
```

And with that, we have successfully applied the mitigating policy. But there is
still ample room for improvement. For instance, we can compile the policy into
WebAssembly. This feature has been introduced in `kwctl` in version 1.39 and
results in a significantly smaller and faster policy. Find out more about
compiling CEL to WebAssembly in the
[tutorial](https://docs.kubewarden.io/admission-controller/1.39/en/tutorials/writing-policies/CEL/02-compile-cel-to-wasm.html).
