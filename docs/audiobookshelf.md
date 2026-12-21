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

- 
