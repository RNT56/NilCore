# Phase 17 — end-to-end audit remediation

Status: **active implementation program; promoted by P17-T00**

Baseline: `main` at `13c221d7cc803f7b5e3f6dce078bd97ca5974577` (`v1.2.0`),
audited 2026-07-30.

This roadmap turns the end-to-end project audit into a finite, dependency-ordered
upgrade. It is deliberately a remediation program, not a new-feature phase. A task is
complete only when its acceptance evidence proves the required state on rebased `main`;
an implementation, a passing narrow unit test, or a self-claimed result is not enough.

The operator explicitly authorized the serialized `P17-T00` bootstrap after the canonical
queue was found empty. That authorization permits this promotion and normal PR publication.
It does not pre-approve merges, image publication, tags, or releases; those remain separate
irreversible gates under `AGENTS.md`.

---

## 1. Why Phase 17 exists

NilCore's shipped baseline is broad and generally strong: the normal build, vet, test, TUI,
lint, race, cross-build, release-integrity, and current CI gates were green during the
audit. The project nevertheless has several places where the implementation is weaker than
its own claims. These are dangerous precisely because ordinary happy-path verification does
not expose them.

The audit's overall baseline rating was **7.8/10**. Phase 17 is done only when the defects
below are closed and the final audit can justify a materially higher rating from current
evidence.

### Confirmed findings

| ID | Current-state evidence | Why it matters | Required end state |
|---|---|---|---|
| A1 | `internal/eventlog.Log.Append` latches failures in `Log.Err`, but `agent.Orchestrator` and the direct run success path can return GREEN without consulting it. `cmd/nilcore/runMain` also discards `Close`; `Open` creates `0644`; appends do not sync. | I5 says every decision is recorded and replayable. A full disk, short write, sync fault, or mirror failure can currently leave a successful result with a broken audit trail. | Audit persistence is private, durable, complete, and fail-closed before any success is reported. |
| A2 | `internal/backend/native.go` returns on a failed provider/model call before emitting the success-only `model_call` event. | A failed call is still a model call and must be reconstructable. | Every attempt records one bounded terminal event, including error/cancel paths. |
| V1 | `internal/verify/vcache.verifyChain` memoizes authenticated-chain status by `(size, mtime)`. | A same-size rewrite followed by mtime restoration can reuse a stale GREEN memo and bypass a fresh chain/HMAC verification. This is I2-load-bearing. | Reuse is bound to authenticated bytes, never mutable metadata alone. |
| G1 | `internal/graapprove.perActionCost` returns zero in production; only tests replace it. | `MaxDollarsDay` appears enforced but the live action charge is always zero, so the dollar axis is inert. | Every action carries authoritative incremental cost or explicit unknown; unknown never silently becomes zero. |
| S1 | `internal/onboard.DefaultImage` is generic `debian:stable-slim`, while the default verifier is normally `make verify`; `nilcore doctor` prints sandbox availability but does not include it in the readiness verdict. `sandbox.Available` checks only whether the runtime executable is on `PATH`. | A fresh config can be declared ready even though the daemon is stopped, the image is missing, or the verifier toolchain cannot run. | The immutable default is actually runnable and doctor proves daemon, image, tools, and verifier readiness. |
| S2 | `images/sandbox*` claim pinned/reproducible builds but use mutable image tags, unversioned apt state, and Go 1.23.4—below the project floor of Go 1.25.12. Normal CI does not build/smoke those images. GitHub Actions use moving major tags. | Source CI can stay green while the trusted execution image rots or its supply chain changes. | Inputs are immutable, images are built/scanned/smoked in CI, and release publication yields a recorded digest. |
| S3 | The Linux namespace backend constructs a read-only view of the host root and makes only the worktree writable. Namespace egress can degrade to a warning/cooperative path. | Read-only is not invisible: model-emitted code may read ambient host data. A warning is not an egress boundary. | Namespace execution has least visibility, and requested egress is enforced or fails closed to an enforcing backend. |
| Q1 | The baseline has one fuzz target, no benchmark suite, no coverage floor, only a selected-package race lane, no automated contained-desktop E2E, and no protected real-provider smoke in CI/release. `cmd/nilcore/main.go` and `internal/backend/native.go` are large change hotspots. | Regressions in security-critical failure paths and wiring can evade the happy-path suite; hermetic adapter fixtures cannot detect upstream auth/protocol drift; large files amplify review risk. | Repeatable fuzz/race/coverage/performance/contained-desktop/live-provider gates and behavior-preserving decomposition prove the upgraded system. |

