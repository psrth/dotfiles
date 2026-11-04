---
name: land
description: Land a ready PR — review loop, merge, watch the deploy, watch it live. /land with-me (I merge) or /land yourself (you merge).
argument-hint: "with-me | yourself [PR#]"
disable-model-invocation: true
---

# land — ready PR → reviewed, merged, live, watched

Two modes, default **with-me**:

- **with-me** — the user merges; you run everything else.
- **yourself** — you merge too.

The PR is the argument, else the open PR for the current branch. Every wait in this skill — reviews, merge, deploy stages, watch ticks — is a Monitor until-loop on the condition. Ping the user with PushNotification at each point marked 📣, since they are likely AFK.

## 0. Preflight — every ask up front

Front-load everything that needs the user, so the rest runs unattended:

- **Deploy path** — how a merge to the base branch reaches prod (CI workflows, build, migrations, rollout target) and how to read which version is serving.
- **Live signals** — 3–7, seeded from the PR body's go-live and monitoring plan: source, exact query, and a baseline captured now. At least one proves the change _does its job_, not merely that errors stayed flat.
- **Access** — prove each deploy stage and signal source with a real read; also prove you can merge a revert without review (branch protection, required approvals).
- **User inputs** (yourself mode) — feature flags, env vars, manual migrations, companion PRs the merge depends on.

📣 One message: mode, PR, deploy path, the signals table with baselines, and every gap in access or inputs. Start step 1 immediately; block only the merge on unanswered gaps. Done when that message is sent.

## 1. Review loop

**Reviewers** are the bot accounts that review or comment on the PR; each posts a score out of 5. A round:

1. Wait until every reviewer has posted on the current head. No reviewer within ~15 min of a push → 📣 and ask.
2. Verify each finding against the code — you hold context the bot lacks. Valid → a surgical fix (the `surgical-diff` skill) as a follow-up commit, under push-to-git's commit rules and attribution gate (`/land` is push-to-git's one stop). Invalid, missing context, or an impossible edge case → no change.
3. Push the round's commits once, then reply on every finding's thread: `Fixed in <sha>` or the reason it stands.
4. One new top-level comment @-mentioning each reviewer, asking for a re-review.

Done when required checks are green and every reviewer's latest score on the head is 5/5 — or the only thing holding a score below 5 is findings you already replied to with a reason.

## 2. Merge

- **with-me** — 📣 the PR is ready: rounds run, fixes made, findings rebutted. Done when the user says it's merged or `gh` shows it merged.
- **yourself** — once every preflight gap is closed, merge with the repo's usual method. Done when `gh` shows it merged.

Record the merge commit sha.

## 3. Watch in-flight

Follow the merge sha through every stage of the deploy path. A failed build, migration, or rollout → 📣 and **Triage**. Done when the serving version includes the merge sha.

## 4. Watch settled

Re-run every signal against its baseline, tight at first (~5 min for the first 15) and then ~15 min, one line per signal per tick: `🟢 checkout p95 412ms (base 390ms)`. A signal going red → **Triage**.

Done after an hour of green from go-live, or when the user says stop: per signal, baseline → observed range → verdict, plus any follow-up or revert PRs.

## Triage

📣 every case, with the evidence: sampled errors, the affected path, the discriminating fact.

- **Critical** — users affected live (broken functionality, an error spike on a user path, bad writes). Open a revert PR of the merge and merge it at once, without waiting for review. Watch the revert through deploy until the signals return to baseline. Then open a fix-forward PR (the original change plus the fix) and land it **with-me**. When the severity is unclear, treat it as critical.
- **Minor** — logically wrong but the experience holds (an edge case, a silent failure, a logged error). Open a follow-up PR with the fix and land it **yourself**, from step 0. The parent watch keeps running.
