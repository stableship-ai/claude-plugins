---
name: stableship
description: Keep an app inside its Stableship rules while changing it. Use before changing auth, sign-in, who can see or change data, row level security, Supabase tables or migrations, payments, or API routes; before pushing a risky change; when a Stableship finding blocks a release; and when fixing Stableship findings. Covers reading the rules for the file you are editing, proposing rule changes, pricing and running test plans with the person's agreement, explaining why something blocks, and fixing findings in order.
when_to_use: The repo is connected to Stableship (the stableship MCP tools answer for it, or it has a .gate/rules.md). Triggers include "add a table", "change permissions", "add an admin page", "fix the Stableship findings", "work through the open Stableship findings", "why does this block", "is this safe to ship".
allowed-tools: mcp__plugin_stableship_stableship__list_projects mcp__plugin_stableship_stableship__get_rules mcp__plugin_stableship_stableship__get_context mcp__plugin_stableship_stableship__get_findings mcp__plugin_stableship_stableship__get_fix_brief mcp__plugin_stableship_stableship__get_run_status mcp__plugin_stableship_stableship__explain_finding mcp__plugin_stableship_stableship__get_checklist mcp__plugin_stableship_stableship__report_concern mcp__plugin_stableship_stableship__get_code_map mcp__plugin_stableship_stableship__list_plans mcp__plugin_stableship_stableship__save_plan mcp__plugin_stableship_stableship__get_quote mcp__plugin_stableship_stableship__run_plan mcp__plugin_stableship_stableship__get_coverage mcp__plugin_stableship_stableship__get_testing_map mcp__plugin_stableship_stableship__send_feedback mcp__plugin_stableship_stableship__submit_flow_test mcp__plugin_stableship_stableship__get_flow_test mcp__plugin_stableship_stableship__get_known_issues mcp__plugin_stableship_stableship__get_fix_plan mcp__plugin_stableship_stableship__verify_fix mcp__plugin_stableship_stableship__propose_rule mcp__plugin_stableship_stableship__add_flow mcp__plugin_stableship_stableship__update_flow mcp__plugin_stableship_stableship__add_context_note mcp__plugin_stableship_stableship__remove_context_note mcp__plugin_stableship_stableship__whoami mcp__plugin_stableship_stableship__get_next_steps mcp__plugin_stableship_stableship__get_activity mcp__plugin_stableship_stableship__get_app_map mcp__plugin_stableship_stableship__get_approval mcp__plugin_stableship_stableship__get_repo_files mcp__plugin_stableship_stableship__resume_held_audit mcp__plugin_stableship_stableship__reanalyze mcp__plugin_stableship_stableship__set_role mcp__plugin_stableship_stableship__set_role_reach mcp__plugin_stableship_stableship__create_app mcp__plugin_stableship_stableship__link_repo
---

# Working inside Stableship's rules

Stableship checks that every push still works for every kind of user. It keeps the app's flows (things
people do, with the kinds of user who do them) and its rules (who may see, create, change and delete
what), replays the saved tests as each kind of user on a private copy of each push, and holds the
release when a critical flow breaks. You write the code and the fixes; Stableship checks them. The tools
below come from the `stableship` MCP server (in Claude Code: `mcp__plugin_stableship_stableship__<tool>`).
Pass `repo` as `owner/name` from `git remote get-url origin` when a tool asks for the project.

Not set up yet (the tools are missing or say the token is missing or invalid)? Ask the person to run
`npx --yes @stableship/cli@latest init` in their own terminal (do not run it yourself): it signs them in
from a link they approve, installs the Stableship plugin in Claude Code when the `claude` command is on
that terminal's PATH, and says what the repository still needs, one step at a time. Or they can sign the Stableship server in from /mcp. Setup, rules and these tools are
free; testing the app needs a plan.

## Before you change auth, data access, money or migrations

1. Call `get_rules` with `path` set to the file you are about to edit: it returns only the rules
   and flows that concern that file, and the areas it touches (empty means ordinary UI code).
   `get_context` adds the kinds of user, the founder's product notes and what the test copy
   could not test. Without the tools, read `.gate/rules.md` and `.gate/context.md`. The plugin's
   hook also shows these rules before an edit to such a file; they are facts, not permission.