### Baseline proof already gathered

The audit established a useful starting point, not completion evidence:

- `make verify`, `make tui-verify`, and pinned `golangci-lint v2.12.2` passed.
- `go test -shuffle=on -count=2 ./...` and `go test -race ./...` passed locally.
- Uncached statement coverage was approximately 75.7%.
- `CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build ./...` and `go mod verify` passed.
- The v1.2.0 CI and release workflows were green.
- On the audit host the Docker CLI existed while the daemon was stopped, demonstrating
  the difference between PATH presence and runtime readiness.

These facts prove the starting tree is coherent. They do not contradict any finding above:
none injects audit-write failure, restores a tampered log's mtime, supplies production
action cost, builds the project image, or makes doctor exercise the real sandbox.

---

## 2. Scope boundaries

### In scope

1. Fail-closed audit persistence and complete attempt logging.
2. Verification-cache authenticity.
3. Real graduated-approval dollar accounting.
4. Reproducible/patched sandbox images and immutable release identity.
5. Runnable defaults and truthful readiness.
6. Least-visible namespace execution and enforced egress.
7. Test-depth and maintainability work needed to prove 1–6.
8. Contract/document reconciliation and a human-gated release.

### Explicitly out of scope

- Deploy execution, cloud fleet/control plane, enterprise identity, remote secret
  distribution, Firecracker, or any `EXT-01..08` capability.
- Provider/API redesign, a change to `model.Provider`, or a change to the frozen
  `backend.CodingBackend`, `backend.Task`, or `backend.Result` contract.
- Changing the `Channel` contract.
- Adding a Go module dependency. Developer-only CI tools may be pinned and invoked
  without entering `go.mod`; any unavoidable module change requires its own serialized
  contract task and new operator decision.
- Claiming that prompt injection is “solved.” Untrusted data remains fenced and
  non-controlling; Phase 17 strengthens enforceable boundaries, not model psychology.
- Relaxing the separate macOS host-control opt-in. Real-desktop control remains an
  explicitly approved, allowlisted exception with a kill switch.
- Deleting historical branches/worktrees as a side effect. Repository hygiene is
  separate from the audited runtime outcome.

### Residual risks that must stay explicit

- A human-approved native macOS host-control session drives the real desktop by design.
- Provider availability, remote API correctness, and third-party registry availability
  cannot be made hermetic; readiness must distinguish local proof from a live network probe.
- A software sandbox reduces authority but is not a hardware VM boundary.
- A model may still misinterpret malicious text; untrusted text must remain data and may
  never acquire execution, credential, gate, or verifier authority.

---

## 3. Invariant-level design rules

The seven invariants remain the law. Phase 17 tightens I2, I4, and I5 and must not trade
away another invariant to do so.

### I1 — frozen backend contract

`internal/backend/backend.go` is read-only in every implementation task. Native-loop
logging and decomposition stay behind the existing `Run(ctx, Task) (Result, error)` shape.
Any pressure to add audit/cost fields to `Task` or `Result` is a design failure; use
host-side collaborators or structured policy evidence instead.

### I2 — verifier is sole authority

The vcache may optimize proof, never replace it with filesystem metadata. A broken audit
trail also cannot produce a shippable success: a verifier pass whose mandatory record was
not durably committed is operationally incomplete and returns non-success.

### I3 — no ambient authority

