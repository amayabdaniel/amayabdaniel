# Daniel Amaya

Senior Cloud / DevSecOps Engineer. I build the Kubernetes layer that makes
self-hosted GPU inference governable: **who is allowed to call a model, what it
costs per request, and what happens when the GPU faults.**

**Right now:** `modelgate` and `gpucast` — admission control and per-tenant cost
attribution for inference running on your own GPUs, as Kubernetes-native
components rather than a SaaS bill you read at the end of the month.

## What I'm building

**GPU inference, governed**

- [inferctl](https://github.com/amayabdaniel/inferctl) — one manifest takes a
  model from local Ollama to vLLM on Kubernetes, unchanged.
- [modelgate](https://github.com/amayabdaniel/modelgate) — inference governance
  for Gateway API: token-aware routing, per-tenant budgets, audit trails, prompt
  and PII screening.
- [gpucast](https://github.com/amayabdaniel/gpucast) — cost per request, per
  model, per tenant for self-hosted GPU inference.

**GPU RAN on Kubernetes**

- [wavekube](https://github.com/amayabdaniel/wavekube) — operator for NVIDIA
  Aerial 5G/6G RAN. gNodeB lifecycle as a CRD, with security policy enforced at
  admission instead of logged after the fact.
- [aerial-ran-platform](https://github.com/amayabdaniel/aerial-ran-platform) —
  the control plane around it: identity, subscribers, eSIM, billing, RAN control.

**Where the numbers come from**

- [gpu-lab](https://github.com/amayabdaniel/gpu-lab) — Terraform to raise a GPU
  test rig on GCP/AWS/Azure and tear it down again.
- [ai-inference-benchmark](https://github.com/amayabdaniel/ai-inference-benchmark)
  — cost per token across GPU types, engines and quantization.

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
