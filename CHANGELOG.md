# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.17.3] - 2026-12-22

### Fixed

- **`session:account-switch` copies the sidebar sections of newer app versions and accepts cleared sessions**
  (`session` Claude Code 1.5.2). The app now keeps the sidebar's sections in `dframe-code-sections` and the order of
  its projects in `code-projects-order.<account>`. The switch only knew the older `dframe-group-scopes`, so the target
  kept its own sections and the source's were left behind without a warning. All three are now copied, checked, rolled
  back and restored together. A session that was cleared and not used since has no current conversation, and its
  record stopped every preview with "has neither a conversation nor transcriptUnavailable". It is now copied as it is
  and listed under `cleared`. A record with no trace of a conversation still stops the switch.

## [1.17.2] - 2026-11-13

### Fixed

- **`worktree:create` repairs a submodule whose linked worktrees all point at its git directory** (`worktree`
  Claude Code 1.2.1, Codex 1.1.1). A submodule's checkout keeps its location in `core.worktree` in the shared git
  config. Linked worktrees ignore it only while per-worktree config is off. Once any tool switches that on (every
  `git config --worktree …` does), the shared value applies to every linked worktree, and each one shows every
  tracked file as deleted. Before adding a worktree, `create` now moves the value into the main checkout's own
  `config.worktree` and says so, which repairs the existing worktrees too. After adding one, it checks that the new
  worktree resolves to itself, and removes the worktree and its branch again if it doesn't. `cleanup` reads the moved
  value as well, so it still names the submodule's checkout.

## [1.17.1] - 2026-11-13

### Fixed

- **`session:account-switch` now recognises the running Claude desktop app** (`session` Claude Code 1.5.1). The
  check that refuses to switch while the app is open used `pgrep -x Claude`, which doesn't match the app on macOS.
  It reported the app as closed even while it was running, so `apply` and `restore` could have run with the app
  open. The app is now recognised by its executable path, `/Claude.app/Contents/MacOS/Claude`, and Claude Code's own
  `claude.app` processes don't count.

## [1.17.0] - 2026-11-13

### Added

- **`session:account-switch <email address>`** (`session` Claude Code 1.5.0; Claude Code only, the Codex package is
  unchanged). It mirrors the whole Claude desktop sidebar onto another account on the same Mac: every session with
  its title, sub-session nesting, sidebar groups, pins, archived state and settings, plus the scheduled tasks.
  Conversations, memory and `CLAUDE.md` are already shared between accounts.
  - The target account's email address is mandatory. An email address seen for the first time is matched once
    against the list of unlabelled accounts, then remembered in `~/claude/account-switch/accounts.json`.
  - The signed-in account is accepted only when the app's cached account agrees with live evidence (this session's
    own record, freshly written). Otherwise the user confirms it.
  - In the app it only previews and arms. The switch itself runs from Terminal with the app closed:
    - it backs up both accounts' sessions, the app's settings, `CLAUDE.md`, the scheduled task instructions and a
      copy-on-write clone of `~/.claude/projects`;
    - it builds the new sidebar on the side and swaps it in;
    - it writes the sidebar groups;
    - it checks the result and reopens the app.

    A journal makes every step recoverable: any failure rolls back, and an interrupted run is finished or undone on
    the next one.
  - Copied sessions drop their Remote Control and connector state; the app rebuilds connectors for the new account
    when a session starts. Queued input in the target is quarantined in the backup.
  - `restore` puts back only the switched-to account's sessions and groups, through the same transaction. It never
    overwrites shared files and copies back only missing ones. The newest three complete backups are kept.
- `tests/test_account_switch.py` covers discovery, preview, apply, a simulated kill at every step, restore,
  retention and locking. The package contract test now allows deliberate Claude-only skills.

## [1.16.0] - 2026-10-29

### Added

- **A hand-over note for every session** (`session` Claude Code 1.4.0, Codex 1.3.0). Each one lives at
  `docs/progress/notes/<main-session>/<session-name>.md` and holds the session's working memory, in a form another
  account can read: what it knows that isn't in its plan or in git, its decisions and why, the gotchas it found, what
  failed, what it's waiting on, and its exact next step.
  - `session:progress-save` asks every sub-session to bring its note up to date before saving. It writes the main
    session's own note, which holds the coordination knowledge, and reports any note that wasn't updated.
  - `session:progress-resume` tells every reopened or recreated session to read its note first and keep it current.
  - In Codex, the save asks the user to have each task update its note.
  - Both templates list the notes.

