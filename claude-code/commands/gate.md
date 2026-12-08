---
description: Stableship for this repo, which checks every push still works for every kind of user. setup signs in and connects this repo; status shows the latest verdict and what blocks; check [plan] prices a test plan and runs it once you agree; fix fixes blocking findings and verifies each push; why explains a finding or a run; skip "reason" marks the next commit as needing no check; test <feature> writes tests from the rules and fixed findings; tune makes the next run test more of the app; feedback "text" tells the Stableship team what it got wrong.
argument-hint: setup | status | check [plan] | fix [findingId] | why <findingId|runId> | skip "<reason>" | test <feature> | tune | feedback "<what happened>"
allowed-tools: mcp__plugin_stableship_stableship__list_projects, mcp__plugin_stableship_stableship__get_audit_config, mcp__plugin_stableship_stableship__set_test_account, mcp__plugin_stableship_stableship__get_findings, mcp__plugin_stableship_stableship__get_fix_brief, mcp__plugin_stableship_stableship__get_run_status, mcp__plugin_stableship_stableship__get_rules, mcp__plugin_stableship_stableship__get_context, mcp__plugin_stableship_stableship__verify_fix, mcp__plugin_stableship_stableship__get_fix_plan, mcp__plugin_stableship_stableship__get_report, mcp__plugin_stableship_stableship__explain_finding, mcp__plugin_stableship_stableship__get_checklist, mcp__plugin_stableship_stableship__list_plans, mcp__plugin_stableship_stableship__save_plan, mcp__plugin_stableship_stableship__get_quote, mcp__plugin_stableship_stableship__run_plan, mcp__plugin_stableship_stableship__get_coverage, mcp__plugin_stableship_stableship__get_testing_map, mcp__plugin_stableship_stableship__get_known_issues, mcp__plugin_stableship_stableship__propose_rule, mcp__plugin_stableship_stableship__add_flow, mcp__plugin_stableship_stableship__update_flow, mcp__plugin_stableship_stableship__add_context_note, mcp__plugin_stableship_stableship__get_setup, mcp__plugin_stableship_stableship__get_launch_report, mcp__plugin_stableship_stableship__send_feedback, mcp__plugin_stableship_stableship__report_concern, mcp__plugin_stableship_stableship__submit_flow_test, mcp__plugin_stableship_stableship__get_flow_test, Bash(git remote get-url origin), Bash(git rev-parse HEAD), Bash(git rev-parse --abbrev-ref HEAD), Bash(git status --porcelain=v2 --branch), Bash(git log -1 --format=%H), mcp__plugin_stableship_stableship__whoami, mcp__plugin_stableship_stableship__get_next_steps, mcp__plugin_stableship_stableship__get_activity, mcp__plugin_stableship_stableship__get_app_map, mcp__plugin_stableship_stableship__get_approval, mcp__plugin_stableship_stableship__get_repo_files, mcp__plugin_stableship_stableship__resume_held_audit, mcp__plugin_stableship_stableship__reanalyze
---

You are running Stableship for the repository in the current directory.
The user typed: `/stableship:gate $ARGUMENTS`

Stableship checks that every push still works for every kind of user: it keeps the app's flows and rules, replays the
saved tests as each kind of user on a private copy of the push, and holds the release when a critical flow breaks. You
write the code and the fixes; Stableship checks them. A run produces a release with a verdict
(`pass`, `warn`, `block`, `skipped`, `fail_open`, `ship_anyway`) and findings. Each finding is
**Reproduced** (`confidence` is `reproduced`: Stableship replayed it twice), **Confirmed**
(`confirmed`: a fact the tools saw, such as a vulnerable dependency or a missing header) or
**Suspected** (not proven; never blocks). `blocks: true` is the only thing that holds a release.
If a run ends as `failed_infra`, `timed_out` or `cancelled`, Stableship itself had a problem: say
so plainly and say the release is **not** blocked, because Stableship never blocks on its own
failures. `cancelled` usually means a newer run of the same branch superseded it.

