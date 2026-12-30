# Agent Guidelines

## Submodule & Directory Development Instructions

When developing, modifying, testing, or investigating code within any submodule or specific directory (e.g., `HSCraftSim/`, `ForgePact/`, `HS-Offline-Tracker/`, etc.), always consult and follow the corresponding development instructions guide:
- Check the centralized index at [`docs/submodules/README.md`](docs/submodules/README.md) for available module guides.
- Check for submodule-specific development guides located at `docs/submodules/<submodule-name>/instructions.md` (or `<submodule-name>/instructions.md` if present within the directory).
- Adhere to the documented architecture, entry points, workflows, testing procedures, dependencies, and command conventions outlined in the relevant `instructions.md`.

## Some of These Rules Are Enforced, Not Just Written

[`.claude/`](.claude/README.md) carries the subset of this file that a machine
can check or run, so those rules stop depending on whether the right section
was read first. One dispatcher, `.claude/hooks/post_tool_use.py`, now runs the
four `PostToolUse` checks (the catalog signature, the Tauri command threading
rules, the hub's frontend tests, and decompiled output reaching a tracked
file), five review agents (`sdk-contract-reviewer`, `tauri-command-reviewer`,
`decompile-output-guard`, `docs-sync-reviewer`, `instrument-blindness-reviewer`),
three phase agents that run a change through plan → implement → verify,
each at its own pinned model tier and effort (`planner`, `implementer`,
`verifier`), a `consultant` a phase can put one hard decision to without
escalating the whole phase, a `live-operator` that runs a workorder's written
live-game procedure so the driver only relays to the person, and three skills:
`/catalog-rebuild`, `/workorder` (drives those phases
and routes defects back to the phase that caused them), and
`submodule-context` (loads the guide named above). MCP servers are in
[`.mcp.json`](.mcp.json).

The phase split exists so an implementer that meets something the plan did not
anticipate returns `PLAN-DEFECT` with evidence instead of improvising, and the
verifier reports what the acceptance criteria actually printed instead of
judging whether the code looks right — this file's "evidence before
assertions" applied to a handover.

A phase merely *stuck* on one decision uses `ADVICE-NEEDED` to put that
question to the `consultant` and resume with the answer, stating what it would
do unaided so the reply confirms or corrects a position rather than replacing
the thinking; which problems start a tier higher is decided from observable
properties of the task, never a model's self-reported confidence, because a
model that cannot solve something is also badly calibrated about whether it
can.

A defect whose fix is already written down does not buy a whole phase. A
reviewer finding that carries its exact `fix` gets a patch round, and a
`PLAN-DEFECT` that states its correction gets an amendment rather than a
replan. Neither is counted against the pipeline's caps, and the files decide
whether one applied (`round_delta.py size`, `tools/amend_check.py`), not the
agent that took it.

Codex runs the same hook dispatcher and gets the same agents and skills, from
`.codex/` and `.agents/skills/` (§ "Shared Agent Tooling" below).

If a hook blocks an edit, it is quoting a rule from this file — read what it
printed rather than working around it. If you add a rule here that is
mechanically checkable, add the check too; `.claude/README.md` says how.

Round bookkeeping (snapshot, delta, State/Log) is deterministic code, not
agents, since hub #485. Read the measurements behind that, and behind which
reviewers run per round, in
[docs/agents/workorder-audit-2026-10/](docs/agents/workorder-audit-2026-10/README.md)
before adding an agent to the round loop.

Story and evidence: [docs/agents/rules-enforced.md](docs/agents/rules-enforced.md);
where `/workorder`'s budgets and tiers come from:
[docs/agents/workorder-calibration.md](docs/agents/workorder-calibration.md)

## Shared Agent Tooling, for Claude Code and Codex Alike

