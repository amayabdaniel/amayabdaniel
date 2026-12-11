# Daniel Amaya

Senior Cloud / DevSecOps Engineer. I build the Kubernetes layer that makes
self-hosted GPU inference governable: **who is allowed to call a model, what it
costs per request, and what happens when the GPU faults.**

**Right now:** admission control and per-tenant cost attribution for inference
running on your own GPUs — as Kubernetes-native components, not a SaaS bill you
read at the end of the month.

## What I'm building

Kubernetes-native pieces for three things: **governing self-hosted inference**
(admission control, per-tenant budgets, cost per request, and the path from a
model running on a laptop to vLLM on a cluster), **GPU RAN** (NVIDIA Aerial
5G/6G gNodeB lifecycle as CRDs, plus the control plane around it), and **the
test rigs that produce the numbers** for both.

The pinned repos below are what I'm on right now.

Go · Kubernetes operators & CRDs · Terraform / Terragrunt · NVIDIA Aerial &
DCGM · vLLM / Ollama · Postgres · Rust · AWS / GCP / Azure

## How I work

Three habits. Each one is checkable in the repos above — that is the point of
listing them.

**A guard is not a control until it has failed on purpose.** Every check I add
gets mutated in isolation, to prove it catches the thing it claims to catch, and
then restored. A test that has never been red has never been tested.

**A claim in a doc is a claim about the code.** Several of these repos carry an
FMEA table or a hardening log where every row names the test that holds it up.
When a row and the code disagree, the row is the defect — including, and
especially, when the row is more generous than the code deserves.

**An instrument that reports a clean result might not have looked.** An empty
grep, a cached test, a guard whose own file is the thing it is checking. I
validate the measurement before I trust the measurement.

## Elsewhere

[LinkedIn](https://linkedin.com/in/amayabdaniel) ·
[X](https://twitter.com/iamdevdan) ·
iamdevdan@outlook.com

Open to Senior Platform / DevSecOps / Cloud Architecture work.
