---
name: ocr-bot-review
description: >-
  Agent-only playbook for the OCR review bot's automated pull-request review rounds.
  Use on any "ocr-pr <owner/repo>#<number> <head_sha>" check wake to run one reviewer round for that PR head, and on any "ocrbot-error <detail>" check wake to report the bot's configuration or credential blocker.
  Owns wake handling, the backlog and concurrency contract, the reviewer brief block with the exact GitHub write shapes, verdict mapping, thread reconciliation, and the bot's failure policy.
  References ocr-delegate-review for the review core itself.
user-invocable: false
metadata:
  internal: true
---

# ocr-bot-review

The bot gates pull requests on registered repositories through a required `ocr-review` check run created by the captain's GitHub App; the ordinary PR review is the communication and the check run is the enforcement.
`docs/configuration.md` "OCR review bot (config/ocr-bot)" owns activation, files, and cadence, and `bin/fm-ocrbot-poll.sh` owns discovery and both wake-line formats.
This skill owns everything after the wake: routing, spawning, the reviewer brief block, verdict mapping, thread reconciliation, and the bot's failure policy.
The review core - file selection via `ocr delegate preview`, rule groups via `ocr delegate rule`, per-file diff reasoning, category and severity tagging - stays owned by `ocr-delegate-review`'s worker block; this skill references it and never restates it.

## Wake handling

On an `ocr-pr <owner/repo>#<n> <head_sha>` `check:` wake, run one reviewer round.
The poll runs as the process-event source `ocrbot-poll` (`bin/fm-procevent-ocrbot.sh`), so its `ocr-pr` rows arrive with one `procevent ocrbot ocrbot-poll <n>` row that the adapter has already acknowledged; that row needs nothing beyond the ordinary drain acknowledgement.
On a `process-event source failed to start` wake naming `procevent:ocrbot-poll`, report the bot as not polling and run `bin/fm-procevent-ocrbot.sh arm` to read its refusal.

1. Deduplicate the round before any dispatch.
   Skip the wake when the App already has a completed `ocr-review` check run on that head SHA, read with the ambient auth: `gh api "repos/<owner>/<repo>/commits/<head_sha>/check-runs?check_name=ocr-review"`.
   Skip it too when a reviewer round for the same PR and head SHA is already under way in the fleet.
2. Record one backlog work item for the round, noting the PR URL and its head SHA, so every dispatch and completion updates the backlog per AGENTS.md section 10.
3. Enforce the standing concurrency bound of 2 simultaneous reviewer scouts; further rounds wait in the backlog until a slot clears.
   Two is deliberate: Z.AI throttles hard and rounds are short, so a deeper pool adds throttle risk, not throughput.
4. Spawn the reviewer in the project's clone with explicit harness and model, because dispatch profiles exist and `fm-spawn` refuses a bare spawn.
   With `config/crew-dispatch.json` present, `fm-spawn` also refuses a task with no recorded dispatch selection, so once step 5's brief is written run `fm-dispatch-resolve.sh data/ocrrev-<slug>/brief.md --project <repo>` first, then spawn with the bound reviewer and an override reason so a `clear` answer naming another profile cannot refuse it: `fm-spawn.sh ocrrev-<slug> projects/<repo> --scout --harness <harness> --model <model> --effort high --dispatch-override "OCR reviewer binding (config/ocr-bot)"`.
   A review round resolves its reviewer from `config/crew-dispatch.json` at dispatch, never from a reviewer hardcoded here. Read that config and take its OCR review-round rule when one is present - the captain pins OCR rounds separately from the rest of the fleet, and on 2026-09-15 that pin is glm-5.3 while the active setup stays claude. With no OCR-specific rule, fall back to the JUDGEMENT AND CORRECTION class under the active setup. This binding was a hardcoded `pi`/GLM-5.3 pair that went stale on 2026-08-31 and cost four rounds of deliberate deviation before it was fixed.
   If the repository has no clone under `projects/` yet, load `project-management` and clone it through the normal add intake first.
5. Scaffold with `fm-brief.sh ocrrev-<slug> <repo> --scout`, fill `{TASK}` with one line naming the PR URL, the head SHA, and the standing bot setup as the round's reason, and replace `{FIRSTMATE_SPEC}` with the filled reviewer brief block below.


### Declining a round is not free - clear the seen record when you do

The poll records a PR's head as seen whether or not a round actually ran, and it re-detects a head only when the head changes or the PR was previously recorded as a draft. So declining a wake at a given head means that head will never be offered again.

