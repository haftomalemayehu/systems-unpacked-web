# GitOps promotion without giving CI production credentials

**Draft — November 30, 2026.** Audience: senior platform engineers and cloud architects. Illustrative architecture; not a claim of deployed personal experience.

SEO title: Safe Kubernetes GitOps Promotion with Argo CD
Meta description: Design digest-based Kubernetes releases with GitOps, scoped Argo CD access, environment approvals, drift detection and tested rollback.

## The problem

A build pipeline that can deploy directly to every cluster is convenient until its credentials are compromised or a release targets the wrong environment. A platform should make the normal release path easy while separating the authority to build software from the authority to change production. GitOps offers a useful boundary: CI produces artifacts and proposes desired state, while a cluster-side reconciler applies approved changes. This is not a guarantee of safety. Git write permissions, controller privileges, artifact provenance and the quality of review all become part of the deployment trust model.

## Architecture

Use an application repository for source and tests, a registry for immutable images, and a separate configuration repository for environment manifests. CI builds once, tests the artifact, records its digest and opens a configuration pull request. Development and staging reconcile their own approved revisions. Production promotion proposes the same digest, rather than rebuilding from a tag. An Argo CD controller watches the approved production path and reconciles it using a restricted identity. Telemetry flows to the platform's monitoring system independently of Git.

Diagram specification: source repository → CI → registry; CI → configuration PR → approval → environment Git path → Argo CD → Kubernetes namespace. Show the production approval and controller authorization as distinct trust boundaries.

Separate environments by repository or directory according to ownership and blast radius. Separate clusters can provide stronger isolation than namespaces, but increase cost and maintenance. A directory is not an authorization boundary by itself: enforce branch protection, ownership review and controller destination restrictions. The configuration repository should not contain plaintext credentials.

## A release contract

The platform team defines a small release contract: immutable image digest, source commit, build identity, test evidence, target environment, owner and rollback candidate. A pull request should show exactly which workload and digest change. Reviewers should not need to interpret generated noise from unrelated applications. A promotion bot can prepare the change, but it should not bypass production approval. Use short-lived registry credentials and scoped repository permissions; avoid giving the build job a production kubeconfig.

The following Kustomize overlay illustrates digest selection. The placeholder must be replaced by the actual verified digest from the registry. The base Deployment must use the matching image name.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
images:
  - name: registry.example.com/payments
    digest: sha256:REPLACE_WITH_VERIFIED_DIGEST
```

Render the overlay before review with `kubectl kustomize environments/prod`. Validate the resulting manifest against the target Kubernetes version and platform policies. A server-side dry run against a dedicated test cluster can catch admission failures, but requires authorized cluster access and is not a substitute for a real rollout. Never silently substitute a mutable image tag if digest resolution fails.

## Reconciliation policy

A minimal production Application might initially use manual synchronization while the team validates the approval and recovery model:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payments-prod
  namespace: argocd
spec:
  project: payments-prod
  source:
    repoURL: https://git.example.com/platform/config.git
    targetRevision: main
    path: environments/prod/payments
  destination:
    server: https://kubernetes.default.svc
    namespace: payments-prod
```

This assumes the AppProject already exists, the namespace is provisioned, and the controller is authorized to access the repository and destination. Configure the project to allow only the required source repositories, destinations and resource kinds. Do not rely on the Application's namespace field alone to limit the controller's privileges. Keep cluster-scoped resources and namespace provisioning in a separate, more tightly controlled platform workflow.

Once the team trusts its release gates, it may choose automated sync with self-healing and pruning explicitly disabled at first. Argo CD documents these as distinct options; enabling automatic synchronization does not automatically mean deletion or drift repair is enabled. Test each behavior separately. Pruning can remove resources that disappear from desired state, so protect stateful and shared resources and review deletion plans. Self-healing can reverse emergency changes; document how authorized operators suspend reconciliation before a break-glass intervention.

## Promotion is not health

