# GitOps with Argo CD: Kubernetes Deployment, Promotion, and Rollback

**Team 4** — Jakub Wilk, Thomas Rafetseder, Esmin Alekic

## Description

We will build a GitOps workflow that deploys a versioned web service to Kubernetes and promotes releases from development to production through GitHub pull requests. Argo CD will keep the cluster configuration in sync with Git, while Argo Rollouts will gradually introduce new production versions using canary releases.

Prometheus will collect per-version request metrics to determine whether a release should continue or abort. We will deliberately deploy a faulty version to demonstrate automatic detection and recovery to the stable version. 
An aborted rollout will also trigger a Discord notification containing the affected application, attempted image, and abort status.

We will compare two release validation policies under healthy, faulty, and low-traffic conditions. Using repeatable experiments, 
we will measure detection time and failed requests to evaluate how the policies affect release reliability. 
The project will include reproducible setup instructions and a live demonstration of successful promotion, automatic abort, and a follow-up Git change that records the recovery.

## Motivation

With GitOps, the desired state of the cluster is stored in Git. Argo CD continuously compares the running cluster with this configuration and,
when automatic synchronization is enabled, applies the required changes.
Pull requests provide a review process, and Git history makes configuration changes traceable and reversible.

A successful deployment, however, does not guarantee that an application behaves correctly.
A release may pass its readiness checks while returning errors or responding slowly. 
Without validation based on application metrics, these problems can affect users and require manual intervention.

We address this with canary releases using Argo Rollouts. The new version is introduced gradually while Prometheus collects error-rate and latency metrics. 
Argo Rollouts evaluates these measurements against defined thresholds and automatically aborts a faulty release, 
restoring service through the stable version.

## Scope

- Run one local Kubernetes cluster using kind, with separate `dev` and `prod` namespaces.
- Build and containerize a Java Spring Boot HTTP service with `/version`, `/health`, and a request-processing endpoint. Store the source code on GitHub, publish images to GHCR, and reference them by digest.
- Provide healthy releases and a deliberately faulty release that returns HTTP errors while continuing to pass its readiness check.
- Keep a shared Kubernetes manifest base and two Kustomize overlays in the same GitHub repository.
- Configure one Argo CD Application per environment, with automated sync and self-healing enabled. Review production configuration changes through pull requests.
- Use Argo Rollouts for gradual production releases with target canary replica proportions of 20%, 60%, and 100%. Measure the observed traffic distribution.
- Expose per-version request metrics through Spring Boot Actuator and Micrometer, and collect them with Prometheus.
- Configure analysis rules that evaluate the canary error rate and automatically abort faulty releases, restoring the stable version. Prevent automatic approval when metrics are missing or request volume is insufficient.
- Send a Discord notification through Argo Rollouts Notifications when a rollout aborts, including the application, environment, attempted image digest, and abort status.
- Compare two validation policies with different observation windows using repeatable load tests. Measure detection time, failed requests, and rollout outcomes.
- Document setup, deployment, promotion, automatic recovery, and the follow-up Git revert or fix in the README. 

## Milestones

| Milestone | Owner | Completion criteria |
|---|---|---|
| Demo app and release images | Jakub Wilk | Three container images (`v1`, `v2`, faulty `v3`) are published with distinct digests. The app exposes Prometheus metrics. A load generator produces traffic for the demo. |
| Cluster, GitOps, and monitoring | Thomas Rafetseder | A fresh kind cluster runs both environments. Argo CD reports both applications as Synced and Healthy. NGINX Ingress, Argo Rollouts, and Prometheus are installed. |
| Manifests and basic scenarios | Esmin Alekic | Kustomize base and overlays use a Rollout. Promotion, drift repair, and rollback scenarios pass, and results are recorded. |
| Canary release and automatic rollback | Esmin Alekic (analysis), Thomas Rafetseder (traffic routing) | The faulty release is detected and rolled back automatically. Time until abort and failed requests are recorded. |
| Documentation and presentation | All team members | The team can reproduce the demo by following `README.md`. The presentation slides and speaking parts are ready. |

## Demo Scenarios

| Scenario | Action | Expected result |
|---|---|---|
| Deploy to development | Merge a change to the image digest in the `dev` overlay. | Argo CD applies the change. `/version` reports `v2` in `dev` and `v1` in `prod`. |
| Promote to production | Review and merge a pull request that sets the `prod` image digest to the one running in `dev`. | Traffic shifts gradually to `v2`. The `prod` application becomes healthy, and `/version` reports `v2`. The pull request records the promoted image digest. |
| Repair drift | Manually scale the `prod` Rollout from two replicas to one. | Argo CD restores the declared count of two replicas. Record how long it takes from the manual change until both replicas are ready. |
| Roll back | Revert the production promotion commit in Git. | `/version` reports `v1` in `prod` and `v2` in `dev`. Git history records both the promotion and the rollback. |
| Faulty release | Merge a pull request that sets the `prod` image to `v3`. | The canary receives a small share of traffic, the analysis fails, and the rollout is aborted. All traffic returns to the stable version without manual action. Record the time until the abort and the number of failed requests. |

### Jakub — Application and Build Pipeline 

| Task | Estimated hours |
|---|---:|
| Build a Spring Boot service with `/version`, `/health`, and a request-processing endpoint, and add tests. | 4 |
| Implement healthy releases and a faulty release with a configurable HTTP error rate that continues to pass readiness checks. | 2 |
| Expose per-version request metrics through Spring Boot Actuator and Micrometer. | 3 |
| Create a multi-stage Dockerfile and test the image locally. | 2 |
| Set up GitHub Actions to build and push release images to GHCR, recording their digests. | 4 |
| Deploy a release to `dev` by changing its image digest and verify the result. | 1 |
| Document the application, failure injection, metrics, and build pipeline in `README.md`. | 2 |
| Support integration testing and prepare his presentation section. | 3 |

### Thomas — Cluster, Argo CD, and Observability 

| Task | Estimated hours |
|---|---:|
| Create the kind configuration, namespaces, and a bootstrap script for a fresh cluster. | 3 |
| Install Argo CD and Argo Rollouts, and configure UI and CLI access. | 3 |
| Create two Argo CD Applications with automated sync, self-healing, and pruning, and verify synchronization. | 3 |
| Install Prometheus and configure collection of the application's per-version metrics. | 3 |
| Implement a repeatable load generator and export request outcomes and timestamps. | 3 |
| Verify the setup on a fresh cluster and document infrastructure and observability in `README.md`. | 3 |
| Support integration testing and prepare his presentation section. | 3 |

### Esmin — Canary Releases and Evaluation 

| Task | Estimated hours |
|---|---:|
| Create a shared Kustomize base with a Service, probes, resource settings, and environment overlays using image digests. | 3 |
| Configure the production Argo Rollouts resource with five desired replicas and canary stages of 20%, 60%, and 100%. | 3 |
| Implement two Prometheus-based analysis policies with different observation windows, including handling of insufficient traffic and missing metrics. | 4 |
| Configure Discord notifications for aborted rollouts, with the webhook URL supplied through a Kubernetes Secret. | 2 |
| Implement and verify production promotion through a pull request and recovery through a follow-up Git revert or fix. | 2 |
| Run both policies against healthy, faulty, and low-traffic scenarios three times each, and summarize the results with Thomas. | 3 |
| Document the release rules, demo scenarios, results, and limitations in `README.md`. | 2 |
| Support integration testing and prepare her presentation section. | 3 |
