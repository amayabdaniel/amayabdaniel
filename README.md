<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <img src="./banner-light.svg" alt="Daniel Amaya — Senior Cloud, DevSecOps and Platform Engineering" width="100%">
</picture>

I build and secure the infrastructure layer: Kubernetes platforms, multi-cloud
provisioning, and the controls that are supposed to enforce something — making
sure they actually do.

**Right now:** platform components where the governance is part of the system
rather than a document about it. Admission that refuses, budgets that bind,
costs attributed to whoever spent them.

### What I work on

**Kubernetes platforms** — operators and CRDs, so an environment is a resource
someone can request rather than a ticket someone has to action.

**Infrastructure as code** — Terraform and Terragrunt, reusable modules with
compositions per environment. No copy-pasted provider blocks.

**Security and compliance** — least-privilege roles, admission policy, audit
trails. A control is only a control if it has failed on purpose at least once.

**Backends and observability** — Go services, Postgres, metrics and traces that
answer a question instead of filling a dashboard.

**Specialised workloads** — GPU and AI infrastructure, and telecom RAN on
Kubernetes, where the failure modes are hardware and the budget is real money.

### How I work

**A guard is not a control until it has failed on purpose.** Every check I add
gets mutated in isolation to prove it catches what it claims to, then restored.
A test that has never been red has never been tested.

**A claim in a doc is a claim about the code.** When a runbook and the system
disagree, the runbook is the defect — especially when it is more generous than
the system deserves.

**An instrument that reports a clean result might not have looked.** An empty
grep, a cached test, a check whose own file is the thing it is checking. I
validate the measurement before I trust the measurement.

### Contact

**iamdevdanaca@outlook.com** — open to Senior Platform, DevSecOps and Cloud
Architecture work.