Log permissions become private. Sandbox readiness and image publication never place keys
in image layers, build arguments, logs, prompts, or workflow artifacts. Namespace mode
loses arbitrary host visibility.

### I4 — model-emitted execution is sandboxed

The immutable image and runtime probes validate the actual box used. Namespace egress is
enforced or the request moves to an enforcing container; a warning is not enforcement.

### I5 — append-only, replayable audit

A line is committed only through a defined write/sync state machine. Fully committed
history is never rewritten; torn, never-committed tails remain the only healable bytes.
The first persistence failure is retained with causal context and blocks success.

### I6 — dependency discipline

Runtime code remains standard-library-only beyond the already sanctioned modules. Image
and workflow scanners are build infrastructure, pinned independently, and do not enter the
default binary.

### I7 — untrusted input is data

Failed-call events record bounded structural classification, never raw response bodies,
credentials, headers, or uncontrolled tool output. New doctor/image output is
operator-facing data and is never fed to the model as instruction.

---

## 4. Dependency and ownership plan

The canonical IDs, `Depends on`, and `Owns` declarations are in `docs/TASKS.md`. The
execution waves are:

| Wave | Tasks | Why they can/cannot overlap |
|---|---|---|
| 0 | P17-T00 | Serialized queue-contract promotion; no implementation. |
| 1 | P17-T01 | Serialized I5 contract: audit health, front-door propagation, and the authenticated snapshot/key seam land together. |
| 2 | P17-T02 | Serialized I2 contract consumes P17-T01's exact-snapshot seam. |
| 3 | P17-T04 | Image/workflow proof starts only after the two audit contracts settle. |
| 4 | P17-T03 | Serialized policy contract consumes authenticated replay and the image-backed production test lane. |
| 5 | P17-T05 | Separately approved image publication, both digest handoffs, defaults, doctor, and key migration. |
| 6 | P17-T06 | Serialized I4 contract reuses sandbox/cmd/workflow ownership only after readiness lands. |
| 7 | P17-T07 | Refactors `cmd/nilcore` and native backend only after behavioral fixes settle. |
| 8 | P17-T08 | Adds cross-cutting proof after final code shape; production sources are read-only. |
| 9 | P17-T09 | Serialized technical closure and release-candidate handoff. |
| 10 | P17-T10 | Prepares the fail-closed staged-RC workflow/harness; RC publication remains a separate program gate. |
| 11 | P17-T11 | Records successful RC evidence, closes the implementation task state, and hands off a separately approved final release without claiming publication. |

`CHANGELOG.md` is appended by every task even when its primary `Owns` row omits it; this is
the one protocol-sanctioned shared ledger. Agents rebase before merge and resolve only the
append conflict.

P17-T01 becomes the lowest eligible implementation task after P17-T00 merges. Every later
task is dependency-ordered: P17-T02 consumes its audit contract, P17-T04 supplies the
image-backed proof lane, and P17-T03 waits for P17-T01/T02/T04. No implementation task may
skip ahead merely because its primary directory appears disjoint; the work-selection rule
and frozen-contract serialization still govern every claim.

---

## 5. Load-bearing implementation decisions

These decisions prevent each task from “fixing” the symptom while preserving the defect.

### 5.1 Audit commit state

The event log needs an explicit state machine:

1. redact and marshal;
2. write exactly one terminated record;
3. synchronize the authoritative file;
4. advance the in-memory sequence/hash anchor;
5. mirror/fold derived state;
6. expose health before any success leaves the orchestration boundary.

An implementation may choose a different ordering for the secondary SQLite mirror, but it
must document which backing is authoritative and prove crash/restart reconciliation. A sync
failure after a complete write must not cause the next append to reuse the same sequence.
Once unhealthy, the writer must not compound ambiguity by pretending later events repaired
the gap.

Model-call failure events carry only fields such as step, path (`complete`/`stream`), terminal
class, retryability, cancellation, and served provider/model when safely available. Raw
error bodies and request headers are forbidden.