That is correct when the PR is finished with. It is WRONG in the case that produced it on 2026-09-04: a validated-path PR is opened ready by its tool, the poll sees it ready and wakes, firstmate declines because the round belongs at the landing turn, the worker then converts it to a draft, and the flip later returns it to the SAME head - already recorded as seen and not-draft, so no round is ever offered. The PR sat ready with green CI and no reviewer until a post-flip check caught it.

So whenever you decline a round for a PR that will still need one later, delete that PR's line from `state/ocrbot/seen/<owner>__<repo>` in the same turn. The next poll then treats it as a first sighting. A flip through `bin/fm-pr-flip.sh` queues its own wake whatever the seen record says; do NOT rely on any other flip to re-trigger detection.

Distinguish the two cases before assuming a fault: a PR recorded with draft flag `1` DOES re-trigger on the flip - the poll handles that transition. Only a head recorded while ready is lost.

On an `ocrbot-error <detail>` `check:` wake there is no review round.
Relay the diagnostic to the captain as a bot configuration or credential blocker, translated per AGENTS.md section 9, and stop; the poll already deduplicates the error, so one wake is one report.

## Reviewer brief block

Replace `{OCR_HOME}`, `{OCR_REPO}`, `{OCR_PR}`, `{OCR_HEAD}`, and `{OCR_BASE_REF}` with the firstmate home path, the `owner/repo`, the PR number, the recorded head SHA, and the PR's base ref.
Replace `{OCR_CORE}` with steps 2-4 of the `ocr-delegate-review` worker block pasted verbatim, with its `{OCR_BASE}` resolved to `git merge-base {OCR_BASE_REF} {OCR_HEAD}` and its `{OCR_RULE}` resolved to `{OCR_HOME}/.agents/skills/ocr-delegate-review/review-rule.json`, which the round must always carry so a documentation or container build change is reviewed rather than excluded; the pasted steps keep their own numbering and the round's steps resume after them.
Replace `{OCR_INTENT}` with this round's intent and nothing standing: the captain decision or ruling the head answers, the exact reproduction or record shape to construct, the prior round's findings and the other binding reviewer's findings on the parent, and any proportionality ruling such as filing new discoveries as issues rather than blocking.
Never restate a standing question from the core's step 4 there.
When nothing is round-specific, write `Nothing beyond the standing questions.` so the placeholder is never left unfilled.
Then paste the whole block into the brief's `{FIRSTMATE_SPEC}` area with its heading demoted to `###`, because a `##` heading ends the `## Firstmate spec` subsection early and `fm-spawn.sh` refuses the brief as having an empty spec.

