# GitOps with Argo CD: Kubernetes Deployment, Promotion, and Rollback

**Team 4** — Jakub Wilk, Thomas Rafetseder, Esmin Alekic

## Description

We will build a GitOps workflow that deploys a versioned web service to Kubernetes and promotes releases from development to production through GitHub pull requests. The project will demonstrate how Argo CD keeps a running cluster in sync with Git, repairs configuration drift, and applies a rollback recorded in Git.

## Motivation

With GitOps, the desired state of the cluster is stored in Git, and Argo CD
makes sure the cluster always matches it. Every change is reviewed and
reversible.

However, Argo CD only checks whether pods start correctly. A release that
starts fine but returns errors or responds slowly still reaches all users at
once, and someone has to notice the problem and roll back manually.

We address this with canary releases using Argo Rollouts. Traffic shifts
gradually to the new version (5% → 25% → 50% → 100%) while Prometheus checks
error rate and latency. If a threshold is exceeded, the rollout is aborted and
rolled back automatically.

## Scope

- Run one local Kubernetes cluster using kind, with separate `dev` and `prod` namespaces.
- Build and containerize a Java Spring Boot HTTP service with `/version` and `/health` endpoints. Version the source code in Git and host it on GitHub.
- Keep a shared Kubernetes manifest base and two Kustomize overlays in the same GitHub repository.
- Configure one Argo CD Application per environment, with automated sync and self-healing enabled. Review production configuration changes through pull requests.

## Milestones

| Milestone | Completion criteria |
|---|---|
| Demo app and release images | Two container images are published with distinct digests. Their `/version` endpoints report `v1` and `v2`, respectively. |
| Cluster and GitOps integration | A fresh kind cluster runs both environments, and Argo CD reports both applications as Synced and Healthy. |
| Promotion, drift repair, and rollback | All four demo scenarios pass. The team records the observed versions, sync statuses, and drift recovery time. |
| Documentation and presentation | Whole team can reproduce the demo by following `README.md`. The presentation slides and speaking parts are ready. |

## Demo Scenarios

| Scenario | Action | Expected result |
|---|---|---|
| Deploy to development | Merge a change to the image digest in the `dev` overlay. | Argo CD applies the change. `/version` reports `v2` in `dev` and `v1` in `prod`. |
| Promote to production | Review and merge a pull request that sets the `prod` image digest to the one running in `dev`. | The `prod` application becomes healthy, and `/version` reports `v2`. The pull request records the promoted image digest. |
| Repair drift | Manually scale the `prod` Deployment from two replicas to one. | Argo CD restores the declared count of two replicas. Record how long it takes from the manual change until both replicas are ready. |
| Roll back | Revert the production promotion commit in Git. | `/version` reports `v1` in `prod` and `v2` in `dev`. Git history records both the promotion and the rollback. |

## Responsibilities

### Jakub — Application and Build Pipeline (approx. 15 h)

| Task | Estimated hours |
|---|---:|
| Build a Spring Boot service with `/version` and `/health` endpoints and add tests. | 4 |
| Create a multi-stage Dockerfile and test the image locally. | 2 |
| Set up GitHub Actions to build and push `v1` and `v2` images to GHCR, recording their digests. | 4 |
| **Scenario 1:** Deploy to development by changing the image digest in the `dev` overlay and verify the result. | 1.5 |
| Document how to build the app and publish images in `README.md`. | 1.5 |
| Prepare slides for his part of the presentation. | 2 |

### Thomas — Cluster and Argo CD (approx. 15.5 h)

| Task | Estimated hours |
|---|---:|
| Create the kind configuration, namespaces, and a bootstrap script for a fresh cluster. | 3 |
| Install Argo CD and set up UI and CLI access. | 2 |
| Create two Argo CD Application manifests with automated sync, self-healing, and pruning. | 2 |
| Debug sync and health issues until both applications are Synced and Healthy. | 2 |
| **Scenario 3:** Repair drift and write a script to measure the time from scaling until both replicas are Ready. | 3 |
| Document cluster and Argo CD setup in `README.md`. | 1.5 |
| Prepare slides for his part of the presentation. | 2 |

### Esmin — Kustomize and Promotion Workflow (approx. 16 h)

| Task | Estimated hours |
|---|---:|
| Create a Kustomize base with a Deployment using two replicas, a Service, probes, and resource settings. | 3 |
| Create `dev` and `prod` overlays with image digests. | 2 |
| Set up branch protection, CODEOWNERS, and a pull request template for production changes. | 1 |
| **Scenario 2:** Promote a release through a pull request. | 2 |
| **Scenario 4:** Roll back by reverting the promotion commit. | 1.5 |
| Collect results, including versions, sync statuses, and timings. | 1 |
| Document the demo scenarios step by step in `README.md`. | 1.5 |
| Prepare slides for her part of the presentation. | 2 |
