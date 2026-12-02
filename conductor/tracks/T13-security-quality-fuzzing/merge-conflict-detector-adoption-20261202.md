# Merge-conflict observer adoption — 2 December 2026

## Scope and ownership

T13 security, quality and fuzzing maintenance. This independent task record does not
change the completed T13 evidence or existing publication workflows.

The allowed files are `.github/workflows/merge-conflict-reconcile.yml` and this record. The target caller was absent
from the complete default-branch tree and the complete current open-PR path
inventory. Existing files and other owners' source are preserved.

## Exact source

- Repository base: `8f7a610ae46610907582a9e612c8b3d34125cefe`.
- Actual base tree: `ab77d00866bbcaeb8972b4f78e7d16a57a152bca`.
- Shared receiving revision: `815472862ddc38564816363f1d7d98a9a83306dd`.
- Selected central implementation source: `521a9fdce31ffec7995f66caf545c18e4e472024`.
- Reviewed shared-workflow Git blob: `8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`.

The caller uses the canonical renderer output for `main` with an explanatory
comment on its read-only PR permission.
Both `uses` and `standards_revision` select the same immutable revision:
[shared observer](https://github.com/edithatogo/repository-standards/blob/815472862ddc38564816363f1d7d98a9a83306dd/.github/workflows/reusable-merge-conflict-reconcile.yml).
The called job has a 12-minute timeout and checks out only the selected central
repository source with persisted credentials disabled.

## Behavior and authority

PR metadata, default-branch pushes, workflow notifications, manual invocation
and the daily fallback wake this observer. It serializes runs and excludes its
own workflow notifications. The shared implementation reads repository and PR
metadata and prepares at most two bounded proposals per invocation. Its artifact
contains observations and candidate evidence.

The caller grants only `contents: read` and `pull-requests: read`. It passes no
inherited secrets and executes no PR checkout. It grants no remote branch write,
automatic merge, model execution, scientific admission or publication authority.
Private inputs and existing explicit holds remain outside this source change.

Source rights, privacy, the fyi-archive package boundary, production-input controls and
separately verified publication remain required.

## Task plan and verification

Preparation records the exact base, reviews path ownership and renders the
immutable caller. Focused workflow syntax and boundary checks are then run on
the prepared bytes, followed by the applicable repository validation. Their
actual results are retained with the candidate payload; unexecuted native gates
remain pending and are not inferred from a historical base check.

This source proposal may be published for review while central qualification is
pending. Promotion requires the selected central source and all applicable
consumer checks on the actual published head, followed by receiving-main
readback. This local record does not claim that publication or execution has
already occurred.

Rollback is a reviewed removal of this caller and its scoped adoption record.
No existing workflow, source branch, task state or scientific receipt needs to
be reset to remove the observer.

## Observed local checks

Actionlint 1.7.12 and Zizmor 1.31.1 in offline pedantic mode passed the new caller.
Sixteen negative controls rejected mutable or unknown source pins, mismatched inputs,
write permissions, inherited secrets, local execution, invalid caller timeout overrides,
weakened concurrency, missing loop guards, wrong branches, duplicate permission mappings
and altered shared timeout or checkout boundaries. The shared source was verified
against the exact provider Git blob and SHA-256 before inspecting its 12-minute bound.

The standalone `python scripts/test_scheduled_reconciliation_workflow.py` and `python
scripts/test_security_fuzz_workflow.py` checks passed with CPython 3.15.2. The exact
Co-Researcher bootstrap executable named in AGENTS.md is absent in this environment. No
replacement was installed and no bootstrap completion is claimed. Existing native Rust
and publication gates remain pending for the actual source head.
