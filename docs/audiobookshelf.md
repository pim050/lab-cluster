# Capstone: Audiobookshelf

Started: 2026-12-21

## Assignment

> Deploy the application "Audiobookshelf". Everything must be done through GitOps!
>
> **Stage 1**
> - The application should use port 3005
> - This should be configured through a ConfigMap
> - It should have a ClusterIP service using port 3005
> - Access the application through a port-forward and upload an audio file.
>
> **Stage 2**
> - Add persistent volumes for all of the suggested volumes in the Audiobookshelf documentation.
> - Audiobooks and configuration should persist when you restart the pod.
>
> **Stage 3**
> - Run Audiobookshelf as the "node" user (meaning: not running it as root) and make it accessible from the public internet.
> - The tunnel secret should be encrypted with SOPS and deployed through Flux.

## Sources

- [audiobookshelf.org](https://audiobookshelf.org/): official Audiobookshelf website
- [Audiobookshelf documentation: Introduction](https://audiobookshelf.org/docs/documentation/introduction/)
- [advplyr/audiobookshelf](https://github.com/advplyr/audiobookshelf): source code repository on GitHub
- [Kubernetes documentation](https://kubernetes.io/docs/)
  - [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
  - [Service](https://kubernetes.io/docs/concepts/services-networking/service/)

## Use of AI

I use [Claude Code](https://claude.com/claude-code) (Anthropic) during this project, within these constraints:

**Claude does**
- Set up the structure of this log (this file's layout and section headings)
- Help with documentation: wording, structure, recording failures and fixes clearly
- Answer general Git/GitHub and tooling questions that aren't part of the assignment

**Claude does not**
- Write, edit or review the manifests under `apps/`, or any other part of the solution
- Give hints, solution steps or troubleshooting answers for the stages
- Run commands against the cluster

If I'm stuck, Claude may at most point me to the relevant page in the [Kubernetes documentation](https://kubernetes.io/docs/). All design decisions, manifests, debugging and fixes in this project are my own work.

## Design

- Overall approach:
- Decisions:
- Open questions:

---

## Stage 1: Deploy, ConfigMap, ClusterIP

**Requirements**
- [ ] App listens on port 3005
- [ ] Port set via a ConfigMap
- [ ] ClusterIP Service on port 3005
- [ ] Port-forward works and an audio file uploads

**Design / thoughts**
- Groundwork done: folder structure, staging kustomization, namespace.
- Next: design `apps/base/audiobookshelf/kustomization.yaml` and decide how the image is pulled in.
- Source for container details (image, ports, volumes, env): the official Docker Compose file from the Audiobookshelf docs, translated to Kubernetes manifests.
- The ClusterIP is declared through `service.yaml` (a Service of type ClusterIP). The ClusterIP is something different from the application port.
- The application port is 3005. It's currently hardcoded in `deployment.yaml`, but it still needs to be set through a ConfigMap.

**Log**

<!-- Template, newest entry on top:
### YYYY-MM-DD: title
**Did:**
**Result:**
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:**
-->

### 2026-12-21: Activated service.yaml, traced the kustomization chain
**Did:** Uncommented `service.yaml` in `apps/base/audiobookshelf/kustomization.yaml`. Then checked the whole reference chain:
1. `apps/staging/kustomization.yaml` → lists `audiobookshelf`
2. `apps/staging/audiobookshelf/kustomization.yaml` → points to `../../base/audiobookshelf/`
3. `apps/base/audiobookshelf/kustomization.yaml` → lists `namespace.yaml`, `deployment.yaml`, `service.yaml`
**Result:** Not pushed yet. `kubectl kustomize apps/staging/audiobookshelf/` renders without errors: Namespace, Service and Deployment all present, `namespace: audiobookshelf` applied to the Service and Deployment. Whether it meets the Stage 1 requirements and actually runs is only known after the push.
**Failed:** `kubectl apply -k apps/staging/audiobookshelf --dry-run=server` → `namespace/audiobookshelf created (server dry run)`, then twice `Error from server (NotFound): namespaces "audiobookshelf" not found`. First suspect: `namespace.yaml`.
**Fix:** No manifest error: a server dry run doesn't really create the namespace, so the other objects (Deployment, Service) can't be validated in it. The namespace itself was accepted. Full dry-run check only works once the namespace exists.
**Learned:** Configs can be tested before pushing: `kubectl kustomize apps/staging/audiobookshelf` (renders the overlay as Flux would see it) and `kubectl apply -k apps/staging/audiobookshelf --dry-run=server` (asks the cluster whether it would accept it, without changing anything).
**Commit/PR:**

### 2026-12-21: service.yaml
**Did:** Wrote `apps/base/audiobookshelf/service.yaml`. Used the example from the Kubernetes docs Service page as a template and compared it with my linkding Service. Result: Service `audiobookshelf`, selector `app: audiobookshelf`, `port: 3005`.
**Note from the docs** (kept as a comment in the file): "A Service can map any incoming port to a targetPort. By default and for convenience, the targetPort is set to the same value as the port field."
**Result:** Not pushed yet.
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:**

### 2026-12-21: Base kustomization.yaml
**Did:** Noticed `apps/base/audiobookshelf/kustomization.yaml` was missing. Created it with linkding's as an example and rewrote it: `namespace: audiobookshelf`, resources `namespace.yaml` and `deployment.yaml`. Commented-out entries (`storage.yaml`, `service.yaml`, `pvc.yaml`) are reminders for files that still need to be made.
**Result:** Not pushed yet.
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:**

### 2026-12-21: Redid deployment.yaml from Kubernetes docs example
**Did:** Rewrote `apps/base/audiobookshelf/deployment.yaml` based on the docs example instead of the linkding copy. Deployment `audiobookshelf-deployment`, label `app: audiobookshelf`, 1 replica, container `audiobookshelf` with image `ghcr.io/advplyr/audiobookshelf:3.0.0`, `containerPort: 3005`. Removed the commented-out linkding leftovers.
**Note to self:** port 3005 is hardcoded for now; in a later revision define it through a ConfigMap.
**Result:** Not pushed yet.
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:**

### 2026-12-21: Kubernetes docs: Deployment
**Did:** Looked up Deployments in the Kubernetes docs (Concepts → Workloads → Workload Management → Deployments) and found the reference example manifest (`nginx-deployment`). Decided to redo my `deployment.yaml` from the docs instead of from my linkding copy.
**Result:**
**Failed:**
**Fix:**
**Learned:** Where Deployment lives in the Kubernetes docs structure, and that each concept page has a minimal example manifest to start from.
**Commit/PR:**

### 2026-12-21: First deployment.yaml from linkding template
**Did:** Wrote `apps/base/audiobookshelf/deployment.yaml` using linkding's deployment as a template. Active: Deployment `audiobookshelf`, 1 replica, label `app: audiobookshelf`, container image `ghcr.io/advplyr/audiobookshelf:3.0.0`. Commented out for later stages: volumes/PVC and volumeMounts (Stage 2), pod/container securityContext (Stage 3), envFrom secretRef, and the container port.
**Note to self:** the port should not be hardcoded here but come from a ConfigMap (`configmap.yaml`), per the Stage 1 requirement.
**Result:** Not pushed yet, so not reconciled by Flux.
**Failed:** Unknown until pushed.
**Fix:** Unknown until pushed.
**Learned:** I'm using my notes as a guide for the groundwork and copying from earlier files, using my own apps (linkding) as a template. I haven't checked the Kubernetes docs: a missed opportunity to learn how to navigate their structure.
**Commit/PR:**

### 2026-12-21: Namespace manifest
**Did:** Created `apps/base/audiobookshelf/namespace.yaml`: a `Namespace` named `audiobookshelf`.
**Result:**
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:**

### 2026-12-21: Staging kustomization from linkding template
**Did:** Copied `apps/staging/linkding/kustomization.yaml` to `apps/staging/audiobookshelf/` to use linkding as a template. Adapted it: `namespace: audiobookshelf`, and `resources` now only points to `../../base/audiobookshelf/`.
**Result:**
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:**

### 2026-12-21: Registered app in staging
**Did:** Added `audiobookshelf` to the `resources` list in `apps/staging/kustomization.yaml`, next to `linkding`.
**Result:**
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:**

### 2026-12-21: Folder structure and base files
**Did:** Created `apps/base/audiobookshelf/` and `apps/staging/audiobookshelf/`, following the linkding layout (base + staging overlay). Audiobookshelf isn't deployed as a Helm chart, so instead of `repository.yaml` and `release.yaml` (as used for kube-prometheus-stack) I'm using plain manifests: `namespace.yaml`, `deployment.yaml`, `service.yaml` and `pvc.yaml`.
**Result:** Folders created.
**Failed:** –
**Fix:** –
**Learned:** Git doesn't track empty folders; they only show up in a commit once they contain a file.
**Commit/PR:**

**Proof it's done**

---

## Stage 2: Persistent volumes

**Requirements**
- [ ] A PVC for every volume the Audiobookshelf docs suggest
- [ ] Audiobooks and config survive a pod restart

**Design / thoughts**

**Log**

**Proof it's done**

---

## Stage 3: Non-root + public access

**Requirements**
- [ ] Runs as the `node` user, not root
- [ ] Reachable from the public internet
- [ ] Tunnel secret encrypted with SOPS, deployed by Flux

**Design / thoughts**

**Log**

**Proof it's done**

---

## Next step

- [x] ~~Design `apps/base/audiobookshelf/kustomization.yaml`~~
- Work out the image for the Deployment, using the Docker Compose file as reference
- [x] ~~Redo `deployment.yaml` based on the Kubernetes docs example~~
- Look up the objects I'm using (Deployment, Service, ConfigMap) in the Kubernetes docs, to learn how the docs are structured
- [x] ~~Write `service.yaml`: ClusterIP Service for Stage 1~~
- Write a ConfigMap for the application port (3005) and use it instead of the hardcoded port
