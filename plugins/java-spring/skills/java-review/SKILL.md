---
name: java-review
description: Run a multi-agent Java code review (correctness, tests, concurrency/performance, security, then independent verification) on the current branch, a diff range or an OpenSpec change. Use when asked to review Java changes, a branch or a PR. Reviewers only report; nothing is fixed unless the user asks.
---
# Java multi-agent review

Arguments (all optional): a diff range, and/or an OpenSpec change name.

The reviewers are this plugin's agents, so launch them by their namespaced names
(`java-spring:<agent>`). Project-specific rules come from the project's own `CLAUDE.md`
and, if present, `.claude/review-exceptions.md`; the agents read both themselves.

## Steps

1. Gather input. Do NOT include your own opinions about the code.
   - DIFF_RANGE = the argument, otherwise `$(git merge-base <base> HEAD)...HEAD`
     plus uncommitted changes (`git diff HEAD`). BASE is the branch this one was
     created from: the default branch (`main`/`master`) unless the branch is based
     on another long-lived branch (e.g. `dev/*`), in which case use that.
   - Run `git diff --stat DIFF_RANGE` and `git log --oneline DIFF_RANGE`.
   - SPEC = the OpenSpec change named in the argument; otherwise the active
     change under `openspec/changes/` (not `archive/`) whose files appear in the
     diff; otherwise, if the project uses OpenSpec, ask the user which change;
     otherwise fall back to the commit messages. Pass the folder path, not its contents.
   - Note which areas the diff touches.

2. Launch reviewers IN PARALLEL as separate subagents, each with the same
   minimal prompt: "Review DIFF_RANGE against the spec in SPEC. Follow your
   instructions and output format exactly." Never pass one reviewer's output
   to another.
   - `java-spring:java-senior-reviewer` — always
   - `java-spring:java-test-reviewer` — always
   - `java-spring:java-concurrency-perf-reviewer` — if the diff touches job queues,
     task executors, pollers, `@Scheduled`/scheduler config, shared state, async code
     or DB queries (if unsure, run it)
   - `java-spring:java-security-reviewer` — if the diff touches controllers, views or
     templates, security config, native SQL, file/FTP/mail/upload handling,
     `application*.properties`/`application*.yml` or build dependencies (if unsure, run it)

3. Collect all findings. If every reviewer reports "FINDINGS: none", skip step 4.

4. Launch `java-spring:review-verifier` with the full combined findings list,
   DIFF_RANGE and SPEC.

5. Report to the user:
   - Overall verdict: REQUEST_CHANGES if any CONFIRMED blocker/major,
     otherwise APPROVE (with minors listed)
   - CONFIRMED findings, most severe first
   - PLAUSIBLE findings, marked as needing a human check
   - One line: how many findings the verifier rejected
   - Test run results from java-test-reviewer
   Do not fix anything unless the user asks.