The eventlog package also owns one bounded snapshot reader: it reads one immutable byte
snapshot, verifies that exact snapshot's sequence/hash/HMAC chain, and folds records from
those same bytes. Its result separates whole-chain integrity from explicit authenticated
epoch/range boundaries; a single snapshot-level boolean is insufficient for mixed history.
Consumers may not scan one file handle and then “verify” a newly reopened path.

Key activation is deliberately split without creating an unsafe gap. P17-T01 defines the
host-side key injection and authenticated-epoch/genesis contract; P17-T05 provisions the
fresh-install key through `SecretStore` and migrates existing unkeyed logs by anchoring a
new authenticated epoch to the integrity-verified terminal hash of the untouched old
epoch. That anchor preserves continuity but never retroactively authenticates the prefix.
Security-authorizing folds see only authenticated ranges: pre-genesis cache, trust,
approval, and cost records are historical data. Migration starts trust at zero and treats
unknown current-UTC-day spend/rate liability as exhausted until rollover. Until a key is
available, ordinary human-gated operation may continue, but persisted GREEN reuse and
replay-backed auto-approval remain unavailable. Configuration stores only a key reference,
never key material.

### 5.2 Vcache authenticity

Acceptable designs include:

- verify and fold P17-T01's one immutable snapshot for every prospective hit; or
- memoize a cryptographic identity of that exact HMAC-authenticated snapshot/prefix and
  prove a later snapshot has the same authenticated bytes before reuse.

Size, timestamps, inode/device, path, file handles, change notifications, or any combination
of mutable metadata are insufficient as the sole proof. An unkeyed SHA chain detects
accidental damage but is forgeable by a writer who can recompute hashes, so an unkeyed log
never authorizes a persisted cache hit; it recomputes the real verifier. In a mixed log, the
matching original verifier record must itself be inside an authenticated range—an HMAC
genesis does not bless an earlier record. Optimization is subordinate to I2.

### 5.3 Dollar semantics

Cost is the metered task/run spend whose result the auto-approved boundary is authorizing,
not the normally-zero API cost of the boundary call itself. One host-side source at the
common graded-approver wrapper returns:

- a stable run/action idempotency ID;
- **known positive cost** — the exact spend since the source's prior granted watermark;
- **known zero cost** — only when the meter positively establishes no new spend; or
- **unknown cost** — never coerced to zero; graduated auto-approval falls through to the
  human when the configured clause relies on a dollar ceiling.

`GateEvidence.SpentUSD` remains cumulative display context. The authoritative action amount
is kept in the cost source/auto-approval record, separately named and validated against
negative, NaN, and infinite values. The current boolean approver has no post-action finalize
signal, so semantics are deliberately **charge at auto-approval grant**: the model spend
already occurred, and a later push/promote failure is conservatively still counted. The
watermark/idempotency record lands atomically with the grant; retries with the same ID never
duplicate spend, and a denied pre-grant decision advances nothing.

Trust and dollar/blast replay use the same immutable snapshot and fold only its authenticated
ranges. Metadata-only trust memoization is forbidden for the same reason it is forbidden in
vcache. A migrated unkeyed prefix earns no approval trust, and any current-day spend that
cannot be authenticated is treated as exhausted capacity until the next UTC day.

### 5.4 Image identity and default handoff

P17-T04 makes both images reproducible and lands a manually gated publisher; it does not
need to write to the registry to merge. The coding/browser image includes the trusted
`nilcore egress-gateway` path hard egress already invokes. The contained-desktop image stays
minimal and carries its own driver/Xvfb/input/capture/accessibility contract rather than the
coding toolchain. The coding image also carries pinned lint and checksum-verified module
state so `make verify` runs with networking disabled and cannot silently skip lint.
Dockerfile-specific deny-by-default context filters admit only the tracked inputs each build
needs; synthetic repository-root secrets must be absent from context transfer, cache,
history, and exported layers.