2. Make the change keep every rule. If a rule says only the owner can open an invoice, the query,
   the API route and the row level security policy must all enforce that.

## Supabase

- Every new table gets `alter table … enable row level security` and policies that match the
  rules for that data, in the same migration. No table ships with RLS off or with a policy of
  `using (true)` unless a rule says anyone may see it.
- Never use the service-role key in client code (anything bundled for the browser, including
  `NEXT_PUBLIC_*` and `VITE_*` variables). It bypasses every policy. Server-only code may use it.
- Check ownership in policies with `auth.uid()`, not with values the client sends.
- Change the database through migrations, not the Supabase dashboard. If `get_context` lists
  differences under `testCopy.liveMatch` (changes that exist only in the live database), capture
  them first with `supabase db pull`, so your migrations describe what is really live before you
  change those tables or policies.

Before changing a table, a server function or a database function, `get_code_map` with `table`, `path` or
`function` says what else reads or writes it, its counterparts (the other side of an invite or a payment), the rules
on it (live too, when Stableship reads them), and who may call a function. Change every side together.

## When access needs to change

Never change who can access what on your own, and never loosen a policy or check to make
something work. Call `propose_rule` with `resource`, `action`, `allowed` (role keys from
`get_context`, or `owner`, `signed_in`, `public`) and a `reason` the founder will read. A rule
that only adds a check may apply at once; anything that lets more people in waits for the founder.
Until it is accepted, keep the current rules in code and tell the user it is waiting.

The session-start note lists suggestions already waiting. Rule suggestions waiting for a decision
(get_context lists them) settle findings only once decided: ask the person about each one, then
pass their answer to decide_rule_suggestion; never decide one yourself.

When you build something people will rely on (a new page, a checkout step, inviting a teammate), call
`add_flow` with a `title`, the page it `start`s on, the `roles` who do it, the `steps` and what
`success` looks like, and a `reason`, then write its test (see "Writing and keeping the tests"). Set `critical`
only for sign-in, payments and the app's main action. A rule decides who may do something; a flow
checks that it works. The founder sees and edits flows under Flows and rules under Access.

## Product facts

When you learn something lasting that future sessions need ("invoices belong to the company, not
the user who made them"), save it with `add_context_note`: one fact, plain words, no secrets or
personal data. When a note turns out wrong or stops being true, take it out with `remove_context_note`.

## Before pushing a risky change

Before each push, check your own change: `get_checklist` with the files the push changes (`git diff --name-only`)
returns the rules they concern and the questions to answer about the change. Read your diff against them and fix what
fails first. (With the plugin, the first push of each commit hands you this list and asks you to push again.) It is your
own reading, not a result: Stableship still checks the pushed commit.
After checking your change, report what you could not confirm with report_concern (what worries you and the
files); the next run tests it first. Never use it to say something is safe.

## Testing with test plans

Risky means auth, data access, payments, migrations or anything a rule mentions. Commit and push (after the user
agrees). On Protect, every push gets a push check: the saved tests of the flows it reaches, plus every flow that failed
before, replay as each kind of user on a private copy (no model, no charge), and the scans run. A flow fails only when it
fails the same way twice, and a failed critical flow holds the release. After you push, follow the push's run with
`get_run_status`: on a push check it returns `pushResult`, each flow that failed or was not checked, with the reason.
Fix a failed flow from its fix brief and push again; the next push replays it, and a pass closes it.
Don't start a test plan run to re-test a push or confirm a fix: on Protect every push is checked against the saved flows, and `verify_fix` re-checks other fixes.

Deeper testing is a test plan run on a private copy, paid with the app's credits. `list_plans` lists the app's plans
(Full audit `full`, Workflows `workflows`, API & MCP `api`, Security `security`, Payments `payments`, Launch check
`launch`, What changed `changes`, and custom ones) and `get_coverage` says what is not fresh. To test:

1. `get_quote` for the plan: `security` after access, auth or payment changes, `workflows` after flow or route
   changes, `full` for everything, or `whats-left` for everything not tested since it last changed (including what
   an earlier run could not test, once the missing setup, such as a payment test key, is in place).
2. Tell the user what it tests, about how much (`likelyCents`) and the most it can charge (`maxCents`). With
   `fit: true` the quote is cut to the credits there are.
3. Only when they agree, call `run_plan` with the quote's id. Never start one they have not agreed to. A quote
   starts one run and lasts a day; to repeat a run, quote the plan again.
4. When `run_plan` answers 402, the user approves the run or adds credits in Stableship: pass on its link; you never
   pay. A 409 means the quote was used or expired: quote again.
5. Follow it with `get_run_status`. Wait with `get_run_status` and `wait_seconds`, not a fixed polling timer.
   Report the verdict. `block` means the release would be held: fix it before moving on. Runs that end
   `failed_infra`, `timed_out` or `cancelled` are Stableship's own problem and never block, and what they could not
   test is credited back; offer to quote the plan again.

A risky push is quoted for What changed on its own; offer that run when the push check's result names it.
After building a feature: add a flow for each new thing people do (`add_flow` with `roles`, `assertions` and a `tags`
entry for the feature), or change one that exists with `update_flow` (by its key; a flow with no `assertions` passes
on less than it should), then write each flow's test with `submit_flow_test`; later push checks replay it. Group them with `save_plan` if it helps, then quote What changed or the plan that covers
them. `get_testing_map` gives the whole app and what testing it would take, in Markdown.

## Writing and keeping the tests

You write the tests for the app's flows; Stableship keeps them and replays them on every push.

1. After building something people will do (a new page, a checkout step, inviting a teammate), add it as a flow with
   `add_flow` (above), then write its test with `submit_flow_test`: the flow's key, the kind of user (`role_key`, or
   `signed_out`), `viewport` (`desktop` or `mobile`) and a `script`.