## [1.15.0] - 2026-10-29

### Changed

- **One progress file per main session** (`session` Claude Code 1.3.0, Codex 1.2.0).
  - `session:progress-save` writes the main session's own `docs/progress/<main-session>.md`. The file name comes from
    the sidebar title in lower case, with hyphens, so "Core: Scrape" becomes `core-scrape.md`.
  - It finds an existing file by the session's identifier, so renaming a session doesn't create a second file. It
    never adopts another main session's file because that file is the only one.
  - The session registry records each session's exact sidebar title, sidebar group, pin, model, effort, permission
    mode, working folder, worktree and branch.
  - `session:progress-resume` recreates the sessions with those exact titles and settings, and puts them back in their
    groups and pins. On the account that owns them, it restores any title, group or pin that has drifted.
  - The Codex variants record titles and settings where Codex exposes them, and keep the Claude sidebar details for a
    return to Claude.

### Added

- **`session:progress-save --all`** saves every main session that has a progress file. In Claude Code, it asks each
  main session, by its recorded identifier, to save itself, and reports any it couldn't reach. In Codex, it saves its
  own file and lists the others to save from their own main sessions.

## [1.14.0] - 2026-10-29

### Added

- **`session:progress-save` and `session:progress-resume`** (`session` Claude Code 1.2.0, Codex 1.1.0). They save and
  resume orchestrated work: an orchestrating session and the sub-sessions it started, each on its own branch and
  worktree. The state lives in `docs/progress/<workstream>.md`, committed and pushed. Its session registry records
  each session's role, worktree and branch, with one column of identifiers per host and account. Save brings the
  sub-sessions to a clean point, checks git, rewrites the file, then commits and pushes it. Resume checks the file
  against git, then works one of two ways:
  - on the account that owns the recorded sessions, it reopens them and catches each one up;
  - on any other account, it recreates the orchestrator and every sub-session from their resume briefs.

  The Codex variant has no desktop session tools. It verifies from git, then delegates or prints each brief as a
  ready-to-paste task. Both bundle the same templates, for a project's `docs/progress/README.md` and for a workstream
  file.

## [1.13.1] - 2026-10-08

### Fixed

- **`claude plugin validate --strict ./gitgraph` passes again** (`gitgraph` Claude Code 1.5.1; the
  Codex package is unchanged at 1.4.0). The validator rejected the hooks module because it passed
  `$` to `read` and `update` imported from `claude-code`, and it follows `$` only into functions
  declared in the same file. The token that pages carry for "add to prompt" is now read and written
  through the session state directly: read with `$.state.get` and, when none exists yet, written
  with `$.state.set` guarded by the version just read, so two runs at once still settle on one
  token. Behaviour is unchanged: the state key is the same, so pages opened before the update keep
  working.

## [1.13.0] - 2026-10-08

### Added

- **`gitgraph` shows uncommitted changes** (Claude Code 1.5.0, Codex 1.4.0). Every worktree of the
  repository with uncommitted work (the folder you ran it from, linked worktrees, detached ones)
  gets a row of its own, placed directly above the commit that folder is on and joined to it by a
  dashed line, with a summary such as "2 staged · 3 not staged · 1 new". An Uncommitted section in
  the sidebar lists those folders. A row's details show its folder, branch and commit; its Changes
  tab reads the folder live and labels each file staged, not staged, both, new or conflicted,
  keeping the staged and not staged parts of its diff apart, so a staged change edited back to its
  committed content stays visible. Find, branch focus and Refresh treat the rows like commits: a
  refreshed row keeps its selection, and when a folder's work is committed the selection moves to
  the new commit. Commit counts stay counts of commits. On a superproject's page a submodule counts
  only when its recorded commit has moved; edits inside it show on the submodule's own page.

### Changed

- The helper and page revision is now `gitgraph-server-7`, and the recorded fingerprint of the
  page's code also covers the functions that shape the page's data.

### Fixed

- A submodule's main checkout is found when per-worktree configuration keeps its location in
  `config.worktree`.
- The shared diff reader keeps one entry per conflicted file.
- The refresh browser test waits for its restore to finish before clicking, which removes a race it
  had occasionally lost.

### Security