P17-T05 begins with a separate operator decision to run the publisher from P17-T04's
protected, merged `main` commit, then consumes both resulting digests. The three live
defaults—general/onboard, browser, and contained desktop—must not point to a tag that does
not yet exist or to a moving tag. The handoff evidence is:

1. CI-built, scanned, and separately smoked multi-platform inputs from P17-T04;
2. operator-approved, commit-addressed registry publication from protected `main`;
3. registry-reported coding/browser and desktop manifest digests;
4. both digests recorded by P17-T05 in source/config migration;
5. doctor inspects/runs the local digest, while explicit `doctor --check` may pull and then
   runs that exact reference.

If registry publication is not approved, P17-T05 stays blocked; it must not substitute a
generic image merely to pass tests. The final release may attach a version label to the same
manifest, but runtime trust continues to use the digest.

### 5.5 Sandbox selection

“Available” means a harmless command actually ran under the selected confinement. Namespace
mode must construct a minimal view or decline selection. When an egress profile is requested,
selection is capability-aware: an enforcing namespace implementation is valid; otherwise an
enforcing container is selected; if neither exists, execution refuses.

### 5.6 Maintainability without redesign

P17-T07 moves cohesive code; it does not redesign behavior. Before movement, tests pin flags,
help, exit codes, provider requests, model/tool transcripts, event ordering, verifier verdicts,
and cancellation. After movement, those same observations must be identical. Line count is a
reviewability constraint, not permission to create circular helpers or widen exports.

---

## 6. Authoritative completion evidence

P17-T09 must fill the technical rows in this matrix with links/commits/run IDs/digests.
P17-T10 prepares the release-candidate workflow and fail-closed attestation harness. The
post-T10 RC program gate supplies actual workflow, asset, image, provider, and fresh-install
evidence; P17-T11 records that attestation in the source of truth, closes only the
implementation task state, and hands the unchanged runtime to the final release gate.
Final-publication evidence lives in the completed release workflow/release record because it
necessarily occurs after every task is merged. Until the applicable task or program gate
supplies successful run evidence, every unfilled row is **unproven**.

| Requirement | Evidence that is strong enough | Evidence that is not enough |
|---|---|---|
| Audit fails closed | Injected marshal/write/short-write/sync/mirror/close faults across direct, supervised, race, chat/serve, and kernel paths; all refuse success and retain causal errors. | `Log.Err` unit test with no production caller. |
| Failed model calls logged | Golden log shows exactly one bounded terminal attempt event for Complete, Stream, provider error, timeout, and cancellation. | Success-only `model_call` coverage. |
| Private/durable log | Mode test, existing-file migration test, crash/reopen test, sync fault test, full chain verify. | A successful `Write` call. |
| Vcache reuse authentic | One immutable snapshot supplies both the matching record and its authenticated-range proof; mixed-prefix, same-size/restored-mtime, and replacement/regrowth attacks force a real verifier; unkeyed records never serve persisted GREEN. | Scanning then reopening by path, treating an HMAC genesis as retroactive trust, or a same-size rewrite whose mtime merely changes. |
| Dollar fence real | Production E2E supplies a stable action ID plus metered run/task positive/zero/unknown cost; concurrent grant/retry and authenticated-range restart replay match exact daily totals without double charge, while mixed-prefix current-day liability fails closed. | Charging the normally-zero boundary API call, trusting pre-genesis grants, or reassigning a package variable in a unit test. |
| Images reproducible | CI builds both Dockerfiles from immutable inputs; separate coding/browser/gateway and desktop stack smokes, scans, Docker/Podman confinement, and both candidate digests pass. | Dockerfile parses or generic Debian confinement passes. |
| Defaults runnable | Fresh config resolves immutable general/browser/desktop digests; local doctor and networked `--check` have explicit semantics and execute required tools/verifier; stopped daemon/unpullable image/wrong arch fail. | Runtime binary found on PATH. |
| Namespace least-visible | Mandatory Linux test plants secrets outside the worktree and proves read denial, plus symlink/race variants. | Whole host mounted read-only. |
| Egress enforced | Network tests prove default deny, exact allow, DNS/rebinding defense, and fail-closed backend selection. | Warning text or model instruction. |
| Quality depth | Green full-tree race, Linux-profile uncached coverage floors, fuzz corpus/long lane, benchmarks, image/browser/contained-desktop E2E, protected live-provider smoke, and four-target build. | One local `make verify` or hermetic provider fixtures alone. |
| Behavior-preserving split | Pre/post CLI, transcript, event, kernel-equivalence, cancellation, TUI, and race tests are identical. | Compilation after moving functions. |
| Program closure | P17-T09 closes technical evidence; P17-T10 prepares the RC gate; the separately approved post-T10 gate publishes and attests an exact RC; P17-T11 records that evidence and closes the implementation queue as “final release pending.” After separate final tag/publication approval, the external release record proves no P17 branch remains and both draft and public fresh-install probes are green. | Calling implementation completion “shipped,” treating a workflow definition as a successful run, requiring a task to prove its own branch is already merged, or finding no TODO by grep. |