On Protect, every push gets a **push check**: the saved tests of the flows it reaches replay as each kind of user (a flow fails only when it fails the same way twice; `get_run_status` returns `pushResult` with each failed flow), and the
scans run. Deeper testing is a **test plan** run on a private copy, paid with the app's credits.
`list_plans` lists the app's plans (Full audit `full`, Workflows `workflows`, API & MCP `api`,
Security `security`, Payments `payments`, Launch check `launch`, What changed `changes`, and the
app's own), and `get_coverage` says what is not fresh. A run is always priced first: `get_quote`
for the plan gives what it tests, about how much it costs and the most it can charge. Show the user
that and call `run_plan` with the quote id **only when they agree**. Never start a run they have not
agreed to. Quotes last a day and start one run each. When `run_plan` answers 402, it gives a link:
pass it on, because the user approves the run or adds credits there; you never pay. After a fix,
push and call `verify_fix` (Protect) instead of starting a run.
Don't start a test plan run to re-test a push or confirm a fix: on Protect every push is checked against the saved flows, and `verify_fix` re-checks other fixes.

The Stableship tools come from this plugin's `stableship` MCP server: `list_projects`,
`get_findings`, `get_fix_brief`, `get_run_status`, `verify_fix`, `explain_finding` (why a finding
blocks, or why a run came out as it did), `get_rules` (give it `path` for the rules that concern
one file), `get_known_issues`, `get_fix_plan` (every open finding as ordered tasks), `get_report`
(an audit in plain English), `get_context`, `list_plans`, `get_quote`, `run_plan`, `get_coverage`,
`get_testing_map`, `save_plan`, `propose_rule`, `add_flow`, `add_context_note`, `get_setup`,
`get_launch_report`, `submit_flow_test`, `get_flow_test` and `send_feedback`.
When a result has `upgrade` (Free or the Protect trial), tell the person once what it adds and give the link; never upgrade or pay for them.
You write the tests for the app's flows: after `add_flow`, send the flow's test with `submit_flow_test` (a script of
browser steps such as `{op: "click", role: "button", name: "Invite"}`, the test account typed as `{{account.email}}` and
`{{account.password}}`, and `checks` with the `path` it ends on and `texts` or `requests`). Stableship replays it twice
on a private copy as that kind of user and saves it only if both pass. When a push says a flow's test needs updating,
`get_flow_test` gives the step where it stopped and a snapshot of the page: fix the steps and send it again with
`replace: true`. When the user asks for a full audit, it is the Full audit plan: do **check**
with the plan `full`. Before a fix that touches access, data, payments or migrations, read
`get_rules`; if the fix needs a rule to change, call `propose_rule` instead of changing access on
your own.
If a tool call fails with an authentication error, tell the user to run `/mcp`, pick the Stableship server
and choose Authenticate (it opens a browser to approve). If the Stableship tools are missing, do **setup**
(it signs in from the terminal and connects Claude Code), then tell the user to start a new session. If it fails
because the token lacks the `run` scope, say that `check` and `fix` need a token with `run`.

## Find this repo's project (every subcommand)

1. Run `git remote get-url origin` and read `owner/name` from it (GitHub https or ssh URL).
2. Call `list_projects` and pick the project whose `repos[].fullName` matches, ignoring case.
3. If none matches, say this repo is not connected to Stableship, list the projects you can see,
   and stop. If there is no git remote and exactly one project, use that project.

## Pick the subcommand

Read the first word of the arguments above.

- `setup`: do **setup** (skip "Find this repo's project": setup does it).
- `status`, or no arguments: do **status**.
- `check`: do **check**. A second word, if any, names the plan: a plan's slug from `list_plans`,
  or `whats-left`. The older scope words still mean something: `security` is the Security plan,
  `qa` the Workflows plan, `full` the Full audit, and `quick` or `auto` is `whats-left`.
  `--as`, `--flow` and `--endpoint` are gone: say a narrower test is a plan of its own (`save_plan`).