- Reading a working folder switches off every filter driver the repository configures (clean,
  smudge and process filters, which Git LFS uses), since the existing guards did not stop them, and
  takes no optional locks, so it never rewrites a worktree's index while someone works in it. New
  files are read directly, not through git. The security test covers these filters, required ones
  included, and fails without the protection.

## [1.12.0] - 2026-10-05

### Added

- **`gitgraph` Refresh button** (Claude Code 1.4.0, Codex 1.3.0). The page's header has a Refresh
  button whenever the helper serves it: the helper rebuilds the page from the repository's current
  history, with the details of the last `/gitgraph` run (so add-to-prompt keeps going to the latest
  session), and the page reloads with what was in view: the selected commit with its details, tab
  and file, find (mode, text, picked file and position), the picked branch, remote or tag, the
  sidebar, and the scroll position (the very top stays at the top, so new commits show). No model
  turn, in either host. An open page pings the helper every five minutes, so it no longer stops
  under an open page.

### Changed

- The helper (now `gitgraph-server-6`) answers only its own pages: every request must name
  `127.0.0.1` or `localhost` on its port as its host, POSTs (refresh and add-to-prompt) must come
  from a page it served, and `/quit` refuses requests from other sites. Before, any website could
  fill the add-to-prompt queue, read a page with its session token through a rebinding name, or stop
  the helper.
- Every `git` call runs with `--no-textconv`, `--no-ext-diff`, `core.fsmonitor=false` and no
  `diff.external`, so a repository's own configuration cannot make the helper run a program; this
  matters in Codex, whose helper runs outside the sandbox.
- The helper's version is now also the page's revision, and a test records a fingerprint of the
  page's code under it, so a helper never rebuilds a page with older page code, and `ensure`
  replaces an older helper. Builds and refreshes of one page take a lock shared across processes,
  and every file is written through a temporary file of its own.

## [1.11.0] - 2026-10-04

### Added

- **`gitgraph` file suggestions** (Claude Code 1.3.0, Codex 1.2.0). In Files mode, a list of the
  matching file paths, written out in full, opens under the find box as you type: newest first, with
  how many commits changed each, and "not in HEAD" for files since deleted or renamed. Picking one
  (click, or the arrow keys and Enter) keeps only the commits that changed exactly that file, on
  either side of a rename; typing again goes back to matching by text, and Escape closes the list.

### Fixed

- File search reads file names exactly as they are: names with quotes, backslashes, tabs or new
  lines were quoted by git and so never matched. It also leaves out the stash, as the page does.
- A file search answer that arrives late no longer undoes what you did since: clearing the box,
  switching mode, closing the list or picking a file.
- Requests arriving together on an expired cache now share one read of the history instead of each
  reading it (the helper, now `gitgraph-server-5`, locks the cache per repository).

## [1.10.0] - 2026-10-04

### Changed

- **`gitgraph` find keeps the whole history in view** (Claude Code 1.2.0, Codex 1.1.0). Instead of
  replacing the graph with a list of matches, find keeps every commit in place: matches stay at
  full strength and the rest fade back, the same way a branch picked in the sidebar does, and the
  two combine. Files mode shows the matching paths on each matching row. Enter and the arrow keys
  step from match to match; clicking a faded commit still opens its details.

## [1.9.0] - 2026-10-03

### Added

- **`gitgraph` for Codex (1.0.0).** The `gitgraph:gitgraph` skill builds the same history page for
  the repository or a submodule and opens it in the default browser, or in Codex's in-app browser
  when asked. It runs its own helper on `127.0.0.1:47322` with pages in `/tmp/gitgraph`, asking to
  run the two steps Codex's sandbox refuses (listening on a port, opening a browser) outside it;
  declined, the page opens from disk. Add-to-prompt stays a Claude Code feature.

### Changed

- **`gitgraph` 1.1.0 for Claude Code builds the page with a shared Python runtime**
  (`gitgraph/runtime/gitgraph.py`), the one the Codex skill runs, so the two cannot drift apart.
  `/gitgraph` now needs Python 3 to build the page and says so when `python3` is missing. The page
  data is unchanged: it was checked byte for byte against the previous TypeScript builder on three
  repositories.
- The page switches on its Changes tab and find by file only when the helper that serves it
  answers, and offers add-to-prompt only when, in addition, it was built by a Claude Code session.
  A page opened from disk shows the history and copying alone.
- The helper (now `gitgraph-server-4`) starts fully detached and records its process id beside the
  pages; an older helper still running is replaced on the next `/gitgraph`.