---

## 7. Release gate

Before P17-T10 merges:

1. fetch/rebase its branch on the latest `main` and rerun every local/platform-appropriate
   gate;
2. confirm all mandatory PR lanes are green and none silently skipped;
3. present the exact P17-T10 merge target to the human approver; only after approval,
   squash-merge it.

After P17-T10 merges:

P17-T10 is Done at step 3. Steps 4–6 are a post-task RC program gate and a mandatory
prerequisite for P17-T11, not retroactive P17-T10 acceptance criteria.

4. verify the merged commit on `main`, then present the exact RC tag, two tested image
   digests, and pre-release target for a separate human approval;
5. after approval, tag and let the workflow promote those manifests by digest, build all
   assets/checksums/SBOM/scan output, and retain the release as a draft while it performs a
   clean install, `nilcore doctor --check`, harmless sandboxed verifier, and all four
   protected provider smokes;
6. publish only the explicit pre-release after every draft check passes, repeat the public
   download/checksum/version probe, and preserve the run/assets/digests/output as P17-T11
   input.

P17-T11 may then proceed:

7. record the successful RC evidence in the closure matrix, keep the runtime/image/workflow
   tree unchanged, rebase and rerun its docs/full gate, confirm it is the sole open P17
   branch/PR, label every source surface **implementation complete; final release pending**,
   and present its exact merge target for a separate human approval. This completes T11;
   steps 8–10 are program release gates, not task acceptance criteria;
8. only after P17-T11 merges, present the exact final tag, release target, and the same two
   image digests for another human approval;
9. after approval, run the final workflow: promote the same image digests, build binaries
   from the runtime-identical tree, retain a draft while repeating install/doctor/verifier/
   provider checks, publish only after they pass, then repeat the public endpoint probes;
10. inspect the completed workflow, final release, manifests, and branch state. A failed
    publication or probe leaves the overall upgrade goal incomplete.

All P17 implementation tasks are Done after step 7, but the phase is not shipped and the
overall upgrade is not “end to end” until step 10 succeeds. The completed release workflow,
published release, manifests, and public probes are the authoritative final-publication
record; the final user-facing audit/rating cites them alongside the source closure matrix.
Conversely, no agent may infer approval for merge, tag, registry publication, or release
from the existence of this roadmap.

---

## 8. Definition of upgraded

Phase 17 is upgraded—not merely implementation-complete—when:

- every P17 task is merged in dependency order with `make verify` green;
- the source closure matrix proves every technical finding and RC attestation against
  current `main`, and the external final-release record proves publication;
- all seven invariants hold, with I2/I4/I5 strengthened as specified;
- mandatory CI and image/release evidence is green and reproducible;
- residual risks and manual host-control coverage are stated without overclaim;
- the human-approved RC and final release are both published from the attested runtime, and
  their clean-install doctor/verifier/provider probes pass; and
- the post-upgrade rating is evidence-backed rather than aspirational.