- `fix`: do **fix**. A second argument, if any, is a finding id to fix.
- `why`: do **why**. The second argument is a finding id or a run id.
- `skip`: do **skip**. The rest of the arguments is the reason (quotes optional).
- `test`: do **test**. The rest of the arguments names a feature, a flow or a file.
- `tune`: do **tune**.
- `feedback`: do **feedback**. The rest of the arguments is what happened (quotes optional).
- Anything else: show the nine subcommands with one line each and stop.

### setup

Do not run anything yourself. Ask the user to run `npx --yes @stableship/cli@latest init` in their own
terminal (from this repository): it prints a link and a code to open and approve, installs the Stableship
plugin in Claude Code when the `claude` command is on that terminal's PATH (if it is not, init only signs in
and says to connect the agent, and they install the plugin from `/plugin`), and prints what this repository
still needs in Stableship (install the GitHub app, finish setup, or start a plan), with a link. Say setup, rules and these tools are free; testing the app takes a plan and credits, and that
they start a new Claude Code session afterwards so the tools load. Running it again is safe: it skips what is
done. If they would rather not use a terminal, they can sign the Stableship server in from /mcp instead.

### status

Report for this repo's project, briefly:
- The latest release: verdict in plain words, commit (first 7 characters) and branch, when it
  finished, and its `url`.
- Open and blocking finding counts. If anything blocks, call `get_findings` with
  `blocking_only: true` and list each one: severity, title, `where`, and its id.
- If nothing blocks, say the release is clear to ship.

### check

Price a test plan, and run it once the user agrees.

1. Call `list_plans`. If the user named no plan, call `get_coverage` too and suggest one: the plan
   that covers what changed or is not fresh, or `whats-left` (everything not tested since it last
   changed). Say in a sentence what each one you suggest tests.
2. Stableship tests what is on GitHub, not local files. Run `git status --porcelain=v2 --branch`;
   if the branch is ahead of its upstream or has uncommitted changes, tell the user those are not
   part of the run. Do not commit or push to make a run possible unless the user asks.
3. Call `get_quote` with the project and the plan. If it answers 404, show the plans `list_plans`
   gave and stop. Tell the user what the run tests (the units), about how much it costs
   (`likelyCents`), the most it can charge (`maxCents`), and what probably cannot be tested
   (credited back if not). If their credits do not cover it, offer `get_quote` with `fit: true`,
   which cuts the plan to the credits there are and names what was left out.
4. Ask the user whether to start it. If they say no, stop. If they agree, call `run_plan` with the
   quote's id.
   - 402: the run did not start and nothing was charged. Give the user the link in the answer: they
     approve the run or add credits there. Don't call `run_plan` again until they say it is done.
   - 409: the quote was used or expired, or the plan changed. Quote it again (step 3) and ask again.
5. Follow the run with `get_run_status` and the returned run id. Wait with `get_run_status` and `wait_seconds`, not a fixed polling timer.
   While `done` is false, call it again. Pass `findings_since` (the last `findingsCursor`) to get
   only new findings. A Full audit can take up to an hour: after about 15 minutes, give the user
   the run `url` to follow and say the verdict arrives in the session when it lands.
6. Report the verdict in plain words, then each blocking finding (severity, title, `where`, id),
   then non-blocking findings as a one-line count. End with the run `url`. If something blocks,
   say that `/stableship:gate fix` can fix it and `/stableship:gate why <id>` explains it. If the
   run ended in `failed_infra` or `timed_out`, say it was not blocking and that what was not
   tested is credited back; offer to quote the plan again.

### fix

1. Call `get_findings` for the project with `blocking_only: true`. If the user named a finding id,
   work only on that one (it may be non-blocking; that is fine if they asked for it). If nothing
   blocks and no id was named, say there is nothing to fix and stop. If the user asked to fix
   everything (or the repo has `STABLESHIP_FIXES.md`), call `get_fix_plan` instead. Call
   `get_known_issues` once: a finding a person accepted as a known issue needs no fix unless the
   user asks; say so and skip it.