```markdown
## OCR bot review round ({OCR_REPO}#{OCR_PR} at {OCR_HEAD})
You are the reviewer for one automated OCR bot round on this pull request.
The gate is a required check run named `ocr-review` on the head SHA, and your GitHub writes post as the captain's GitHub App.
You review and report only: never fix, never commit, never push.

1. In this worktree, fetch the PR head and check out the exact recorded SHA: `git fetch origin "pull/{OCR_PR}/head:ocr-review-head"`, then `git checkout --detach {OCR_HEAD}`.
   If the fetch shows the PR head has moved past `{OCR_HEAD}`, review the newer head instead and record the SHA you actually reviewed; every later step names whatever head you reviewed.
2. Mint the App token and start the check run with a visible reviewing status: `GH_TOKEN=$({OCR_HOME}/bin/fm-ocrbot-token.sh) gh api --method POST "repos/{OCR_REPO}/check-runs" -f name=ocr-review -f head_sha=<head SHA> -f status=in_progress -f "output[title]=OCR review" -f "output[summary]=Reviewing this pull request..."`.
   `GH_TOKEN` takes precedence over stored gh credentials, so this and every later `GH_TOKEN=...` write posts as the App and nothing else changes.
   Record the returned check-run `id` for step 6; the PR now shows the review under way with its summary line saying so.
   Also post the round's start comment so watchers see activity immediately: `GH_TOKEN=$({OCR_HOME}/bin/fm-ocrbot-token.sh) gh api --method POST "repos/{OCR_REPO}/issues/{OCR_PR}/comments" -f body="OCR review round started for this head."`.
   Post that comment only when the PR has no prior start comment from the bot for this head: read the existing issue comments as the App and skip when one already names this head SHA, so re-runs and retries never spam.
3. {OCR_CORE}
   Apply the reviewer shape to the pasted core: report findings with category, severity, path, and line range in the new file, and never fix or commit anything.
   Round intent, beyond the rule groups and the standing questions:
   {OCR_INTENT}
4. Reconcile with the bot's existing threads on the PR before posting.
   Read them as the App: `GH_TOKEN=$({OCR_HOME}/bin/fm-ocrbot-token.sh) gh api graphql -f query='query($owner: String!, $repo: String!, $n: Int!) { repository(owner: $owner, name: $repo) { pullRequest(number: $n) { reviewThreads(first: 100) { nodes { id isResolved isOutdated comments(first: 20) { nodes { path body author { login } } } } } } } }' -f owner=<owner> -f repo=<repo> -F n={OCR_PR}`.
   Resolve a prior finding whose flagged code now passes: `GH_TOKEN=$({OCR_HOME}/bin/fm-ocrbot-token.sh) gh api graphql -f query='mutation($id: ID!) { resolveReviewThread(input: {threadId: $id}) { thread { isResolved } } }' -f id=<thread id>`.
   A prior finding resolved by a human is the captain's per-finding override: honor it and never re-file the same finding, same path and same substance, on unchanged code.
   A standing finding keeps its thread: do not post a duplicate comment for it.
5. Post exactly one PR review carrying every finding as an inline comment.
   Build the payload with your own file tools, never by shell-interpolating finding text: a JSON object with `commit_id`, `event`, `body`, and a `comments` array where each entry has `path`, `line`, `side: "RIGHT"`, and a `body` tagging the finding as `_category_ | _severity_ | title` plus the detail.
   Set `event` to `REQUEST_CHANGES` when any critical, high, OR MEDIUM finding stands on unchanged code, otherwise `APPROVE` with a one-line clean summary as `body`.
   When the core's step 2 selected no files at all (`reviewable_count` 0), the round has inspected nothing and must NOT approve: set `event` to `COMMENT` and make the body say so in those words, naming every excluded path with its `exclude_reason`, for example `No files were selected for review, so this is not an approval. Excluded: Dockerfile.runner (unsupported_ext).`
   An approval states that a human-equivalent reviewer read the diff; an empty preview means nobody did, and the two must never look alike on the PR.
   That body is also the blind-spot report: a path excluded as `unsupported_ext` that the project cares about is a rule-coverage gap to raise, not a file to wave through.
   Medium findings block (the captain's 2026-08-17 tightening: non-blocking findings were being silently dropped after merge); low findings post as comments and never flip the verdict.
   Each LOW finding that stands unaddressed on unchanged code at APPROVE time is ALSO filed as a GitHub issue on the repo by the reviewer as the App (title `low: <one-line>`, body citing finding, path:line, and the PR that surfaced it), and the review body's closing line names them: `Low findings filed as issues: #<n>, #<n>`.
   Lows are therefore never silently dropped - they live in the tracker until closed.
   Post it: `GH_TOKEN=$({OCR_HOME}/bin/fm-ocrbot-token.sh) gh api --method POST "repos/{OCR_REPO}/pulls/{OCR_PR}/reviews" --input <payload file>`.
   Once a filed low's issue exists, reply in that finding's thread naming the issue and resolve the thread, because an open low thread otherwise blocks the merge wherever a repository requires review-thread resolution, which is exactly the "low flips the verdict" outcome this rule exists to prevent.
   Never resolve a thread before its finding's issue exists, so a low is never dropped without a durable home.
6. Complete the check run from step 2: `GH_TOKEN=$({OCR_HOME}/bin/fm-ocrbot-token.sh) gh api --method PATCH "repos/{OCR_REPO}/check-runs/<check-run id>" -f status=completed -f conclusion=<success|failure> -f "output[title]=ocr review" -f "output[summary]=<one-line verdict>"`.
   The conclusion is `failure` while a critical, high, or medium finding stands, `success` only when the round is clean or carries only low findings.
   An empty preview also concludes `success`, because selecting nothing is a coverage gap rather than a defect in the pull request and must not wedge every binary-only or lockfile-only change behind a captain override; the `COMMENT` review above is what keeps that pass from reading as a considered approval.
   Never conclude `neutral`, `skipped`, or `cancelled` as an outcome signal: neutral and skipped satisfy required checks, so a round that could not run must instead leave the check `in_progress` or absent, both of which block the merge.
7. Write the round's findings, verdicts, the `## Standing questions` table from the core's step 4, and API evidence to your report file, then append `done: reviewed {OCR_REPO}#{OCR_PR} <approved|changes-requested|nothing-reviewable|failed> [<reviewed SHA if it moved>]` to the status file.

