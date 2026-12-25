---
description: Review the owner's hand-written code with all reviewers and report findings
---

Review what I wrote. Scope (empty means the uncommitted changes, "all" means the whole project): $ARGUMENTS

I plan and code myself: no planner, no coder, and nobody fixes anything.

Tests are Go `*_test.go` files that I write. No agent writes them.
Pass every agent the path of the original PHP app from your memory; ask me if you have none. Never write it into the repo.

0. Run `docker compose run --rm app go test ./...` and put the real result at the top of the report. A failing test is a
   Blocker; "no test files" is not a pass, say so.
1. In one message, launch `reviewer`, `idioms`, `security`, `query-cost`, `test-reviewer` and `manual-tester` in parallel, each with
   the scope. Skip `query-cost` when there is no database code yet, and `manual-tester`
   when there is nothing to run, and say so.
2. Give me one merged list, without duplicates, following `.claude/rules/learning.md`: `path:line`, what is wrong
   and why. Do not add fixes of your own and do not edit any file. End with what was skipped and why.

I will fix the findings and run `/go-ship` again; then check the previous findings are closed.
