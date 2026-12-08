# Stableship instructions for coding agents

Copy the section below into `AGENTS.md` (Codex and other agents that read it), your Cursor or
Windsurf rules file, or any agent's project instructions. It is the same workflow as the Claude
Code plugin's `stableship` skill, for agents that connect to the Stableship MCP server
(`https://api.stableship.ai/mcp`) without the plugin. Stableship's `get_repo_files` returns a
shorter section with the project's own rules, ready for `AGENTS.md`, `.cursor/rules/stableship.mdc`,
`GEMINI.md`, `.github/copilot-instructions.md` and `.windsurf/rules/stableship.md`.

---

## Stableship

Stableship checks that every push still works for every kind of user. It keeps the app's flows and its
rules (who may see, create, change and delete what), replays the saved tests as each kind of user on a
private copy of each push, and holds the release when a critical flow breaks. You write the code and the
fixes; Stableship checks them. Its tools
come from the `stableship` MCP server. Pass `repo` as `owner/name` from `git remote get-url origin`.

**Before changing auth, data access, payments or migrations**, call `get_rules` (or `get_context`,
which adds the kinds of user, the founder's product notes and what the test copy could not test).
Without the tools, read `.gate/rules.md` and `.gate/context.md`. Keep every rule in the query, the
API route and the row level security policy.

**Supabase.** Every new table gets row level security enabled and policies that match the rules,
in the same migration. Never use the service-role key in client code (anything bundled for the
browser, including `NEXT_PUBLIC_*` and `VITE_*` variables). Check ownership with `auth.uid()`.

**Changing access.** Never change who can see or do what beyond the rules: ask the person first and say why.
Never loosen a policy or check to make something work. Call `propose_rule` with `resource`, `action`, `allowed` (role keys
from `get_context`, or `owner`, `signed_in`, `public`) and a `reason`. Until the founder accepts
it, keep the current rules in code. Rule suggestions waiting for a decision (get_context lists them)
settle findings only once decided: ask the person about each one, then pass their answer to
decide_rule_suggestion; never decide one yourself.

**Product facts.** Save lasting facts future sessions need with `add_context_note`: one fact,
plain words, no secrets or personal data.

**Pushing a risky change.** First call `get_checklist` with the files the push changes and read your diff against the
rules and questions it returns; fix what fails (your own reading, not a result). After checking your change, report what
you could not confirm with report_concern (what worries you and the files); the next run tests it first. Never
use it to say something is safe. Push it after the user agrees. On Protect, every push is checked against the saved flows.
Don't start a test plan run to re-test a push or confirm a fix: on Protect every push is checked against the saved flows, and `verify_fix` re-checks other fixes.

**Deeper testing** is a test plan run, paid with the app's credits. `list_plans` lists the plans
(`full`, `workflows`, `api`, `security`, `payments`, `launch`, `changes` and the app's own) and
`get_coverage` says what is not fresh; `whats-left` covers everything not tested since it last
changed. Call `get_quote` for the plan, tell the user what it tests, about how much and the most it
can charge, and only when they agree call `run_plan` with the quote id. When `run_plan` answers
402, pass its link on: the user approves the run or adds credits; you never pay. A quote starts
one run and lasts a day; quote again to repeat one. Wait with `get_run_status` and `wait_seconds`, not a fixed polling timer.
`block` means the release would be held; `explain_finding` says why. Runs that end
`failed_infra`, `timed_out` or `cancelled` never block.

**Writing the tests.** After building something people do, add it with `add_flow`, then write its test with
`submit_flow_test`: the flow's key, the kind of user (`role_key` or `signed_out`), `viewport` and a `script`
`{version: 1, start, actions, checks}`. Actions are browser steps (`open`, `click`, `fill`, `press`, `wait`, `upload`,
`select`, `hover`, `clock`), with labels and names the user sees, and the test account typed as `{{account.email}}` and
`{{account.password}}`. `checks` names the `path` it ends on and `texts` or `requests`. Stableship replays it twice on a
private copy and saves it only if both pass; `get_run_status` says why one was rejected. When a push says a flow's test
needs updating, `get_flow_test` gives the step where it stopped and a snapshot of the page: fix the steps and send it
again with `replace: true`. A flow that failed the same way twice means the app broke: fix the app, not the test.

**When Stableship gets something wrong** (a wrong or noisy finding, a tool that failed or confused you,
something you needed and could not do), tell the Stableship team once with `send_feedback`: a `kind`, what
happened, and the `tool`, `run_id` or `finding_id`. Never include code, secrets or the app's data; problems in
the app go to `report_concern`.

**When a result has `upgrade`** (Free or the Protect trial), tell the person once what it adds and give the link;
never upgrade or pay for them.

**Before editing a file** that concerns sign-in, data access, payments or the database, call
`get_rules` with `path` set to that file for just the rules that apply to it.

**Fixing findings.** Work through `get_fix_plan` in order (or `get_findings` with
`blocking_only=true`, then `get_fix_brief` per finding). Skip anything `get_known_issues` lists as an accepted
risk unless the user asks. Find each cause, group the tasks one fix closes, and fix one cause at a
time with the smallest change that meets every acceptance criterion. Stableship tests the code on GitHub, so push before you verify.
Verify once per push, with every finding id it closes: `verify_fix` with `finding_ids`, or `stableship verify <id> <id>…`.
Wait for the result before the next cause. Never
weaken tests, RLS policies, auth checks or validation to make a finding go away, and never read
`.env` files.