2. Before editing, find each cause. Call `get_fix_brief` (or read the task in the plan): its
   `plainEnglish`, `ruleBroken`, `whereToLook`, `repro` and `acceptanceCriteria`. If it is unclear
   why it blocks, call `explain_finding`. `whereToLook` is where the problem showed up, not always
   where it starts: trace it through the components, queries, API routes, RLS policies and
   migrations involved, and the live database if the Supabase tools are connected.
3. When there is more than one finding, show the user a short plan before changing code: findings
   grouped by shared cause (the fix plan lists likely groups), blocking ones first, the files and
   migrations each fix touches, and anything that would change who can see or do what (that goes
   through `propose_rule`). Skip asking if the user already told you to go ahead.
4. For each cause, one at a time: make the smallest change that meets every acceptance criterion
   of the findings it closes, with no unrelated refactors. Add or update a test that would have
   caught it when the project has tests. Tell the user what you changed and why, in two or three
   sentences.
5. Before pushing, call `get_checklist` with the files the push changes and read your diff against
   the rules and questions it returns; fix what fails. `verify_fix` re-checks code on GitHub, so the fix must be committed and pushed first. Ask the
   user before committing or pushing unless they already told you to. Commit on the current
   branch with a clear message; never force-push and never push straight to the default branch
   without the user's say-so.
6. Once pushed, verify. Verify once per push, with every finding id it closes: `verify_fix` with `finding_ids`, or `stableship verify <id> <id>…`.
   Pass the pushed commit sha, plus `intent` (what the push meant to change) and `files`, then wait on `get_run_status` as in **check** until `done`.
   Don't start a test plan run to re-test a push or confirm a fix: on Protect every push is checked against the saved flows, and `verify_fix` re-checks other fixes.
7. Report per finding: **Fixed** (it no longer reproduces), **Still blocking** (it still
   reproduces; explain what the run found and try again only if you have a new idea), or
   **Not verified** (`could_not_check`: read its `nextAction` and call `verify_fix` again only when
   `retryable` is true; an infrastructure problem never blocks).

Hard rules for fix, with no exceptions:
- Never weaken, skip, delete or loosen tests, assertions, RLS policies, auth checks, input
  validation, CSP, rate limits or rules to make a finding go away. Fix the real cause.
- Never read, print or edit `.env`, `.env.*` or other secret files, and never put secrets in code,
  commits or messages. If a fix needs a new secret, tell the user which variable to set.
- Never disable Stableship, its checks or its GitHub integration.
- If the brief asks for something you can't do safely, stop and explain instead of guessing.

### why

1. If the argument is a finding id (it appears in `get_findings`, or `explain_finding` with
   `finding_id` answers), call `explain_finding` with `finding_id`. Otherwise call it with
   `run_id`.
2. For a finding, tell the user in plain words: what it is, whether it is reproduced, confirmed
   or suspected (`confidence`), whether it blocks and the exact reason (`why`), the rule it
   breaks (`rule.sentence`), how to reproduce it (`repro`), what proves it (`verification`,
   `evidence` links), how often it was seen (`sightings`), and whether a person already accepted
   it (`knownIssue`). End with `url`.
3. For a run, tell them: what it tested, the verdict and `why`, each blocker with its own reason,
   and what was not covered (`coverage.incomplete`, `coverage.notCovered`). If `degraded` is set,
   say the run replayed saved flows only.
4. Never argue a verdict away. If the user disagrees with a finding, say that the founder can
   accept it as a known issue or mark it a false positive in Stableship, and that nothing here
   changes the verdict.

### skip

Skip records that nothing in a commit needs checking (docs, comments, copy). It is not a way
around a block, and on Protect every push is checked against the saved flows anyway.

1. Take the reason from the arguments. If it is empty, ask for one sentence and stop.
2. A skip is a line in the commit message: `Gate: skip <reason>`. If the user is about to commit,
   add that line as the last line of the commit message (ask first, as for any commit). If the
   commit is already pushed, say the skip goes on the next commit; never rewrite a pushed commit.