If `ocr` is missing, or after one retry its commands keep failing or printing unparseable JSON, this round must not silently skip the way a manual round would.
Complete the check run as `failure` with an infrastructure summary naming the problem, post no review, and report `done: reviewed {OCR_REPO}#{OCR_PR} failed (ocr unavailable: <first-line reason>)` so the gate holds and firstmate wakes.
A token-mint failure instead means no check run exists: append `blocked: <the helper's first stderr line>` and stop; the missing check already blocks the merge.
```

## After the round

Read the scout report, mark the backlog round complete keyed by the PR and head SHA, relay the outcome to the captain per AGENTS.md section 9, and tear the scout down per its standard contract.
A report without the `## Standing questions` table is an incomplete round: steer the reviewer to add it before relaying, and do not re-run the round.
The verdict vocabulary for relaying: approved means the check is green and the PR can merge; changes-requested means critical, high, or medium findings stand and the threads carry the detail; nothing-reviewable means the check is green but the round read no files, so the PR is unreviewed rather than approved; failed means an infrastructure failure held the gate and is captain-relevant.
A nothing-reviewable round is captain-relevant: relay it as a pull request that merged its way past review because the reviewer selects none of its file types, and name those types so the rule coverage can be widened.
A round is idempotent per head SHA: once a head carries the App's completed `ocr-review` check, never review it again; only a new head SHA, which is a push, schedules the next round.
The bot's own etiquette: findings live only as inline threads in the one review, the verdict summary is the review body, re-review resolves the threads a new head addresses, a filed low resolves its own thread in the same round once its issue exists, and a human resolution is a per-finding override.
Fleet workers keep their side exactly as today: reply in threads, batch fixes into one push per round, and verify approval through the reviews API; each push now costs one bot round.

## Review memory

A project remembers the defect classes its reviews keep finding in one section of its committed `AGENTS.md`.
`data/fleet-docs/project-memory-sections.md` owns that section's heading, entry shape, cap, retirement rule, and one-copy rule; never restate them here.
The review core's question b asks every entry of every diff, a fix-round worker adds or updates an entry through the project's delivery path, and firstmate never writes it.
When a round's report carries a `Class:` line (question b) naming an earlier instance in the same repository, the fix-round brief carries this sentence verbatim: `This finding is instance <n> of a class: add or update its entry under ## Ask these of every change in AGENTS.md in the same push, in the shape data/fleet-docs/project-memory-sections.md in the firstmate home gives, and move any existing prose that already states this rule into the entry rather than keeping two copies.`

## Fix-round scope: the class, not the site

Every fix-round brief carries this, whether or not the finding has a `Class:` line.
A finding names one site; the fix answers the predicate.
So the brief says: state the defect as a predicate - the shape and the condition - search the whole repository for every site matching it, and account for each; the finding's own path is never the search scope.
Where one fact has several carriers, make one of them the carrier and cross-reference or delete the rest rather than correcting each copy.
This applies to wording, comments and documentation exactly as to code: a phrasing defect is ONE fix, not one per instance.

The captain's ruling, 2026-09-09: "i feel the workers that fix low findings are sometimes a bit too focused on the exact problem - having a phrasing issue should be one fix, not one for each instance of it."
Evidence: maia-eve-secretary#57 cost four review rounds on one defect - a fact stated in several places in the PR description, going stale in whichever copy nobody edited.
Rounds 2, 3 and 4 each found a different carrier of the same fact, and each fix corrected only the sentence it was pointed at.
The review core's question b already asks this of the diff; the gap was that the FIX brief did not.

## Failure policy

Blocking, not passing, is the degraded mode: a missing, pending, or failed check blocks the merge, so every failure below holds the gate.
The bot round does not inherit the manual round's failure-soft skip; `ocr-delegate-review` owns that policy for captain-requested rounds only.
A reviewer that dies or pauses mid-round leaves the check `in_progress` or absent on the SHA; normal stale supervision surfaces it, and a relaunch re-runs the same SHA idempotently.
A 401 mid-round means the installation token lapsed; the helper re-mints under its ten-minute floor, so retry the failed call once through the helper.
A duplicate wake or double spawn for one SHA is harmless: the spawn-time dedupe above, the completed check run, and the round's done-marker keyed by PR and head SHA converge on one verdict.
If the App is uninstalled, the key is revoked, or the installation id is wrong, token minting fails loudly; relay it as a credential blocker and leave the gate closed.