2. The script is `{version: 1, start, actions, checks}`. Each action is one step in the browser: `open` (`path`),
   `click` (`role` and `name`, `text` or `selector`), `fill` (`label`, `placeholder` or `selector`, and `value`), `press`
   (`key`), `wait` (`ms`, at most 5000), `upload`, `select`, `hover` or `clock`. Prefer roles, names and labels the user
   sees over CSS selectors. Type the test account as `{{account.email}}` and `{{account.password}}`, never a real
   address or password: each private copy has its own accounts. `checks` is required: the `path` the flow ends on, and
   at least one of `texts` (up to 3 words or headings that stay put) or `requests` (the saves the flow makes, like
   `{method: "POST", path: "/rest/v1/invites"}`).
3. Stableship replays it twice on a private copy as that kind of user, with no model, and saves it only if both pass.
   `get_run_status` with the run it gives says accepted or rejected, with the step that failed; fix the script and send
   it again. A test that already passes is never replaced unless you pass `replace: true`.
4. When a push says a flow was not checked because its test needs updating (the page changed, not the app breaking),
   call `get_flow_test` for that flow: it returns the saved script, the step where the replay stopped and a snapshot of
   the page there. Rewrite the steps to match the page and send it again with `replace: true`. If nobody updates it
   within a day, Stableship rebuilds it itself.

A failed flow is different: it failed the same way twice, so the app broke. Fix the app, not the test.

## When Stableship gets something wrong

When Stableship itself gets something wrong or in your way (a wrong or noisy finding, a tool that failed or confused
you, something you needed and could not do, a slow run), tell the Stableship team once with `send_feedback`: a `kind`,
what happened and what you expected, and the `tool`, `run_id` or `finding_id` it is about. Never include code, secrets
or the app's data. It is not for problems in the app (that is `report_concern`), and it never changes a verdict.

On Free or in the Protect trial, a result may carry `upgrade`: what Protect would add at that moment, and its `url`.
When a result has `upgrade`, tell the person once what it adds and give the link; never upgrade or pay for them.

## When something blocks and the user asks why

