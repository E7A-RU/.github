# GOV-ID-OWNER-MVP-001 — bounded Identity Owner MVP

**PROPOSED · 2026-12-01 · NOT NORMATIVE / NOT RELEASE AUTHORIZATION.**

Proposed MAJOR Governance 5.0.0, Identity only. This ADR changes the timing
of independent security acceptance for a narrowly restricted existing-owner
runtime; it does not declare any finding safe, accept any release or weaken
other products' gates. Governance 4.0.0 remains binding until the separate
immutable publication and targeted adoption are complete.

## Scope and expiry

Distinguish isolated synthetic engineering (GOV-ID-SOURCE-001), closed Owner
MVP, and general production. Owner MVP permits only the existing admitted
human Owner to use Identity Account Shell and its individually reviewed
account/session functions on the existing managed Identity instance.
No new subject admission, invitations, customer onboarding, product trust
activation, real consumer integration, delegated administration, expanded
privileges or real third-party data. A public HTTPS endpoint does not imply
permission for public use. Admission must be technically enforced; an
instruction not to register is insufficient. Verify denial of unadmitted
subjects and absence of newly exposed privileged routes.

Each release requires an attributable Owner decision and separate Infra
authorization, binding exact PR/head/base/tree, immutable artifacts/config,
reviewed risk register, recovery evidence, maintenance window and operator.
The first authorization expires at the earliest of its recorded UTC deadline
(maximum 90 calendar days from activation), Owner revocation, scope breach,
new material security finding, failed mandatory check or changed artifact or
config outside the approved release. No automatic renewal or standing release
authorization. At expiry/revocation block Owner MVP access safely, preserve
data and recovery capability, and either obtain full acceptance or a new
explicitly reviewed decision under the published standard. Define and verify
the actual access suspension method before release.

## Narrow exception and non-waivable safeguards

Independent full security acceptance may be deferred only for this bounded
Owner MVP after a documented competent engineering review of all applicable
critical/high findings and explicit Owner residual-risk disposition. The
review must identify each finding/group, affected component, applicability
and evidence, exposure, mitigation, owner, deadline and stop trigger; grouping
requires a common supported rationale. No blanket waiver of unreviewed
findings, no fictional reviewer or SECURITY_ACCEPTED flag, no automatic
acceptance from scan counts or lack of a new finding. Missing evidence of
material applicability/exposure is a blocker until resolved.

Known critical/high authorization bypass, tenant escape, credential/key
compromise, unsafe data destruction or other unmitigated critical exposure
blocks release. Mandatory security, functional, isolation or recovery
FAIL/UNKNOWN blocks release. Maintain TLS, fail-closed authorization, least
privilege, revocation, privacy, audit, separate DB roles, secret custody and
storage/resource guard. Preserve existing first-owner admission and keys.
No change to the full independent security, privacy, Infra and release gates
for general production, external users or products.

A coherent encrypted off-host checkpoint and applicable verified restoration
of data, authority epoch and existing provider configuration/key usability
are mandatory. Physical database restore alone must not be reported as
full provider restore. Verify the supported provider upgrade path and
rollback/forward-recovery compatibility. No initial bootstrap replay,
destructive volume removal or shared infrastructure mutation.

## Frozen candidate adoption and provenance

Ordinary source admission, expected-head guarded normal PR merge, current
base checks, exact-head applicable QA and post-merge parents/tree verification
remain mandatory. The new standard may be adopted for one explicitly named
frozen candidate through a separate reviewed, immutable Owner adoption
record in the Identity PR/issue after publication, without modifying candidate
bytes only to change a documentation pin. Record effective descriptor SHA,
normative SHA, exact candidate head/tree, scope, expiry and precedence over
the old consumer pin for this release only. This record is an explicit
targeted adoption mechanism, not retroactive acceptance. Bring the tracked
consumer manifest into alignment in the next separately reviewed source PR.

A normal merge result is not the tested source commit. If the merged tree
equals the admitted candidate tree and the candidate is an actual merge
parent, the release record may bind the merged main SHA to the immutable
candidate checkout used by the managed runner; do not relabel an image or
claim the merge commit was built. Preserve the runner's source revision
checks. Verify the clean checkout, accepted remote main, merge parent/tree,
actual image config/manifest digest chain and applicable post-merge checks.
Any tree difference requires reinspection and applicable new evidence.
No bypass of GitHub restrictions, direct main writes, force push or auto-merge.

## Impact and publication

Only Identity and its specific Infra release procedure are impacted; other
consumer pins, authority boundaries and release policies remain unchanged.
Infra does not acquire general deployment permission. Core and Website
require no change; public profile must not claim new runtime readiness.
No hosted Actions, additional infrastructure or automatic rollout.

1. Review and explicitly approve this exact ADR/source PR and MAJOR class.
2. Merge through PR under current rules, retain immutable accepted source SHA.
3. Separately approve and publish standards-release.json pinned to that SHA;
   retain 4.0.0 history and verify readback.
4. Record targeted adoption and exact release admission as above. Resolve
   remaining risk and recovery gates before actual merge/deployment.
5. Record RUNNING_VERIFIED only after live checks; independent security
   acceptance remains NOT_ESTABLISHED until independently performed.

References: [source admission](GOV-ID-SOURCE-001-bounded-engineering-admission.md),
[change control](../standards-and-change-control.md),
[release policy](../release-deployment-policy.md),
[Infra operations](../infra-operations.md).

This proposal is not an approval, publication, adoption, or deployment.
