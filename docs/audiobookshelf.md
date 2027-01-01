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
- [Audiobookshelf documentation: Install: Docker](https://audiobookshelf.org/docs/documentation/install/docker): suggested volumes (Stage 2)
- [advplyr/audiobookshelf](https://github.com/advplyr/audiobookshelf): source code repository on GitHub
- [Kubernetes documentation](https://kubernetes.io/docs/)
  - [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
  - [Service](https://kubernetes.io/docs/concepts/services-networking/service/)
  - [Use Port Forwarding to Access Applications in a Cluster](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)
  - [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
  - [Configure a Pod to Use a ConfigMap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/)
  - [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) (Stage 2)
  - [Volumes → hostPath](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath) (Stage 2)
  - [Volumes → local](https://kubernetes.io/docs/concepts/storage/volumes/#local) (Stage 2)
  - [Configure a Security Context for a Pod or Container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) (Stage 3)
  - [Configure a Pod to Use a PersistentVolume for Storage](https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/) (Stage 2)

## Use of AI

I use [Claude Code](https://claude.com/claude-code) (Anthropic) during this project, within these constraints: (full description of how we work together: [claudecoach-audiobookshelf.md](claude-coach/claudecoach-audiobookshelf.md))

**Claude does**
- Set up the structure of this log (this file's layout and section headings)
- Help with documentation: wording, structure, recording failures and fixes clearly
- Answer general Git/GitHub and tooling questions that aren't part of the assignment
- Suggest general `kubectl` commands for inspecting and testing (e.g. `kubectl kustomize`, `--dry-run=server`, `kubectl get ... -o yaml`), without saying what the outcome should be. Where this happened, the log entry says so.

**Claude does not**
- Write, edit or review the manifests under `apps/`, or any other part of the solution
- Give hints, solution steps or troubleshooting answers for the stages
- Run commands against the cluster

If I'm stuck, Claude may at most point me to the relevant page in the official documentation of the tool I'm working with (e.g. [Kubernetes](https://kubernetes.io/docs/), [Flux](https://fluxcd.io/flux/), [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) or [SOPS](https://getsops.io/docs/)). All design decisions, manifests, debugging and fixes in this project are my own work.

## Design

- Overall approach: I drafted a flowchart/roadmap for how to set up a new app (Obsidian: `Homelab OS/New app recipe.canvas`) and tried to follow it. My notes and roadmap keep me on track for now; in time this will be committed to memory more and more.
- Decisions:
  - **Stage 2 (2026-12-24):** `ReadWriteOnce`, keep the Deployment at 1 replica, and create 4 separate PVCs. Server-side storage in a local main folder on the server: `/srv/k8s/<app>/<pvc>`, so `/srv/k8s/audiobookshelf/<name of pvc>`.
  - **Storage location (2027-01-01):** not the default StorageClass (`local-path`, which picks its own path under `/var/lib/rancher/k3s/storage/`). I want to declare myself where the data goes.
  - **PersistentVolume (2027-01-01):** statically created `local` PVs, **one per folder** under `/srv/k8s/audiobookshelf/` (confirmed by the test: 1 PV binds only 1 PVC), bound to node `prodesk01`. `storageClassName: local-storage` on PVs and PVCs. No `hostPath` in the Deployment.
  - **Folder naming (2026-12-24):** naming options suggested by Claude (`/poddata/<app>/<pvc>`, `/apps/<app>/data/<pvc>`, `/srv/k8s/<app>/<pvc>`). **My choice and reason, in my own words:** `/srv/k8s/<app>/<pvc>`. There won't be a lot of folders in here, and with a reasonable folder name it's easy to navigate. Adding `/<app>/backup` later would still make sense 8 months later when browsing through the filesystem. Keeping true to a Linux standard is smart now, and builds muscle memory for the future.
- Open questions: I'm still grasping the topology and flow of the chain, starting from where it begins in Flux.

---

## Stage 1: Deploy, ConfigMap, ClusterIP

**Requirements**
- [x] App listens on port 3005 (verified with `netstat -ntlp` in the pod)
- [x] Port set via a ConfigMap (`PORT` in `audiobookshelf-configmap`, loaded with `envFrom`)
- [x] ClusterIP Service on port 3005 (`kubectl get svc`: ClusterIP, 3005/TCP; port-forward via `svc/audiobookshelf` works, upload done through it)
- [x] Port-forward works and an audio file uploads (port-forward directly to the pod, uploaded a file and played it back in the browser)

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
**Looked up `hostPort`** (Kubernetes API reference, container ports):
> hostPort (integer): the number of port to expose on the host. If specified, this must be a valid port number, 0 < x < 65536. If HostNetwork is specified, this must match ContainerPort. *Most containers do not need this.*

My interpretation: `hostPort` should be the external port. (To verify by testing on the branch.)

**ConfigMap, revised** (`apps/base/audiobookshelf/configmap.yaml`):
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: audiobookshel-configmap
data:
  hostPort: 3005
  type: ClusterIP
```
Removed `type: ClusterIP` from the ConfigMap: the Service type only belongs in `service.yaml`.

Added `configmap.yaml` to `resources` in `apps/base/audiobookshelf/kustomization.yaml`.

Open question: how do the values in the ConfigMap get pulled into `deployment.yaml`? To read: Configure a Pod to Use a ConfigMap (Kubernetes docs, Tasks).

**Connected ConfigMap to Deployment:**
- `configmap.yaml`: fixed name typo (`audiobookshel-configmap` → `audiobookshelf-configmap`), data now only `hostPort: 3005`.
- `deployment.yaml`: added to the container:
  ```yaml
  envFrom:
  - configMapRef:
      name: audiobookshelf-configmap
  ```
- Dry run failed:
  ```
  kubectl apply -k apps/staging/audiobookshelf/ --dry-run=server
  namespace/audiobookshelf unchanged (server dry run)
  deployment.apps/audiobookshelf-deployment configured (server dry run)
  Error from server (BadRequest): ... ConfigMap in version "v1" cannot be handled as a ConfigMap:
  json: cannot unmarshal number into Go struct field ConfigMap.data of type string
  ```
  "doh": the dry run caught it before applying.
  **Fix:** quoted the value: `hostPort: '3005'`. ConfigMap `data` values must be strings, so a bare number fails.
  Re-ran the dry run after the fix: success.
  ```
  namespace/audiobookshelf unchanged (server dry run)
  configmap/audiobookshelf-configmap created (server dry run)
  deployment.apps/audiobookshelf-deployment configured (server dry run)
  ```
- Applied for real, checked inside the new pod with `netstat -ntlp`: app still listens on **80**. The ConfigMap is applied, but the app's port didn't change.
- `kubectl exec -n audiobookshelf <pod> -- env` (command suggested by Claude) shows `hostPort=3005`: the ConfigMap value **does** reach the container as an environment variable. So question 1 (does the value arrive?) = yes. Open: question 2, does the app understand this variable? Check the Audiobookshelf docs.
- Audiobookshelf docs, environment variables, section **Network**:
  | Variable | Default | Description |
  |---|---|---|
  | `HOST` | | The host Audiobookshelf binds to. Use 127.0.0.1 for localhost only, or leave unset for all interfaces. |
  | `PORT` | | The TCP port Audiobookshelf will listen on. |
- My conclusion: the ConfigMap key `hostPort` needs to be `HOST`. To test.
- Looked at the `env` output again: next to my `hostPort=3005` there's already `PORT=80`, set by the image. That's the variable the app uses for its port. **Got it.**
- Changed the ConfigMap key to `PORT`, applied, checked with `netstat -ntlp` inside the new pod: **app listens on 3005!** Port is now set through the ConfigMap.
- Uncommented `service.yaml` in `kustomization.yaml` again. My reasoning: the Service asks for port 3005 from outside the pod; since `targetPort` defaults to `port`, it's effectively 3005:3005 now. Type is ClusterIP.
- Connected at http://127.0.0.1:3005 **directly to the pod**: `kubectl port-forward -n audiobookshelf <pod> 3005:3005` was still running in another terminal. (Correction: I first thought this went through the Service, but local port 3005 was already taken by the pod port-forward, so the Service port-forward couldn't have opened it.) Route via the Service still to be verified.
- Stopped all old port-forwards (`ss -ltnp` showed two `kubectl` processes still holding 3005 and 8080), restarted `kubectl port-forward -n audiobookshelf svc/audiobookshelf 3005`: website came up immediately, **uploaded the audiobook through the Service route.** Route laptop 3005 → Service 3005 → pod 3005 verified.
- Set up the `root` account on first launch (password chosen myself, not logged here), **uploaded an audio file and played it back in the browser.**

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

**Stage 1: what I learned**
- **In my own words:** I was under the impression I had set it as 3005:3005, and I missed that the variable is declared as `PORT`, not `Port` or `port`.
- A Service is only a fixed address plus a forwarding rule (`port` → `targetPort` on pods matching the selector). It never checks whether the app actually listens. My Service was correct from the first push; it didn't connect until the app itself listened on 3005. *(Explanation by Claude after Stage 1 was solved.)*

  | When | Service | App in pod listens on | Result |
  |---|---|---|---|
  | First push | 3005 → pod:3005 | 80 (image default `PORT=80`) | `connection refused` |
  | Experiment (`service.yaml` commented out) | still there: `kubectl apply` doesn't delete | 80 | same |
  | `PORT: '3005'` in ConfigMap | 3005 → pod:3005 | 3005 | connects |
- `containerPort` in the Deployment is documentation for Kubernetes; the **app** decides which port it listens on (here via the `PORT` env var from its own docs). *(Explained by Claude after Stage 1 was solved.)*
- "Service exists" ≠ "endpoint exists" ≠ "app answers". Check each layer.
- If a test succeeds, check which route it took (two port-forwards on the same local port made a pod test look like a Service test).
- `kubectl apply` merges; it doesn't remove fields or objects another tool (Flux) created. Use delete + apply or `replace` to test removals.

**Proof it's done**

**GitOps** (2026-12-21): merged `wip/stage1-port` into `main` (`62ff950`), `flux resume kustomization apps` → `apps` Ready True, applied from `main`.

**Service** (2026-12-21):
```
kubectl get svc -n audiobookshelf
NAME             TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)    AGE
audiobookshelf   ClusterIP   <internal>   <none>        3005/TCP   7h47m
```

---

## Stage 2: Persistent volumes

**Requirements**
- [x] A PVC for every volume the Audiobookshelf docs suggest (4 PVCs: config, metadata, audiobooks, podcasts; each `Bound` to its own `local` PV)
- [x] Audiobooks and config survive a pod restart (uploaded podcast still there and playable after deleting the pod; login still works)

**Design / thoughts**
- **Volumes, in my own words:** I will need 4 separate volumes for `/config`, `/metadata`, `/audiobooks` and `/podcasts`. All these are on the pod side (right of the `:`).
- **Storage layout:** on the server side, my side (left of the `:`): a local main folder on the server, `/srv/k8s/audiobookshelf/<name of pvc>`: 1 folder per app name, and 1 subfolder per PVC. See *Decisions* at the top for the reasoning.
  - *Changed 2026-12-24: first plan was `/poddata/audiobookshelf/<volume>`, then `/apps/audiobookshelf/data/<name of pvc>`.*
  | Pod path | Server path | Holds (my expectation) |
  |---|---|---|
  | `/config` | `/srv/k8s/audiobookshelf/<name of pvc>` | To check inside the pod |
  | `/metadata` | `/srv/k8s/audiobookshelf/<name of pvc>` | Probably podcast images etc. |
  | `/audiobooks` | `/srv/k8s/audiobookshelf/<name of pvc>` | The `.mp3` files, or whatever format they are |
  | `/podcasts` | `/srv/k8s/audiobookshelf/<name of pvc>` | The audio files for podcasts |
- **How storage and deployment fit together, in my own words:**
  - `storage.yaml` will request the volume and claim it. Here the `accessMode: ReadWriteOnce` can be declared. Multiple nodes can still access the PVC.
    - **Checked in the docs** ([Access Modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes)):
      > ReadWriteOnce: the volume can be mounted as read-write by a single node. ReadWriteOnce access mode still can allow multiple pods to access (read from or write to) that volume when the pods are running on the same node. For single pod access, please see ReadWriteOncePod.
    - **Decision, in my own words:** With `ReadWriteOncePod` you limit access to the PVC to a single pod. However, to use this I need to use sidecars, and I don't want to bother with that just now. If I set the replicas of the Deployment to 1, I effectively create `ReadWriteOncePod`, without the extra work. So: `ReadWriteOnce` + 1 replica.
  - In `deployment.yaml` we tell Kubernetes about the internal path and the now available external path, so the claim can be mounted into the container. This is done with `volumeMounts`. My notes say this goes under `spec.template.spec.containers`.
- **Open: server path not declared yet (2026-12-24).** Noticed myself, after the dry run passed: I have not declared `/srv/k8s/audiobookshelf/<pvc>` as a path on the server side anywhere yet.
  - First idea: put it under `containers` → `volumeMounts` → `mountPath: /srv/k8s/...`. Dropped, see below.
  - **Corrected, in my own words:** `mountPath: "/config"` is the file location on the pod side. One line below is `name`. One line below that, I could add `hostPath:` → `path: "/srv/k8s/..."`. Not tried yet.
- **Open question: ebooks.** I was under the impression Audiobookshelf manages ebooks as well. They're probably in a subfolder of `/audiobooks`; if not, that will be a 5th folder with its own PVC.
- **Open question:** what's in `/config`? Check inside the pod.
- **Branch naming, in my own words:** I named the branch `wip/audiobookshelf-stage2-storage` (`wip/<project>-<stage>-<topic>`). This way multiple projects can use the same convention, because the branch name declares which project it belongs to.

**Log**

### 2027-01-01: Persistence test
**Plan (in my own words):**
1. Download a podcast.
2. Log in to Audiobookshelf.
3. Upload the podcast.
4. Delete the pod.
5. Log back in to Audiobookshelf, and expect to find the podcast.
**Did:**
- Port-forward through the Service: `kubectl port-forward -n audiobookshelf svc/audiobookshelf 3005`
- Logged in and uploaded the podcast.
- Deleted the pod; the Deployment created a new one. Restarted the port-forward.
**Result:** **The podcast is still there after the pod restart.** Played a small section of *Ali Baba and the 40 Bandits* in the browser.
**Failed:**
**Fix:**
**Learned (in my own words):** 1 PVC needs 1 PV of its own. You need a `kind: PersistentVolume` and a `kind: PersistentVolumeClaim`, and the deployment needs a StorageClass set.
*(Explanation by Claude after Stage 2 was solved: `storageClassName` is set on the **PV and the PVC** (both `local-storage`, so they match); the Deployment only refers to the PVC by `claimName`.)*
**Commit/PR:**

### 2027-01-01: First real test with Flux suspended
**Did:** Followed the *Recipe* (command reference), `storageClassName` still commented out:
```
$ flux suspend kustomization apps
✔ kustomization suspended
$ kubectl get kustomization apps -n flux-system -o jsonpath='{.spec.suspend}'
true
$ kubectl apply -k apps/staging/audiobookshelf/
persistentvolume/audiobookshelf-pv created
persistentvolumeclaim/audiobookshelf-audiobooks-pvc created
persistentvolumeclaim/audiobookshelf-config-pvc created
persistentvolumeclaim/audiobookshelf-metadata-pvc created
persistentvolumeclaim/audiobookshelf-podcasts-pvc created
deployment.apps/audiobookshelf-deployment configured

$ kubectl get pods -n audiobookshelf
NAME                                         READY   STATUS    RESTARTS   AGE
audiobookshelf-deployment-557449655c-6jqh6   1/1     Running   0          12s

$ kubectl get pv
NAME                                       CAPACITY   RECLAIM POLICY   STATUS      CLAIM                                          STORAGECLASS
audiobookshelf-pv                          15Gi       Delete           Available                                                  local-storage
pvc-28688d5c-...                           5Gi        Delete           Bound       audiobookshelf/audiobookshelf-podcasts-pvc     local-path
pvc-983d7787-...                           1Gi        Delete           Bound       audiobookshelf/audiobookshelf-config-pvc       local-path
pvc-b6a0c98c-...                           5Gi        Delete           Bound       audiobookshelf/audiobookshelf-audiobooks-pvc   local-path
pvc-b9eb7c75-...                           1Gi        Delete           Bound       audiobookshelf/audiobookshelf-metadata-pvc     local-path
pvc-aac4740c-...                           1Gi        Delete           Bound       linkding/linkding-data-pvc                     local-path

$ kubectl get pvc -n audiobookshelf
NAME                            STATUS   VOLUME                                     CAPACITY   STORAGECLASS
audiobookshelf-audiobooks-pvc   Bound    pvc-b6a0c98c-d069-49da-9999-04bab4fb192f   5Gi        local-path
audiobookshelf-config-pvc       Bound    pvc-983d7787-363a-485a-a733-463cf8fd91d2   1Gi        local-path
audiobookshelf-metadata-pvc     Bound    pvc-b9eb7c75-0d95-421a-bd3e-a2980f6c0660   1Gi        local-path
audiobookshelf-podcasts-pvc     Bound    pvc-28688d5c-1977-4eed-8eef-ab61b77ed0f9   5Gi        local-path
```
(Columns trimmed.)
**Result:** Pod `Running`. All 4 PVCs `Bound`, but to new `pvc-...` volumes with StorageClass `local-path`. My own `audiobookshelf-pv` (`local-storage`) is `Available`, with an empty CLAIM.
**Failed (in my own words):** In `kubectl get pv` I see the `audiobookshelf-pv` I declared, and 4 `pvc-...` volumes generated because of the unset `storageClassName`, similar to linkding's. So my PVCs used the default StorageClass (`local-path`) instead of my PV.
**Fix:** Set `storageClassName: ""` in all 4 PVCs in `storage.yaml`. Result of the next apply:
```
$ kubectl apply -k apps/staging/audiobookshelf/
namespace/audiobookshelf unchanged
configmap/audiobookshelf-configmap unchanged
service/audiobookshelf unchanged
persistentvolume/audiobookshelf-pv unchanged
deployment.apps/audiobookshelf-deployment unchanged
Error from server (Invalid): error when applying patch: ... (trimmed) ...
PersistentVolumeClaim "audiobookshelf-audiobooks-pvc" is invalid: spec: Forbidden: spec is immutable after creation except resources.requests and volumeAttributesClassName for bound claims
-  "StorageClassName": "local-path",
+  "StorageClassName": "",
```
The existing PVCs can't be changed: they were created with `local-path` in the first test.
Plan (in my own words): delete the 4 PVCs and apply again.
`kubectl delete pvc ...` hangs on `Terminating`. In my own words: the pod still wants to use the PVC.
Next (in my own words): I need to kill the pod first, by deleting the Deployment (recipe step 6).
```
$ kubectl delete deployments.apps -n audiobookshelf audiobookshelf-deployment
deployment.apps "audiobookshelf-deployment" deleted from audiobookshelf namespace
```
The Deployment is gone, and so are the 4 PVCs.
Applied again, keeping `storageClassName: ""` in all 4 PVCs and `storageClassName: local-storage` on the PV. In my own words: everything was created.
```
$ kubectl get pv
NAME                                       CAPACITY   RECLAIM POLICY   STATUS      CLAIM                        STORAGECLASS
audiobookshelf-pv                          15Gi       Delete           Available                                local-storage
pvc-aac4740c-...                           1Gi        Delete           Bound       linkding/linkding-data-pvc   local-path

$ kubectl get pvc -n audiobookshelf
NAME                            STATUS    VOLUME   CAPACITY   STORAGECLASS
audiobookshelf-audiobooks-pvc   Pending                                  
audiobookshelf-config-pvc       Pending                                  
audiobookshelf-metadata-pvc     Pending                                  
audiobookshelf-podcasts-pvc     Pending                                  

$ kubectl get pods -n audiobookshelf
NAME                                         READY   STATUS    RESTARTS   AGE
audiobookshelf-deployment-557449655c-8mms2   0/1     Pending   0          101s
```
**In my own words:** The PV is `Available`, which is good, but it's not bound. The PVCs are `Pending`: they're not connected to the PV. And the pod isn't launching: also `Pending`, 0/1 ready.
```
$ kubectl describe pvc audiobookshelf-config-pvc -n audiobookshelf
...
Events:
  Type    Reason         Age                  From                         Message
  Normal  FailedBinding  3s (x17 over 3m55s)  persistentvolume-controller  no persistent volumes available for this claim and no storage class is set
```
**Conclusion (in my own words):** If the class name isn't set, it will default to the default StorageClass. But I want `local-storage`, so I need to set that 4 times (in all 4 PVCs), matching the PV.
Plan (in my own words): kill the pod, delete the PVCs and reapply (PVCs are immutable).
Set `storageClassName: local-storage` in all 4 PVCs, deleted the Deployment and the PVCs, applied again. (Was too fast and didn't check after deleting the Deployment.)
```
$ kubectl get pv
NAME                CAPACITY   RECLAIM POLICY   STATUS   CLAIM                                          STORAGECLASS
audiobookshelf-pv   15Gi       Delete           Bound    audiobookshelf/audiobookshelf-audiobooks-pvc   local-storage
pvc-aac4740c-...    1Gi        Delete           Bound    linkding/linkding-data-pvc                     local-path

$ kubectl get pvc -n audiobookshelf
NAME                            STATUS    VOLUME              CAPACITY   STORAGECLASS
audiobookshelf-audiobooks-pvc   Bound     audiobookshelf-pv   15Gi       local-storage
audiobookshelf-config-pvc       Pending                                  local-storage
audiobookshelf-metadata-pvc     Pending                                  local-storage
audiobookshelf-podcasts-pvc     Pending                                  local-storage

$ kubectl get pods -n audiobookshelf
audiobookshelf-deployment-557449655c-jfp6f   0/1     Pending   0          79s
```
**Result:** First real binding to my own PV: `audiobookshelf-audiobooks-pvc` ↔ `audiobookshelf-pv`. The other 3 PVCs are still `Pending`, and so is the pod.
**Learned (in my own words):** There is only one volume created, but the claims need 4.
**Plan (in my own words):** 4 PVs, one per folder under `/srv/k8s/audiobookshelf`. That seems like a lot of work.
Added 3 more PVs to `storage.yaml`. The 4 PVs now (name, size, path as in the file), all with `storageClassName: local-storage`:

| PV | Size | `local.path` |
|---|---|---|
| `audiobookshelf-config-pv` | 1Gi | `/svr/k8s/audiobookshelf/config/` |
| `audiobookshelf-metadata-pv` | 1Gi | `/svr/k8s/audiobookshelf/metadata/` |
| `audiobookshelf-audiobooks-pv` | 5Gi | `/svr/k8s/audiobookshelf/audiobooks/` |
| `audiobookshelf-podcasts-pv` | 5Gi | `/svr/k8s/audiobookshelf/podcasts/` |

**Failed:** Typo in all 4 paths: `/svr/...` instead of `/srv/...` (compared with my *Folder naming* decision from 2026-12-24).
**Fix:** Changed `/svr` to `/srv` in all 4 PVs (after first forgetting to save the file: `:w`, or `:x` to save and close). Deleted the Deployment and the PVCs, then applied:
```
$ kubectl apply -k apps/staging/audiobookshelf/
persistentvolume/audiobookshelf-audiobooks-pv created
persistentvolume/audiobookshelf-config-pv created
persistentvolume/audiobookshelf-metadata-pv created
persistentvolume/audiobookshelf-podcasts-pv created
persistentvolumeclaim/audiobookshelf-audiobooks-pvc created
persistentvolumeclaim/audiobookshelf-config-pvc created
persistentvolumeclaim/audiobookshelf-metadata-pvc created
persistentvolumeclaim/audiobookshelf-podcasts-pvc created
deployment.apps/audiobookshelf-deployment created

$ kubectl get pv
NAME                           CAPACITY   RECLAIM POLICY   STATUS   CLAIM                                          STORAGECLASS    AGE
audiobookshelf-audiobooks-pv   5Gi        Delete           Bound    audiobookshelf/audiobookshelf-audiobooks-pvc   local-storage   26s
audiobookshelf-config-pv       1Gi        Delete           Bound    audiobookshelf/audiobookshelf-config-pvc       local-storage   26s
audiobookshelf-metadata-pv     1Gi        Delete           Bound    audiobookshelf/audiobookshelf-metadata-pvc     local-storage   26s
audiobookshelf-podcasts-pv     5Gi        Delete           Bound    audiobookshelf/audiobookshelf-podcasts-pvc     local-storage   26s
audiobookshelf-pv              15Gi       Delete           Failed   audiobookshelf/audiobookshelf-audiobooks-pvc   local-storage   118m
pvc-aac4740c-...               1Gi        Delete           Bound    linkding/linkding-data-pvc                     local-path      17d

$ kubectl get pvc -n audiobookshelf
NAME                            STATUS   VOLUME                         CAPACITY   STORAGECLASS
audiobookshelf-audiobooks-pvc   Bound    audiobookshelf-audiobooks-pv   5Gi        local-storage
audiobookshelf-config-pvc       Bound    audiobookshelf-config-pv       1Gi        local-storage
audiobookshelf-metadata-pvc     Bound    audiobookshelf-metadata-pv     1Gi        local-storage
audiobookshelf-podcasts-pvc     Bound    audiobookshelf-podcasts-pv     5Gi        local-storage

$ kubectl get pods -n audiobookshelf
audiobookshelf-deployment-557449655c-sf7gn   0/1     ContainerCreating   0          112s
```
**Result (in my own words):** This looks a lot better. **All 4 PVCs are `Bound`, each to its own PV.** I noticed the old `audiobookshelf-pv` (age 118m) is still there, now `Failed`. The Deployment is still `ContainerCreating`.
```
$ kubectl describe pod -n audiobookshelf audiobookshelf-deployment-557449655c-sf7gn
...
Warning  FailedMount  kubelet  MountVolume.NewMounter initialization failed for volume "audiobookshelf-metadata-pv" : path "/srv/k8s/audiobookshelf/metadata/" does not exist
Warning  FailedMount  kubelet  MountVolume.NewMounter initialization failed for volume "audiobookshelf-podcasts-pv" : path "/srv/k8s/audiobookshelf/podcasts/" does not exist
Warning  FailedMount  kubelet  MountVolume.NewMounter initialization failed for volume "audiobookshelf-config-pv" : path "/srv/k8s/audiobookshelf/config/" does not exist
Warning  FailedMount  kubelet  MountVolume.NewMounter initialization failed for volume "audiobookshelf-audiobooks-pv" : path "/srv/k8s/audiobookshelf/audiobooks/" does not exist
```
**In my own words:** I declared where the path on the server should be claimed, but it did not exist yet. I was under the impression the Deployment would create the folders.
**Fix:** Created the 4 folders on prodesk01 myself (with a `local` PV, I'm the provisioner). First set up SSH to the node (separate key `~/.ssh/id_homelab`, added with `kubectl debug node/prodesk01`; `ssh prodesk01`), then on prodesk01:
```
sudo mkdir -p /srv/k8s/audiobookshelf/{config,metadata,audiobooks,podcasts}
```
Removed the old `Failed` PV (`audiobookshelf-pv`). Result:
```
$ kubectl get pods -n audiobookshelf
NAME                                         READY   STATUS    RESTARTS   AGE
audiobookshelf-deployment-557449655c-sf7gn   1/1     Running   0          26m

$ kubectl get pv
NAME                           CAPACITY   STATUS   CLAIM                                          STORAGECLASS
audiobookshelf-audiobooks-pv   5Gi        Bound    audiobookshelf/audiobookshelf-audiobooks-pvc   local-storage
audiobookshelf-config-pv       1Gi        Bound    audiobookshelf/audiobookshelf-config-pvc       local-storage
audiobookshelf-metadata-pv     1Gi        Bound    audiobookshelf/audiobookshelf-metadata-pvc     local-storage
audiobookshelf-podcasts-pv     5Gi        Bound    audiobookshelf/audiobookshelf-podcasts-pvc     local-storage
pvc-aac4740c-...               1Gi        Bound    linkding/linkding-data-pvc                     local-path

$ kubectl get pvc -n audiobookshelf
NAME                            STATUS   VOLUME                         CAPACITY   STORAGECLASS
audiobookshelf-audiobooks-pvc   Bound    audiobookshelf-audiobooks-pv   5Gi        local-storage
audiobookshelf-config-pvc       Bound    audiobookshelf-config-pv       1Gi        local-storage
audiobookshelf-metadata-pvc     Bound    audiobookshelf-metadata-pv     1Gi        local-storage
audiobookshelf-podcasts-pvc     Bound    audiobookshelf-podcasts-pv     5Gi        local-storage
```
**Pod `Running` 1/1, all 4 PVCs `Bound` to my own 4 PVs on `/srv/k8s/audiobookshelf/`.** (Flux still suspended.)
**Failed (check against the Audiobookshelf docs):** Compared my `mountPath` lines with the right side of the `:` in the Docker snippet. In my own words: `mountPath` is `/app/config`, but it should be `/config` (same for metadata, audiobooks, podcasts). The `/app/...` paths came from my renaming on 2026-12-31.
**Learned (in my own words):** Somewhere the `/app/...` style snuck in from linkding (its data path is `/etc/linkding/data`), but Audiobookshelf needs `/config` etc. *(Claude: the `mountPath` isn't a naming convention you choose; it's where the **app** expects its data, so it comes from the app's own docs. Same lesson as `PORT` in Stage 1.)*
**Fix:** Changed the 4 `mountPath` lines back to `/config`, `/metadata`, `/audiobooks`, `/podcasts` in `deployment.yaml`. Deleted the pod; with `replicas: 1` the Deployment recreated it.
But the new pod still had the old paths: I hadn't applied the change first.
```
$ kubectl describe pod -n audiobookshelf audiobookshelf-deployment-557449655c-6qxjm | grep -A6 Mounts
    Mounts:
      /app/audiobooks from audiobookshelf-audiobooks-pvc (rw)
      /app/config from audiobookshelf-config-pvc (rw)
      /app/metadata from audiobookshelf-metadata-pvc (rw)
      /app/podcasts from audiobookshelf-podcasts-pvc (rw)
```
A recreated pod is built from the Deployment **in the cluster**, not from the file on disk. Next: `kubectl apply -k` first.
Applied, Kubernetes replaced the pod by itself (new ReplicaSet `668db75cbf`):
```
$ kubectl describe pod -n audiobookshelf audiobookshelf-deployment-668db75cbf-fm6z2 | grep -A6 Mounts
    Mounts:
      /audiobooks from audiobookshelf-audiobooks-pvc (rw)
      /config from audiobookshelf-config-pvc (rw)
      /metadata from audiobookshelf-metadata-pvc (rw)
      /podcasts from audiobookshelf-podcasts-pvc (rw)
```
Pod `Running`, `Ready: True`, `Restart Count: 0`, on `prodesk01`. **Mount paths now match the Audiobookshelf docs.**
(Placeholder gotcha again: `<new-pod-name>` typed literally gives a bash syntax error; `<` and `>` are special in bash.)
**Learned:**
**Commit/PR:**
**State:** Flux `apps` is **suspended**.

### 2027-01-01: Drafted the PersistentVolume
**Did:** Added a `kind: PersistentVolume` to `storage.yaml`, after a `---` below the last PVC. Based on the `local` example in the docs:
- `metadata.name: audiobookshelf-pv`
- `capacity.storage: 15Gi`, `volumeMode: Filesystem`, `accessModes: ReadWriteOnce`
- `persistentVolumeReclaimPolicy: Delete`, `storageClassName: local-storage`
- `local.path: /svr/k8s/audiobookshelf/`
- `nodeAffinity`: `kubernetes.io/hostname` `In` `prodesk01`
- Next, in my own words: I need to set `storageClassName`. It's still commented out (in the config PVC), but I need to set it to `""`.
- `deployment.yaml`: removed the `hostPath` and `path:` lines from all 4 `volumes` entries. In my own words: now it only declares 1 type there.
- Still thinking about `storageClassName`.
**Result:** Dry run passes:
```
$ kubectl apply -k apps/staging/audiobookshelf/ --dry-run=server
persistentvolume/audiobookshelf-pv created (server dry run)
persistentvolumeclaim/audiobookshelf-audiobooks-pvc created (server dry run)
persistentvolumeclaim/audiobookshelf-config-pvc created (server dry run)
persistentvolumeclaim/audiobookshelf-metadata-pvc created (server dry run)
persistentvolumeclaim/audiobookshelf-podcasts-pvc created (server dry run)
deployment.apps/audiobookshelf-deployment configured (server dry run)
```
Namespace, ConfigMap and Service `configured`, only the usual `last-applied-configuration` warnings. The `more than 1 volume type` error is gone.
**Failed:**
**Fix:**
**Learned (in my own words):** Storage is used in 3 places: declare the PV, declare the PVC, and in the Deployment bind the PV to the PVC.
**Commit/PR:**

### 2027-01-01: My picture of PV, PVC and volumeMounts
**Did:** Went over my notes from giving linkding persistent storage: a lot of similarities with Audiobookshelf.
**Result (my picture, in my own words):**
- The PVC is declared in `storage.yaml`.
- The PV is declared in `deployment.yaml` at `spec.volumes`.
- I think they're linked together at the container level, in `volumeMounts`. I was under the impression that the PVC, the volume and the connection between them happen there.
- Noticed: linkding's `mountPath` is `/etc/linkding/data`. With Audiobookshelf I've applied a newer naming convention (`/app/<folder>`).
- I have not declared a `kind: PersistentVolume` yet. But neither have I in linkding, and there it works with just a `storage.yaml` of kind PVC and a `deployment.yaml` of kind Deployment.
  - Open question: if there's no PV in my files, where does linkding's data end up on the server?
  - Looked it up in the cluster:
    ```
    $ kubectl get pvc -n linkding
    NAME                STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
    linkding-data-pvc   Bound    pvc-aac4740c-a929-4029-b224-df369304af98   1Gi        RWO            local-path     17d

    $ kubectl get storageclasses.storage.k8s.io
    NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
    local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  40d
    ```
    Typos on the way: `-O wide` (flag is lowercase `-o`) and `-A wide` (kubectl reads `wide` as a resource name; needs `-A -o wide`).
  - The PV behind linkding's PVC:
    ```
    $ kubectl describe pv pvc-aac4740c-a929-4029-b224-df369304af98
    Annotations:       local.path.provisioner/selected-node: prodesk01
                       pv.kubernetes.io/provisioned-by: rancher.io/local-path
    StorageClass:      local-path
    Status:            Bound
    Claim:             linkding/linkding-data-pvc
    Reclaim Policy:    Delete
    Access Modes:      RWO
    VolumeMode:        Filesystem
    Capacity:          1Gi
    Node Affinity:     kubernetes.io/hostname in [prodesk01]
    Source:
        Type:  LocalVolume (a persistent volume backed by local storage on a node)
        Path:  /var/lib/rancher/k3s/storage/pvc-aac4740c-a929-4029-b224-df369304af98_linkding_linkding-data-pvc
    ```
    My first read (in my own words): the path `/var/lib/rancher` looks like it lives inside a folder inside Rancher, but not in a specific declared folder in the node's filesystem?
    - *Note from Claude: `/var/lib/rancher/k3s/` is a normal folder on the node's disk (prodesk01), where k3s keeps its data.*
    - **In my own words:** Rancher itself provisioned it (`provisioned-by: rancher.io/local-path`). I've never set a `storageClass` in my config. Up until now that was a deliberate choice, following my notes and the setup from earlier modules.
    - **Decision (in my own words):** `local-path` is what it would default to with the current config. But I want to declare myself where it needs to go (`/srv/k8s/audiobookshelf/<pvc>`).
  - Found in the docs: [Volumes → local](https://kubernetes.io/docs/concepts/storage/volumes/#local). Key lines:
    > Local volumes can only be used as a statically created PersistentVolume. Dynamic provisioning is not supported.

    > You must set a PersistentVolume nodeAffinity when using local volumes.

    > When using local volumes, it is recommended to create a StorageClass with volumeBindingMode set to WaitForFirstConsumer.

    > The local PersistentVolume requires manual cleanup and deletion by the user if the external static provisioner is not used to manage the volume lifecycle.

    The example is a `kind: PersistentVolume` with `volumeMode: Filesystem`, `storageClassName: local-storage`, `local: path: /mnt/disks/ssd1` and a `nodeAffinity` on `kubernetes.io/hostname`.
  - **My plan (in my own words):**
    - I need a `kind: PersistentVolume`.
    - I can choose to declare it in a `pv.yaml`, but I could also add it to `storage.yaml`: under the last PVC, after a new `---` line.
    - There I declare `spec` → `local` → `path: /srv/k8s/audiobookshelf/audiobooks` etc.
    - Remove the `hostPath` lines from `deployment.yaml`, because the files are stored locally.
    - The pod may never move to another server in the cluster, and needs to be bound to `prodesk01`.
    - Next: draft the `kind: PersistentVolume`.
  - For the `nodeAffinity`, looked up the node's labels:
    ```
    $ kubectl get nodes --show-labels
    NAME        STATUS   ROLES           AGE   VERSION        LABELS
    prodesk01   Ready    control-plane   40d   v1.37.2+k3s1   beta.kubernetes.io/arch=amd64,beta.kubernetes.io/instance-type=k3s,beta.kubernetes.io/os=linux,kubernetes.io/arch=amd64,kubernetes.io/hostname=prodesk01,kubernetes.io/os=linux,node-role.kubernetes.io/control-plane=true,node.kubernetes.io/instance-type=k3s
    ```
    Question: do I need everything under LABELS? Which `key` and `values` go in `matchExpressions`? *(Claude explained the `key=value`, comma-separated format.)*
    **Pivotal discovery (in my own words):** In the docs example the key is `kubernetes.io/hostname`, and I can leave that as it is. For the value I should take `prodesk01`. *(Same label k3s used for linkding's PV: `Node Affinity: kubernetes.io/hostname in [prodesk01]`; link added by Claude.)*
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:**

### 2026-12-31: Working on `may not specify more than 1 volume type`
**Did:** Reading [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/) (Concepts → Storage) to understand the error:
- *hostPath volume types*: "In addition to the required path property, you can optionally specify a type for a hostPath volume."
- *local*: "A local volume represents a mounted local storage device such as a disk, partition or directory."
**Result:** Understood the error. Each of my 4 `volumes` entries gives 2 volume types: `persistentVolumeClaim` (`claimName`) and `hostPath` (`path`). Only 1 is allowed per entry.
**Failed:**
**Fix:**
**Learned:** "Volume type" in the error = the kind of volume (`persistentVolumeClaim`, `hostPath`, `local`, `configMap`, …), checked per entry in `volumes` (`volumes[0]`, `[1]`, …). Not the same as the optional `type:` field under `hostPath`. *(Term explained by Claude; counting the 2 types per entry was my own conclusion.)*
**Next idea:** Where can the server path go instead? Back to [Persistent Volumes → Raw Block Volume Support](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#raw-block-volume-support) (the example from the KubeCraft module): it shows 3 manifests, a `PersistentVolume`, a `PersistentVolumeClaim` and a `Pod`. I think the answer should be in here.
**Commit/PR:**

### 2026-12-31: Renamed PVCs, new mount paths, storageClassName note
**Did:** Changes after studying PV/PVC (v2 note):
- `storage.yaml`:
  - Renamed the 4 PVCs with a `-pvc` suffix: `audiobookshelf-config-pvc`, `audiobookshelf-metadata-pvc`, `audiobookshelf-audiobooks-pvc`, `audiobookshelf-podcasts-pvc`.
  - New comment on the config PVC: `# PVC, points to claimName, mounted at '- mountPath: /app/<folder-name>`.
  - Added a commented-out line under `accessModes` in the config PVC: `# storageClassName: ""` with the note *Empty string must be explicitly set otherwise default StorageClass will be set.*
- `deployment.yaml`:
  - `volumeMounts`: `mountPath` changed from `/config`, `/metadata`, `/audiobooks`, `/podcasts` to `/app/config`, `/app/metadata`, `/app/audiobooks`, `/app/podcasts`; `name` now with the `-pvc` suffix.
  - `volumes`: `name` and `claimName` now with the `-pvc` suffix. Removed the `# this is the receiving end ...` comment from 3 of the 4 volumes (kept on config). `hostPath` blocks unchanged.
**Why (in my own words):** I changed the names in an effort to specify more what the name/function is. It's still a bit vague, or at least it's not muscle memory yet.
**Result:** Dry run with the `-pvc` names: the 4 PVCs pass (`audiobookshelf-*-pvc created (server dry run)`). The Deployment has the same errors as in Dry run 4 (`may not specify more than 1 volume type` for all 4 volumes, plus `volumeMounts[...].name: Not found`), now with the `-pvc` names.
**Failed:**
**Fix:**
**Learned (in my own words):** The name under `volumes` → `name` (e.g. `appname_folder-1-pvc`) is arbitrary. But on the container level, that arbitrary name needs to be copied to match the source in `spec.volumes` → `persistentVolumeClaim` → `claimName: <arbitrary>`.
**Learned, refined (in my own words):** In `deployment.yaml`, `spec.volumes` → `name` can be arbitrary. `spec.containers` → `volumeMounts` → `name` must be an exact copy of that arbitrary name.
Also: `metadata.name` in `storage.yaml` needs to exactly follow the arbitrary name as well.
**My model so far (in my own words, to test):** The only arbitrary one, the origin, is in `deployment.yaml` and is declared at pod level, under `volumes` → `name`. The PV name (the name under `volumes` → `name`) is arbitrary, and everything else belonging to that PV name needs to copy/link the PV name.
  - Test: give `volumes` → `name` (and `volumeMounts` → `name`) a different name than the PVC, e.g. `config-vol`, and run the dry run. If my model is right, `claimName` and `metadata.name` then have to change to `config-vol` too.
**Commit/PR:**

### 2026-12-31: Studied PV and PVC again
**Did:**
- Watched a module on PV and PVC in the KubeCraft resources.
- Went over [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) again, looking at *Raw Block Device path in container*, which was used in the KubeCraft module.
- Wrote a new note on storage: Obsidian `Kubernetes OS/05-02 - Persistent Storage -v2` (v1: `05-02 Persistent Storage`).
**Result:** v2 is easier to read compared to v1. Still not completely happy with the layout.
**Failed:**
**Fix:**
**Learned (in my own words):** In my example I tried to mark which parts of the structure need to be an exact copy of a path or name, and at what level (indentation) the volume is declared and at what level the PVC is declared.
**Commit/PR:**

### 2026-12-24: Dry run 4: hostPath for the server path
**Did:** Added `hostPath` to declare the server path, then ran the dry run. In the applied config it shows up in `volumes`, next to `name` and `persistentVolumeClaim`:
```
"volumes":[{"hostPath":"/srv/k8s/audiobookshelf/config","name":"audiobookshelf-config","persistentVolumeClaim":{"claimName":"audiobookshelf-config"}}, ... (same for metadata, audiobooks, podcasts)
```
Dry run output (long JSON trimmed):
```
$ kubectl apply -k apps/staging/audiobookshelf/ --dry-run=server
persistentvolumeclaim/audiobookshelf-audiobooks created (server dry run)
persistentvolumeclaim/audiobookshelf-config created (server dry run)
persistentvolumeclaim/audiobookshelf-metadata created (server dry run)
persistentvolumeclaim/audiobookshelf-podcasts created (server dry run)
The request is invalid: patch: Invalid value: "map[...]": cannot restore struct from: string
```
**Result:** PVCs still pass. The Deployment is invalid again since adding `hostPath`.
**Failed:** I wrote the path on the same line: `hostPath: /srv/k8s/audiobookshelf/config`. Kubernetes expected a block under `hostPath:` and got a single value (`cannot restore struct from: string`).
**Fix:** Compared with the example on [Volumes → hostPath](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath) (docs page pointed to by Claude). In my own words: `hostPath:` needs to be followed one line below by `path: /actual/path`. Result: the `cannot restore struct` error is gone; a new error appeared:
```
The Deployment "audiobookshelf-deployment" is invalid:
* spec.template.spec.volumes[0].persistentVolumeClaim: Forbidden: may not specify more than 1 volume type
  (same for volumes[1], [2], [3])
* spec.template.spec.containers[0].volumeMounts[0].name: Not found: "audiobookshelf-config"
  (same for metadata, audiobooks, podcasts)
```
Each volume now has both `persistentVolumeClaim` and `hostPath`.
**Learned:**
**Commit/PR:**

### 2026-12-24: Dry run 3: volumeMounts names not found
**Did:** Dry run after the three fixes from Dry run 2:
```
$ kubectl apply -k apps/staging/audiobookshelf/ --dry-run=server
namespace/audiobookshelf configured (server dry run)
configmap/audiobookshelf-configmap configured (server dry run)
service/audiobookshelf configured (server dry run)
persistentvolumeclaim/audiobookshelf-audiobooks created (server dry run)
persistentvolumeclaim/audiobookshelf-config created (server dry run)
persistentvolumeclaim/audiobookshelf-metadata created (server dry run)
persistentvolumeclaim/audiobookshelf-podcasts created (server dry run)
The Deployment "audiobookshelf-deployment" is invalid:
* spec.template.spec.containers[0].volumeMounts[0].name: Not found: "config"
* spec.template.spec.containers[0].volumeMounts[1].name: Not found: "metadata"
* spec.template.spec.containers[0].volumeMounts[2].name: Not found: "audiobooks"
* spec.template.spec.containers[0].volumeMounts[3].name: Not found: "podcasts"
```
Plus the usual harmless `last-applied-configuration` warnings.
**Result:** All 4 PVCs pass the dry run. The Deployment is still invalid: 4 `volumeMounts` names not found.
**Failed:**
**Fix:** Attempt 1: switched the order of `volumes` and `volumeMounts` in `deployment.yaml`. My idea: maybe one needs to be declared before the other. Result: same error, so the order is not the cause.
Attempt 2: compared my file with the example on [Configure a Pod to Use a PersistentVolume for Storage](https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/) (docs page pointed to by Claude). Found it, in my own words: the volume name did not match the claim name. Result: **dry run passes.**
```
persistentvolumeclaim/audiobookshelf-audiobooks created (server dry run)
persistentvolumeclaim/audiobookshelf-config created (server dry run)
persistentvolumeclaim/audiobookshelf-metadata created (server dry run)
persistentvolumeclaim/audiobookshelf-podcasts created (server dry run)
deployment.apps/audiobookshelf-deployment configured (server dry run)
```
Namespace, ConfigMap and Service `configured (server dry run)`, only the usual `last-applied-configuration` warnings. No errors.
**Learned (in my own words):** I need to work out a template for this, colour-coded, with arrows pointing from A to B. I'm still not grasping the concept well enough, and my visual brain needs a little more to 'see' the errors. Also, this is the kind of thing that will grow with experience.
**Commit/PR:**

### 2026-12-24: Dry run 2: PVC quantity and Deployment fields
**Did:** Ran the dry run again after fixing the hidden spaces and the missing `apiVersion: v1`:
```
$ kubectl apply -k apps/staging/audiobookshelf/ --dry-run=server
namespace/audiobookshelf configured (server dry run)
configmap/audiobookshelf-configmap configured (server dry run)
service/audiobookshelf configured (server dry run)
persistentvolumeclaim/audiobookshelf-audiobooks created (server dry run)
persistentvolumeclaim/audiobookshelf-config created (server dry run)
persistentvolumeclaim/audiobookshelf-metadata created (server dry run)
Error from server (BadRequest): error when creating "apps/staging/audiobookshelf/": PersistentVolumeClaim in version "v1" cannot be handled as a PersistentVolumeClaim: unable to parse quantity's suffix
Error from server (Invalid): error when applying patch: ... (long JSON of the Deployment, trimmed) ...
strict decoding error: unknown field "spec.template.spec.volumes[0].persistentVoumeClaim", unknown field "spec.template.spec.volumes[1].persistentVoumeClaim", unknown field "spec.template.spec.volumes[2].persistentVoumeClaim", unknown field "spec.template.spec.volumes[3].persistentVoumeClaim"
```
Plus the `last-applied-configuration` warnings for the namespace, ConfigMap, Service and Deployment (the harmless warning already seen in Stage 1).
**Result:** The error got bigger. `storage.yaml` is now read, and 3 PVCs pass the dry run. Two errors left: one from a PersistentVolumeClaim, one from the Deployment.
**Failed:** Typo in `deployment.yaml`: `persistentVoumeClaim` instead of `persistentVolumeClaim` (the `unknown field` error, once for each of the 4 volumes).
**Fix:** Corrected it to `persistentVolumeClaim` in `deployment.yaml`.
**Failed (2):** Next dry run: the `unknown field` errors were gone, the PVC error was still there:
```
Error from server (BadRequest): error when creating "apps/staging/audiobookshelf/": PersistentVolumeClaim in version "v1" cannot be handled as a PersistentVolumeClaim: unable to parse quantity's suffix
```
Cause: a typo in `storage.yaml`: `storage: 5Gik`.
**Fix (2):** `storage: 5Gik` should be `storage: 5Gi`. Corrected it.
**Failed (3):** In the `volumeMounts` of `deployment.yaml` I had `mountPath` and `name` mixed up: `mountPath: config` and `name: /config` (same for the other 3 volumes).
**Fix (3):** In my own words: the `/` needs to be on the path (`mountPath: /config`) and not in the name.
**Learned:**
**Commit/PR:**

### 2026-12-24: Dry run: storage.yaml malformed
**Did:** Dry run after adding `storage.yaml` to the kustomization:
```
$ kubectl apply -k apps/staging/audiobookshelf/ --dry-run=server
error: accumulating resources: accumulation err='accumulating resources from '../../base/audiobookshelf/': '/home/pim/lab-cluster/apps/base/audiobookshelf' must resolve to a file': recursed accumulation of path '/home/pim/lab-cluster/apps/base/audiobookshelf': accumulating resources: accumulating resources from 'storage.yaml': MalformedYAMLError: yaml: line 8: could not find expected ':' in File: storage.yaml
```
**Result:** Failed before anything reached the cluster.
**Failed:** There were hidden spaces in `storage.yaml` that showed up with `cat -An` as `M-BM-`. They came in through copy-paste from a Google result.
**Fix:** Replaced the hidden spaces with normal spaces.
**Failed (2):** The sections for PVC 2, 3 and 4 were missing `apiVersion: v1`, which gave an error.
**Fix (2):** Added `apiVersion: v1` to each of those sections.
**Learned (in my own words):** I should learn better vim commands to help with copy-paste.
With `---`, apparently each section is treated as a new file, and hence `apiVersion: v1` needs to be on line 1 of each section. *(In my own words.)*
`M-BM-` is how `cat -A` shows a non-breaking space (bytes `C2 A0`): it looks like a space, but YAML doesn't treat it as one. *(Explanation by Claude after it was fixed.)*
**Commit/PR:**

### 2026-12-24: First draft of storage.yaml and volumes in deployment.yaml
**Did:** Drafted `storage.yaml` (the PVCs) and the volume part of `deployment.yaml`. I was stuck on how to point from storage to the deployment, and how to list multiple PVCs. I had a hard time reading from the docs how to do this, so I looked up an example. I think I have the formatting right now.
**Result:** Draft, not tested yet. Committed and pushed to the work branch (`70488c4`).
**Failed:** Forgot to add `storage.yaml` to `kustomization.yaml` (noticed it myself after the push).
**Fix:** Added `storage.yaml` to `resources` in `apps/base/audiobookshelf/kustomization.yaml`. Kustomize now reads it (see the dry run below).
**Learned (in my own words):** It's a process that I still find a bit complicated, but having made this draft, it starts to make a little sense how it connects.
**Commit/PR:** `70488c4`

### 2026-12-24: Kubernetes docs: Persistent Volumes
**Did:** Read [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) (Concepts → Storage). Picked two sections as templates:
- *Pod specification adding Raw Block Device path in container*: take some of the code and add it to `deployment.yaml`.
- *Reserving a PersistentVolume*: to build `storage.yaml`.
**Result:** Not written yet.
**Failed:**
**Fix:**
**Learned (in my own words):** This is knowledge carrying over from my notes, referring to the official docs. The concept I'm applying is from the notes I've made. The experience of finding what I need in the docs is still hard: reading and understanding all the options being offered.
**Commit/PR:**

### 2026-12-24: Audiobookshelf docs: suggested volumes
**Did:** Looked up the volumes in the Audiobookshelf Docker install docs ([Install: Docker](https://audiobookshelf.org/docs/documentation/install/docker)):
```yaml
volumes:
  # These volumes are needed to keep your library persistent
  # and allow media to be accessed by the ABS server.
  - </path/to/config>:/config
  - </path/to/metadata>:/metadata
  # The path to the left of the colon is the path on your computer,
  # and the path to the right of the colon is where the data is
  # available to ABS in Docker. You can change these lines freely
  # or add additional mounts for additional libraries.
  - </path/to/audiobooks>:/audiobooks
  - </path/to/podcasts>:/podcasts
```
**Result:** The docs suggest 4 volumes: `/config`, `/metadata`, `/audiobooks`, `/podcasts`. Storage layout and open questions: see *Design / thoughts* above.
**Failed:**
**Fix:**
**Learned:** In `<left>:<right>`, the left side is the path on the server (my side), the right side is the path inside the pod.
**Commit/PR:**

### 2026-12-24: Work branch for Stage 2
**Did:** Checked which branch I was on, then created a work branch and switched to it:
```
$ git branch --show-current
main
$ git switch -c wip/audiobookshelf-stage2-storage
Switched to a new branch 'wip/audiobookshelf-stage2-storage'
```
**Result:** Working on `wip/audiobookshelf-stage2-storage`. Flux only deploys `main`, so nothing on this branch reaches the cluster until I merge.
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:**

**Proof it's done**

**Stage 2: what I learned**
- **In my own words:** 1 PVC needs 1 PV of its own. You need a `kind: PersistentVolume` and a `kind: PersistentVolumeClaim`, and the deployment needs a StorageClass set. *(Claude: `storageClassName` goes on the PV and the PVC; the Deployment refers to the PVC by `claimName`.)*

**Stage 2: the big lessons** *(reviewed after Stage 2 was solved, one theme at a time)*

**1. Names**
- **In my own words:** The PV can be named whatever; it does not matter. It helps if it's descriptive of what it is. Looking at `storage.yaml`, there is no direct connection whatsoever between the details listed in the `kind: PersistentVolume` and the `kind: PersistentVolumeClaim`.
- **In my own words (2):** `storageClassName` and `accessModes` match in `storage.yaml`. In `deployment.yaml`, from the pod side, the internal `/config` folder has a name, `audiobookshelf-config-pvc`: `mountPath` is linked with the `name` one line below. This happens at the container level. At the level where the volumes are claimed, the `-pvc` names match. The binding happens here.
- *Explanation by Claude after Stage 2 was solved:* there are **3 separate links**, each with its own rule:
  ```
  PV  audiobookshelf-config-pv          (name: free choice)
   ▲  BINDING, done by the cluster, not by a name:
   │  same storageClassName (local-storage), same accessModes (ReadWriteOnce),
   │  PV capacity ≥ PVC request. 1 PV ↔ 1 PVC.
   ▼
  PVC metadata.name: audiobookshelf-config-pvc
   ▲  LINK A: exact copy
   ▼
  Deployment (pod level)  volumes[].persistentVolumeClaim.claimName: audiobookshelf-config-pvc
                          volumes[].name: <free choice, here also audiobookshelf-config-pvc>
   ▲  LINK B: exact copy
   ▼
  Deployment (container level)  volumeMounts[].name  +  mountPath: /config (from the app's docs)
  ```
  So #2 ↔ #3 is one pair (PVC name ↔ `claimName`), and #4 ↔ #5 is another pair (`volumes.name` ↔ `volumeMounts.name`). The two pairs don't have to match each other; in my files they happen to be the same name. The `volumes` list is at **pod** level (in the pod spec), not node level. The PV ↔ PVC **binding** isn't in the Deployment at all: the cluster does it, matching on `storageClassName`, `accessModes` and size.
  - Test that would show it: rename #4 and #5 to `config-vol`, leave #2 and #3 alone. It should still work. (The open `config-vol` test from 2026-12-31.)
  - Decided not to run the `config-vol` test (2027-01-01).
- Visual version (made by Claude): Obsidian `Homelab OS/Storage links - PV PVC Deployment.canvas`, colour-coded with arrows.

**2. One volume type per entry**
- **In my own words:** `hostPath` and `persistentVolumeClaim` are specific ways to reach a "folder" that the pod can use. When you list a new volume in `spec.volumes` and give it a name, it's not possible to have that name point to two different locations. At the time I was trying to link/bind the concepts of the PV and the PVC in the wrong place. In short: a volume type is a folder, reached/found through a whole range of possible ways. Options to reach a volume: https://kubernetes.io/docs/reference/storage/volume-types/. In the end I removed the node's path from `spec.volumes` and declared it in `storage.yaml`.
- *Explanation by Claude after Stage 2 was solved:* the node's path went into the **PV** as `local.path`, and `local` is itself a volume type. So the rule holds on both sides: the pod's volume has 1 type (`persistentVolumeClaim`), the PV has 1 type (`local`). The PVC is the bridge between them. (The list of types is also on [Volumes → Types of volumes](https://kubernetes.io/docs/concepts/storage/volumes/#volume-types).)

**3. StorageClass**
- **In my own words:** When you do not declare a StorageClass and leave it out (`# storageClassName`), the cluster will default to local-storage. When you do declare it but leave the string `""` empty, the cluster will default. If you want control, you declare the StorageClass. First they had no class name. Later it was the same, but created with `""`. And with `local-storage` I was able to point to a specific location of my choosing.
- *Explanation by Claude after Stage 2 was solved* (two corrections, with the evidence from my own log):

  | PVC `storageClassName` | What happened (my tests, 2027-01-01) | Who made the PV |
  |---|---|---|
  | left out | 4 new `pvc-...` PVs with `local-path`, under `/var/lib/rancher/k3s/storage/` | the cluster: **dynamic provisioning** by the **default** class `local-path` (not `local-storage`) |
  | `""` | PVCs `Pending`: *no persistent volumes available for this claim and no storage class is set*; **no** new PVs | nobody: `""` means "**no** class, don't use the default". It only binds to a PV that also has no class |
  | `local-storage` | each PVC `Bound` to my own PV | me: **static provisioning**, PVs written in `storage.yaml` |

  `local-storage` is not a StorageClass object in the cluster (`kubectl get storageclass` only shows `local-path`). Here it works as a **label** that the PV and the PVC share, so they find each other.

- **In my own words:** The clarification on `""` helped.
- **My question:** Why did the data for linkding survive, and was there a connection? Because the PV was made by the cluster, and that's how the volume was bound to the claim?
- *Answer by Claude:* Yes. linkding's PVC has no `storageClassName`, so the default `local-path` provisioner **created a PV for that exact PVC** and bound them right away (the PV's CLAIM says `linkding/linkding-data-pvc`). The data lives on prodesk01 in `/var/lib/rancher/k3s/storage/pvc-aac4..._linkding_linkding-data-pvc`. It survives because the **PV and PVC live independently of the pod**: a pod restart only unmounts and remounts the same folder. Same as my Audiobookshelf test.
  - When data **would** be lost: if the PVC is deleted (by hand, or by Flux `prune` when it leaves `main`). Reclaim policy `Delete` then makes `local-path` delete the PV **and its folder**. My own `local` PVs behave differently: there's no provisioner to delete anything, so the PV goes `Failed` and the folder stays (manual cleanup, like `audiobookshelf-pv`).

**4. 1 PV ↔ 1 PVC**
- **In my own words:** Was it maybe an alphabetical-order thing? In the end, it's as simple as: you can only make a bind between a single volume and a single storage class?
- *Explanation by Claude after Stage 2 was solved:*
  - **Alphabetical: partly, yes.** `kubectl apply -k` sends the PVCs in name order (`audiobooks`, `config`, `metadata`, `podcasts`), as the apply output shows. All 4 fitted the 15Gi PV, so the first claim the cluster handled got it. That's luck of the order, not a rule.
  - **The rule is 1 PV ↔ 1 PVC, not 1 volume ↔ 1 storage class.** A StorageClass can be shared by many PVs and PVCs: all 4 of mine now use `local-storage`, and all `local-path` PVs share `local-path`. Binding is exclusive: a PV stores exactly **one** claim (its CLAIM column), even if that claim asks for less than the PV's size (5Gi request got the whole 15Gi PV).

**5. `local` volumes**
- **In my own words:** I had to create and declare a folder on the node. I had to create the claim that the container could make for that folder. And in the pod I had to link the container's folder to the PVC.
- *Explanation by Claude after Stage 2 was solved:* the claim and the pod link were also needed for linkding. What's **extra** because I chose `local` PVs (what `local-path` did for linkding automatically):

  | Task | linkding (`local-path`) | Audiobookshelf (`local`) |
  |---|---|---|
  | Write the PV | the provisioner | me (`kind: PersistentVolume`) |
  | Create the folder on the node | the provisioner | me (`sudo mkdir -p` on prodesk01; otherwise `FailedMount: path ... does not exist`) |
  | Tie it to a node | the provisioner (`selected-node: prodesk01`) | me (`nodeAffinity`: `kubernetes.io/hostname In prodesk01`) |
  | Clean up after the PVC is deleted | the provisioner deletes PV + folder | me (PV went `Failed`; `kubectl delete pv`; folder stays on disk) |

**6. `mountPath` comes from the app**
- **In my own words:** The container would still write its data to `/config`. The PVC and PV were set up to watch `/app/config`, so everything would work and pass. The data would be ephemeral, because it would stay in the pod and not find its way out to the persistent volume. The door was open at the time, but at `/app/config`. Killing and redeploying would have meant loss of data.
- *Claude:* exactly, and no check would have warned me: `Running`, `Bound` and a passing dry run all look fine. Only the persistence test (or comparing with the app's docs) catches it. Same lesson as `PORT` in Stage 1: the **app** decides where it listens and where it writes; Kubernetes just has to point there.

**7. What's in the cluster vs. what's in my file**
- **In my own words:** The cluster is in a state. Changing something in the deployment only appears in the cluster when the deployment is run, and that only happens during pod creation.
- *Explanation by Claude after Stage 2 was solved:* there are **3 copies** of the truth, and a change has to travel through all of them:
  ```
  vim buffer ──:w──▶ file on disk ──apply -k / Flux──▶ cluster (desired state) ──controller──▶ running pod
  ```
  - `/svr` still on disk: stuck before `:w`.
  - New pod still had `/app/...`: stuck before `apply`. Deleting a pod doesn't read my file; the Deployment **in the cluster** makes the new pod. After `apply` with a changed pod template, the Deployment replaces the pod **by itself** (that's how `/config` arrived).
  - `spec is immutable`: some fields can't travel that route at all (a PVC's `storageClassName`); the object has to be deleted and recreated.
  - `Terminating`: the cluster protects a PVC while a pod still uses it (`pvc-protection`).
  - Routine (suggested by Claude): `:x` → `grep` the file → `--dry-run=server` → `apply -k` → check the **cluster**, not the file (`describe ... | grep -A6 Mounts`, `get pv,pvc`).

**8. Testing: dry run vs. real test**
- **In my own words:** The dry run showed whether the binding and links were correct, for all the separate PVs/PVCs. The checks after `kubectl apply` showed the old 15Gi PV, and that only the first (audiobooks) PVC was bound while the 3 remaining didn't get anything.
- *Explanation by Claude after Stage 2 was solved:* the dry run **doesn't** check binding. It checks whether each object is **valid on its own**. Proof from my log: the dry run with 1 PV and 4 PVCs passed, but the real test left 3 PVCs `Pending`.

  | Caught by the dry run (object is invalid) | Only shown by the real test (objects valid, but don't work together) |
  |---|---|
  | hidden spaces (`MalformedYAMLError`), missing `apiVersion` | default `local-path` took over (no `storageClassName`) |
  | `persistentVoumeClaim`, `5Gik` | `""` vs `local-storage`: PVCs `Pending` |
  | `volumeMounts[].name: Not found` (link B) | 1 PV for 4 PVCs: 3 `Pending` |
  | `may not specify more than 1 volume type`, `cannot restore struct` | `spec is immutable`, `Terminating`, old PV `Failed` |
  | | `FailedMount: path ... does not exist` (folders) |
  | | `/app/config` vs `/config`: only the persistence test / the app's docs |

  Rule of thumb: **dry run = "is each piece valid?"**, **real test = "do the pieces work together, on this node, for this app?"**

- **Insight (in my own words):** The real testing is where having a production and a staging cluster comes in. How else would you safely test these last parts without impacting a live service?
- *Claude:* yes, that's exactly why teams split environments. My repo already has that shape (`clusters/staging/`, `apps/staging/`): right now staging is the only cluster, so my "real tests" ran on the cluster that also runs linkding. A `production` overlay/cluster would get the change only after it has proven itself in staging. Cheaper ways to get a safe test place: a separate namespace, or a throwaway local cluster (e.g. k3d/kind).


**Storage** (2027-01-01, applied from `wip/audiobookshelf-stage2-storage` with Flux suspended):
```
$ kubectl get pv
NAME                           CAPACITY   STATUS   CLAIM                                          STORAGECLASS
audiobookshelf-audiobooks-pv   5Gi        Bound    audiobookshelf/audiobookshelf-audiobooks-pvc   local-storage
audiobookshelf-config-pv       1Gi        Bound    audiobookshelf/audiobookshelf-config-pvc       local-storage
audiobookshelf-metadata-pv     1Gi        Bound    audiobookshelf/audiobookshelf-metadata-pvc     local-storage
audiobookshelf-podcasts-pv     5Gi        Bound    audiobookshelf/audiobookshelf-podcasts-pvc     local-storage

$ kubectl describe pod -n audiobookshelf audiobookshelf-deployment-668db75cbf-fm6z2 | grep -A6 Mounts
    Mounts:
      /audiobooks from audiobookshelf-audiobooks-pvc (rw)
      /config from audiobookshelf-config-pvc (rw)
      /metadata from audiobookshelf-metadata-pvc (rw)
      /podcasts from audiobookshelf-podcasts-pvc (rw)
```

**Persistence** (2027-01-01): uploaded a podcast through `kubectl port-forward -n audiobookshelf svc/audiobookshelf 3005`, deleted the pod, logged back in on the new pod: the podcast was still there and played (*Ali Baba and the 40 Bandits*).

**GitOps** (2027-01-01): merged `wip/audiobookshelf-stage2-storage` into `main` (merge commit `a5e5653`; git opened nano for the merge message because `main` had new commits), pushed, then resumed Flux:
```
$ flux resume kustomization apps
✔ kustomization resumed
✔ applied revision main@sha1:a5e56532445320baba846813605de32b348cf27e

$ flux get kustomizations
NAME    REVISION              SUSPENDED    READY    MESSAGE
apps    main@sha1:a5e56532    False        True     Applied revision: main@sha1:a5e56532
```
After Flux applied `main`: all 4 PVs and PVCs still `Bound` (age 56m, so not recreated; `prune: true` kept them because they're in `main`), pod `audiobookshelf-deployment-764749cd6b-lh596` `Running` 1/1 (new pod, rolled out by Flux).

---

## Stage 3: Non-root + public access

**Requirements**
- [ ] Runs as the `node` user, not root
- [ ] Reachable from the public internet
- [ ] Tunnel secret encrypted with SOPS, deployed by Flux

**Design / thoughts**
- **Non-root (my draft):**
  ```yaml
  securityContext:
    fsGroup: 1000     # group ID
    runAsUser: 1000   # user ID
    runAsGroup: 1000  # group ID
  ```
  UID/GID 1000 = the `node` user from `/etc/passwd` in the pod.
  - **Where (in my own words):** `securityContext` goes in `spec.template.spec`, at the same indentation as `containers`. So: pod level.
  - **`fsGroup` (in my own words):** `fsGroup` sets the group ID on all files made in the folders declared in `volumeMounts`. From the docs ([Configure a Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)):
    > The owner for volume /data/demo and any files created in that volume will be Group ID 2000.
  - **Current ownership on prodesk01** (written while the app ran as root):
    ```
    pim@prodesk01 /srv/k8s/audiobookshelf/podcasts/alibaba_01_anoniem_64kb $ ls -lah
    drwxr-xr-x 2 root root 4.0K Jan  1 16:13 .
    drwxr-xr-x 3 root root 4.0K Jan  1 16:13 ..
    -rw-r--r-- 1 root root  12M Jan  1 16:13 alibaba_01_anoniem_64kb.mp3
    -rw-r--r-- 1 root root  13M Jan  1 16:13 alibaba_02_anoniem_64kb.mp3
    -rw-r--r-- 1 root root  16M Jan  1 16:13 alibaba_03_anoniem_64kb.mp3
    -rw-r--r-- 1 root root  13M Jan  1 16:13 alibaba_04_anoniem_64kb.mp3
    ```
    User error during the Stage 2 test: I uploaded the audiobook (*Ali Baba*) into the **podcasts** folder. The persistence proof still holds: the files are on the node's disk and survived the pod restart.
  - **My expectation (to test):** these files will remain owned by root, because they were uploaded when the app ran as root.

**Log**

### 2027-01-01: First test with securityContext (non-root)
**Did:** Added the pod-level `securityContext` (`runAsUser: 1000`, `runAsGroup: 1000`, `fsGroup: 1000`) to `deployment.yaml`. Dry run passed (everything `configured (server dry run)`). Then `flux suspend kustomization apps` and `kubectl apply -k apps/staging/audiobookshelf/`: everything `configured`.
- The `last-applied-configuration` warning now also shows for the PVs and PVCs: since the Stage 2 merge they were created by Flux, not by `kubectl apply` (same harmless warning as in Stage 1).
**Result:** *Ali Baba* is still owned by root (matches my expectation):
```
pim@prodesk01 $ ls -ln /srv/k8s/audiobookshelf/podcasts/alibaba_01_anoniem_64kb/
-rw-r--r-- 1 0 0 12359168 Jan  1 16:13 alibaba_01_anoniem_64kb.mp3
-rw-r--r-- 1 0 0 12769280 Jan  1 16:13 alibaba_02_anoniem_64kb.mp3
-rw-r--r-- 1 0 0 15792128 Jan  1 16:13 alibaba_03_anoniem_64kb.mp3
-rw-r--r-- 1 0 0 12964352 Jan  1 16:13 alibaba_04_anoniem_64kb.mp3
```
Owner **and** group are both still `0` (root); `fsGroup: 1000` did not change the group on these existing files.
The new pod doesn't start:
```
$ kubectl get pods -n audiobookshelf audiobookshelf-deployment-d8847d66-2w7tq
NAME                                       READY   STATUS   RESTARTS        AGE
audiobookshelf-deployment-d8847d66-2w7tq   0/1     Error    5 (2m17s ago)   3m55s
```
Logs of the crashed container (trimmed):
```
$ kubectl logs -n audiobookshelf audiobookshelf-deployment-d8847d66-2w7tq --previous
Options: CONFIG_PATH=/config, METADATA_PATH=/metadata, PORT=3005, ...
[Database] Initializing db at "/config/absdatabase.sqlite"
[Database] Db connection was successful
FATAL: [Server] Unhandled rejection: Error ...
  parent: [Error: SQLITE_READONLY: attempt to write a readonly database] { code: 'SQLITE_READONLY', sql: 'DELETE FROM `playbackSessions` WHERE `timeListening` <= 3' }
[LogManager] Appended crash log [Error: EACCES: permission denied, open '/metadata/logs/crash_logs.txt']
```
**Failed (in my own words):** What stood out for me: *attempt to write a readonly database*.
- On prodesk01 I went to `/srv/k8s/audiobookshelf/metadata/logs/` but did not find `crash_logs.txt`: the app couldn't write it. The folder itself is 'locked' and owned by root.
- **Options (in my own words):**
  1. Delete the Deployment, the volumes and all the data, otherwise the read/write rules would be a problem.
  2. On the node, `chown` all the root-owned folders/files to `1000:1000`.
- **Thinking it through (in my own words):** The `mkdir` was run as user pim, probably a different ID. Option 2 is not GitOps: true, good call. I hadn't thought about checking the docs to see whether Kubernetes could change ownership itself.
  - *Claude:* the folders were made with `sudo mkdir`, so they're owned by **root** (UID 0), not by pim; `ls -ln` shows `0 0`. (pim on prodesk01 has UID 1000 too, but `sudo` runs the command as root.)
- **Option 3 (in my own words):** From the docs, [Configure volume permission and ownership change policy for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/#configure-volume-permission-and-ownership-change-policy-for-pods): adding `fsGroupChangePolicy: "OnRootMismatch"` to the Deployment should force `fsGroup: 1000`. To test.
  - **After re-reading (in my own words):** `OnRootMismatch` looks at the ownership of the volume's root directory, and only when it doesn't match the expected permissions does it change things. `Always` forces the change of permissions and ownership of the volume every time it's mounted. **`Always` is the first to test.**
  - **Default (from the docs):** "By default, Kubernetes recursively changes ownership and permissions for the contents of each volume to match the `fsGroup` specified in a Pod's `securityContext`." So the default already behaves like `Always`; my first test ran with it, and the group still stayed `0`. Open question: why wasn't it applied?
**Failed:**
**Fix:**
**Learned:**
**Commit/PR:**
**State:** Flux `apps` was suspended during the test. At 22:00 resumed for the night:
```
$ flux resume kustomization apps
✔ applied revision main@sha1:2e29fee6b23c2044df9eadc20024cfe743d43956
$ kubectl get pods -n audiobookshelf
audiobookshelf-deployment-764749cd6b-8hwp4   1/1     Running   0          20s
```
Flux rolled back to `main` (no `securityContext`, runs as root), so the app works overnight. Same ReplicaSet hash `764749cd6b` as before the test. Tomorrow: `flux suspend` again before applying the branch.

### 2027-01-01: Work branch for Stage 3 (non-root)
**Did:** `git switch -c wip/audiobookshelf-stage3-nonroot` (same convention as Stage 2: `wip/<project>-<stage>-<topic>`).
**Result:** Working on `wip/audiobookshelf-stage3-nonroot`. Flux only deploys `main`.
**Commit/PR:**

### 2027-01-01: Start Stage 3: find the UID of the `node` user
**Did:** Opened a shell in the running pod to look up the user:
```
$ kubectl exec -it -n audiobookshelf pods/audiobookshelf-deployment-764749cd6b-lh596 -- sh
```
Explored first (`whoami`, `ps aux`, `ls -lah`, `cat /etc/pwd` (wrong name), `tree` (not in this image)), then found the user list:
```
/etc # cat passwd
root:x:0:0:root:/root:/bin/sh
...
nobody:x:65534:65534:nobody:/:/sbin/nologin
node:x:1000:1000::/home/node:/bin/sh
```
**Result (in my own words):** `node:x:1000:1000::/home/node:/bin/sh` would be my guess for the non-root user. 1000/1000 is the typical first user number, I believe.
**Failed:** `cat /etc/pwd`: the file is called `/etc/passwd`.
**Fix:**
**Learned:** `/etc/passwd` format: `name:x:UID:GID:comment:home:shell`. So `node` = UID 1000, GID 1000. *(Format explained by Claude.)*
**Commit/PR:**

**Proof it's done**

---

## Command reference

Commands that proved useful in this project. *(c) = suggested by Claude, (d) = found in the Kubernetes docs, (m) = from memory or my own notes.*

**Inspect**
| Command | What it shows |
|---|---|
| `kubectl get pods -n <ns>` (m) | Pods, status, restarts, age |
| `kubectl get pods -n <ns> --sort-by=.metadata.creationTimestamp` (c) | Pods sorted by age |
| `kubectl describe pod -n <ns> <pod>` (m) | Image, ports, env, mounts, events |
| `kubectl describe pod -n <ns> <pod> \| grep -A6 Mounts` (c) | Which paths the running pod really mounts |
| `kubectl get all -n <ns>` (c) | Everything in a namespace |
| `kubectl get events -n <ns> --sort-by=.lastTimestamp` (c) | What happened, in order |
| `kubectl logs -n <ns> <pod>` (c) | App output |
| `kubectl logs -n <ns> <pod> --previous` (c) | Output of the **previous** (crashed) container |
| `kubectl get svc -n <ns>` | Services, type, ports |
| `kubectl get endpointslices -n <ns>` (c) | Which pod IP:port a Service forwards to |
| `kubectl get <resource> <name> -n <ns> -o yaml` (c) | Object as the cluster stored it (incl. defaults) |
| `kubectl get pod -n <ns> <pod> --template='{{(index (index .spec.containers 0).ports 0).containerPort}}'` (d) | Declared containerPort |
| `kubectl explain deployment.spec.template.spec.containers` (c) | Field docs in the terminal |
| `kubectl get pvc -A -o wide` (c) | PVCs in all namespaces, with their volume and StorageClass |
| `kubectl get pv` (c) | PersistentVolumes (cluster-wide, no namespace) |
| `kubectl describe pv <name>` (c) | Details of a PV, including where the data lives |
| `kubectl get storageclass` (c) | StorageClasses and which one is the default |
| `kubectl describe pvc <name> -n <ns>` (c) | Details and **Events** of a PVC: why it's `Pending` |
| `kubectl delete pv <name>` (c) | Remove a PV (cluster-wide, no `-n`) |
| `kubectl get nodes --show-labels` (m) | Nodes and their labels (`key=value`, comma-separated) |
| `cat -An <file>` (m) | Shows hidden characters and line numbers (`M-BM-` = non-breaking space, `$` = end of line) |
| `sudo mkdir -p /srv/k8s/<app>/{a,b,c}` (m) | On the node: create several folders at once (`-p` also creates the parents, `{}` = one folder per name) |

**Inside the container**
| Command | What it shows |
|---|---|
| `kubectl exec -it -n <ns> <pod> -- sh` (d) | Shell in the container (space after `--`; this image has no bash) |
| `netstat -ntlp` (inside pod) (m) | Which port the app **really** listens on |
| `ps aux` (inside pod) (m) | Running processes and the user they run as |
| `cat /etc/passwd` (inside pod) (m) | All users: `name:x:UID:GID:comment:home:shell` |
| `id node` (inside pod) (c) | UID, GID and groups of one user |
| `kubectl exec -n <ns> <pod> -- env` (c) | Environment variables (did the ConfigMap arrive?) |

**Access**
| Command | What it does |
|---|---|
| `kubectl port-forward -n <ns> <pod> LOCAL:POD` (d) | Laptop port → pod port. LOCAL must be ≥1024 and free |
| `kubectl port-forward -n <ns> svc/<svc> LOCAL:SVC` (c) | Same, through the Service |
| `ss -ltnp` (c) | Which local program holds a port (`address already in use`) |
| `jobs` / `kill %1` (c) | List and stop background port-forwards in the shell |

**Test before pushing**
| Command | What it does |
|---|---|
| `kubectl kustomize <path>` (c) | Render the overlay as Flux sees it |
| `kubectl apply -k <path> --dry-run=server` (c) | Cluster validates without changing anything (fails for objects in a namespace that doesn't exist yet) |
| `kubectl diff -k <path>` (c) | What would change |

**Change and roll out**
| Command | What it does |
|---|---|
| `kubectl apply -k <path>` | Apply locally (merges; doesn't remove) |
| `kubectl delete deployment <name> -n <ns>` + `apply -k` (c) | Clean re-create to test removals |
| `kubectl rollout status deployment/<name> -n <ns>` (c) | Wait for the new pod |
| `kubectl rollout restart deployment/<name> -n <ns>` (c) | Fresh pod without changing config |

**Recipe: test a branch in the real cluster, without Git/Flux** *(method from Stage 1, suggested by Claude)*
1. `flux suspend kustomization apps` (c): Flux stops syncing `apps/` from `main`.
2. `kubectl get kustomization apps -n flux-system -o jsonpath='{.spec.suspend}'` (c): check it says `true`. *Stage 1 gotcha 1: if Flux isn't suspended, it re-applies `main` and undoes the test.*
3. `kubectl apply -k apps/staging/audiobookshelf/ --dry-run=server` (c): last check.
4. `kubectl apply -k apps/staging/audiobookshelf/` : apply the branch version for real.
5. Check the result (e.g. `kubectl get pv`, `kubectl get pvc -n <ns>`, `kubectl get pods -n <ns>`).
6. If fields were removed compared to `main`: `kubectl delete deployment <name> -n <ns>` + `apply -k` again (c). *Stage 1 gotcha 2: `apply` merges, it doesn't remove fields Flux set.*
7. When done: merge into `main` and push, then `flux resume kustomization apps` (c). Or resume without merging: the cluster goes back to `main`.
   - ⚠️ `apps` has `prune: true` (`clusters/staging/apps.yaml`): on resume, Flux **deletes** objects that aren't in `main` (e.g. a PV/PVCs that only exist on the branch), and the data that goes with them depends on their reclaim policy.

**Flux** *(not available in the CKA)*
| Command | What it does |
|---|---|
| `flux suspend kustomization apps` (c) | Stop syncing `apps/` to test locally |
| `flux resume kustomization apps` (c) | Hand control back; cluster returns to `main` |
| `flux reconcile kustomization apps --with-source` (c) | Fetch and apply now |
| `kubectl get kustomization apps -n flux-system -o jsonpath='{.spec.suspend}'` (c) | Is it suspended? |

**Git**
| Command | What it does |
|---|---|
| `git switch -c <branch>` (c) | Work on a branch; Flux only deploys `main` |
| `git pull --rebase` (c) | Get remote changes (commit first) |
| `git restore <file>` (c) | Back to the last commit |

## Next step

**Stage 1: done** (2026-12-21). Merged into `main` (`62ff950`), Flux resumed, `apps` Ready True. Deployed through GitOps.

**Stage 2: done** (2027-01-01). Merged into `main` (`a5e5653`), Flux resumed, `apps` Ready True on `main@sha1:a5e56532`. Deployed through GitOps.

**Stage 2: persistent volumes**
- **Where I left off (2027-01-01, 22:00, Stage 3 non-root):** On branch `wip/audiobookshelf-stage3-nonroot`. Stage 2 big lessons done (commit `516a115`). `securityContext` (`runAsUser/runAsGroup/fsGroup: 1000`) applied by hand: the pod **crashes** (`SQLITE_READONLY`, `EACCES` on `/metadata`) because the files on prodesk01 are still `0 0` (root). Flux `apps` resumed for the night (app runs as root from `main`); suspend again before testing. Next: find out why `fsGroup` wasn't applied (check the Deployment in the cluster, `id` + `ls -ln` in the pod, pod events, which volume types support `fsGroup`). Then the fix through GitOps, merge, `flux resume`. Then the Cloudflare tunnel + SOPS.
  - **Pick up at:** the docs section [Set the security context for a Container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/#set-the-security-context-for-a-container).
- *Earlier:* end of Stage 2: deployed through GitOps, Flux resumed.
- [ ] Make a colour-coded template with arrows (A → B) of how the PVCs, `volumes` and `volumeMounts` connect
- [x] Look up the volumes the Audiobookshelf docs suggest
- [x] Read Kubernetes docs: Concepts → Storage → Persistent Volumes
- [x] Design per volume: what it holds, size, where it mounts
- [x] Work on a new branch (`wip/audiobookshelf-stage2-storage`, created 2026-12-24), test with Flux suspended, merge when it works (merged 2027-01-01)
- [x] Proof: audiobooks and config survive a pod restart

**Done:**
- [x] ~~Stage 1: all four requirements, verified via the Service and deployed by Flux~~
