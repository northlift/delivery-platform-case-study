# Northlift delivery-platform case study

Northlift is a privately operated, self-hosted software delivery platform serving several independently versioned internal applications. This case study explains why reliable delivery needs separate control points — build, release authorization, deployment, verification and recovery — so a failed rollout stays bounded and inspectable rather than becoming a narrative written after the fact. It is a qualitative, sanitized account containing no source code, credentials or operational data, and a methodological companion to the public [EvalGate](https://github.com/northlift/evalgate) project.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/delivery-model-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/delivery-model-light.svg">
  <img alt="Northlift delivery model: five numbered control points — Build, Authorize, Deploy, Verify and Recover. Solid arrows marked with trust boundaries connect the first four, with a green check on Verify for the promoted path; a dashed path labelled 'rejected — evidence preserved' runs from Verify to an idempotent Recover, then back to Build as 'new revision: rebuild and authorize separately'." src="assets/delivery-model-light.svg" width="880">
</picture>

**[Read the case study →](case-study.md)** · [EvalGate](https://github.com/northlift/evalgate) · [License](LICENSE) · [Security and privacy](SECURITY.md)