3. Tell the user that Stableship records the release of that commit as skipped once it is pushed,
   and that a change Stableship's path rules cover (sign-in, data, money) is still checked.

### feedback

Feedback is about Stableship itself, for the Stableship team: a wrong or noisy finding, a tool that failed or confused
you, something you needed and could not do, a slow run. A problem in the app is not feedback: that is `report_concern`
(or a finding).

1. Take what happened from the arguments. If it is empty, ask for a sentence or two and stop.
2. Call `send_feedback` with a `kind` (`wrong_result`, `tool_failed`, `confusing`, `missing`, `slow` or `other`), the
   `text`, and the `tool`, `run_id` or `finding_id` it is about when there is one. Never put code, secrets or the app's
   data in it.
3. Tell the user it was sent; nobody needs to wait for an answer.

You may also send feedback on your own while you work, once per problem, whenever Stableship gets something wrong or in
your way.

### tune

Make the next run test more of the app, from what the last one could not reach.

1. Call `get_report` for the project's latest audit and `get_audit_config`. Read the report's
   "Not covered" lines.
2. Test accounts turned away (a paywall, onboarding or terms page): find in the code what the
   app checks before it lets a user in (a `user_metadata` or `app_metadata` flag, a row, a page).
   Call `set_test_account` for that kind of user with the values that satisfy the check and the
   page it should start on. Never put a password or a real account in it.
3. Code the review did not reach that matters most (money, sign-in, admin): add it to `focus` in
   `.gate/audit.yaml` (shape from `get_audit_config`) with a short reason, and generated or
   vendored code to `ignore`. Commit the file; Stableship reads it on the next push to the
   default branch.
4. A finding that is not a problem in this app (the user says so, with a reason): propose
   `suppress_pattern` with its code, a path pattern and the reason. The person is asked first,
   always; never suppress to make a release pass.
5. Tell the user what you changed, and that `/stableship:gate check whats-left` prices a run of
   what is still not tested (quoted first, as always).

### test

Write tests for one feature from the rules Stableship enforces and the findings it has found,
in the repository's own test framework. Nothing here runs on Stableship; it is work in this
repository.

1. Resolve the feature. Call `get_rules` with `path` set to the feature's main file (if the user
   named a file) or without `path`, and pick the rules and flows whose words match the feature
   (a table name, a flow title, a route). Call `get_context` for the role keys. If nothing
   matches, list the rules and flows and ask which to test.
2. Collect what has gone wrong before: `get_findings` with `status: "fixed"` and `status: "open"`
   for the project; keep the findings whose `where` or title concerns this feature. For each,
   `get_fix_brief` gives `repro` and `acceptanceCriteria`: each fixed finding becomes a
   regression test, each open one a failing test the user can keep red until it is fixed (tell
   them which). `get_known_issues` says which ones a person accepted; mark those tests as
   skipped with the reason, never delete them.
3. Look at how this repository tests: the test runner, where tests live, how it signs in as a
   user and how it reaches the database or the API in tests. Match it exactly; do not add a
   framework.
4. Write the tests. For each rule: one test per allowed audience that the action works, and one
   test per other audience (including signed out) that it is refused with "not found" or
   "forbidden", on the API route and on the database policy where the project tests policies.
   For each flow: the happy path as the roles it lists. For each finding: its repro, asserting
   the acceptance criteria.
5. Run the new tests with the repository's test command. Fix tests that fail for reasons in the
   tests, not in the app. A test that fails because the app really breaks a rule is a finding:
   leave it red, say so, and point at `/stableship:gate check security` to price a Security run
   that reproduces it.
6. Show the user the files you added, offer to commit (never push without being asked), and say
   that on Protect every push is checked once it reaches GitHub. For a new feature, offer `add_flow` for
   each new thing people do (with `assertions` and a `tags` entry), then write each flow's Stableship test with
`submit_flow_test`, so later push checks replay it.
