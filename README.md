# Northlift delivery-platform case study

Northlift is a privately operated, self-hosted software delivery platform serving several independently versioned internal applications. This case study explains why reliable delivery needs separate control points — build, release authorization, deployment, verification and recovery — so a failed rollout stays bounded and inspectable rather than becoming a narrative written after the fact. It is a qualitative, sanitized account containing no source code, credentials or operational data, and a methodological companion to the public [EvalGate](https://github.com/northlift/evalgate) project.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/delivery-model-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/delivery-model-light.svg">
  <img alt="Northlift delivery-control schematic: five numbered control points — Build turns a source revision into an immutable artifact; Authorize binds artifact and target; Deploy records desired versus observed state; Verify compares observed revision and service behavior with expected outcome; Recover performs an idempotent rollback and verifies restored state. Solid arrows show the promoted path; dashed paths show rejected evidence preserved from Verify to Recover and a corrected new revision returning to Build for separate authorization." src="assets/delivery-model-light.svg" width="880">
</picture>

Solid arrows show the promoted path; dashed arrows show failure and corrected-release paths. Each control point checks its own invariant: artifact identity ≠ build identity, authorization ≠ successful publication, deployment progress ≠ verified behavior, and attempted rollback ≠ restored, verified state.

**[Read the case study →](case-study.md)** · [EvalGate](https://github.com/northlift/evalgate) · [License](LICENSE) · [Security and privacy](SECURITY.md)

## Relationship to EvalGate

EvalGate is not extracted from Northlift and does not depend on it at runtime. It
demonstrates the delivery lessons as a small public reference:

| Northlift lesson | EvalGate demonstration |
|---|---|
| Revision-specific build and release | Revision- and archive-identity-bound release manifest |
| Build success is not release authorization | Worker emits raw observations without a verdict |
| Observed state differs from desired state | Controller records execution intent and fails closed on missing or replaced Jobs |
| Verification before promotion | Independent verifier/policy plus standalone gate over exported evidence |
| Recovery is a bounded process | Retry/cancellation cleanup, deadlines, reconciliation and controlled restoration tests |
| Public/private boundary | Synthetic fixtures, sanitized distributed artifacts and separate pre-publication review |
