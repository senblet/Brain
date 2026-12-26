# AI — coding with agents

Building software with a coding agent, written against Claude Code: how big
a task to give it, what the repo has to tell it, how it checks its own work,
what it may run without asking, how changes get reviewed, and which
maintenance to put on a schedule. For agents in general — writing a task,
guardrails, long-running goals, scheduled loops — see [agents.md](agents.md);
for which model and effort, [models.md](models.md).

**Tags:** as in the [README](../README.md#how-notes-are-written). Three kinds
of source: Claude Code's docs (vendor documentation), Anthropic's own account
of how its teams work (vendor practice; its numbers come from its own repos),
and practitioners, for the exploring, reflecting and debugging habits.

---

## Giving it the work

- **Explore before coding.** The agent reads the code and the request, then
  returns its understanding and clarifying questions — scope, data model,
  interface, validation — with no code yet.
- **Plan in a file.** Turn the exploration into a `plan.md` in the repo: a
  summary, the key decisions, tasks with a status the agent updates as it
  goes. Agree on it, then execute against it; it keeps long runs on course.
- **Size the task by how you will check it.** With an end the agent can
  check itself, ask for the whole outcome: all the flaky tests fixed at the
  root, not one test; the feature designed and built, stopping for you on
  the key architecture decisions. Without one ("re-architect the codebase"),
  work in small loops — specify a piece, it writes it, review, specify the
  next — because a wrong large refactor damages many files. **Decided:**
  small loops used to be the default here (practitioner advice); they are
  now only for work without a check. The creator of Claude Code asks for the
  bigger version first, and Anthropic's guidance is to give the goal, not
  the steps ([agents.md](agents.md#writing-a-task)). Opinion on both sides,
  no measurements; the newer one is about the current models.
- **Keep a list of what it couldn't do** and try it again on the next model.
- **Reuse before writing.** Stop at the first that holds: a helper already
  in the repo, the standard library, a platform feature (CSS over JS, a
  database constraint over app code), an installed dependency. DON'T add a
  dependency for what a few lines cover. Fix bugs at the root, in the shared
  function, not with a guard in every caller.
- **Reflect before fixing.** "List the differences between the screenshot
  and your implementation — no code." "List possible causes of this error —
  no code." Then choose which to fix.
- **Debug in order:** let it try; have it add logs, run, and read them; ask a
  different model to diagnose; revert, rewrite the request, and ask what a
  better request would have been.
- **Few big tasks beat many tabs.** One session that splits a large task
  among subagents and asks when it is stuck needs less of you than several
  terminals you keep unblocking. Long unattended work runs in the cloud, so
  it doesn't depend on an open laptop; keep local sessions for what only
  exists on that machine (one person's setup, at Anthropic).

## What the repo tells it

- **Roles, written into the project's `CLAUDE.md`:** the person owns the
  problem and how users should feel; the agent owns how it is built and
  challenges the person rather than pleasing them.
- **SHOULD write the principles down, in the repo.** Without them the agent
  builds the way it assumes a product should work. Three short files,
  linked from `CLAUDE.md`: `docs/PRODUCT.md`, `docs/DESIGN.md` and
  `docs/SECURITY.md`. Start with security: say what you are protecting,
  from whom, and what you accept. Without a threat model the agent can
  assume the worst and turn overly conservative. (Cherny calls this an
  experiment that is working; no numbers.)
- **Let it see what you look at:** issues, logs, database, team docs,
  connected and read-only to start
  ([agents.md](agents.md#guardrails-live-in-the-tools-not-the-prompt)).
  When it makes a wrong call, ask what it would have needed to see.
- After each feature, update the docs the agent reads, in the same change.

## Give it a way to check its work

The one tip Claude Code's creator says hasn't aged. Tests and type checks
are not enough: the agent has to run the thing — a browser it can click in,
a phone simulator, a container with the service up.

- **SHOULD keep a `verify` skill in the repo** (`.claude/skills/verify/`).
  Claude Code's own `/verify` builds and drives the app, and writes the
  recipe that worked to that file; a monorepo can have one per package.
  Commit it, then add what the agent can't guess: how to try to break this
  app (odd or huge input, cancelling halfway, the same action twice, the
  flag off).
- **Ask for the evidence, not a verdict:** what it ran and what came back,
  or the error if it didn't build.
- It runs once, on the finished change. With a project skill named `verify`
  in place, Claude Code already tells the agent to run it before each
  commit that isn't only docs or tests, so DON'T add "check your work"
  lines on top ([agents.md](agents.md#structure-the-model-no-longer-needs)).

## What it may run without asking

- **Use auto mode for everyday work.** A second model judges each command
  that your rules don't already settle, and blocks what looks destructive,
  irreversible or aimed outside the project. **Decided:** auto mode replaces
  approving each command by hand. In Anthropic's test with 1,053 paid
  testers, people caught 13.6% of dangerous commands and auto mode 89% —
  vendor numbers, but clicking yes all day is not a check. This is about
  commands on your own machine or branch; publishing, sending and spending
  keep their approval
  ([agents.md](agents.md#guardrails-live-in-the-tools-not-the-prompt)).
- **MUST turn a limit that has to hold into a rule.** "Don't push" said in
  the chat works only while that message is in context: compaction can drop
  it. Put it in a deny rule, which blocks in every mode.
- **Know what it lets through.** By default auto mode allows pushing to any
  branch of the repo, `main` included. If a push to `main` deploys, or only
  a person may merge, protect the branch on GitHub or deny the push. It
  does block, by default, force pushes, production deploys and migrations,
  and merging a pull request no person approved.
- When it blocks something it shouldn't, allow that one action in
  `/permissions` rather than leaving auto mode. Broad allow rules
  (`Bash(*)`, `Bash(python*)`) are ignored while it is on.
- DON'T use `bypassPermissions` outside an isolated container or VM. Auto
  mode is not a guarantee either: review sensitive work yourself.

## Reviewing what it wrote

Agents write more than people can read. Let agents do the first reading and
spend a person's attention where a mistake would hurt.

- **Nothing ships until a person understands it** (workspace rule), and a
  person merges. **Decided:** Anthropic now merges low-risk changes with no
  person once automated reviews are green. Rejected here: that rests on
  feature flags, staged releases, an on-call rotation and a trusted-author
  list, and its own authors want automatic brakes before going further. What
  the studio takes is how to understand a change without reading every
  line, below.
- **An agent reviews first, in a fresh context.** `/code-review` works on
  any plan, on a branch or a pull request; `low` reports only the findings
  it is surest of. (The hosted version on every pull request needs a Team
  or Enterprise plan.) Its approval never counts as a person's.
- **The change sets how much review it gets, not who wrote it.** Docs, copy
  and additions behind a flag: read the evidence. Auth, billing,
  permissions, migrations, CI and release files: read the code, always.
  Start strict and loosen with evidence.
- **Read the evidence:** the commands run and their output, screenshots, the
  review's findings. If you can't say what the checks would miss, read the
  code.
- **Ask for an explainer** of a part you don't know — a page, a diagram, a
  short [video](../development/video-with-code.md) — and ask it about
  trade-offs. One on the module you are about to change teaches more than
  small diffs read line by line. Attach it to the pull request.
- **SHOULD cap review at three rounds.** After that, rethink the approach.
  After the first few passes review only the new diff, and name the class
  of bug so every instance gets fixed at once. Left alone it doesn't end:
  one of Anthropic's pull requests went past fifty rounds overnight, and
  about 59% of what the reviewer kept flagging had been there since its
  first pass.
- **Every finding gets an answer:** fixed, or closed with the reason. One
  that keeps coming back becomes a lint rule, a skill or a line in
  `CLAUDE.md`.
- **A short `REVIEW.md`** once reviews get noisy: what failure looks like in
  this repo, a cap on nits, paths to skip, and a file and line behind every
  finding.
- **Pull requests say** how the change was tested, what the risk is and how
  to undo it. The agent fills it in; the person who asked signs off.
- **An approval covers one commit.** New commits need it again.
- Watch reverts and incidents. If they rise, review time wasn't saved, only
  moved.

## Maintenance on a schedule

Upkeep nobody gets round to suits a weekly scheduled run: dead code, flaky
tests, finished experiments left behind a flag, CI time, bundle size, stale
docs, fuzzing for crashes. The prompt can be short if the outcome is clear:
"fix the root causes of our flaky tests, find them in the CI data, weekly";
"get 90th-percentile CI time under 5 minutes and keep it there". Each run
ends in a pull request. A target number follows
[long-running goals](agents.md#long-running-goals), and the run itself the
rules for [scheduled loops](agents.md#scheduled-loops).

## Sources

Boris Cherny (creator of Claude Code, Anthropic), "This is how I use Claude
Code today", 12-part thread (2026-12-23),
`https://x.com/bcherny/status/2135821781680509089` (read 2026-12-25, every
item in full), via
`https://x.com/alexalbert__/status/2136114693060313461` — task size, few big
tasks, principle files, the `verify` skill, auto mode, explainers, the
maintenance list. One person's practice at the vendor, no measurements.

"How the Claude Code team does code review", claude.dev (2026-10-15),
`https://claude.dev/blog/solving-code-review-at-anthropic/` (read
2026-12-25), linked from the thread — everything under *Reviewing what it
wrote* that isn't a workspace rule. Internal numbers.

"Auto mode is now the default in Claude Code", claude.com (2026-08-07,
updated 2026-10-22),
`https://claude.com/resources/articles/auto-mode-default-in-claude-code`
(read 2026-12-25), linked from the thread — the 13.6% and 89% figures.

Claude Code docs: `https://code.claude.com/docs/en/permission-modes`,
`https://code.claude.com/docs/en/skills` (`/verify`),
`https://code.claude.com/docs/en/code-review` and
`https://code.claude.com/docs/en/code-review-local` (read 2026-12-25).

`refoundai/lenny-skills` (MIT), `https://github.com/refoundai/lenny-skills`
(read 2026-10-15) — `building-with-ai-agents` (Zevi Arnovitz's explore →
plan commands), `ai-assisted-prototyping` (reflection, debugging order). Its
"never edit by hand" and self-review advice is not adopted.

`garrytan/gstack` (MIT), `https://github.com/garrytan/gstack` (v1.98, read
2026-11-07) — `agents-digest/gstack-AGENTS.md` (the reuse ladder).

Claude Code changes monthly; re-read when this file is more than six months
old.
