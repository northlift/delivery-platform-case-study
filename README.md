# Northlift delivery-platform case study

**Revision 1 — 2026-12-20** · Maintainer: Northlift contributors · License: Apache-2.0 (see [`LICENSE`](LICENSE))

> **Scope.** This case study describes **Northlift**, a privately operated, self-hosted software
> delivery platform, in abstract and sanitized form. It is **not** a deployed public Northlift
> distribution, **not** an offer of Northlift source code, configuration or access, and **not** an
> independent security attestation. It contains no hostnames, addresses, domains, repository
> identifiers, credentials, operational receipts, logs or agent conversations. The companion public
> code artifact is [EvalGate](https://github.com/northlift/evalgate); the relationship is
> methodological only.

Start with [`case-study.md`](case-study.md).

## What this document is

Northlift is a privately operated, self-hosted software delivery platform serving several
independently versioned internal applications. This case study explains the engineering problem it
solves — a build can succeed while the authorized release is wrong, a deployment can apply while the
running revision is unverified, and a rollback can itself fail midway — and how separate control
points for build, authorization, deployment, observation and recovery make failure classified,
bounded, inspectable and recoverable.

It is a companion to the public [EvalGate](https://github.com/northlift/evalgate) project: lessons
from operating a private delivery platform shaped that open-source reference, but EvalGate is not a
component extracted from Northlift and does not depend on it at runtime.

## Links

| Target | URL |
|---|---|
| This repository | https://github.com/northlift/delivery-platform-case-study |
| Case study | https://github.com/northlift/delivery-platform-case-study/blob/main/case-study.md |
| EvalGate project | https://github.com/northlift/evalgate |
| EvalGate release referenced | https://github.com/northlift/evalgate/releases/tag/v0.1.8 |
| EvalGate companion case study | https://github.com/northlift/evalgate/blob/main/docs/case-study-evalgate.md |

## Files

- [`case-study.md`](case-study.md) — the sanitized engineering case study.
- [`README.md`](README.md) — this landing page.
- [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) — Apache-2.0 license and attribution.
- [`SECURITY.md`](SECURITY.md) — how to report a concern about accidentally included private information.
- [`scripts/check-boundaries.sh`](scripts/check-boundaries.sh) — repository boundary scan, also run in CI.

## Accuracy and corrections

This is a qualitative, sanitized narrative, not an independent security attestation. If you find a
factual error, please open an issue on this repository. If you believe something private was
included, follow [`SECURITY.md`](SECURITY.md) and do not quote the detail publicly.
