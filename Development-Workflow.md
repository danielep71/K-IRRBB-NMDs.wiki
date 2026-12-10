# 🌿 Development Workflow

Work happens on the active release branch through focused task branches and pull requests; `main` receives the release branch only when I ask for an integration, and a release is cut only at my explicit request. This page summarizes the branch model, how pull requests are merged and reviewed, how a release branch is levelled with `main`, the issue rules and the release sequence. The governing documents are [`CONTRIBUTING.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/CONTRIBUTING.md), [`docs/GOVERNANCE.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/docs/GOVERNANCE.md) and [`RELEASING.md`](https://github.com/danielep71/K-IRRBB-NMDs/blob/main/RELEASING.md); where this page differs, they win.

## Branches

| Branch | Role |
| --- | --- |
| `main` | Default branch. Receives the release branch only through a pull request I request, merged with a merge commit |
| `release/<version>` | Active integration branch, at present `release/v0.3.0`. Task pull requests are squash-merged into it; the pull request that levels it with `main` is merged with a merge commit |
| `release/v0.2.0` | The released v0.2.0 branch. Kept, since no one may delete a release branch; it takes no more changes |
| Task branches | One per change, from the release branch: `fix/<issue>-<slug>`, `docs/<slug>`, `test/<slug>`; a levelling branch is `fix/level-<release>-after-<PR>` |

Never assume GitHub's default branch is the right base. Nothing is committed directly to a release branch or to `main`. Pushed history on a shared branch is never rewritten: no rebase, amend or force-push; bring a moved base into a task branch with a merge commit.

## Task pull requests

1. Start from the active release branch and create one focused task branch.
2. Reproduce the current behavior before changing it.
3. Define the observable contract, affected callers, compatibility impact and validation plan.
4. Make the smallest coherent change.
5. Run `python tools/check.py` before every push; all gates must pass.
6. Update the affected documentation and add an entry under `## [Unreleased]` in `CHANGELOG.md`.
7. Open the pull request **against the release branch**, with evidence and explicit limitations.
8. Merge with a **squash** after review, with **Repository integrity** green and every finding resolved. The pull request must be up to date with the release branch.

A pull request answers five questions: what problem it solves, what observable contract changes, what remains compatible, how the exact source was validated and what remains unverified.

### Commit messages

A conventional subject (`fix: …`, `docs(plan): …`, `test: …`, `fix(ci): …`), then a body stating what changed, why, and what was validated at that commit, separating static checks from Excel runs and stating plainly what was not validated.

### Linking issues

A task pull request names the issues it completes with `Resolves #N`. An integration pull request, or any pull request that only carries earlier work, uses `Refs #N`. GitHub closes issues only when a pull request merges into the default branch, so a task issue is closed by hand when its pull request merges into the release branch. Milestones belong to issues, never to pull requests; a workflow removes any milestone set on a pull request.

## Review and required check

- **Final-head review.** Before merging, the pull request records its final head SHA, the commit the review covered and its result, and the Static repository checks run on that head. Any push after the record renews both the review and the CI run. Every review finding is fixed or answered, with its thread resolved.
- **Repository integrity** is the required check. It runs the portable gates of `tools/check.py`, Ruff, `mypy --strict` and actionlint. Static repository checks run on every pull request and on pushes to `main` and `release/**`.
- No ruleset has a bypass, for admins included.
- VBA may be merged before Excel evidence exists; a release needs Excel evidence on its candidate ([Excel Evidence](Excel-Evidence)).

## Integration into `main`

Done only when I ask; it is an integration, not a release.

1. Confirm the release branch is green and has no open review findings.
2. Open a pull request from `release/vX.Y.Z` into `main`.
3. Merge it with a **merge commit**, not a squash, once the hosted checks are green. The release branch is kept.
4. **Level the release branch with `main`:** start `fix/level-<release>-after-<PR>` from the release branch, merge `main` into it, open a pull request into the release branch and merge it with a **merge commit**, never a squash. At a milestone closeout, the next `release/vX.Y.Z` branch is instead opened from the integration merge commit.
5. Verify that both branches contain the merge commit and that CI passed on them.

### Unchanged levelling

A levelling pull request needs no new automated review when all three hold:

- its head is the integration merge commit;
- its diff against the release branch is empty;
- the integration pull request's final-head review covered the same tree.

Its record names that review. The required check still runs on its head. A levelling pull request that changes any file is reviewed as usual.

## Issue rules

Every open issue carries:

| Field | Rule |
| --- | --- |
| Assignee | `danielep71` |
| Priority | Exactly one of `P1` (a confirmed calculation bug: wrong results for valid inputs, always with `bug`), `P2` (other material correctness defects; robustness or maintainability), `P3` (non-blocking quality, testing, documentation or technical debt) |
| Milestone | An open milestone with a due date |
| Start date | ISO date (`YYYY-MM-DD`, Europe/Rome), on or before the target end date |
| Target end date | ISO date, before the milestone's due date |
| Dependencies | A "Dependencies" section; `Blocked by #N` lines name prerequisites; "None." when there is nothing to say |
| `blocked` label | Present exactly while a `Blocked by` line names an open issue or an external condition is named |

The issue forms (bug, feature, documentation) set the assignee and a provisional priority and require the dependencies and both dates. I confirm the priority, set the milestone and may change the dates during triage. The Issue triage workflow runs `tools/check_issues.py` and reports anything missing; it never changes an issue. Close an issue only when its acceptance criteria are evidenced, with links to the code and tests.

## Releases

Nothing is released, versioned, tagged or stamped unless I ask for it explicitly. Closing a milestone does not authorize a release.

| Step | What happens |
| ---: | --- |
| 1 | Finalize the changelog: move `[Unreleased]` into `## [X.Y.Z] - YYYY-MM-DD` and update `VERSION`, through a task pull request |
| 2 | Integrate into `main`; the merge commit is the candidate |
| 3 | Run `python tools/check.py --ci` on the candidate; confirm **Repository integrity** is green on the same SHA |
| 4 | Certify in Excel: all 13 stages of `docs/EXCEL_EVIDENCE.md` on the candidate |
| 5 | Build artifacts *(to be defined; no artifact is distributed today)* |
| 6 | Create an annotated `vX.Y.Z` tag on the candidate, with a tag message that records the SHA, Excel results, reference cases and deviations |
| 7 | Publish the GitHub Release and verify a fresh clone of the tag |

The licensing and distribution review in `docs/GOVERNANCE.md` must be recorded and closed by me before a release. If source changes after certification, the evidence is stale and must be rerun. A published tag is never deleted and recreated; a correction is a new patch version.

## Definition of done

A change is complete only when the issue contract is satisfied; tests, diagnostics and failure behavior are addressed; docs and changelog are current; `python tools/check.py --ci` passes on the exact source commit; and genuine Excel compilation, execution and independent result evidence is attached when relevant.

**Related pages:** [Getting Started](Getting-Started) · [Excel Evidence](Excel-Evidence) · [Roadmap](Roadmap) · [Repository Map](Repository-Map) · [Open Items and Limitations](Open-Items-and-Limitations)