- `scripts/sync-gitgraph.py` regenerates the Claude plugin's `hooks/runtime.ts` and the Codex
  package's copy from the runtime, with `--check` for drift. The contract tests now cover Codex
  packages built from a Claude function-hooks plugin, and new runtime tests cover parsing, lanes,
  refs, the stash exclusion, the 20,000-commit cap, the helper from a fresh folder, and the page's
  four modes in headless Chrome.

## [1.8.0] - 2026-10-03

### Added

- **`gitgraph` plugin (Claude Code only).** `/gitgraph` opens the whole commit history of the
  repository, or of a submodule (`/gitgraph flow`), as a page in your browser; `-i` (`--internal`)
  opens it in the Claude desktop app's built-in browser instead. The page shows every commit in one
  scroll with a colour per line of development, and a sidebar of branches, remotes, and tags as
  folder trees: clicking one jumps to it and dims everything outside its history, right-clicking
  copies its full name or adds it to the prompt. Find lists matching commits by subject, author,
  hash, or ref, or (Files mode) the commits that changed a file whose path contains the text. A
  details drawer shows the full message, people, dates, refs, and change counts, and a Changes tab
  with each changed file's diff, one card per changed section; the arrow keys move through commits.
  Messages copy as text or as Markdown that pastes into Slack as a code block. Dark by default,
  with a light mode switch.
- `gitgraph` is the repository's first function-hooks plugin: Claude Code's plugin engine runs its
  TypeScript module, and a small Python helper on `127.0.0.1:47321` serves pages, reads diffs and
  file matches with `git`, and passes add-to-prompt requests to the session that opened the page.
  A Codex version is planned; until then a contract test lists `gitgraph` as the one Claude-only
  plugin and checks its package is self-contained.

## [1.7.0] - 2026-09-25

### Added

- Every command now also answers to its bare name while no other command claims it:
  `/scrutinise`, `/plan-review`, `/good-morning`, `/call-it-a-day`, `/deprecate`,
  `/publish`, `/interrogate`, `/query-analysis`, `/purge`, `/create`, `/list`, and
  `/remove`, alongside the existing `/plan-verify`, `/cleanup`, and `/explain`. Claude
  Code's built-in `/init` keeps its bare name, so the worktree plugin's init command
  stays reachable only as `/worktree:init`.

### Changed

- **Every Claude Code command moved from `commands/*.md` to `skills/<name>/SKILL.md`**,
  so all nine Claude packages now share one layout. Command text is unchanged apart from
  a name line added to the frontmatter and two argument hints (on the dead-code and
  release plugins) that now say "for example" instead of the abbreviation "e.g."
- A contract test now requires the skills layout: no Claude package may ship a
  `commands` directory. Claude manifests were bumped so installations pick up the move:
  review and worktree to `1.2.0`; session, repo, release, requirements, db, and
  dead-code to `1.1.0`. Codex packages are unchanged.

## [1.6.1] - 2026-09-25

### Fixed

- **`explain` no longer invents small facts.** When run through the real Claude Code plugin, the
  1.6.0 skill occasionally stated things its source did not say — for example what a refused person
  sees on screen, a reason for a rename, or a currency — paraphrased old code names instead of
  quoting them, and placed remarks about the source before its summary. Both skills (Claude Code and
  Codex carry identical writing rules) now require every factual statement to be something the source
  actually states, call out the kinds of guesses that slip in most often, and move anything unsettled
  to a "what is still open" section. They now show an unfaithful example beside a correct one, forbid
  quoting or paraphrasing code names, require that any name given to a person in an example appear
  nowhere in the source, put the summary first and remarks about the source last, forbid anything
  appearing after a length-limited explanation, and require re-reading fact by fact against the
  source before finishing. The explain plugin is now version `1.1.1` on both hosts.
- The acceptance record now also includes runs of the released 1.6.0 skill through the installed
  plugin and of the corrected skill, with full outputs recorded in
  `tests/acceptance/explain-outputs-2026-09-25.md`.

## [1.6.0] - 2026-09-25

### Changed

