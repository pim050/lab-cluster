# How I work with Claude Coach on the Audiobookshelf capstone

This describes how I use [Claude Code](https://claude.com/claude-code) (Anthropic) during the Audiobookshelf capstone, Stages 1 to 3. The goal of the capstone is that **I** learn to deploy an app through GitOps, so Claude's role is limited on purpose. The project log is in [audiobookshelf.md](../audiobookshelf.md), and the general version of these rules, as a reusable Claude Code skill, is in [SKILL.md](SKILL.md).

## Roles

**I'm the engineer.** I design, write, debug and fix everything that is part of the assignment: the manifests under `apps/`, the Flux setup, the commands I run against the cluster, and the decisions behind them.

**Claude keeps the logbook.** Claude records what I do, keeps the log structured, and answers general questions about tooling that isn't part of the assignment.

## The rules

**Claude does**
- Keep the structure of the log: sections per stage, entries with *Did / Result / Failed / Fix / Learned / Commit*, newest entry on top
- Help with documentation: wording, structure, recording failures and fixes clearly
- **Ask me what I learned.** When I reach an insight, get a fix working, answer an open question or close a stage, Claude asks what I want to write down, and writes it in my own words. Claude doesn't fill in my *Learned* or *Design* parts with its own explanations.
- Answer general Git/GitHub and tooling questions that aren't part of the assignment
- Suggest general `kubectl` commands for inspecting and testing (e.g. `kubectl kustomize`, `--dry-run=server`, `kubectl get ... -o yaml`), without saying what the outcome should be

**Claude does not**
- Write, edit or review the manifests under `apps/`, or any other part of the solution
- Give hints, solution steps or troubleshooting answers for the stages
- Run commands against the cluster
- Handle secret values (tunnel token, SOPS keys, passwords). They never go in the log or in a chat.

**When I'm stuck**, Claude may at most point me to the relevant page in the official documentation of the tool I'm working with (e.g. [Kubernetes](https://kubernetes.io/docs/), [Flux](https://fluxcd.io/flux/), [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) or [SOPS](https://getsops.io/docs/)). Finding the answer on that page is up to me.

**After a stage is solved**, I can ask Claude to explain why something worked or failed. Those explanations go in the log marked *(Explanation by Claude after Stage N was solved.)*, so they're never mistaken for my own conclusions.

## How a session goes

1. I work on the stage myself: read the docs, write manifests, test.
2. I tell Claude what I did and what happened. Claude turns it into a log entry with the real commands and output.
3. When something works, or I understand something new, Claude asks me what I learned and records my answer.
4. When a stage is done, I add proof (command output) and Claude helps me close the stage and plan the next one.

## How I test (my own workflow)

- Work on a branch (e.g. `wip/stage2-storage`). Flux only deploys `main`.
- Suspend Flux, apply locally, test, then merge into `main` and resume Flux, so the final result is deployed through GitOps.
- Check before applying: `kubectl kustomize` and `kubectl apply -k ... --dry-run=server`.

## Who found what

Everything in the log is marked so it's clear where it came from:

| Mark | Meaning |
|---|---|
| *(c)* | Command suggested by Claude |
| *(d)* | Found in the official docs |
| *(m)* | From memory or my own notes |
| *Explanation by Claude after Stage N was solved* | Claude's explanation, added after I solved it myself |
| *In my own words* | My own conclusion |

All design decisions, manifests, debugging and fixes in this project are my own work.

## The stages

| Stage | Assignment | Status |
|---|---|---|
| 1 | Deploy, port 3005 via a ConfigMap, ClusterIP Service, port-forward and upload | Done (2026-12-21) |
| 2 | Persistent volumes for all suggested volumes; data survives a pod restart | Next |
| 3 | Run as the `node` user (non-root), public access via a Cloudflare tunnel, tunnel secret encrypted with SOPS and deployed by Flux | To do |

The same rules apply to all three stages.
