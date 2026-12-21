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
  - [Use Port Forwarding to Access Applications in a Cluster](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)
  - [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
  - [Configure a Pod to Use a ConfigMap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/)

## Use of AI

I use [Claude Code](https://claude.com/claude-code) (Anthropic) during this project, within these constraints:

**Claude does**
- Set up the structure of this log (this file's layout and section headings)
- Help with documentation: wording, structure, recording failures and fixes clearly
- Answer general Git/GitHub and tooling questions that aren't part of the assignment
- Suggest general `kubectl` commands for inspecting and testing (e.g. `kubectl kustomize`, `--dry-run=server`, `kubectl get ... -o yaml`), without saying what the outcome should be. Where this happened, the log entry says so.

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
- **Approach after first working connection (2026-12-21):** the pod works in its basic state (no ports in `deployment.yaml`, port-forward 8080:80). That's the fixed baseline. From here, add the ConfigMap and experiment in `configmap.yaml` instead of changing the working `deployment.yaml`: one change at a time, so a failure points to the last change.
- **Decision (2026-12-21):** Two options: fix the connection with the current file structure, or add the ConfigMap into the mix now (harder, more moving parts). Chose to keep the ConfigMap out for now and get the connection working first.
- Draft ConfigMap for later: placed as `apps/base/audiobookshelf/configmap.yaml`, but not yet listed in `kustomization.yaml` (so Flux ignores it), not tested:
  ```yaml
  apiVersion: v1
  kind: ConfigMap
  metadata:
    name: audiobookshel-configmap
  data:
    port: 3005
    type: ClusterIP
  ```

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

### 2026-12-21: Port-forward test: connection failed
**Did:** Found a port-forward example in the Kubernetes docs and ran it against the pod:
```
kubectl port-forward -n audiobookshelf <pod-name> 3005:3005
```
**Result:** The port-forward itself started (`Forwarding from 127.0.0.1:3005 -> 3005`), but the connection failed as soon as I opened it.
**Failed:**
```
Handling connection for 3005
E1221 16:00:13 portforward.go:549] "An error occurred forwarding" err="error forwarding port 3005 to pod ...:
failed to connect to localhost:3005 inside namespace ..., IPv4: dial tcp4 127.0.0.1:3005: connect: connection refused
IPv6 dial tcp6: address localhost: no suitable address found" localPort=3005 remotePort=3005
error: lost connection to pod
```
**Investigating:** Looked in the official Docker Compose file for clues:
```yaml
services:
  audiobookshelf:
    image: ghcr.io/advplyr/audiobookshelf:latest
    # ABS runs on port 13378 by default. If you want to change
    # the port, only change the external port
    ports:
      - 13378:80
```
Not sure yet how to interpret this. How containers handle networking/ports is something I don't fully grasp yet. To read: Kubernetes docs, Concepts → Services, Load Balancing, and Networking.
**Ruled out: indentation.** Suspected `- containerPort: 3005` in `deployment.yaml` needed 2 more spaces. Checked how the cluster stored the Deployment (`kubectl get deployment audiobookshelf-deployment -n audiobookshelf -o yaml`):
```yaml
      containers:
      - image: ghcr.io/advplyr/audiobookshelf:3.0.0
        imagePullPolicy: IfNotPresent
        name: audiobookshelf
        ports:
        - containerPort: 3005
          protocol: TCP
```
`containerPort` sits under `ports`, with the defaulted `protocol: TCP` next to it at the same indentation, so the cluster read it correctly. Indentation was not the issue.
*Note: the `kubectl get ... -o yaml` command was suggested by Claude; I wouldn't have found it on my own yet. The conclusion is my own.*
**Checked containerPort** (command found myself on the Kubernetes docs port-forward page):
```
kubectl get pod -n audiobookshelf <pod-name> --template='{{(index (index .spec.containers 0).ports 0).containerPort}}{{"\n"}}'
3005
```
**Inside the pod (after break):**
```
kubectl exec -it -n audiobookshelf <pod-name> -- sh        # works
kubectl exec -it -n audiobookshelf <pod-name> -- /bin/bash # doesn't: image has no bash
```
**Found in my own notes (Docker ports):**
```
-p HOST_PORT:CONTAINER_PORT
docker run -d -p 8080:80 nginx
# localhost:8080 gets forwarded to port 80 INSIDE THE CONTAINER
```
**Experiment: back to a basic state** (branch `wip/stage1-port`, not deployed):
- `kustomization.yaml`: commented out `service.yaml`
- `deployment.yaml`: commented out the whole `ports:` block (`containerPort: 3005`, `hostPort: 3005`)
- Applied locally with `kubectl apply -k apps/staging/audiobookshelf/` (Flux suspend/apply/resume method suggested by Claude). Output: `namespace/audiobookshelf configured`, `deployment.apps/audiobookshelf-deployment configured`, plus a harmless warning per object about the missing `kubectl.kubernetes.io/last-applied-configuration` annotation (objects were created by Flux, not `kubectl apply`; kubectl patches it automatically).
- **Gotcha 1:** first apply was undone: Flux wasn't suspended yet and re-applied `main` (`Applied revision: main@sha1:5e4e95a`). Checked with `kubectl get kustomization apps -n flux-system -o jsonpath='{.spec.suspend}'`, then suspended.
- **Gotcha 2:** after suspending and re-applying, a 5s-old pod still showed `3005/TCP`. `kubectl apply` only removes fields it applied itself (tracked in the `last-applied-configuration` annotation); the ports were added by Flux, so kubectl left them. Fixed by `kubectl delete deployment ...` + `kubectl apply -k ...` (explanation and fix from Claude; the method was Claude's suggestion in the first place).
- Outcome: new pod without any port in `kubectl describe pod`.
- **Looked inside the new pod** (`kubectl exec -it -n audiobookshelf <pod> -- sh`; note: space after `--`, `--sh` is read as a kubectl flag):
  ```
  /app # netstat -ntlp
  Proto Recv-Q Send-Q Local Address    Foreign Address  State   PID/Program name
  tcp        0      0 :::80            :::*             LISTEN  -
  /app # ps aux
  PID   USER     TIME  COMMAND
      1 root      0:00 tini -- node dist-server/index.js
      7 root      0:02 {MainThread} node dist-server/index.js
  ```
  Found myself: `netstat -ntlp` shows which port the app really listens on inside the container.
- **Port-forward 80:80 failed:**
  ```
  Unable to listen on port 80: ... listen tcp4 127.0.0.1:80: bind: permission denied
  ```
  Local side (my laptop): on Linux, ports below 1024 are privileged; a normal user can't open them (explained by Claude).
- **Port-forward 8080:80 works:** `kubectl port-forward -n audiobookshelf <pod> 8080:80`, then http://127.0.0.1:8080 shows the Audiobookshelf web UI. **First working connection!**
  - The first number (8080) is the outside: my laptop. The second (80) is the inside: the port in the pod.
**Fix:**
**Learned:** In `port-forward LOCAL:POD`, the first number is the outside (my machine), the second the inside (the pod). `netstat -ntlp` inside the pod shows which port the app really listens on.
**Commit/PR:**

### 2026-12-21: First push: pod running
**Did:** Committed and pushed the Stage 1 groundwork (namespace, deployment, service, kustomizations). Pushed, then checked the cluster in k9s.
**Result:** Flux deployed it. Audiobookshelf pod status `Running`, age 4m26s at time of checking.
**`kubectl describe pod` (first via k9s, then repeated with plain kubectl):**
```
Image:          ghcr.io/advplyr/audiobookshelf:3.0.0
Port:           3005/TCP
State:          Running (started Mon, 21 Dec 2026 15:46:06 +0100)
Ready:          True
Restart Count:  0
Environment:    <none>
Mounts:         only the default service account token (no volumes yet)
```
**Events:** Scheduled → Pulling image → Pulled (≈150 MB, 9.2s) → Created → Started. No warnings.
**Commands used (CKA-style, no k9s, typed from memory):**
```
kubectl get pods -n audiobookshelf
kubectl describe pod -n audiobookshelf <pod-name>
```
**Failed:** `git pull --rebase` refused to run with uncommitted changes.
**Fix:** Commit first, then `git pull --rebase`, then push.
**Learned:** Order of git commands matters (commit → pull → push). `flux reconcile kustomization apps --with-source` forces Flux to fetch and apply instead of waiting. In k9s, Shift+A sorts by age. But k9s and flux aren't available in the CKA exam, so practise the same checks with plain `kubectl`.
**Commit/PR:** `e9dbf87` feat(audiobookshelf): add namespace, deployment and service

### 2026-12-21: Activated service.yaml, traced the kustomization chain
**Did:** Uncommented `service.yaml` in `apps/base/audiobookshelf/kustomization.yaml`. Then checked the whole reference chain:
1. `apps/staging/kustomization.yaml` → lists `audiobookshelf`
2. `apps/staging/audiobookshelf/kustomization.yaml` → points to `../../base/audiobookshelf/`
3. `apps/base/audiobookshelf/kustomization.yaml` → lists `namespace.yaml`, `deployment.yaml`, `service.yaml`
**Result:** Not pushed yet. `kubectl kustomize apps/staging/audiobookshelf/` renders without errors: Namespace, Service and Deployment all present, `namespace: audiobookshelf` applied to the Service and Deployment. Whether it meets the Stage 1 requirements and actually runs is only known after the push.
**Failed:** `kubectl apply -k apps/staging/audiobookshelf --dry-run=server` → `namespace/audiobookshelf created (server dry run)`, then twice `Error from server (NotFound): namespaces "audiobookshelf" not found`. First suspect: `namespace.yaml`.
**Fix:** No manifest error: a server dry run doesn't really create the namespace, so the other objects (Deployment, Service) can't be validated in it. The namespace itself was accepted. Full dry-run check only works once the namespace exists.
**Learned:** Configs can be tested before pushing: `kubectl kustomize apps/staging/audiobookshelf` (renders the overlay as Flux would see it) and `kubectl apply -k apps/staging/audiobookshelf --dry-run=server` (asks the cluster whether it would accept it, without changing anything). *Both commands were suggested by Claude.*
**Commit/PR:** `e9dbf87`

### 2026-12-21: service.yaml
**Did:** Wrote `apps/base/audiobookshelf/service.yaml`. Used the example from the Kubernetes docs Service page as a template and compared it with my linkding Service. Result: Service `audiobookshelf`, selector `app: audiobookshelf`, `port: 3005`.
**Note from the docs** (kept as a comment in the file): "A Service can map any incoming port to a targetPort. By default and for convenience, the targetPort is set to the same value as the port field."
**Result:** Not pushed yet.
**Failed:**
**Fix:**
**Learned:** If `spec.type` is omitted, a Service defaults to `ClusterIP`. Verified in the cluster:
```
kubectl get svc -n audiobookshelf
NAME             TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)    AGE
audiobookshelf   ClusterIP   <internal>   <none>        3005/TCP   29m
```
**Update:** Added `type: ClusterIP` explicitly anyway, with a comment that it's the default. Not pushed yet. My plan: port and type should eventually be configured through `configmap.yaml`, but first I want it to run like this.
**Commit/PR:** `e9dbf87`

### 2026-12-21: Base kustomization.yaml
**Did:** Noticed `apps/base/audiobookshelf/kustomization.yaml` was missing. Created it with linkding's as an example and rewrote it: `namespace: audiobookshelf`, resources `namespace.yaml` and `deployment.yaml`. Commented-out entries (`storage.yaml`, `service.yaml`, `pvc.yaml`) are reminders for files that still need to be made.
**Result:** Not pushed yet.
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:** `e9dbf87`

### 2026-12-21: Redid deployment.yaml from Kubernetes docs example
**Did:** Rewrote `apps/base/audiobookshelf/deployment.yaml` based on the docs example instead of the linkding copy. Deployment `audiobookshelf-deployment`, label `app: audiobookshelf`, 1 replica, container `audiobookshelf` with image `ghcr.io/advplyr/audiobookshelf:3.0.0`, `containerPort: 3005`. Removed the commented-out linkding leftovers.
**Note to self:** port 3005 is hardcoded for now; in a later revision define it through a ConfigMap.
**Result:** Not pushed yet.
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:** `e9dbf87`

### 2026-12-21: Kubernetes docs: Deployment
**Did:** Looked up Deployments in the Kubernetes docs (Concepts → Workloads → Workload Management → Deployments) and found the reference example manifest (`nginx-deployment`). Decided to redo my `deployment.yaml` from the docs instead of from my linkding copy.
**Result:**
**Failed:**
**Fix:**
**Learned:** Where Deployment lives in the Kubernetes docs structure, and that each concept page has a minimal example manifest to start from.
**Commit/PR:** `e9dbf87`

### 2026-12-21: First deployment.yaml from linkding template
**Did:** Wrote `apps/base/audiobookshelf/deployment.yaml` using linkding's deployment as a template. Active: Deployment `audiobookshelf`, 1 replica, label `app: audiobookshelf`, container image `ghcr.io/advplyr/audiobookshelf:3.0.0`. Commented out for later stages: volumes/PVC and volumeMounts (Stage 2), pod/container securityContext (Stage 3), envFrom secretRef, and the container port.
**Note to self:** the port should not be hardcoded here but come from a ConfigMap (`configmap.yaml`), per the Stage 1 requirement.
**Result:** Not pushed yet, so not reconciled by Flux.
**Failed:** Unknown until pushed.
**Fix:** Unknown until pushed.
**Learned:** I'm using my notes as a guide for the groundwork and copying from earlier files, using my own apps (linkding) as a template. I haven't checked the Kubernetes docs: a missed opportunity to learn how to navigate their structure.
**Commit/PR:** `e9dbf87`

### 2026-12-21: Namespace manifest
**Did:** Created `apps/base/audiobookshelf/namespace.yaml`: a `Namespace` named `audiobookshelf`.
**Result:**
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:** `e9dbf87`

### 2026-12-21: Staging kustomization from linkding template
**Did:** Copied `apps/staging/linkding/kustomization.yaml` to `apps/staging/audiobookshelf/` to use linkding as a template. Adapted it: `namespace: audiobookshelf`, and `resources` now only points to `../../base/audiobookshelf/`.
**Result:**
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:** `e9dbf87`

### 2026-12-21: Registered app in staging
**Did:** Added `audiobookshelf` to the `resources` list in `apps/staging/kustomization.yaml`, next to `linkding`.
**Result:**
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:** `e9dbf87`

### 2026-12-21: Folder structure and base files
**Did:** Created `apps/base/audiobookshelf/` and `apps/staging/audiobookshelf/`, following the linkding layout (base + staging overlay). Audiobookshelf isn't deployed as a Helm chart, so instead of `repository.yaml` and `release.yaml` (as used for kube-prometheus-stack) I'm using plain manifests: `namespace.yaml`, `deployment.yaml`, `service.yaml` and `pvc.yaml`.
**Result:** Folders created.
**Failed:** –
**Fix:** –
**Learned:** Git doesn't track empty folders; they only show up in a commit once they contain a file.
**Commit/PR:** `e9dbf87`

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

**Where I stopped (2026-12-21, break):**
- Stage 1: pod runs, Service is ClusterIP on 3005, but the port-forward connection fails (`connection refused`, see log).
- Untested change in `deployment.yaml`: added `hostPort: 3005` under `ports`. Committed on branch `wip/stage1-port`, **not on main**, so Flux doesn't deploy it.
- `configmap.yaml` drafted, not listed in `kustomization.yaml`.

**When I come back:**
- [ ] `git switch wip/stage1-port` and `git pull`
- [ ] Write down what each port number means (13378, 80, both 3005s in the port-forward) and check them against the Service and port-forward docs
- [ ] Test the deployment change without pushing to main (suspend Flux + `kubectl apply -k`, or a separate `kubectl run` test pod)
- [ ] If it works: merge into main and push
- [ ] Then: ConfigMap for the port (Stage 1 requirement)

**Done:**
- [x] ~~Design `apps/base/audiobookshelf/kustomization.yaml`~~
- [x] ~~Redo `deployment.yaml` based on the Kubernetes docs example~~
- [x] ~~Write `service.yaml`: ClusterIP Service for Stage 1~~