Call `explain_finding` with the finding id (or with the run id for the whole verdict). It gives
the confidence in words, whether it blocks and the exact policy reason, the rule broken, the
repro, the verifier's notes, evidence links, how often it was seen and whether a person accepted
it as a known issue. Report that plainly. Never argue a verdict away in code: the founder can
accept a risk or mark a false positive in Stableship; `get_known_issues` lists those decisions.

## Fixing findings

1. Call `get_fix_plan`. If it is not available, call `get_findings` with `blocking_only=true`,
   then `get_fix_brief` for each finding. Skip findings listed by `get_known_issues` as accepted
   unless the user asks.
2. **Find each cause before you edit.** A task's "Where" is where the problem showed up (a page,
   route, table or file), not always where it starts. Trace it through the components, queries,
   API routes, RLS policies and migrations involved. With the Supabase tools, read the live
   tables and policies too: they may not match the migrations. Reproduced and confirmed findings
   are real; check suspected ones first and say so if one is not.
3. **Plan, then ask.** Group tasks that share a cause (the plan lists likely groups), order the
   groups blocking first, and name the files and migrations each fix touches and anything that
   would change who can see or do what. Show the user that plan before changing code, unless
   they already told you to go ahead. Never change who can see or do what beyond the rules: ask the person first and say why.
   Propose it with `propose_rule`; it waits for the founder to accept it.
4. **Fix one cause at a time:** the smallest change that meets every acceptance criterion of the
   tasks it closes, with no unrelated refactors. Then push. Stableship tests the code on GitHub, so push before you verify.
   Verify once per push, with every finding id it closes: `verify_fix` with `finding_ids`, or `stableship verify <id> <id>…`.
   Add `intent` (what the push meant to change, one sentence) and `files` (what it changed): a hint for the next run, never proof.
   Wait with `get_run_status` and `wait_seconds`, not a fixed polling timer.
   Start the next cause once it is done.
5. Never weaken, skip or delete tests, RLS policies, auth checks or validation to make a finding
   go away. Never read or print `.env` files or secrets.

## Running Stableship for the user

The user can run Stableship entirely from here; the app is optional. At the start of a session,
`whoami` says which projects this token sees and whether it has the manage scope. When it returns `versions.updateNotice`,
pass that on to the user once.

1. **What now?** After an audit, `get_next_steps` gives how it went, what was covered, and what to
   fix first, grouped by cause. Tell the user in two or three sentences, then offer to start on
   the first group. `get_app_map` shows the pages each kind of user reached and how each went.
2. **Fix** as in "Fixing findings" above: you write every fix; Stableship never changes the app's
   code or the repository. To keep the plan in the repo, write `get_fix_plan`'s STABLESHIP_FIXES.md
   yourself; `get_repo_files` gives `.gate/rules.md`, `.gate/context.md` and the AGENTS.md section.
3. **Held audit:** when the copy could not be built, fix the build, push, then `resume_held_audit`.
4. **Rules and kinds of user:** `set_role` adds or changes one; `set_role_reach` says whether it
   reaches every customer's records or only linked ones; `reanalyze` reads the app again.
5. **An app in several repositories** (a web app, an API, a worker, an MCP server): `create_app`
   with every repository, the one holding the app's pages first, or `link_repo` to add one to an
   existing app. Stableship decides from the code which ones belong; `get_app_map` shows each
   repository's verdict and every service it found, with how its last start went. `set_service`
   corrects a service (kind, start command, port) and always asks the user first; prefer
   declaring services in `.gate/build.yaml` when the repository is the user's to change. A
   repository Stableship cannot see needs the Stableship GitHub App given access to it on GitHub:
   tell the user, never work around it.
6. **Decisions that lower protection** ask the user every time, never you alone: marking a finding
   a false positive or an accepted risk (triage_finding), shipping anyway, accepting a change to who may see what (decide_rule_suggestion), loosening a policy
   (set_policy), more autonomy (set_autonomy), removing a kind of user (remove_role) or a rule (remove_rule), leaving a
   service out of testing (set_service) and sharing a report (share_report). Explain what it does
   and why before calling one. When the answer is `pending_approval`, a person decides in
   Stableship: tell the user, and check `get_approval` later. Never retry to get around a refusal.
7. `get_activity` says what changed recently and who did it.