- **`explain` now writes for its reader instead of at them.** Both skills (Claude Code and Codex,
  identical writing rules) start by naming who the explanation is for, then judge every sentence
  against that person. The closing list of terms is gone entirely — an unclear word must now be
  replaced with an everyday one, or explained right where it stands, in brackets or a short clause,
  never deferred to a glossary. The rules also name the words that leak into explanations most often,
  with plain replacements, including everyday words that quietly carry a technical meaning ("request",
  "call", "run", "build", "job", "check"). File paths, commands, and other identifiers stay out of the
  explanation. Every change a person could actually notice must now carry a worked scene — a named
  person, a moment, an outcome — and that scene may add nothing the source artefact does not say; a
  change nobody would notice must say so plainly rather than being given an invented scene. The rules
  now show one complete worked example end to end, and close with a re-read pass that checks a draft
  against each of these rules before it is sent. Length limits no longer come at the example's expense.
  The explain plugin moves to `1.1.0` on both hosts. Acceptance checks were tightened first, and
  baseline and revised outputs from the same three fixtures are kept in
  `tests/acceptance/explain-outputs-2026-09-25.md`.

## [1.5.0] - 2026-09-19

### Added

- **`worktree:cleanup`** — a fifth entry point on the worktree plugin that tidies up the
  calling session's own worktrees and branches (merged, abandoned or never used) across
  the repository and every initialised submodule, while keeping what the session is
  still working on. The engine now records provenance markers at creation time (session,
  path, creation time, start commit) stored beside the existing base marker, derived from
  whatever identity the host exposes to shell commands (`--session`, `WORKTREE_SESSION`,
  `CLAUDE_CODE_SESSION_ID`, `CODEX_SESSION_ID`, `CODEX_THREAD_ID`) — so both hosts work
  with zero configuration. `cleanup` reports only this session's candidates with
  supporting facts and a safety verdict; with `--apply` it removes exactly the
  identifiers it is given, each re-checked against live git state immediately before
  removal (clean, contained in the recorded base, not locked, not the current directory,
  base still present), deletes branches at the verified tip using `git update-ref -d`,
  never prunes globally, and refuses to run at all without a session identity — so it can
  never touch another session's work. Claude Code: `/worktree:cleanup`, also aliased
  `/cleanup`; user-invocable only (not for the agent to run on its own initiative).
  Codex: `worktree:cleanup`. Covered by harness test cases (337 assertions), a package
  test run against an installed copy of the plugin, acceptance scenarios, and an
  execution record kept in `tests/acceptance/cleanup.md`.

### Changed

- Worktree plugin manifests bumped to `1.1.0` on both hosts; `create` now accepts
  `--session` and reports the recorded session; `list --json` gains `session`,
  `recordedPath` and `createdAt` fields; `remove --delete-branch` now clears all
  provenance markers; a shared retry mechanism now covers lock contention for creation,
  removal and branch deletion (previously creation only).

## [1.4.0] - 2026-09-17

### Added

- **`review:plan-verify`** — a third entry point on the review plugin that verifies a plan
  has been fully and correctly implemented. It maps the workspace first (main checkout,
  linked worktrees, superproject, submodules and their worktrees) and resolves where the
  plan and the implementation live rather than assuming the current directory, turns the
  plan into a numbered checklist of every promise, and runs three reviewers in parallel: a
  coverage verifier, the scrutiniser with test-adequacy ownership, and a verification
  runner that executes only the project's own designated checks under its test
  configuration. The synthesis (`ultrathink` on Claude Code) produces a computable verdict
  with a coverage line, reporting a plain-language summary first, then the technical
  report. Read-only. Named `plan-verify` rather than `verify` because Claude Code ships a
  built-in skill named `verify` that owns the bare name. Claude Code: `/review:plan-verify`,
  also reachable as the bare `/plan-verify`; user-invocable only. Codex:
  `review:plan-verify`. Acceptance scenarios and the print-mode execution record are in
  `tests/acceptance/plan-verify.md`.

### Changed

- Review plugin manifests bumped to `1.1.0` on both hosts; the review plugin's
  descriptions and its README now use namespaced command names throughout.
- The `scrutinise` argument hint no longer uses an abbreviation.

## [1.3.0] - 2026-09-15

### Added

- **`explain` plugin** — one read-only skill that turns the previous outcome, or a named
  subject, into a plain-language explanation for a non-technical reader: what changed,
  what it fixes, and what they will notice, with concrete examples. Claude Code:
  `/explain:explain`, also reachable as the bare `/explain`; user-invocable only, with no
  automatic invocation by the model. Codex: `explain:explain`. Initial native package
  version is `1.0.0`. Acceptance scenarios and the execution record are in
  `tests/acceptance/explain.md`.

### Changed

