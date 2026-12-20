# Northlift delivery-platform engineering case study

> **Scope.** This case study describes **Northlift**, a privately operated, self-hosted software
> delivery platform, in abstract and sanitized form. It is **not** a deployed public Northlift
> distribution, **not** an offer of Northlift source code, configuration or access, and **not** an
> independent security attestation. It contains no hostnames, addresses, domains, repository
> identifiers, credentials, operational receipts, logs or agent conversations. The companion public
> code artifact is [EvalGate](https://github.com/northlift/evalgate); the relationship is
> methodological only.

## Context

Northlift is a privately operated, self-hosted software delivery platform that
serves several independently versioned internal applications. Its engineering
problem is not simply building artifacts: a build can succeed while the
authorized release is wrong, a deployment can apply while the running revision
is unverified, and a rollback can itself fail midway. Reliable delivery needs
distinct control points for build, authorization, deployment, observation and
recovery.

This narrative is deliberately abstract. It contains no hostnames, addresses,
domains, repository identifiers, credentials, private receipts, logs, agent
conversations or infrastructure diagrams. Illustrative failure/repair sequences
describe the engineering pattern rather than reproducing a specific incident.

## Architecture abstraction

The platform separates four concerns:

1. **Source and build.** Independently versioned application sources are built
   from an identified revision into immutable artifacts. A successful build is
   evidence of compilation and tests at that revision, not permission to
   release or proof of a correct deployment.
2. **Authorization and publishing.** An explicit release decision selects an
   immutable artifact and target environment. Publishing and deployment actions
   are constrained by declared authorization rather than inferred from build
   success.
3. **Deployment and observation.** A reconciling deployment path applies the
   selected artifact and observes workload and service state. The desired and
   observed revisions are recorded separately so transient progress is not
   mistaken for convergence.
4. **Verification and recovery feedback.** Post-deployment checks compare the
   observed revision and service behavior with the expected outcome. A failure
   routes to rollback or a corrected release path with its evidence preserved.

The trust boundaries are explicit: artifact identity differs from build
identity; authorization differs from successful publication; deployment
progress differs from verified service behavior; and an attempted rollback
differs from a restored, verified previous state. Control-plane credentials do
not belong in application artifacts, and deployment feedback must not be able
to silently rewrite the authorization or revision that produced it.

## Controlled failure, feedback and corrected-release sequence

Consider a sanitized delivery sequence for an independently versioned
application:

1. A change is built from a recorded source revision and tests pass.
2. The release authorization binds a chosen immutable artifact to a target.
3. Deployment applies the selected artifact. The rollout begins, but service
   health checks reject it as incomplete or unhealthy.
4. The platform records the failed verification against the exact candidate
   artifact and target instead of rewriting history as a successful release.
5. Automated or operator-directed recovery requests the previous known-good
   artifact. The rollback path is idempotent and checks the observed state:
   a partially completed rollback is retried, not assumed successful.
6. Verification confirms the restored revision and expected service behavior.
7. A corrected candidate is built from a new revision, authorized separately,
   deployed and verified. Evidence from the failed attempt remains associated
   with its own immutable revision.

The engineering point is not that every rollout succeeds on the first attempt.
It is that failure classification, artifact identity, feedback and recovery are
bounded and inspectable, so a corrected release follows evidence rather than a
narrative written after the fact.

## Operational lessons

- **Bind evidence to immutable identity.** Revision names and human summaries
  are insufficient; artifact and configuration identities must survive copy and
  re-export boundaries.
- **Separate observation from decision.** A workload report is input to an
  independent verification and policy step, never its own verdict.
- **Make recovery idempotent and explicit.** Interrupted deletion, retry and
  rollback paths must be safe to repeat and must not finalize success before
  cleanup or convergence is observed.
- **Keep authorization narrow.** Build and deployment components receive only
  the permissions needed for their control point.
- **Treat disposable verification environments as safety-sensitive.** Ownership
  proof prevents destructive test teardown from touching unrelated environments.
- **Preserve privacy in public engineering communication.** Public case studies
  should retain methodology and failure models while excluding private
  topology, identifiers and raw operational records.

## Relationship to EvalGate

The methodological connection is how the later public project, EvalGate, turns
these Northlift delivery lessons into a small open-source reference:

| Northlift lesson | EvalGate demonstration |
|---|---|
| Revision-specific build and release | Revision- and archive-identity-bound release manifest |
| Build success is not release authorization | Worker emits raw observations without a verdict |
| Observed state differs from desired state | Controller records execution intent and fails closed on missing or replaced Jobs |
| Verification before promotion | Independent verifier/policy plus standalone gate over exported evidence |
| Recovery is a bounded process | Retry/cancellation cleanup, deadlines, reconciliation and controlled restoration tests |
| Public/private boundary | Synthetic fixtures, sanitized distributed artifacts and separate pre-publication review |

EvalGate is not a component extracted from Northlift and does not depend on it
at runtime. The relationship is methodological and documented to keep the
public flagship's scope honest. See [EvalGate](https://github.com/northlift/evalgate),
its [v0.1.8 release](https://github.com/northlift/evalgate/releases/tag/v0.1.8) and the
[EvalGate audit and repair case study](https://github.com/northlift/evalgate/blob/main/docs/case-study-evalgate.md).

## Limitations

This case study is qualitative and sanitized. It does not expose private platform
source, deployment topology, real release receipts or application identities,
and it is not an independent security attestation of Northlift. Quantitative
claims about the private platform require separate internal review and are
outside the scope of this case study.

Revision 1 — 2026-12-20. Repository landing page: [`README.md`](README.md) · Companion project: [EvalGate](https://github.com/northlift/evalgate).