This project is developed with both Claude Code and ChatGPT's Codex, and every
rule and tool here must work for both. This file is the rule file for both
(Claude Code reads it through `CLAUDE.md`'s import). Each piece of tooling has
one source and a derived copy for the other agent:

| What | Claude Code reads | Codex reads |
|---|---|---|
| Skills | `.claude/skills/` (mirror) | `.agents/skills/` (**source**) |
| Review and phase agents | `.claude/agents/*.md` (**source**) | `.codex/agents/*.toml` |
| MCP servers | `.mcp.json` (**source**) | `.codex/config.toml` |
| `PostToolUse` checks | `.claude/settings.json` | `.codex/hooks.json` |

Edit the source, then run `py -3 tools/sync_agent_tooling.py`;
`tests/test_agent_tooling_sync.py` fails on a copy edited by hand or left
stale. The effort variants in `.claude/agents/` (`planner-xhigh.md` and the
rest, how `/workorder` picks an effort per spawn) are derived the same way,
from their source agent's `effort-variants:` line. Never add a skill, agent or server for one agent only without saying
why in `.claude/README.md` § "Codex"; `/workorder` is the one current
exception, because it drives Claude Code's own subagent and workflow tools.

- **Frontend and motion skills** in `.agents/skills/` (vendored from
  `emilkowalski/skill`, MIT, see `.agents/skills/THIRD_PARTY.md`). Before you
  build or review UI or animation in `hub/`, `HSCraftSim/` or
  `HS-Offline-Tracker/src`, read the matching `SKILL.md`: `animate`,
  `review-animations`, `improve-animations`, `find-animation-opportunities`,
  `emil-design-eng`, `apple-design`, `mobile-native`, `pick-ui-library`,
  `prototype`, `animation-vocabulary`, `ask-sonner`.
- **Design plugins**: `impeccable` (the frontend design audit and polish
  skill) and the `taste-skill` design skills. Claude Code enables them, with
  `claude-code-setup`, from `.claude/settings.json` and offers to install them
  the first time a contributor trusts the folder. Codex users install them once
  per machine, user-wide: `npx impeccable install --providers=codex
  --scope=global` and `npx skills add https://github.com/Leonxlnx/taste-skill
  -g -a codex`. Never install them into this project, where they would land in
  `.agents/skills/` or overwrite `.codex/hooks.json`. `impeccable` also adds a
  design-detector hook under Claude Code; set `IMPECCABLE_HOOK_DISABLED=1` to
  switch it off for yourself. Under Codex, run `$impeccable audit` on changed
  UI instead.
- **MCP servers**: `tauri-hub`, `hs-drive`, `ghidra`, `x64dbg`, `context7`,
  `github`, `figma` and `playwright`. Use `playwright` to drive and screenshot a
  browser-based frontend, the same way `tauri-hub` drives the hub. `ghidra`
  reads the local Ghidra project (§ "Check for a Named Ghidra Project" below).
  `x64dbg` attaches a headless debugger to the running game for
  `live-operator` alone, with non-breaking hardware logging breakpoints
  ([docs/tools/x64dbg-mcp.md](docs/tools/x64dbg-mcp.md)). `github` and `figma` need
  a personal access token; on a new machine, run
  `py -3 tools/setup_agent_secrets.py` once. On Windows it asks for each
  missing token and saves it as a user environment variable that both agents
  read; elsewhere it prints the `export` line to add to your shell profile.

Codex loads `.codex/` only for a trusted project, asks you to approve
`.codex/hooks.json` under `/hooks`, and should be started at the repository
root. `.claude/README.md` describes each of these, and § "Codex" there lists
what does not carry over.

## Offer `/workorder` When the Work Has Shape, and Respect "Plan Only"

`/workorder` is user-invoked only. The skill sets `disable-model-invocation:
true`, because it spawns at least three agents, which is the wrong response to
a typo — so reaching for it through the `Skill` tool returns a refusal, not a
pipeline. You cannot start it; you can only **offer** it, in one line, before
starting, when the request matches any of these:

- the change spans several files, or touches a submodule;
- the user asks to **implement, execute or carry out a plan** — theirs, or one
  from an earlier session;
- it introduces concurrency, changes how a hook attaches, alters a contract the
  C++/Python/TypeScript bindings must agree on, or would ship a player-visible
  change;
- there are three or more distinct steps and a later one depends on an earlier
  one being right.

Offer, then wait. One line — *"This spans the SDK and two bindings; want me to
run it through `/workorder`, or just make the change?"* — and if the answer is
no, do the work directly and drop it. Do not re-offer within a session, and do
not ask about a one-line fix.

**"Plan it" means plan it, and nothing else.** When the request is for a plan,
a design, an approach, or an assessment of how something should be done, the
mode that fits is `/workorder plan <task>` — so name it and ask the user to run
it, the same way you offer the full pipeline. Do not try to invoke it yourself;
that is the refusal above, and it costs a round to discover.

Once it is running, **stop when the plan exists**. Report it, name the
`resume` command, write no code, and edit nothing. The user is splitting the
work across sessions on purpose: implementation starts from the file, not from
the conversation, and the plan not surviving that split is exactly the signal
they are trying to get. Starting the implementation because the plan looked
obviously right removes the review checkpoint they asked for, and it is the one
outcome that makes the split worthless.

## Spend Each Check Once, and Overlap What Does Not Wait

A check shared between two changes is cheaper than the same check run after
each one, and work that does not depend on a phase should not wait for it.
So, in `/workorder` and anything run like it:

- **Changes that are ready together get one round and one full verify**, not
  one each. Plan fewer, larger workorders, with lanes and one join verify,
  rather than a chain of small ones. A middle workorder's criteria run what
  its change can reach; the full suite set runs at the join and in the
  final workorder.
- **Start read-only or disjoint-file work as soon as its input is
  committed**, beside the verifier rather than behind it. Stream a review's
  findings to fixers one by one against a pinned snapshot, and verify all the
  fixes once, after the stream drains.
- **Name commits by tag or merge-base in criteria, never by a hash of a
  moving head.** `tools/plan_lint.py` flags a bare hash as `pinned-sha`.
- **Merge a clean `origin/main` that misses the plan's files in place**; stop
  only when it conflicts or touches them. Before a plan, merge `origin/main`
  when it touches files the plan will edit; otherwise merge once before the
  pull requests.
- **Batch the owner's decisions before the next plan, and fix a flaky test
  in the round that saw it**, rather than retrying it.
- **During development run only the relevant subset; the full suite runs
  once, as the last step before the pull request** (the owner, 2026-09-27:
  *"run relevant tests only if possible"*, widened 2026-10-02: *"full suite
  runs shouldnt be run so frequently. it should be reserved to the last step
  before the pr"*). A first verify and an items gate run every criterion but
  the whole suites and the ones marked `(final)` (`tools/run_criteria.py
  --dev`); a fix round after a verify that passed everything else runs the
  criteria whose `(reads ...)` the fix touches plus the failed ones
  (`--changed-since`), deferring the same. The full set runs at the final
  gate before the PR, or whenever the delta is unknown, touches a shared
  contract, or the verifier cannot tell. So every module a change touches
  needs a targeted criterion beside its whole suite.
- **After a write, read the diff, not the file** (the owner, 2026-10-02):
  an agent checks its own edit with `git diff -- <path>`, a grep or a ranged
  read, and an agent after it (verifier, reviewer, re-entered implementer,
  replanning planner, scribe) reads the diff since its base or the one
  section it needs, never the whole file again. `workorder_audit.py` R26
  fails an implementer or planner that does.
- **A question never idles the pipeline.** Before asking the owner, start
  everything the answer cannot change. Spin off an out-of-scope bug instead
  of asking about it. Apply the default to a reversible choice and say how
  to undo it. In the ForgePact UI redesign, 19 of 60.75 hours passed with a
  question open and nothing running.
- **The owner's own scope is not a failure.** A plan change or round that
  exists only to carry the owner's new decision costs no replan, no tier
  step and no round of the cap (`amend_check.py`'s `SCOPE`, State's `scope
  rounds:`, audit R25).
- **Plan when the inputs exist, and review the design before building it.**
  A plan that waits on another workorder's result stays `status: DRAFT`,
  which `plan_lint` refuses. Design checks run on the comps and after the
  first restyle round, not at ship.

Independence is not traded for speed: the verifier and every reviewer still
run fresh, and a check is shared, never skipped. In the ForgePact UI redesign
a full panel verify took 25-35 minutes and was paid at least 15 times over 14
workorders.

Procedure: `.claude/skills/workorder/SKILL.md` § "Spend each check once, and
overlap what does not wait" and `.claude/agents/planner.md` § "Spend each
check once". Story and evidence:
[docs/agents/workorder-calibration.md](docs/agents/workorder-calibration.md#spending-each-check-once-the-forgepact-ui-redesign-2026-09-26)

## Legal: Decompiled Output Never Reaches Any Origin

This toolkit reverse-engineers Hero Siege's runtime (memory layout, hooked functions,
GameMaker object/script indices) to build offline tools. **The constraint is entirely
about output, not technique**: decompiling or disassembling the game locally — reading
a script body in Ghidra/IDA/UndertaleModTool/dnSpy to understand what a mechanism does —
is not restricted and is a legitimate research step when static name/hierarchy search
and live measurement (hooking, tracing, before/after diffing) run out, same as the rest
of this toolkit's reverse-engineering. What must never happen is for that output to
land in a repository that gets pushed to its origin (this includes every submodule's
own remote, not just this hub) — see the hard rule below.

**Hard rule: never commit, paste, or embed decompiled or disassembled Hero Siege
source (GML script bodies, decompiled bytecode, IDA/Ghidra/UndertaleModTool
listings or exports, disassembly dumps) into any tracked file.** This applies to
production code, `docs/` research notes, commit messages, and comments alike — write
up *what was learned*, in your own words, never the decompiled text itself.

What is fine to commit — because it documents *interoperability facts*, not the
game's copyrightable expression:
- Object/script/room/sprite/sound **names and their numeric indices** (e.g. the
  `hs-game-sdk` tables, or a hook installed by name via `HookOneScript`).
- **Measured runtime behavior**: what a function does when called, what it reads
  or writes, observed crashes and their signatures, before/after values.
- **Our own** C++/Python/TypeScript code that reacts to that behavior (hooks,
  panels, SDK bindings) — original work, not derived from the game's source text.
- Function/struct *offsets and calling conventions* needed to hook or read memory.

What must stay local and out of version control:
- Full or partial decompiled/disassembled script bodies, however they were
  produced (Ghidra, IDA, dnSpy, UndertaleModTool, manual transcription).
- Exported decompiler project files or listings (e.g. `.gpr`, `.i64`, `.idb`,
  UndertaleModTool `Export/` dumps) — kept on the researcher's machine only.
- Screenshots or copy-pasted excerpts of the game's own script source in issues,
  PRs, or docs.

If a research note needs to explain *why* something behaves a certain way,
paraphrase the mechanism ("the door script rolls the same die as case 11/31/40")
rather than quoting the script. `ForgePact/docs/*.md` is the existing example to
follow — behavior and our own hook code only, no game script text, and that
practice is what keeps the AGPL-3.0 "original work" claim in `ForgePact/CREDITS.md`
true. `.gitignore` also excludes common decompiler artifact paths as a mechanical
backstop; extend it rather than working around it if a new tool produces a new
artifact type.

## Check for a Named Ghidra Project Before Researching a Game Mechanism

Without a decompiler, a question about how a game script behaves — what it is
really called, what arguments and `self` it wants, what it leaves behind — can
only be answered by guessing, building and asking the owner for a live session.
Each guess costs a whole round. Reading the script's body locally usually
answers the question before the first build, so development without it is much
slower. Before planning or researching an unknown game mechanism, check what
this machine can read, and say what you found.

- **The `ghidra` MCP server comes first.** Run
  `py -3 -m tools.ghidra_mcp status`; when it prints no `missing` line,
  answer the question through the `mcp__ghidra__*` read tools (search and
  list functions and strings,
  decompile, xrefs, callers, callees and call graph, function info). It serves
  a copy of the research project, so it never locks the original. The planner
  and its effort variants, `implementer`, `implementer-medium`,
  `implementer-xhigh`, `consultant` and `consultant-max` carry those read tools
  and no write or debugger tool.
  Under Claude Code that `tools:` allowlist keeps the MCP write tools off them,
  but it does not stop a Bash `curl` to the server's REST port, and Codex has
  no allowlist at all, so the ban on writes and debugging through either route
  is a prompt rule each of those agents is told to keep, not something the
  tooling enforces ([docs/tools/ghidra-mcp.md](docs/tools/ghidra-mcp.md)).
- **An empty callers or xrefs answer is "not observed", not a negative.** The
  MCP's callers and xrefs come from Ghidra's reference table, and compiled GML
  calls scripts by direct `call rel32`. That a `-noanalysis` import leaves the
  table mostly empty is inferred from one probe (`SaveStash`: no callers, one
  `DATA` xref), not measured across the project. A `FindCallers.java` zero does
  not close the question either: it sees only direct `E8`/`E9` sites, needs a
  positive control in the same project, and is blind to calls through the
  script table, a global pointer or a method value (§ "Prove the Instrument"
  below).
- **The headless route is the fallback**, for what the read tools cannot do: a
  fresh import and symbol naming (`ImportSymbols.java`), bulk dumps to files
  (`DecompileTo.java`), byte-level scans (`FindCallers.java`, `FindWrites.java`
  and the rest) and the slot-name table. It runs `analyzeHeadless` from the
  Ghidra install (conventionally `%USERPROFILE%\tools\ghidra_<version>_PUBLIC`,
  through `support\analyzeHeadless.bat`) on the project (conventionally
  `%USERPROFILE%\ghidra_projects\HeroSiege`, program `Hero_Siege.exe`), with
  the scripts in `ForgePact/tools/ghidra/`, as
  [ForgePact/tools/ghidra/README.md](ForgePact/tools/ghidra/README.md) says.
  Give those paths in the plan or report when you use it.
- **If the MCP is unavailable but the project is present**, say what `status`
  printed and offer `py -3 -m tools.ghidra_mcp setup` (its download needs the
  owner's go-ahead); meanwhile the headless route still works.
- **Record the check.** A plan that researches a game mechanism carries one
  `## State` line, `ghidra mcp: used — <what it answered>`, `ghidra mcp:
  unavailable — <what status printed>; offered setup` or `ghidra mcp: skipped —
  <reason>`. `tools/plan_lint.py` refuses a research plan without it
  (`ghidra-unchecked`) or with another value (`ghidra-bad-value`).
- **Whichever route answers, decompiled text never reaches a tracked file**,
  a commit message, an issue or a PR (§ "Legal" above). Paraphrase.
- **If there is no Ghidra project at all, offer the owner two options** and let them choose:
  1. **Set up Ghidra first (recommended).** Install a JDK 21 and Ghidra; run
     `citrace symdump` in the research build to write `bp_ipc\symbols.csv`;
     then import the exe headless with `-noanalysis` and
     `ForgePact/tools/ghidra/ImportSymbols.java` as its post-script, as that
     script's header describes. Downloads and the game launch need the owner's
     go-ahead.
  2. **Continue without decompilation (not recommended).** Every mechanism
     question then has to be settled by live measurement, one round each.

Two things about the setup are not visible from the script. The headless
launcher cannot take a path containing `(x86)`, so import a byte-identical copy
of `Hero_Siege.exe` from a plain path. And functions carry the bare script
names (`SaveStash`, not `gml_Script_SaveStash`), because that is how the CSV
stores them. In the 2026-09-24 import every drop script came out unnamed. The
cause is an open question: one untested explanation is that the dump ran while
table hooks were in place, so until someone checks it, run `citrace symdump`
with no ForgePact hooks installed as a precaution, not a known fix (see
[static-model-workflow.md](docs/agents/static-model-workflow.md#tooling-findings)).

**Ask the decompile index before a headless decompile.** A script someone already
decompiled for this build is a file on this machine, not a new headless run, but
only if it can be found: on 2026-10-04 ForgePact #160 decompiled scripts again
because the earlier output had no index. MCP reads need no indexing: a tool
call writes no file, so there is nothing to `scan`, and asking again is cheap.

- Before decompiling, run `py -3 tools/decomp_index.py has <name>` (add
  `--contains` for a partial name) and reuse what it lists for the current
  build. A match labelled as another build is stale, not missing.
- After a headless run, `scan` its output directory so the next reader finds it.
- The index file and every decompile stay outside any repository; the tool
  refuses to write either inside a git checkout.
- In a body the decompiler left unnamed, name a variable slot with the tool's
  `slot-name`, `find-name` and `annotate` subcommands rather than by guessing.

Detail, defaults and the slot-name mechanism: [docs/tools/decomp-index.md](docs/tools/decomp-index.md).

## Mod Development Workflow: Test Before / After, Then Build to It

When developing a mod, hook, or any gameplay-affecting change (drop rates, stats,
spawns, combat, crafting, etc.), don't start by editing the hook and checking it
live in-game. Establish both ends of the behavior change as tests first, then
write the mod to close the gap:

1. **Baseline test** — capture how the game behaves *without* the mod (vanilla
   read, unmodified value, default probability/roll). This pins down the exact
   starting point so a regression in "no mod applied" behavior is caught too.
2. **Target test** — capture how it *should* behave once the mod is applied
   (the new value, rate, or code path the mod is meant to produce).
3. **Implement the mod** to turn the target test green without breaking the
   baseline test's assumptions about the unmodified path (e.g. a toggle/config
   that's off by default should still reproduce baseline behavior).

Place these alongside existing coverage — see `tests/` at the repo root for the
`hs-game-sdk` test style, or a submodule's own test directory per its
`instructions.md`. Where a real game process is required to observe the
behavior, prefer a fixture or mock built on `hs-game-sdk` structs over a live
game session for the baseline/target tests, and reserve actual in-game runs for
final verification.

**Choose representative cases, not every case.** A feature that applies to many
skills, items or objects (the toggle-skill border, the double-cast guard, the
skill-timer countdown and the like) does not need every covered case exercised.
Most of those cases share one code path and behave the same way. So pick one or
two ordinary cases, plus the outliers: the cases that take a different code path
or read a different kind of value. For the toggle table, the outliers were a skill
with no upgrade slot (Bushido) and a marker the game returns as a bool (Meteor
Storm). This applies most to live sessions, where the owner's time in the game is
the cost. The owner asks for more cases when they want them. It does not relax
"Prove the Instrument" below: a negative result still needs a positive control
in the same session, and a case left untested is recorded as "not observed
live", never as a pass.

**Where a mechanism can be written down, model it before you launch.** Read the
game locally, write the mechanism in your own words with each claim labelled
static reading, measured or not established, and build a stdlib-only model from
that spec and the recorded measurements. Then write the baseline and target
tests against the model. Keep the split clean: whoever builds the model works
from the spec alone, and returns a gap to the reader instead of opening the
decompiler. Specs go in `docs/models/`, models in `hs-game-sdk/python/hs_game_sdk/`,
and the measurements they are checked against in `hs-game-sdk/curated/`. The
model covers only the game; a mod's levers stay in the test as input transforms,
pinned to the mod's source. The first one is
[`drop_roll_model`](hs-game-sdk/python/hs_game_sdk/drop_roll_model.py), from
[`docs/models/drop-roll-spec.md`](docs/models/drop-roll-spec.md). Replayed over the
drop-lever research, it answers five of eight recorded live rounds without a
launch, including both releases that shipped a defect. A model is a pure function
of numbers, so it cannot catch whether a hook attaches, frame timing, value kinds,
stale addresses or moving closure names, the game's RNG sequence, or how a rate
feels in play. Those still need the live run and the rules below.

Story and evidence: [docs/agents/static-model-workflow.md](docs/agents/static-model-workflow.md)

## Limit Rebuilds & Reruns During Development

Full recompiles and relaunching the game for every change are slow and make the
edit-verify loop expensive. Before or alongside mod development:
- Look for an existing tool that lets you exercise the change without a full
  rebuild/relaunch (e.g. a standalone test harness, a script that replays
  captured game state, incremental/unity builds, hot-reloadable hook code).
- If nothing suitable exists for the submodule you're working in, build one
  (or extend `tools/`) and document it in that submodule's `instructions.md`
  so the shortcut is reusable rather than one-off.
- `tools/freeze_probe.ps1` is an example of this pattern applied to diagnostics
  (observe the running game from outside it instead of adding print-and-relaunch
  instrumentation); prefer the same "build a tool once, reuse it" approach for
  mod iteration.
- Reserve full rebuild + in-game relaunch cycles for final confirmation once
  the baseline/target tests above already pass against the faster loop.
- For arithmetic about a game mechanism (rates, gates, multipliers), the fastest
  loop is a model written from a spec in `docs/models/`, with its test beside
  the hub's other tests. It runs in under a second, with no build and no game.

When the goal is "find which of several unknown candidates does X," exhaust
the static search before any live session, then hook every candidate it turns
up in one build behind one research command — each rebuild/relaunch/live-collect
round is expensive, and several such rounds have turned out to be one round
done broad enough the first time:
- Exhaust the static search first: every name matching the concept (by
  substring, by shared object/parent, by shared event) across
  `scripts.hpp`/`objects.hpp`, not just the one name a prior guess assumed.
  Read `hs-game-sdk`'s existing research docs (`ForgePact/docs/*-research.md`)
  for a technique already proven there.
- Hook every candidate the search turns up in the *same* build, gated behind
  one research command, before asking for a single relaunch.
- Only fall back to a narrower, more expensive technique (e.g. hooking hot
  builtins instead of named scripts) after the broad static-search round has
  been exhausted and come back empty, and even then hook every plausible
  candidate at once rather than one per relaunch.

When the question is "does this function fire, with what arguments, how
often", a live debugger can answer it without a research build or a relaunch.
The `x64dbg` MCP server attaches headless x64dbg to the running game, under
the hs-drive lease, and logs each hit through a non-breaking hardware
breakpoint: at most four at once, a positive control first, and an address
mapped from Ghidra stays a research finding. Only `live-operator` carries its
tools, so a debugger question becomes a step of a written live procedure. See
[docs/tools/x64dbg-mcp.md](docs/tools/x64dbg-mcp.md).

Story and evidence: [docs/agents/limit-rebuilds-reruns.md](docs/agents/limit-rebuilds-reruns.md)

## Drive a Tauri App Yourself Instead of Asking Someone to Click It

The same "build the fast loop first" rule applies to the Tauri submodules
(`hub`, `HS-Offline-Tracker`). A change to a window is not verified by the
frontend compiling, and the alternative to verifying it should not be asking a
human to click it and describe what happened.

`hub/src-tauri` carries `tauri-plugin-mcp-bridge` as an **optional dependency
behind a non-default `mcp-bridge` feature, registered under
`#[cfg(all(debug_assertions, feature = "mcp-bridge"))]`**, listening on
`127.0.0.1:9223`. `npm start` turns the feature on, so a dev build can be
clicked, screenshotted, queried and measured from a terminal, while `tauri
build` — what the release workflow runs — does not even compile the crate. The
gate is not a detail: the bridge can invoke any command in the application, so
a release build must never carry one. Copy that arrangement — the feature, the
`cfg` and the loopback bind — into any other Tauri submodule that wants this,
rather than shipping a listener. `tests/test_hub_release_dev_tooling.py` pins it.

```bash
npm start                                                     # in hub/, wait for :9223
npx -y -p @hypothesi/tauri-mcp-cli tauri-mcp driver-session start --port 9223
npx -y -p @hypothesi/tauri-mcp-cli tauri-mcp webview-screenshot --window-id hub --file-path shot.png --format png
npx -y -p @hypothesi/tauri-mcp-cli tauri-mcp webview-interact  --window-id hub --action click --selector "button[aria-label='Star ForgePact']"
```

No single wait in that sequence should block one tool call for more than
about four minutes — poll for the port with a capped, re-issued check (or
`Monitor`, where available) instead of blocking longer. The Bash tool's own
ceiling is 10 minutes, and a poll loop that reaches it returns nothing, so a
longer block risks a dead, timed-out wait rather than a finished one.

Four things cost an afternoon to work out and none are visible from the code.
Each one makes the bridge *look* broken while it is working fine:

- **The hub's window label is `hub`, not `main`.** Every bridge tool defaults
  to `main` and fails with `Window 'main' not found`. Pass `--window-id hub`.
- **`npx @hypothesi/tauri-mcp-cli` does not run anything** — the package's
  binary is named `tauri-mcp`, so it must be
  `npx -y -p @hypothesi/tauri-mcp-cli tauri-mcp <subcommand>`.
- **`--script` must be one line.** A multi-line script fails with
  `Script execution timeout` even when it would return instantly. Write the
  whole IIFE on a single line.
- **Long work needs two calls.** The transport gives up well before
  `--timeout` claims it will, so kick the work off, stash the result on
  `window`, and read it back in a second call.

The CLI is one of two front ends to the same bridge, and **it has no server
mode** — `@hypothesi/tauri-mcp-cli` is a terminal wrapper, so `tauri-mcp serve`
does not exist and looking for it wastes a round. The MCP server is a separate
package, `@hypothesi/tauri-mcp-server`, wired up as `tauri-hub` in
[`.mcp.json`](.mcp.json); prefer it, and keep its version pinned to the
`tauri-plugin-mcp-bridge` major in `hub/src-tauri/Cargo.toml`, because some
tools return a version error against an older plugin rather than working
partially.

Subcommands are spelled either way — `webview-screenshot` or
`webview_screenshot`. The ones worth knowing beyond the three above:
`webview-dom-snapshot` (an accessibility or structure tree, better than a
screenshot for asserting text), `webview-find-element` (geometry, attributes
and computed styles — use it instead of `webview-execute-js` for
`querySelector`/`getBoundingClientRect`/`getComputedStyle` reads),
`webview-wait-for`, `read-logs --source console`, `ipc-execute-command` and
`ipc-monitor` (Tauri IPC, not browser network), and `manage-window list` when
you need to confirm the label rather than assume it.

Prefer a **selector** over a coordinate (`--selector "button[aria-label='…']"`,
or `--strategy text`): a selector re-queries after the interface has re-laid
itself out, and a coordinate captured from an earlier screenshot does not. Then
assert against what the change actually wrote — `state.json`, the log — rather
than only against the screenshot, and record the result in that submodule's
verification table. This is the "prove the instrument" rule below applied to a
window instead of a hook.

If you do start a process here (`npm start`, `cargo`, a `tauri-mcp
driver-session`) and later need to end it, never kill a process you did not
start, and never kill by image name — `taskkill /IM node.exe` takes out every
session's MCP servers along with the one you meant.

## Prove the Instrument Before Trusting a Negative Result

The batching advice above is necessary but was not sufficient. The same Pet
Quest Collector research spent several more sessions on a *false negative*:
34 hooked call sites reported 0 calls across confirmed, observed collects,
because `HookOneScript`'s table-swap hook never saw this build's compiled GML
calling another script by a direct `call rel32` — every zero measured the
instrument, not the game, and two whole mechanisms were abandoned on that
evidence.

So, before a "0 calls" / "no effect" / "never fires" result is allowed to
close a line of investigation:
- **Run a positive control through the same instrument.** Point it at
  something you already know fires - in this case any hook that had ever
  logged a call - in the same build, in the same session. An instrument that
  cannot produce a non-zero anywhere has told you nothing about your target.
- **Know how your instrument attaches, and whether the code under test can
  reach it.** Script-table swaps only see calls routed through the table;
  address-patching hooks (`MmCreateHook`) see the call itself. Prefer the
  latter whenever a table-based hook reports zero, before concluding anything
  about the game.

The same blindness is a shipping bug, not only a research one: a table-only
hook prints "HOOK INSTALLED" and then silently changes nothing on the paths
compiled GML actually uses, which is a feature that reports armed and does
nothing (origin's review of ForgePact PR #2 found several stat/drop hooks in
exactly that state). `HookOneScript` therefore installs **both** a table swap
and an inline detour at the function's own address, and hands the hook body
the trampoline; `HookOneScriptTable` survives only as the deliberately blind
baseline `citrace nativetrace` compares against.

The general rule: **put the interception in the installer, not in whichever
call sites a review happened to verify.** Fixing the five named functions
would have left every other gameplay hook, and every future one, blind.

And the rule applies to every installer, including a shared one: origin's
review of hub PR #3 found `hs-game-sdk`'s own shared `InstallScriptHook` — the
API other submodules are told to adopt — still table-only, and worse,
overwriting the saved original on a second install. It now installs both
routes too, attempts the detour only on the first install, and reports
`TableOnly` with a reason rather than plain success; a correction landing in
one submodule is not done until the shared SDK that others copy has it too.

Story and evidence: [docs/agents/prove-the-instrument.md](docs/agents/prove-the-instrument.md)

## Check a Permission Where It Is Used, Not Where It Is Convenient

`EVENT_FRAME` (what `FrameCallback`/`OnFrame` run on) is dispatched from
`HkPresent` — the **end** of a frame. Object step events run **before** it. So
a flag that a step-time consumer reads cannot be validated at `EVENT_FRAME`:
whatever the consumer did this frame, it already did.

Map reveal's pack pass validated a step-time permission at `EVENT_FRAME`,
which passed its own tests but ran after the consumer that read it, so the
first call in a new zone still got the previous zone's answer — the exact
call that leaves a spawner inert; only moving the check to the consumer fixed
it.

- **Validate at the point of use**, with the thing being acted on. The
  question "may I do this to *this* object" is usually answerable from the
  object itself (here: does this creator report a real `enemyCreatorTimer`),
  and that answer is correct regardless of when any cached state was last
  refreshed.
- **A sentinel that means "unknown" must never compare equal to a real
  value.** The same code stored `INT64_MIN` for an unreadable room and then
  compared against it, so "unreadable" silently matched "unreadable" and the
  guard passed. Prefer a read that fails as a unit over a magic value.
- **Frame-boundary work is for budgets and housekeeping** — counting a window
  down, throttling expensive polls — not for anything another system's
  correctness depends on within the same frame.
- **Write the negative down as "not observed", not "does not happen"**, until
  a control backs it. Research docs in this repo are read later as settled
  fact; a mislabeled negative costs more sessions than the one that produced
  it.

Story and evidence: [docs/agents/check-a-permission.md](docs/agents/check-a-permission.md)

## Never Call an Address You Resolved by Hand

Reading a function's address in Ghidra is a legitimate research step (see the
legal section above). **Shipping that address as a constant is not.** A game
build's RVAs are not an interface: the next recompile moves every one of them,
and the constant then names whatever bytes happen to sit at that offset. A
*read* through a stale address returns garbage; a *call* through one transfers
control into arbitrary code on a player's machine.

This toolkit has shipped this defect twice: a `relicgate` RVA inside
`DropItem` that silently stopped being inside `DropItem`, and a Pet Quest
Collector call through `GetModuleHandleA(nullptr) + 0xB489070` that validated
neither the module, the bytes, nor the build and survived one release before
review caught it.

So, before a pointer is called or dereferenced in code that reaches a player:

- **Resolve by name.** `GetNamedRoutinePointer` / `HookOneScript` /
  `HookBuiltin` for scripts and builtins, `asset_get_index` for assets,
  `CallBuiltin` for anything the runtime exposes. This is the default and it
  covers nearly everything.
- **Otherwise let the runtime do the work, still by name.** `CallBuiltinEx`
  supplies `self` and `other` to any builtin, so the runtime's own dispatcher
  resolves a value whose internals you never inspect — no address, no struct
  layout.
- **Only then resolve off a runtime struct YYToolkit defines** (`CScriptRef`,
  `CScript`, `CInstance`, `RValue`), and treat that as an assumption to
  measure, not a fact: a struct layout is the quiet version of a hardcoded
  address, since it fails silently (a plausible zero) instead of loudly.
  **Find a positive control on the same target first** — something already
  proven to work on this runtime, whose value you can compare against.
- **A measured address is a research finding, not an implementation.** Keep it
  in `docs/` and behind `#ifndef FORGEPACT_RELEASE`, where a wrong value costs
  a session, not a release; `citrace collect`'s `native` path is the pattern.
- **If an address genuinely cannot be avoided, validate it and refuse.**
  Confirm the target is committed, executable, and inside the intended
  module's image (`AddrIsExecutableInModule`) before calling, and on failure
  disable the feature with a message instead of falling through to the call.
  Count the refusal so it surfaces in a `stat` command instead of as silence.

`ForgePact/tests/test_release_hook_contract.py`'s
`test_player_binary_calls_no_hand_resolved_game_address` enforces this
mechanically: it strips the research blocks and fails if anything left can
reach a `*Rva*` constant or computes a call target from a module base plus a
literal. Extend that test rather than working around it.

A corollary, learned from the same investigation: when a call shape is
rejected, record *what was supplied* alongside the result. Nine name-resolved
invoke shapes were written off as a measured negative before a later round
found the callee just wanted one argument and a specific `self`, neither of
which those nine had passed — one of those nine is now the shipped mechanism,
so a rejected call shape is a labelling problem to revisit, not a settled
dead end.

Finally, make a refusal say why. `InvokeMethodValue` logs one line naming the
field that failed, and `petquest 0` reports which route actually ran plus a
`dispatched-but-item-remained` counter that separates "nothing ran" from "ran
and did nothing". Those two outputs turned a hypothesis that would have cost a
research session into two launches. A mod that fails silently is a mod nobody
can debug from a bug report.

Story and evidence: [docs/agents/never-call-resolved-address.md](docs/agents/never-call-resolved-address.md)

## Don't Suspend the Game's Own Runtime

Every mod in this toolkit that works does one of two things: it **reads** game
state, or it **changes one value inside a call the game is already making** — a
`droprate.base` divided before the game's own die is rolled, a base speed scaled
for the duration of one `PathFindStartPath`, a marker object multiplied so the
game places and runs the mechanic itself. The game stays in charge of its own
loop throughout.

**Features that take the loop away from the game are not recommended**: pause,
time scaling or slow-motion, save-state/rewind, forced state restore, freezing
or wholesale deactivating instances — anything whose contract is "suspend the
world and give it back unchanged". They are a different risk class, and the
reasons are structural rather than a matter of implementation quality:

- **The failure mode inverts.** Ordinary mods fail by doing nothing; a
  suspension feature instead leaves the session stuck or lets the game save
  mid-removal — needing a panic hotkey, a watchdog and a fail-open path on
  every branch before it can ship is the signal, not the mitigation.
- **The precise instruments are unavailable on this build.** YYToolkit's
  per-event hook is deliberately disabled (it crash-looped on Season 10) and
  named-script hooks are structurally blind against this YYC build's direct
  calls, leaving only blunt, whole-subtree instance deactivation.
- **The claim cannot be verified.** "Everything stops" covers every timer,
  DoT, cooldown and internal counter, including ones nobody has enumerated;
  contract tests can pin the mod's own structure but not that.
- **It taxes every future game patch.** Anything that has to know the game's
  full object or UI surface is upkeep on someone else's release schedule.

The worked example is `ForgePact/docs/menu-pause-plan.md` — a complete design
for "pause the world while a menu is open", researched to the point where the
mechanism was clear, and **not recommended for implementation** for exactly the
reasons above. Read its §0 before proposing anything in this class; if one is
built anyway, that is a deliberate decision to accept those risks, and it
belongs in the submodule's Known Limitations with the acceptance recorded.

Prefer the alternatives: read-only tooling outside the game, a change to one
value the game is about to use, or leaving the behaviour alone.

Story and evidence: [docs/agents/dont-suspend-runtime.md](docs/agents/dont-suspend-runtime.md)

## Documentation & Instructions Maintenance

Upon completing any task or making changes to features, workflows, architecture, or dependencies:
- Update documentation, instructions (such as submodule `instructions.md` files), and `README.md` files when and where relevant to reflect the changes.
- Ensure any new guides, updated links, or modified commands remain accurate and in sync across project and submodule documentation.

**Record what was built, not what you meant to build.** `*-plan.md` is in this
repository's `.gitignore`. A plan is a working note: it is out of date the
moment the thing exists, and a repository carrying both leaves the next reader
two documents and no way to tell which describes the software they are running.
So when a plan's work lands, fold the reasoning that is still true into the
document that describes the result — `docs/hub/design.md`, a `docs/adr/` entry
for a decision that outlived its discussion, or the submodule's
`instructions.md` — and leave the plan on your own machine.

This is a rule about *this* repository. The research and plan documents under
`ForgePact/docs/` belong to that submodule, which keeps them deliberately: an
investigation that came back negative is a result, and re-running it is the
expensive mistake.

## Fold What a Mod Learned About the Game Into the Shared References

A mod's research doc is where its measurements are argued out, and only that
mod's developers read it. Facts about the game itself belong to every module:
where a structure lives, what a container holds, what a script reads and
writes, what an argument means, which call crashes the game. So when a
research phase is recorded, the facts it established about the game go into
the shared references as part of the same feature, not "later" (a static
reading goes in even sooner, as the paragraph after the list says). The shared
references live in this hub, so they ride the feature's hub pull request: the
one that accompanies the submodule's PR, per § "One Branch and One Pull
Request per Module, per Feature" below. A later commit on that same hub
branch is fine. A separate follow-up feature is not, and neither is merging
the hub PR without the fold.

- **`docs/RUNTIME_DATA_MODELS.md`**: instance variables, container layouts,
  key and fingerprint formats, the shapes scripts return, and the state
  invariants the game relies on (for example, that a stash cell whose map
  entry is gone crashes the game's own save).
- **`hs-game-sdk`**: a name or index the research used that the SDK lacks,
  through `tools/extract_and_generate_sdk.py`, never a hand-typed constant.
  Put curated knowledge a generator cannot produce under `hs-game-sdk/curated/`.
  Before you record a name as "missing from the SDK", search every binding
  for it, bare name included. A script can be listed without the
  `gml_Script_` prefix.
- **The module's `instructions.md`**: only what that module's developers need
  to work in it.

Copy only what was measured, or what a decompiled body shows. Label a static
reading as a reading, in your own words, per the Legal section above. Leave
the argument, the negative results and the session history in the research
doc, and link to it. A fact that exists only in one mod's research doc gets
rediscovered by the next mod, at the price of another live session.

**Fold a static reading when it is made**, not after the live session. A local
reading that establishes a game fact goes into `docs/RUNTIME_DATA_MODELS.md` in
the same feature and at the time it is made, labelled as a static reading and
in your own words; when a later session measures it, change the label to
measured. Plans are written from the shared
references, so a reading that is not there yet cannot shape the next live
procedure: in ForgePact #160 (2026-10-04) the readings reached this file only
after a live session, and Live 1 was planned around a script that White Mage
casts never reach.

## Every Piece of Work Belongs to an Issue on the Board

The owner runs this project from the **"Hero Siege Tools"** board (user project
1 of `falorfrozen-cmd`). Work that has no issue, or whose issue sits in the
wrong column, is invisible to them. So, in the hub and in every submodule:

1. **Find the issue first; create one if there is none.** Search the
   repository the change lands in (`gh issue list --search ...`). If nothing
   covers the work, open an issue there before the branch.
2. **Put the issue on the "Hero Siege Tools" project, in a column.** Every
   repository in this toolkit feeds that one board, and an issue that is not
   on it does not exist as far as the owner is concerned. Do it in the same
   step that files the issue, not when work starts: `gh issue create
   --project "Hero Siege Tools" ...`, then `py -3 tools/issue_board.py move
   <owner/repo> <n> Todo`, which adds the issue if it is missing and sets its
   Status and `Development` iteration. An issue you found in step 1 gets the
   same check: if it is not on the project, or sits there with no Status,
   run the same `move`. Being on the project is not enough on its own: an
   issue the project's auto-add picked up has no Status, so it is on the
   project but in no column of the board (ForgePact #74 went missing twice
   that way).
3. **Titles start with a type prefix**: `[Bug]`, `[QoL]`, `[Mod]`,
   `[Adjustment]`, `[Research]`, `[Tooling]` or `[Docs]` — e.g.
   `[QoL] Stash tabs renaming`. `py -3 tools/issue_board.py check-title
   "<title>"` checks one. When you touch an older issue without a prefix,
   add one.
4. **Attach the branch to the issue.** Create it with
   `gh issue develop <n> -R <owner/repo> --name <branch>` (then fetch and
   check it out), which lists it under the issue's Development section; for a
   branch that already exists, put `Closes #<n>` (or `owner/repo#<n>` across
   repositories) in the pull request body, which links it the same way. A
   feature spanning modules has one issue per module it touches, each linked
   to its own branch and each on the project, per the next section.
5. **Move the issue on the board as the work moves.** `In Progress` when work
   starts, with the running `Development` iteration:
   `py -3 tools/issue_board.py move <owner/repo> <n> "In Progress"`. `Done`
   follows from the pull request closing it; `Impossible` and `Backlog` are
   the owner's call, or yours with the reason in a comment.
6. **Keep it maintained.** Comment when something material happens — a
   finding that changes the scope, a blocker, a question for the owner, a
   pull request opened — so the issue, not a session transcript, is where
   the state of the work can be read.

`gh` needs the `project` scope for steps 2 and 5 (`gh auth refresh -s
project`). Where there is no `gh` with that scope (a cloud session that
reaches GitHub only through an MCP server, which can file an issue but not
edit a user project), file the issue anyway and tell the owner, in your
report and in a comment on the issue, that it still has to be added to the
board. Never report an issue as filed and tracked while it is off the
project, and if an edit fails, say which fields are still unset rather than
reporting the issue as done.

Every submodule's own `AGENTS.md` repeats this rule in short, for an agent
working in a standalone clone; change those copies in the same feature when
this one changes.

## One Branch and One Pull Request per Module, per Feature

A feature gets exactly **one branch and one pull request in each module it
touches** — one in this hub, one in each submodule repository it changes, and
no more. Follow-on work for that feature (a fix a live gate found, a doc
correction, a verification result) is committed onto that same branch and
rides that same pull request; it never becomes a second branch or a second PR
for the same feature in the same module.

- **Before pushing, look for the feature's existing branch on the remote**
  (`git branch -r`, `gh pr list --state all`). If one exists and your branch
  contains it, fast-forward it (`git push origin HEAD:<that-branch>`) instead
  of pushing a sibling; if it has diverged, merge onto it rather than
  force-pushing.
- **A submodule's PR is opened in the submodule's own repository**, from its
  own branch, and the hub PR links it. The hub never bumps the gitlink in the
  same breath, and no agent bumps it by hand afterwards: once the submodule
  PR merges to its `main`, that repository's `notify-hub.yml` dispatches to
  the hub and `.github/workflows/submodule-dispatch.yml` opens and merges the
  `chore: bump <submodule> to <sha>` pull request itself. If no bump PR
  appears, look at that workflow's run rather than committing the pointer.
- **After opening pull requests in more than one module, print the merge
  order** as the last thing you report, with each PR's link:
  1. each submodule PR, in dependency order if one submodule consumes
     another;
  2. wait for `submodule-dispatch.yml`'s bump PR for each of them to land on
     hub `main`;
  3. the hub PR last. If its change needs the new pointer, update the hub
     branch from `main` before merging so its checks run against it.

  Merged the other way round, hub `main` carries code that calls into a
  submodule commit it does not yet point at.
- **Different features stay apart** even when they touch the same module:
  one feature per branch is what lets a single reviewer read, approve or
  revert each one on its own.

This is the rule that keeps concurrent sessions in `.claude/worktrees/` from
turning one feature into several overlapping PRs and a merge-conflict queue.

## Every Pull Request Gets `ai-review`, and Its Comments Are Fixed Before Merge

Whichever agent opens a pull request, in the hub or in a submodule's own
repository:

1. **Add the `ai-review` label when you open it** (`gh pr create --label
   ai-review`, or `gh pr edit <n> --add-label ai-review`). The label is what
   starts the AI review; a pull request without it gets no reviewer.
2. **Wait for the review, then fix what it found** on the same branch, per the
   rule above. Reply to each comment with what changed, or why nothing did.
   After fixing, request a re-review with a comment whose body **starts
   with** `@claude review`; the label does not re-run on later pushes. Post it
   as its own comment, apart from the fix summary: `ai-review.yml` checks
   `startsWith(comment.body, '@claude review')`, so a trigger anywhere but the
   start is skipped without a word (hub #402, 2026-10-03). Then confirm the
   run started (`gh run list --workflow ai-review.yml -L 1`).
3. **Do not merge, and do not report the pull request ready to merge, while
   the review has not posted or a comment of it is unaddressed** — nor while CI
   is red. Merging is still the owner's call, per pull request.

The review workflow (`.github/workflows/ai-review.yml`) exists in this hub and
in `ForgePact`, `HS-Offline-Tracker` and `hero-siege-item-editor`. The other
submodules have neither the workflow nor the
label. Before opening a pull request in one of them, check
(`gh api repos/<owner>/<repo>/contents/.github/workflows`), and if it is
missing, **offer the owner two options** rather than skipping the review
silently:

- **add the workflow** to that repository, copied from the nearest submodule
  that has one, with the label created (`gh label create ai-review`); it also
  needs the Claude GitHub App installed and the `CLAUDE_CODE_OAUTH_TOKEN`
  secret, which only the owner can provide; or
- **open a GitHub issue** in that repository to track adding it, on the Hero
  Siege Tools project board.

A pull request that edits `ai-review.yml` itself cannot be reviewed by it
(the action requires the workflow to match the default branch); say so in the
pull request instead of waiting for a review that will not come.

## YYToolkit Integration

When a prompt or task requires the use of `yytoolkit`, attempt to retrieve `yytoolkit` documentation and references from the `context7` MCP server if it is available.

**The modified YYToolkit's source of truth is [`third_party/yytoolkit/`](third_party/yytoolkit/README.md)**
— one pinned upstream commit (`upstream.json`) plus the patch series in
`patches/`, built by `tools/build_yytoolkit.py` — and not any submodule's
`yytoolkit-modified/` copy. A change to the distributed YYToolkit is a new
documented patch (`Why` / `Evidence` / `Fails-safe` / `Log-markers` /
`Upstream-status`), never an edited tree, and a binary is never built from a
tree that is not the pin plus that series: the DLL this toolkit distributed
through ForgePact v1.3.16 contains changes its notice never listed, from source
nobody kept, which is why nobody can say what is in it.
`tests/test_yytoolkit_patch_series.py` enforces the series' shape mechanically,
and `verify-dll` fails a binary that lacks a marker its patches declare.

**The modified `AurieCore.dll`'s source of truth is
[`third_party/aurie/`](third_party/aurie/README.md)**, under the same rules:
one pinned upstream commit (Aurie v2.0.2) plus a documented patch series, built
by `tools/build_aurie.py` (a second profile of the same build tool), never an
edited tree, and never a patch to the plugin-facing `shared.hpp`.
`ForgePact/aurie-modified/` holds only the notice and BUILD-INFO that ship
beside the DLL, not its source. `tests/test_aurie_patch_series.py` enforces the
series' shape; [ADR 0006](docs/adr/0006-modified-auriecore-is-a-patch-series-in-the-hub.md)
says why the hook-freeze fix took this form.

Story and evidence for the YYToolkit series: [docs/agents/yytoolkit-provenance.md](docs/agents/yytoolkit-provenance.md)

## HS Game SDK Usage

When developing, modifying, testing, or reverse-engineering game logic, hooks, drops, and items across any submodules:
- Use `hs-game-sdk` (`hs-game-sdk/`) as the central source of truth for GameMaker object indices, script names, room indices, sprite indices, sound indices, stat IDs, proc bundles, and runtime item/stat structs.
- In **C++** plugins (`ForgePact/plugin`, `HS-Offline-Tracker/aurie-producer`, `hs-stat-forge`), `#include <hs_game_sdk/hs_game_sdk.hpp>` and use strongly-typed definitions from namespace `HeroSiege` (such as `HeroSiege::Objects::GameObject`, `HeroSiege::Scripts::gml_Script_*`, `HeroSiege::Stats::StatId`, and `HeroSiege::YYTK`).
- In **Python** submodules (`ForgePact/src`, `hero-siege-item-editor`, `HSSaveEditor`, `HS-Offline-Launcher`), import models and constants from `hs_game_sdk` (e.g. `from hs_game_sdk import GameObject, GameScript, StatId, PROC_FAMILIES, ItemDefinitionStruct, ItemStatStruct`).
- In **TypeScript / Web** submodules (`HSCraftSim`, `HS-Offline-Tracker/src`), import from `@hero-siege/sdk`.
- Avoid declaring raw string literals or magic numbers for game scripts, asset indices, object types, and stat keys when equivalent constants exist in `hs-game-sdk`.
- If game updates shift asset or script indices, regenerate the SDK bindings using `tools/extract_and_generate_sdk.py`.

**Identify a thing by what it is, not by a field it happens to carry.** A C++
relic scanner once accepted any item with a level field and so misread an
ordinary item as a maxed relic (hub PR #3) — level-shaped fields are
everywhere in this game's structs, so use the documented positive signal
instead (rarity tier 16, the relic-specific `relicLevel` field,
`docs/RUNTIME_DATA_MODELS.md`) and read the value only from the fields
documented to hold it.

**Accept the kinds the runtime actually produces, and never let a kind check
decide whether the work happens at all.** A relic scan that rejected anything
but `VALUE_OBJECT` returned nothing for every player, because this runner
resolves the local player as `VALUE_REF` — a recurring bug class in this
codebase (also hit in `orbpickup` and upstream's Headhunter path), and the
reason kind checks now live in a named `IsInstanceHandle` predicate rather
than deciding whether the work happens at all. Prefer a log line that names
what a feature *did* ("holding back N") over one that names what it *is*,
since "reports itself ON while doing nothing" is this bug's expensive shape.

**A stub that cannot represent the failing input cannot catch the bug.** Nine
C++ SDK tests missed that dead scanner because the test double didn't define
the kind the real runtime returns at all. When a stub stands in for a runtime
surface, give it the values the real runtime returns, assert both bindings
agree on one shared fixture, and keep a negative control alongside so
widening what is accepted cannot quietly become accepting anything.

**When two language bindings answer the same question, test them against the
same fixture — and make the contract itself comparable.** A single flat
fixture still missed a divergence where C++ and Python each accepted fields
the other didn't, so the accepted fields, limits and container names are now
declared as enumerable constants in both bindings, and a test asserts the two
lists match field for field.

Story and evidence: [docs/agents/hs-game-sdk-usage.md](docs/agents/hs-game-sdk-usage.md)

Where the two genuinely cannot match - C++ reads named variables off a live
`CInstance` and cannot enumerate a struct's keys, Python walks a whole decoded
save tree - say so in the docs and scope the parity claim to what is actually
shared. Do not claim parity you have not tested.