- Contract tests now accept the `skills/` layout for Claude Code packages, and fail
  cleanly when a Codex manifest is missing.
- Hard-coded plugin counts were removed from the README, the packaging script's help
  text, and a test name, so they no longer need updating each time a plugin is added.

## [1.2.0] - 2026-09-05

### Added

- **Native Codex support for all eight plugins** — 13 skills covering review, session handoffs,
  repository deprecation, releases, requirements, query analysis, dead-code cleanup and worktrees.
- Codex marketplace `sebastiansulinski-codex` in `.agents/plugins/marketplace.json`, with
  self-contained native packages under `plugins/`. Initial native package versions are `1.0.0`.
- Codex-specific instruction discovery, input handling, delegation and package-relative resources.
  The three specialist agent procedures are preserved as bundled references.
- Package contract tests, installed-copy worktree tests, independent workflow acceptance records,
  and deterministic per-plugin release ZIP generation.
- Worktree runtime synchronization and equality verification, preserving the existing shell engine.

### Changed

- Installation and update documentation now covers both Claude Code and Codex, including migration
  from legacy Claude imports in Codex. Existing Claude plugin paths and behaviour are unchanged.

## [1.1.0] - 2026-06-11

### Added

- **`worktree` plugin** — isolated git worktrees for parallel agents, on plain repositories and submodules:
  - `/worktree:create` — creates a worktree on its own branch (base resolved local-then-remote: `develop` → `origin/HEAD` → `main` → `master`), bootstraps it (`.env` copy, `composer install`, optional `npm ci`, optional post-setup hook), and never touches the main checkout. For submodules the destination defaults to a sibling of the superproject.
  - `/worktree:remove` — removes a worktree resolved from git's own metadata; refuses dirty worktrees without `--force`, refuses worktrees the tool did not create without `--unmanaged`, and judges `--delete-branch` merged-ness against the base recorded at create time, never the main checkout's HEAD.
  - `/worktree:list` — branch, dirty state, created-by-tool marker, and merge status per worktree.
  - `/worktree:init` — guided per-project `.worktree.json` written through the validating `config --write` script surface.
  - Ships `scripts/worktree.sh` (the deterministic core, usable by any tool that can run a shell command) and a fixture-based test harness (`tests/run.sh`, 138 assertions, plain-repository and superproject-plus-submodule fixtures, no network).

## [1.0.0] - 2026-05-22

### Added

- **`review` plugin** — two commands for critical code and plan review:
  - `/review:scrutinise` — deep forensic review of recent work; surfaces bugs, design flaws, anti-patterns, missing tests, and edge cases.
  - `/review:plan-review` — multi-agent grounded review of a plan file, combining a scrutiniser, architect, and fact-verifier pass synthesised with an ultrathink step.
  - Ships the `scrutiniser` subagent, which can also be invoked directly via `subagent_type:`.
- **`session` plugin** — two commands for session lifecycle management:
  - `/session:good-morning` — resumes work from the previous session by loading memory, lessons, config, and the project prompt, then proposing next steps.
  - `/session:call-it-a-day` — end-of-session capture that records state so the next session resumes with no context loss.
- **`repo` plugin** — one command for repository lifecycle:
  - `/repo:deprecate` — fully deprecates and archives a repository, including notices, branch protection, and GitHub archival.
- **`release` plugin** — one command for the full release workflow:
  - `/release:publish` — runs the complete changelog update, git tag creation, and GitHub release publication in strict order.
  - Ships the `manager` subagent, which can also be invoked directly via `subagent_type:`.
- **`requirements` plugin** — one command for pre-implementation requirements gathering:
  - `/requirements:interrogate` — exhaustively interrogates project requirements through structured questioning; never writes code.
- **`db` plugin** — one command for database performance analysis:
  - `/db:query-analysis` — read-only audit of Eloquent and query-builder usage in a repository, identifying queries with measurable potential for performance or memory improvement; writes findings to `docs/analysis/`.
- **`dead-code` plugin** — one command for codebase hygiene:
  - `/dead-code:purge` — finds and safely removes dead code and unused dependencies; only proceeds after explicit approval.
  - Ships the `purger` subagent, which can also be invoked directly via `subagent_type:`.
- Marketplace manifest (`.claude-plugin/marketplace.json`) registering all 7 plugins under the `sebastiansulinski` namespace, installable via `/plugin marketplace add sebastiansulinski/claude-plugins`.