A successful reconciliation says that the desired configuration was applied, not that customers can use the service. Require workload readiness, synthetic requests and application-level signals. For a payment service, monitor error rate, latency and duplicate-processing indicators. Compare the new release with a pre-release baseline using a meaningful observation window and sufficient traffic. Define what happens when the signal is inconclusive: hold promotion rather than interpreting missing data as success.

A deployment can pass Kubernetes readiness checks while failing downstream requests. Include a representative transaction in a test environment and make sure test data cannot trigger real financial operations. Use a rollout controller if progressive delivery is required; ordinary GitOps reconciliation is not itself a canary analysis engine. Decide who owns the health gates and how the release system receives their results.

## Recovery and drift

Prefer reverting the configuration commit to a known-good digest. The previous image must still exist and be compatible with current configuration and database schema. A Git revert does not undo an irreversible database migration. Use expand-and-contract schema changes, test mixed-version compatibility and define separate data recovery procedures. For an emergency manual rollback, coordinate with the reconciler: Argo CD documents restrictions on rollback when automated sync is enabled. Avoid a race in which the controller immediately restores the failed revision.

Drift is useful evidence, not merely an annoyance. Distinguish authorized emergency changes, controller-managed fields and unauthorized mutations. Ignore only specific fields with a documented owner and reason. Broad ignore rules can conceal security regressions. When a hotfix is necessary, record the incident, reconcile the intended state back into Git, and re-enable normal controls after validation.

## Security and operational trade-offs

A compromised configuration repository can be as damaging as compromised deployment credentials. Require independent review of production changes, protect workflow definitions, and restrict bot tokens. Verify artifact signatures or attestations with an admission policy where feasible; a digest identifies bytes but does not establish who built them. Keep secrets in an approved secret-management system and grant workloads narrowly scoped identities. Audit controller actions and repository changes, and ensure logs do not expose credentials.

Centralized reconciliation reduces the number of direct cluster clients but concentrates authority in the controller. Scope controllers and projects by trust boundary, monitor reconciliation errors and queue delays, and test loss of registry or Git access. GitOps is eventually reconciled state, not a distributed transaction across clusters. If several services must change together, design compatible interfaces and explicit sequencing instead of assuming atomic multi-application deployment.

## Validation checklist

Before enabling production automation, run these exercises in an isolated environment:

1. Promote a tested digest and confirm the rendered manifest, deployed image identity and application health.
2. Attempt a prohibited destination or resource kind and verify that policy rejects it.
3. Introduce a controlled drift change and observe the chosen self-healing behavior.
4. Remove a disposable resource from Git and verify the configured pruning policy.
5. Simulate a bad release, revert the commit, and measure recovery through a real synthetic transaction.
6. Simulate unavailable Git or registry access and verify alerting and recovery.
7. Verify that CI cannot directly authenticate to production and that the promotion bot cannot bypass required review.

Record timestamps, expected and observed results, controller events and any deviations. These examples have not been executed; all validation is pending.

## Conclusion

A good GitOps platform makes safe promotion routine. Build once, identify artifacts immutably, review desired-state changes, scope reconciliation authority and verify customer-facing health. Start with explicit approval and conservative deletion behavior. Increase automation only after the team has demonstrated recovery and understands the controller's failure modes.

## References

- Argo CD, Automated Sync Policy, release 3.3 documentation, accessed November 30, 2026: https://argo-cd.readthedocs.io/en/release-3.3/user-guide/auto_sync/
- Argo CD, Automated Sync Policy, current documentation, accessed November 30, 2026: https://argo-cd.readthedocs.io/en/latest/user-guide/auto_sync/
- Further implementation references to verify before publication: https://argo-cd.readthedocs.io/en/stable/user-guide/projects/ and https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/

Publication gate: verify remaining references, render example manifests with actual digest and test cluster, review accessibility and SEO, obtain explicit owner approval. Keep this Markdown draft out of public navigation until approved.
