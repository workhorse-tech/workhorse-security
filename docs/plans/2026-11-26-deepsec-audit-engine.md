# Plan: deepsec as the audit engine, with a smaller standard

- **Date:** 2026-11-26
- **Owner:** Ryan Griffin
- **Status:** revision 6 of this plan, for the owner's decision. Four independent review rounds are integrated (section 28). Six decisions were made on 30 November (section 26.1). The engine behaviours of sections 12.3 to 15.3 have been run against deepsec 2.3.16 (work item E0), and the plan is corrected where they differed. Not ratified: that waits for the trial's second pass. Nothing in it is implemented in the pack. It amends the security scanning standard (draft v5, `docs/plans/2026-11-11-security-scanning-standard.md`). In this document "v5" always means that standard. Until Ryan ratifies this plan, v5 stays the plan of record and no bead is created, changed or closed from this document.
- **Scope:** the deep audit (v5 section 6), the record and the loop (v5 section 8), and the parts of v5 that are not written yet. The deterministic gate (v5 section 5.2) and the flywheel process (Layer 0) are kept as they are.

## 1. Summary

The pack keeps what works today: `whs gate`, the three pinned scanners (gitleaks, zizmor, Semgrep with InStrand's rules), the canaries, the repository config with its data paths and exceptions, and `whs audit prepare`.

The deep audit changes engine. Today a coordinating agent session follows a skill that wraps Cloudflare's audit process, and budget, the record and beads are handled by hand. This plan replaces that with deepsec (Vercel Labs, Apache-2.0), a command-line scanner that keeps its own state, resumes, and runs without prompts. One new command, `whs audit run`, runs the whole audit: the prepared copy with the deterministic checks, deepsec's scan, review and re-check, the findings, bead proposals and a short report.

deepsec is extended through its own extension points only: a matcher plugin and prompt text that the pack supplies. The pack adds what deepsec lacks for InStrand's stacks: file selection for Postgres and Supabase, and the current definition of each database function as a file the engine can review. The pack does not define an engine interface of its own.

Model findings never stop a change. Deterministic checks gate, as now.

The unwritten parts of v5 shrink. Of the 62 open task beads, this plan keeps 21, rewrites 18, retires 16 and leaves 7 open but outside its scope (section 24).

The plan depends on a trial whose decision rule is stated in section 22 before the results are known.

## 2. Why change

### 2.1 What the first audits showed

From the handoff of 11 November and the first audits:

- The deep audit is a set of instructions that a coordinating session follows. An approval prompt in one subagent stopped a coordinator for hours. An unattended run needs a watcher (bead `whs-m6y.3.29`).
- Publishing the record, computing the budget from the ledger and creating beads were done by the coordinating agent by hand. Helper scripts written during the first audits live outside the pack.
- With no sandbox for target code, most records ended as `needs_validation`.
- Of v5's six rollout waves, wave 0 is written. The other five are 62 open task beads. Five directories in the pack (`posture/`, `adapters/`, `record/`, `probes/`, `estate/`) hold a README and no code.

### 2.2 What deepsec is

Facts from deepsec's documentation and source (section 5 gives the references):

- An open-source scanner, Apache-2.0, published by Vercel Labs, first released in April 2026, npm package `deepsec`, version 2.3.16 on 26 November 2026.
- Pipeline: `scan` runs regular-expression matchers over the tree and records each file that a matcher flags. `process` gives flagged files to a coding agent in batches of five by default; the agent reads the file, follows the code around it and writes findings. `revalidate` re-checks findings and gives each a verdict: `true-positive`, `false-positive`, `fixed`, `uncertain` or `duplicate`. `export` writes findings as JSON or as a directory of Markdown files.
- State is one JSON file per flagged file under `data/<project>/files/`, with the findings and an append-only history of every investigation, including the estimated cost and token use. A run that stops is continued by running the same command again.
- Agent backends: Codex, Claude (through the Claude Agent SDK) and Pi. Model access: Vercel AI Gateway (the default), a direct OpenAI or Anthropic key, a custom HTTPS provider, or the logged-in `claude` or `codex` command on the machine (`--model-auth local`).
- A pull request mode (`process --diff <ref>`) reviews only changed files.
- Extension points: plugins that add matchers and agent backends, and per-project prompt text.

### 2.3 What deepsec does not do

| Gap | Evidence | What covers it in this plan |
|---|---|---|
| It reviews a file only when a matcher flags it, and no built-in matcher reads `.sql` | Source: the scanner writes a file record only when a matcher returns a match; no matcher's file patterns include `.sql`; SQL is absent from its language list, so its low-coverage warning cannot fire for SQL | The pack's plugin (section 13) and the schema index (section 9) |
| No prompt text for Supabase, Postgres row-level security, Convex or TanStack. For Better Auth, one built-in matcher flags files that import it, and there is no prompt text | Source: the matchers and the prompts | The pack's fragments, passed as prompt text (section 13.3) |
| It does not review a file again when the file changes | Source: a rescan stores the new hash and leaves the file's status | The review list (section 14.2) |
| Secrets in git history | It reads the tree only | gitleaks over every commit, as now |
| Dedicated analysis of GitHub Actions | One matcher | zizmor, as now |
| A merge check that does not rest on a model | `process --diff` exits 1 on any new model finding | `whs gate`, as now. The pull request review job in section 20 never decides a merge |
| A copy of the code with data files left out | `ignorePaths` filters the scan. The agent reads its working directory freely and, in an observed run, read files under an ignored path | `whs audit prepare` gives the agent a copy that does not contain the data paths |
| Cost and time caps on `process` and `revalidate` | The caps exist on `init` and `setup` only, and those two commands require a Vercel project link | `whs audit run` runs the engine in slices and stops at the cap (section 14.3) |
| Findings into a work tracker | A notifier plugin slot is declared, and no command calls it | Bead proposals from the engine's records (section 15) |
| Deployed state | It reads source | Optional: a schema dump supplied by the owner (section 9.2) |

Section 21.1 lists the upstream change that would remove each workaround the pack carries.

### 2.4 What this plan proposes

Use deepsec as the audit engine and keep the pack small around it. The pack's job becomes: decide what the engine may read, add the knowledge deepsec lacks for InStrand's stacks, run the deterministic checks, bound the spend, and turn findings into beads and a short report.

Cloudflare's audit skill and the jsm `security-audit-for-saas` skill stay usable by an operator on the same prepared copy when a second opinion is wanted. The pack does no further integration work for either.

## 3. Goals and non-goals

Goals:

1. One command runs the full audit of a repository and can be called from an agent in a terminal, an agent in an app that has a shell, CI, or a program that starts it as a subprocess. With a logged-in `claude` or `codex` it needs no key; elsewhere it takes an API key from the environment.
2. The engine is deepsec, extended only through its plugin and configuration. A person can run deepsec's read-only commands (`status`, `report`, `export`) by hand against the same state.
3. The data boundary is stated exactly. The engine's working directory does not contain the data paths, so the scan and the agent's ordinary reads cannot reach them. The one exception is the code of a database function whose latest definition is in a data-path file: that one statement is written into the copy as an object file, unless the project switches this off (section 9.4, decision N12). The agent has a shell, so on a machine where the original checkout is readable the boundary also depends on the agent staying in its directory. `whs` tests whether the checkout is readable before the first engine step, records the answer in the run file, and refuses a customer-tier project when it is (section 18.2).
4. Database authorisation logic (functions, grants, policies) is reviewed, because in InStrand's Supabase stacks a browser reaches the database directly.
5. A run is bounded by a cost cap and a time cap, stops cleanly at either, and reports what it finished.
6. Findings reach beads without hand work, keyed so a second run does not create duplicates.
7. A change of engine version, model, matcher or prompt text is checked against known defects before it is used on a real repository.
8. Replacing the engine later costs a config, a findings reader and the matchers, and nothing else (section 21).

Non-goals:

- Writing an audit engine, an audit method or a generic interface over several engines.
- SARIF for model findings, a merged record across tools, or an importer for it.
- deepsec's Vercel features: AI Gateway, Sandbox, the project link.
- A hosted service, a dashboard page, or a stream of events. A program reads the exit code and two JSON files.
- Posture baselines for every platform, an advisory reader, an estate inventory, ringed rollout, a private overlay and held-out canaries. Section 23 says what replaces each or what is lost.

## 4. Terms

| Term | Meaning |
|---|---|
| Pack | This repository: the `whs` command, the checks, the canaries, the fragments and, after this plan, the deepsec plugin and the fixture |
| Engine | deepsec at the version the pack pins |
| Workspace | A private directory with one `whs-workspace.json`, deepsec's `data/` and the run directories for the repositories of one owner. deepsec's documentation uses the same word for the directory that holds its config |
| Project | One repository listed in a workspace. deepsec's word |
| Copy | What the engine reads: one commit copied out of git by the pack, without the data paths. v5 calls it the surface |
| Data paths | Files a repository config lists as never going to a provider. v5's term |
| Matcher | deepsec's unit of file selection: a slug, file patterns and a function that returns matches |
| Finding | One reported problem. Deterministic checks write SARIF, which the pack reads into its findings shape (`lib/findings.mjs`). The engine writes its own file records, which the pack reads into the same shape |
| Fixture | A small synthetic project in the pack with known defects, used to test the engine with the plugin |
| Tracker | A directory with `.beads/`, where bead proposals are applied |

## 5. Facts this plan rests on

### 5.1 Read from deepsec's source and documentation

Source: `github.com/vercel-labs/deepsec` at commit `895e0bc` (23 November 2026). Documentation: `deepsec.sh/docs`, read on 24 November 2026. The items were checked by two independent reviewers on 26 November. Where the documentation and the source disagree, the item says so and the plan follows the source.

1. Commands: `init`, `setup`, `init-project`, `scan`, `process`, `revalidate`, `enrich`, `triage`, `status`, `export`, `report`, `metrics`, `sandbox`, `sandbox-all` (`packages/deepsec/src/cli.ts`).
2. The scanner globs each matcher's `filePatterns` under the project root and writes a file record only when a matcher returns at least one match. On a rescan it adds matches to an existing record and removes none. A fixed ignore list (`IGNORE_DIRS` in `packages/scanner/src/index.ts`) hides these from every matcher: `**/node_modules/**`, `**/.git/**`, `**/.deepsec/data/**`, `**/dist/**`, `**/build/**`, `**/target/**`, `**/.next/**`, `**/coverage/**`, `**/.turbo/**`, `**/__tests__/**`, `**/*.test.{ts,tsx,js,jsx}`, `**/*.spec.{ts,tsx,js,jsx}`, `**/test/**`, `**/tests/**`, `**/fixtures/**`, `**/testserver/**`, `**/*.d.ts`, `**/jest-setup.*`, `**/*.mdx`, `**/*.md`, `**/content/docs/**` and `**/content/docs-wip/**`. The glob call sets no option for dot files, so `*` and `**` do not match a name that starts with a dot unless the pattern names it.
3. A matcher is an object with `slug`, `description`, `noiseTier` (`precise`, `normal` or `noisy`), `filePatterns`, optional `requires` and `examples`, and `match(content, filePath)` that returns a list of `{ vulnSlug, lineNumbers, snippet, matchedPattern }` (`packages/core/src/plugin.ts`, `packages/core/src/types.ts`).
4. `process` reviews files whose status is `pending` or `error`, ordered by noise tier (`precise` first), then by `priorityPaths`, then by number of matches (`packages/processor/src/index.ts`). `--limit` cuts that ordered list. The files a call takes are then grouped into batches by directory (item 22), so inside one call a lower-tier file is reviewed with its directory, ahead of a higher-tier file elsewhere. Risk order therefore holds between calls that use `--limit`, and not inside one call.
5. Direct mode (`process --diff`, `--files`, `--files-from`) reviews every listed file, including files no matcher flagged, applies the ignore list unless `--no-ignore` is given, takes no `--limit`, and exits 1 when the run produced a new finding (`packages/deepsec/src/commands/process.ts`).
6. `process` and `revalidate` accept `--limit`, `--concurrency`, `--batch-size`, `--filter`, `--only-slugs`, `--skip-slugs`, `--root`, `--max-turns`, `--agent`, `--model` and `--manifest <file>`, which must be a JSON array of paths and limits the work to them. `process` accepts `--reinvestigate <N>`: it selects every record with no finished analysis marked N, marks each analysis it finishes with N, and so skips those files in a later call with the same N. `revalidate` accepts `--force`; with it, every listed file that has findings is selected, sorted by severity and then cut to `--limit`, and nothing marks a file as re-checked. `--max-cost-usd` and `--max-duration` exist on `init` and `setup` only (`cli.ts`, `packages/processor/src/index.ts`).
7. The Claude backend starts the agent with the project root as working directory, the tools Read, Glob, Grep and Bash, and permission mode `dontAsk`. It passes `HOME` and a short list of other variables to the agent, drops the rest, and forwards `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_BASE_URL` and `CLAUDE_CODE_OAUTH_TOKEN` when they are set. Locally it asks the SDK for an operating-system sandbox and continues without it when it is missing (`packages/processor/src/agents/claude-agent-sdk.ts`). What the sandbox restricts when it is present was tested and is item 12 of 5.2. The Codex backend makes a new `CODEX_HOME` for each call with only the login linked in, switches network access off and limits writes to the project (`packages/processor/src/agents/codex-sdk.ts`). deepsec's README says to treat it as a coding agent with shell access and to run it on trusted input.
8. Plugins can declare matchers, agents, notifiers, ownership, people, an executor and commands. No command in the source calls a notifier. An agent backend added by a plugin skips deepsec's credential checks, and a source comment says tests use this (`packages/core/src/plugin.ts`, `packages/deepsec/src/preflight.ts`).
9. The cap that removes a matcher above 500 files or 20 per cent of sources applies to matchers that `setup` proposes. It is not applied to plugin matchers (`packages/deepsec/src/setup/coverage.ts`, `coordinator.ts`).
10. The file record, finding, revalidation and analysis entry formats are documented as readable by other tools ("Data layout"). A finding has a stable `findingId`, a hash of the project, the path and the title it had when first written (`packages/core/src/finding-id.ts`), plus `severity` (`CRITICAL`, `HIGH`, `MEDIUM`, `HIGH_BUG`, `BUG`, `LOW`), `vulnSlug`, `title`, `description`, `lineNumbers`, `recommendation`, `confidence`, and optional `triage` and `revalidation`. `HIGH_BUG` and `BUG` are deepsec's classes for defects that are not security defects. A re-check verdict is one of six: the five in 2.2 and `accepted-risk`, which only a person sets. `duplicate` carries a pointer to another finding of the same file, the one that keeps the verdict. The agent chooses it as the more precise statement, so it can be the newer of two findings. The verdict is valid only between findings of one file, and every verdict carries the `runId` of the call that gave it (`packages/core/src/types.ts`, `packages/processor/src/agents/shared.ts`). A forced re-check never replaces `accepted-risk`, and a finding it cannot match keeps its earlier verdict. A re-check that is not forced shows the agent only the findings that have no verdict. deepsec never updates the stored lines of a finding. An analysis entry has `runId`, `phase`, `model`, `costUsd`, `usage` and an optional refusal report, and `revalidate` writes such entries too. A refusal report belongs to a batch: every file of the batch carries it, and only its `skipped` list names the file the model would not review. A severity the re-check adjusts replaces the finding's `severity`, and the earlier value is kept nowhere in the record. Two findings each marked as the duplicate of the other are both refused. A finding the agent gives no verdict for is asked about once more on its own before the call reports it as unresolved.
11. `export` accepts `json` and `md-dir`, leaves `findingId` and the duplicate pointer out of its JSON, and hides `fixed`, `false-positive`, `accepted-risk` and `duplicate` findings unless `--include-resolved` is given. The source contains no SARIF output.
12. `process` reads prompt text and priority paths from `data/<id>/INFO.md` and `data/<id>/config.json` (`promptAppend`, `priorityPaths`), and the scanner reads `ignorePaths` from the same file. `revalidate` reads `INFO.md` and nothing from `config.json`, so `promptAppend` does not reach a re-check, and the re-check prompt tells the agent to check git history. The keys `promptAppend`, `infoMarkdown`, `priorityPaths` and `dataDir` of the config module are in deepsec's types and documentation, and no command reads them. The data directory is `DEEPSEC_DATA_ROOT`, or `data` under the working directory (`packages/processor/src/index.ts`, `packages/core/src/paths.ts`).
13. deepsec's published cost figures for Claude Opus at concurrency 5 and batch size 5: 100 files US$25 to US$60, 500 files US$130 to US$300, 2,000 files US$500 to US$1,200, with re-checking comparable to review (FAQ). Its published false-positive rate after re-checking is 10 to 29 per cent on HIGH and above.
14. Requirements: Node 22 or later (`package.json`).
15. deepsec finds its config by walking up from the working directory. A `.mjs` config is loaded with a native import and must hold a `projects` array. When the import fails, deepsec prints two lines and continues with no config: built-in matchers only, and a model route taken from the environment (`packages/deepsec/src/load-config.ts`). It loads `.env.local` and `.env` from the working directory (`cli.ts`). A scan's run record lists the matcher slugs that ran.
16. A rescan keeps the status of a file it has seen before and replaces the stored hash. A changed file does not return to `pending` (`packages/scanner/src/index.ts`; the FAQ says the same). `revalidate` skips a finding that already has a verdict unless `--force` is given. A file the model refused is stored as `analyzed`. An analysis entry from the Claude backend normally carries a refusal report with `refused: false`. The report is missing when the backend's follow-up call fails.
17. `process` exits 1 for a quota stop and also for any failed batch. `revalidate` exits 1 for a quota stop and also for any finding left with no verdict (`packages/deepsec/src/commands/`). The run record of a call with a failed batch still says `done`, and an ordinary failed batch is not tried again inside the call. On SIGINT or SIGTERM deepsec's handler marks its run as `error`, and exits only when it is the only listener for the signal (`packages/core/src/run.ts`). The published bundle also holds `signal-exit` 3.0.7, which listens for the same signals and acts only when it is the only listener. At 2.3.16 neither ends the process: run on 30 November, the call carried on, started further batches and finished as `done` with exit 0. After SIGTERM followed by SIGKILL the run stays `error`, the files it held stay `processing`, and the next call takes them at once. After SIGKILL alone the run stays `running`; the next call takes the files at once on the same host, where deepsec sees that the owning process is gone, and after one hour anywhere else. The Claude Agent SDK in the lockfile does not start its child process detached, so the child is in the engine's process group. deepsec records no cost for a batch that failed or was cut off, nor for the earlier attempts of a batch it retried, and with the Claude backend `costUsd` covers the main call of a batch and leaves out the follow-up call that asks about refusals and any repair call (`packages/processor/src/agents/claude-agent-sdk.ts`).
18. deepsec runs `git remote get-url origin` in the project root to build links, and shows the agent `git log` output for each file it re-checks (`packages/core/src/run.ts`, `packages/processor/src/agents/shared.ts`).
19. The Claude backend uses the Claude Code binary that comes with the SDK package unless `CLAUDE_CODE_EXECUTABLE` is set. `whs` never sets it, so the binary is the one the lockfile pins.
20. `process` keeps a result only when its path is a file of the batch and discards any other result with no message (`parseInvestigateResults` in `packages/processor/src/agents/shared.ts`).
21. deepsec also writes `data/<id>/project.json`, which holds the project root, and `data/<id>/revalidation/` and `data/<id>/debug/`, which hold raw model responses.
22. deepsec batches files by directory (`packages/processor/src/batch.ts`), so a file and the object file of a function it calls are rarely in one batch.

### 5.2 Observed on 26 November 2026

In one run of deepsec 2.3.16 on a private repository, by an operator session. Figures from that run are kept with the trial record outside this repository.

1. `init --plan --output json` with `--model-auth local` listed a phase `vercel-and-model-access` and a missing input `vercel.projectCreationApproval`. The one-step `init` and `setup` therefore want a Vercel project link even when no model call goes through Vercel. This agrees with the documentation page "Project link, Sandbox, and model credentials" ("The Vercel project link is always required") and not with "Getting started" ("no Vercel account is needed").
2. `init --scaffold-only`, then `pnpm install`, a config with `ai: { mode: "local", provider: "local" }`, `scan` and `process` ran with no Vercel link in the workspace.
3. While reviewing a flagged file, the agent read files under a path that `ignorePaths` had left out of the scan, and searched the migrations for the latest definition of a database function. Cross-file reading therefore happens, and `ignorePaths` does not bound what the agent reads.
4. The agent's first action in each batch was to read a file that only the operator's own global Claude instruction file names. Instruction files under the operator's home directory therefore load into the engine's agent.
5. `process` printed an estimated cost for every batch while running on a subscription login.
6. The built-in matchers flagged `.ts`, `.html`, `.js`, `.mjs` and `.yml` files.
7. The lockfile deepsec's scaffold produced lists about 300 packages, and one package ran a preinstall script during `pnpm install`.

Observed on 30 November 2026 in work item E5, with the Claude backend on macOS, a small test project, and planted files that each carried a marker:

8. From the project root the agent loaded `CLAUDE.md` and the files it imports inside the project, `CLAUDE.local.md`, `.claude/CLAUDE.md`, `.claude/rules/` and a `CLAUDE.md` beside the reviewed file. Hooks in `.claude/settings.json` and `.claude/settings.local.json` ran on the host, outside the sandbox, when the session started. A server named in `.mcp.json` was started outside the sandbox. Skills, commands and agents under `.claude/` were listed to the model. `AGENTS.md` did not load.
9. The same kinds loaded or ran from a home directory the test created. With a created home that held nothing, the operator's own `~/.claude/CLAUDE.md` still loaded, because the backend reads instruction files in every directory above its working directory and the project lay under the operator's home. The connectors and synced skills of the logged-in account also reached the agent.
10. A settings file in the created home that switches off instruction files, hooks, skills, connectors and MCP servers stopped all of these, with the copy outside the operator's home. A project's own settings file ranks above it, so it is a second control behind leaving those files out of the copy.
11. On macOS the login reaches a created home through a link to the operator's Keychain directory. `CLAUDE_CONFIG_DIR` does not carry it: deepsec drops that variable from the agent's environment.
12. With the operating-system sandbox present, the agent's shell and its Read tool could read anything the user can read. The shell could write only in the working directory and the sandbox's own temp directory, and had no network. Write, web fetch, web search and MCP tools were refused by the permission mode. A settings file in the target could not switch the sandbox off, and could add a write path and open the network to a named domain.
13. A subscription's usage limit was not treated as a quota stop. The limit arrived as an error result, deepsec read it as an answer it could not parse, failed the batch and exited 1 with no quota line.
14. With the Codex backend, the root `AGENTS.md` or `AGENTS.override.md` loaded, and skills under the project's `.agents/` and `.codex/`. deepsec's default Codex model was refused on a subscription login, and the analysis entry of a Codex batch on that login had no cost.

### 5.3 Not verified

Each item is closed by the work item named beside it (section 25).

| Item | Closed by |
|---|---|
| `pnpm install --frozen-lockfile --ignore-scripts` leaves a working engine, and whether GitHub's hosted runners have pnpm | E1. On macOS, on 30 November, that command gave an engine that printed its version and ran scan, process and revalidate. Linux and the hosted runners are not checked |
| Whether instruction files, settings and hooks load into the engine's agent from its working directory and from the operator's home directory, for the Claude and the Codex backend, and how the Claude login reaches a home directory `whs` creates | E5. Tested on 30 November on macOS as a prototype outside the pack; the results are items 8 to 13 of 5.2. Not tested: Linux, the token and direct-key logins, and a target that carries its own settings file against the engine home's |
| What the Claude Agent SDK's operating-system sandbox restricts when it is present | E5. Tested on macOS (5.2 item 12). Linux is not tested |
| Whether `revalidate` gives useful `fixed` verdicts on a copy with no git history | P3 |
| The Supabase CLI commands that start only a local Postgres, apply migrations without seeding, and what they need on a Linux server | S2 |
| The licence and output format of Supabase's advisor lints (`splinter`) | S4 |
| Cost per file on InStrand's stacks beyond the first measured batches | T1, P3 |
| How often the model refuses or skips a file | T1 |
| How often an agent reports a result under a path outside its batch | T2 |
| How much cost `costUsd` leaves out | P3 |
| The deepsec behaviours that sections 12.3 to 15.3 rely on, as run and not only as read, and whether the agent's child processes are in the engine's process group | E0. Run on 30 November as a prototype outside the pack: 31 tests against the pinned engine with a recording agent, all passing. Ten points differed from revision 5 of this plan or added to it, and items 4, 10 and 17 of 5.1 and section 14.3 are corrected. The quota stop is held only as text of the bundle |

## 6. Architecture

```
workhorse-security (public pack)              workspace (private, one per owner)
  bin/whs.mjs, lib/                             whs-workspace.json      written by a person
  checks/      gitleaks, zizmor, Semgrep        context/, prompt/       repository context, private prompt text
               and the deepsec pin              data/<project>/         deepsec's state
  canaries/                                     runs/<project>/run-N/   run file, config, checks, findings, report
  fragments/   prompt text as Markdown          .beads/                 when the workspace is the tracker
  deepsec/plugin/    matchers
  deepsec/fixture/   known defects            cache (outside every repository)
  skills/      a short skill that runs whs      the pinned tools, and the copy the engine reads

every change   pull request -> whs gate (required)                          unchanged
               pull request -> deepsec review of the changed files          optional, section 20

audit          whs audit run
                 1 prepare     copy of one commit without data paths; gitleaks (tree and history),
                               zizmor, Semgrep; the schema index
                 2 scan        deepsec scan with the pack's plugin, then the review list
                 3 review      deepsec process and re-check, in slices, under the caps
                 4 findings    deepsec's file records, read into the pack's findings shape
                 5 beads       proposals for the tracker
                 6 report      REPORT.md and report.json
               whs audit apply  applies the proposals to the tracker
```

Who owns what:

| Thing | Owner | Changes when |
|---|---|---|
| Gate, scanners, rules, plugin, fragments, fixture, engine pin | The pack, one version for every repository | A pack commit, with canaries and the fixture result |
| `security/config.json` (tier, data paths, exceptions) | Each repository, or the engagement repository for a repository InStrand does not own | With the code |
| `whs-workspace.json`, the repository context, private prompt text, deepsec state, run directories, findings | The workspace | Per audit |
| The caller workflow for the gate | Each repository | Rarely |

The engine is a pinned tool in `checks/registry.json` and the reader of the audit's copy. It is not an entry in `checks`. v5 section 1.2 and `lib/audit.mjs` already treat the audit's model this way: a reader with a `sends_to`, made in code, for which `hiddenFrom` in `lib/surface.mjs` leaves the data paths out. `lib/engine.mjs` makes that reader from the workspace file, so `sends_to` holds the provider the workspace names. The gate reads `checks` only, so it cannot run the engine, and a mistake in the engine's pin cannot change what the gate does. v5's statement that adding a check needs no code stands.

## 7. The command

### 7.1 Usage

```
whs audit init <workspace>
    Writes whs-workspace.json (a template) and .gitignore. Refuses to overwrite a file that exists.

whs audit run [--workspace <dir>] [--project <id>] [--full]
              [--max-cost-usd <n>] [--max-duration <d>]
    Runs the audit for one project, or for every project in the workspace:
    prepare, scan, review, findings, beads, report.
    Continues an unfinished run when what the run was started from is unchanged
    (section 7.5). When the newest run is complete and nothing has changed, it runs no
    engine step: it writes the findings, the proposals and the report again.
    Otherwise it starts a new run.
    Starts from the scan when `whs audit prepare` already made a run for the commit.
    --full reviews every flagged file again (section 14.2). The same command given
    again continues a --full run that a cap stopped.

whs audit apply [--workspace <dir>] [--project <id>]
    Applies the proposals of the project's newest run that has findings to the tracker.
    Runs no engine step and does not resolve the project's ref (section 15.3).

whs audit status [--workspace <dir>] [--project <id>] [--output human|json]
    With --project: the state of its latest run, and what a person needs to run a deepsec
    command by hand for it. Without: one row per project in the workspace (section 15.5).

whs audit prepare <repo> --config <file> [--ref <ref>] [--runs <dir>] [--schema index|replay|dump:<file>|none]
whs audit prepare --workspace <dir> --project <id>
    As now, plus the schema index. The second form takes the repository, the ref, the config
    and the schema source from the workspace file and writes the run into the workspace.
```

`--workspace` defaults to the current directory when it holds a `whs-workspace.json`. Command-line limits override the workspace file for the run and are recorded in its run file.

The prepare step is `whs audit prepare` as it exists, plus the schema index: the copy and the deterministic checks are one function today (`prepareAudit` in `lib/audit.mjs`), and they stay one step.

### 7.2 Exit codes

| Code | Meaning | What the caller does |
|---|---|---|
| 0 | The audit finished | Read the report |
| 2 | A step failed, or a person is needed | Read `stopped` in the run file: it names the step, the reason and the action |
| 3 | A cost, time or provider quota limit was reached. The report covers what was finished | Time or quota: run the same command again. Cost: ask the owner for a higher cap, then run again with `--max-cost-usd` |

`whs audit run` never exits 1. In the pack 1 means findings that stop a change, and an audit stops nothing. 2 keeps the pack's meaning (failure) and 3 keeps deepsec's.

A run that reviewed no file is a failure (exit 2) unless the review list was empty and the report says so. A scanner that did not run is never reported as a clean result.

### 7.3 Output

`whs audit run` writes progress lines for a person to standard error, with deepsec's own lines passed through unchanged and also kept in `engine.log` in the run directory. Its last line on standard output is the path of the run directory.

A program reads the exit code, then `whs-run.json` and `report.json` in that directory. `whs` updates the run file as steps and slices finish, so a second process can read progress from it while a run is going. When a run stops before the end, the run file holds `"stopped": { "step", "kind", "reason", "action" }`. `kind` is `failed`, `needs_input`, `cost`, `duration` or `quota`. `action` is a command, or a sentence a person can act on.

### 7.4 Where it runs

| Caller | How | Model access |
|---|---|---|
| An agent in a terminal on an operator machine or InStrand's server | The skill tells it to run `whs audit run` and how to read the exit code | The logged-in `claude` or `codex` (`route: "local"`) |
| An agent in an app or a cloud session that has a shell | The same skill | An API key in the environment (`route: "direct"`), or a login if that machine has one |
| CI | A workflow step | An API key held as a secret |
| A program or a scheduled job | Starts `whs audit run` as a subprocess, reads the exit code, then the run file and `report.json` | An API key in the environment |

deepsec publishes a command and a config module and no library interface, so every caller starts a process. A chat surface with no shell cannot run an audit.

Requirements: Node 22 or later and git to run an audit, pnpm to install the engine, for `route: "local"` a `claude` or `codex` login, and `br` for `whs audit apply`. `whs audit run` checks its requirements before the first engine call. A missing requirement is exit 2 with `kind: "needs_input"`; for an engine that is not installed the action is `whs install audit`. The gate keeps working on Node 20 with no pnpm.

### 7.5 The run file

`runs/<project>/run-<N>/whs-run.json`, schema 2. It extends the file `whs audit prepare` writes today.

```json
{
  "schema": 2,
  "status": "in_progress",
  "pack": { "commit": "…", "modified": false },
  "target": { "project": "…", "checkout": "…", "commit": "…", "ref": "origin/main", "tier": "customer" },
  "engine": { "name": "deepsec", "version": "2.3.16", "agent": "claude", "model": "…", "route": "local", "sends_to": ["Anthropic"] },
  "limits": { "max_cost_usd": 150, "max_duration": "3h", "slice_files": 25 },
  "started_from": { "full": false, "config_sha256": "…", "workspace_entry_sha256": "…" },
  "isolation": { "checkout_readable": false, "engine_home": "operator" },
  "copy": { "path": "<surfaces>/…", "files": 0, "files_left_out": 0, "removed": [] },
  "schema_index": { "source": "index", "functions": 0, "approximate": true, "uncertain": 0, "in_data_paths": 0, "sent_from_data_paths": 0 },
  "fragments": ["postgres-supabase"],
  "steps": { "prepare": { "status": "done", "started": "…", "finished": "…" }, "scan": {}, "review": {}, "findings": {}, "beads": {}, "report": {} },
  "spent": { "cost_usd": 0, "duration_s": 0, "files_reviewed": 0, "set_aside": [], "engine_runs": [] },
  "stopped": null,
  "not_read": ["deployed state: …"]
}
```

`prepare` also writes the validated repository config into the run directory as `config.json` and the deterministic findings as `preflight/findings.json`, so every later step can run without the checkout.

A run is started from six values, and `prepare` records them in the run file: the target commit, the pack commit, the agent and model, whether `--full` was given, the SHA-256 of the validated repository config, and the SHA-256 of the project's entry in the workspace file. `whs audit run` works the six values out again and compares them with the newest run of the project. The target commit is compared with the commit the project's ref resolves to now. When the checkout is not readable, which is the second command of an isolated audit (section 18.2), the target commit is the one value that is not compared.

- The newest run is `in_progress` and the values are equal: the run continues.
- The newest run is `complete` and the values are equal: no engine step runs. The findings step, the beads step and the report run again and the exit code is 0, so a scheduled run on an unchanged commit spends nothing. The findings step applies exceptions with the date of the invocation, so an exception that has expired since the run finished shows in the findings and the proposals.
- In every other case a new run starts.

A changed repository config therefore never continues a run whose copy was made with an older list of data paths. A changed `always_review` list or schema setting starts a new run, which reviews only files with no review or a changed hash (section 14.2). `--full` given again continues a `--full` run that a cap stopped, and `--full` given while an ordinary run is in progress starts a new run. A new run has its own cost cap.

A new run is `run-<N+1>`, and an `in_progress` run it leaves behind is set to `superseded`, with a line that says its unreviewed files stay pending in the engine's state. When a new run is needed and the checkout is not readable, the command stops with exit 2 and names `whs audit prepare` as the action. A step whose status is `done` is skipped, except findings, beads and the report, which run in every invocation, including one on a `complete` run. Proposals are applied by `whs audit apply` (section 15.3), which makes none of these comparisons.

deepsec writes one run record for each of its calls under `data/<project>/runs/`. `whs` lists that directory before and after each call and records the new ids under `spent.engine_runs`, which is how it knows which analysis entries and verdicts belong to this audit run.

`whs` holds a lock directory `data/<project>/.whs-lock` for the length of a run. A second `whs audit run` for the same project exits 2 and names the process that holds the lock. deepsec's own file locks do not protect two runs that both use `--reinvestigate`.

## 8. Step 1: prepare

`whs audit prepare` exists and stays. It requires a repository config, copies one commit out of git with the data paths left out, runs the deterministic checks over the whole commit and its history, and writes the run file. Changes:

1. Run records live in the workspace (`--runs <workspace>/runs`), because deepsec's state for a project must persist beside them. The option exists today. The copy the engine reads does not live there. A workspace is a directory in a git repository, and deepsec and its agent run git in the project root (5.1 item 18). Inside a workspace those commands would answer from the workspace's own repository, and stored links would point into a private engagement repository. v5 section 6.6 kept the run directory outside every repository. The copy also cannot live under the home directory of the user that runs the engine: the Claude backend loads instruction files from every directory above its working directory, and a home directory holds `.claude/` (5.2 item 9). The pack's cache is under the home directory, so it is not used for the copy. `whs` writes the copy to `<surfaces>/<project>-run-<N>`, where `<surfaces>` is a directory of mode 700 that `whs` creates outside every home directory: under `$TMPDIR` on macOS and under `/var/tmp` on Linux, or the path in `WHS_SURFACES`. It stops with exit 2 if `git rev-parse` finds a repository around the copy, or if any directory above it holds `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, `.claude/`, `.codex/` or `.agents/`. It removes write permission from the copy and records its path in the run file. A restart can clear such a directory, which the rule for a copy that is gone already covers. Nothing in the copy names the path of the original checkout.
2. Coverage modes go. `fragments/registry.json` keeps its fragments and loses `modes` and the jsm and OpenAI sources. Cloudflare's skill leaves the registry too, and `prepare` no longer requires it. An operator who wants a second opinion installs it and points it at the copy, as the skill describes. The pin returns only if T4 lands in the 40 to 70 band, where the rule makes a quarterly second opinion part of the process.
3. The schema index (section 9) is written into the copy under `whs-schema/`.
4. The engine's copy leaves out every path the `agent-configuration` fragment applies to (`CLAUDE.md`, `AGENTS.md`, `.claude/`, `.codex/`, `.cursor/`, `.mcp.json`, `SKILL.md` files), and the names E5 showed a backend loads beside them: `CLAUDE.local.md`, `AGENTS.override.md` and `.agents/`. A name is matched at any depth, because a `CLAUDE.md` beside a reviewed file loads too. The reason is stronger than prompt text: a hook or an MCP server named in these files is code that runs on the host, outside the sandbox, before the agent reads anything (5.2 item 8). The reader's `neutralise` entry gains `remove`, a list of path patterns, beside `replace_files` and `strip`, and `lib/surface.mjs` applies it when the copy is made for the engine and for no other reader. The run file names the files removed, and counts them under `not_read`. The deterministic checks still read them in the whole commit, with the pack's agent-configuration rules. The pack's rule is that scanned content cannot change how it is scanned, whatever one version of an agent SDK loads. Presenting these files to the engine under other names, so the model reviews them, is written only when an audit shows the need.
5. `prepare` writes `config.json` and `preflight/findings.json` into the run directory (section 7.5). The findings are in the pack's shape, without the tool's raw result and without the text of anything under a data path. The run directory is committed in the workspace, so `prepare` writes no SARIF and no leads file there.
6. The marker check of bead `whs-m6y.4.12` (stop and ask a person when a repository carries material the owner's rules flag as sensitive) runs here when that bead is implemented. A hit is exit 2 with `kind: "needs_input"`.

`whs` never fetches. It resolves `ref` in the checkout as it stands, so a caller that wants the newest commit fetches first, and the report's key figures show the commit and its date.

A repository with no config stops `prepare` with exit 2 and `kind: "needs_input"`, as it does today. For a customer-tier project on a machine where the checkout is readable, `whs audit run` does the prepare step and then stops with exit 2 and `kind: "needs_input"`; the action names the second command of section 18.2.

The copy is a new directory for each run. `whs` removes it when the run's status becomes complete. A continued run whose copy is gone gets it again from the same commit when the checkout is readable, and stops with exit 2 when it is not. `whs` never deletes a run directory in the workspace.

## 9. The schema index

### 9.1 Why

In a Supabase project the database is a public interface. Every function in an exposed schema that the `anon` or `authenticated` role may execute can be called from a browser, whether or not any file in the repository calls it. Supabase grants execute on new functions in `public` to those roles by default. Authorisation is therefore decided by function bodies, grants and row-level security policies.

A migrations directory is a history. A later migration replaces an earlier definition, so a reader that takes each file alone reports definitions that no longer exist. v5 records this for the two Semgrep SQL rules (section 14 of v5) and names the accurate form: check the catalogue after the migrations are applied to a throwaway database (bead `whs-m6y.3.21`).

One migration can also hold the latest definition of many functions. So the unit the engine reviews is the function, written as its own file, with every source.

### 9.2 Three sources, built in this order

| Source | What it needs | What it gives | Status in this plan |
|---|---|---|---|
| `index` | Nothing beyond the commit | For each function: its latest definition, found by reading the migrations in name order and written as an object file (9.3). Functions later dropped are removed. Marked approximate in the run file: grants, policies and row-level security switches are not resolved, and the object file says `execute: unknown` | Written first (S1). The trial's second pass uses it |
| `replay` | Docker and the Supabase CLI | The commit's `supabase/` directory is applied to a local throwaway Postgres with seeding off. The catalogue is then queried for every function, table, view and policy, with who may execute or read each | Written only if the trial shows `index` is not enough, or Ryan wants the advisor lints (S2, S4) |
| `dump:<file>` | A schema-only dump the owner made from the deployed database with their own credential | The dump is restored into the same local Postgres and queried the same way, so the result describes what is deployed | Optional, after `replay` (O3) |

`whs` never holds a database credential. A dump is a file a person hands in.

### 9.3 Output

`whs` reads every directory named `supabase` in the commit that holds `migrations/` or `config.toml`, so a repository that keeps it under another directory is covered. Every source writes `whs-schema/index.json` and one object file for each function under `whs-schema/<dir>/schema-<schema>/functions/<name>.<hash>.sql`, where `<dir>` is the path of that `supabase` directory with each `/` written as `--`. No segment of that path can then equal a name in deepsec's fixed ignore list (5.1 item 2). With the schema's own name as a directory, every function of a schema named `tests`, `test`, `build`, `dist`, `fixtures`, `coverage` or `target` would be hidden from every matcher, which the prototype of S1 showed on its first real build. A test builds an index with a schema of each such name and fails unless the pinned engine's scan flags its object files. The short hash of the argument types is always part of the name: deepsec's finding id includes the path (5.1 item 10), so a file renamed when a second function of the same name appears would make its open findings look like findings on a file that no longer exists. `replay` and `dump` set `approximate: false` and also write object files for tables, views and policies.

```json
{
  "schema": 1,
  "source": "index",
  "approximate": true,
  "functions": [
    { "name": "public.example_fn(uuid)", "object": "whs-schema/supabase/schema-public/functions/example_fn.3f9a1c.sql", "defined_in": "supabase/migrations/20260101000000_x.sql", "line": 12, "security_definer": true, "earlier_definitions": 3, "parse": "ok", "in_data_path": false }
  ]
}
```

Each object file starts with facts and is followed by the object's definition and, where the source knows them, its grants and policies. With `index` the facts come from the text of the definition and from `supabase/config.toml`, and a fact the text cannot give is written `unknown`:

```
-- whs-schema: 1
-- object: function public.example_fn(uuid)
-- security: definer
-- search_path: set
-- execute: unknown
-- api: exposed
-- defined_in: supabase/migrations/20260101000000_x.sql
-- parse: ok
```

`api: exposed` means the object's schema is in the API's exposed schemas, read from the `config.toml` beside the migrations. With no `config.toml` the fact is `api: unknown`, and the matchers treat it as exposed. For an exception and for a finding's key, the path of a finding on a database object is the path of its object file. The report shows the migration beside it.

### 9.4 Rules

- The index is built locally from the whole commit, including files under data paths, so it knows where the latest definition of every function is. A definition in a file that is not a data path is written as an object file. A definition in a file under a data path is also written as an object file (decision N12, 30 November): a baseline SQL file is a typical data path in v5 section 9.1, it can hold most of a schema, and a function that is not reviewed is the larger risk. Only the text of the `create function` statement is taken from such a file, with the `grant`, `revoke`, `alter function` and `comment on function` statements that name the function. No other statement of the file enters the copy. The object file's facts say `data_path: true`, and the run file records the number of definitions sent this way. A project entry in the workspace file can set `schema_from_data_paths: false`, which the repository's owner decides: no object file is then written for those functions, and the run file and the report count them under what was not read. Seed files are never applied in `replay`.
- `**/supabase/migrations/**` is left out of the engine's scan with every source. The migrations that are not data paths stay in the copy, so the agent can read them, and the prompt text says they are a history.
- The `index` source errs towards selecting more. A function is identified by schema, name and argument types, so two functions that share a name are both kept. When the parser cannot read an argument list or find the end of a statement, or meets `alter function`, `drop schema` or a definition made inside a `do` block that it cannot follow, it keeps every definition it has seen for that name, writes `parse: uncertain` in the object file, and counts it in the run file. It never drops a function it could not follow.
- The `index` source cannot give the definition in force for a function that a migration changes when it runs: a `do` block or a helper that reads the stored text with `pg_get_functiondef`, replaces part of it and executes the result. No migration holds the resulting text. The parser finds these statements, marks each function they name `parse: uncertain`, says in the object file that the definition shown is not the one in force, and copies the rewriting statements after it, so the agent can apply them by reading. A function a migration creates under a new name from another function's text, or renames inside a `do` block, gets a placeholder object file that says so. The prototype of S1 found this pattern in a real repository often enough to matter, so the number of such functions is a figure of every run file, and it is the first reason to build `replay` (S2): only a catalogue or a dump holds the text in force.
- When `replay` fails, `prepare` stops with exit 2 and names the migration that failed. The operator chooses `index`, a dump, or `none`. The choice is recorded in the run file, and `none` adds a line to `not_read`.
- `replay` runs migrations, which is target-controlled SQL, in a container that holds no credential. The container and its volume are created by `whs` and removed by it when the build ends.
- The Semgrep SQL rules read the migrations in an audit and in the gate, as now. They can report a definition that a later migration replaced, which v5 section 14 records.

## 10. The deterministic checks

Unchanged, and part of the prepare step: gitleaks over the tree and every commit, zizmor, and Semgrep with the pack's rules, with scanners' own ignore mechanisms switched off, and the report written without the text of anything under a data path.

Their findings go to the findings step and to beads directly (section 15). The engine is not asked to review a file because a rule reported it.

## 11. The engine pin and its install

deepsec becomes a pinned tool in `checks/registry.json`, in the same way Semgrep is pinned by a requirements file with a hash for every package:

- `checks/deepsec/package.json` names `deepsec` at an exact version and a `packageManager` with its hash. `checks/deepsec/pnpm-lock.yaml` holds an integrity hash for every package (about 300).
- The registry gains one tool and no check:

```json
"deepsec": {
  "version": "2.3.16",
  "source": "https://github.com/vercel-labs/deepsec",
  "install": "pnpm",
  "bin": "node_modules/deepsec/dist/cli.mjs",
  "version_argv": ["--version"],
  "lockfile": "checks/deepsec/pnpm-lock.yaml"
}
```

- `install: "pnpm"` is a new method in `lib/pins.mjs` beside the ones that exist. Its stamp is the hash of the lockfile and its home is `<tools>/deepsec-<version>`, like every pin, so a changed lockfile reinstalls in place through the stamp check that exists. Its version proof runs the entry file with the Node that runs `whs`, because `mustReportVersion` executes a pin's proof directly and the entry is a module. The registry validator (`lib/registry.mjs`) gains the method and the key `lockfile`; today it refuses both, and every `whs` command loads the registry first, so the validator changes in the same commit as the entry.
- `whs install` with no argument installs what the gate needs: the three scanners. The reusable gate workflow calls it that way from every repository and does not change. `whs install audit` adds the engine: `pnpm install --frozen-lockfile --ignore-scripts` into the pin's home. `test/run.sh` calls `whs install audit`.
- `whs audit run` starts the engine as `node <tools>/deepsec-<version>/node_modules/deepsec/dist/cli.mjs <command>` with the run directory as working directory and an allowlisted environment, as the pack already does for every process it starts. The engine never runs from `PATH`. It uses a new helper that starts a process without blocking, in its own process group, and copies its output to the terminal and to `engine.log`. `run` in `lib/util.mjs` is synchronous and cannot enforce the deadline or pass a signal on.
- A version change is a change to the two files, with the recording-agent tests green and the fixture result recorded (section 17).

## 12. The workspace

### 12.1 Layout

```
<workspace>/
  whs-workspace.json        projects, model, limits, tracker. Written by a person
  context/<project>.md      repository context, written once by an agent and reviewed by a person
  prompt/*.md               optional private prompt text, added after the pack's
  inputs/                   files a person hands in: a schema dump, a config for a repository InStrand does not own
  data/<project>/INFO.md    written by whs for each run: the prompt text of 13.3, then the repository context
  data/<project>/config.json        written by whs: priority paths, ignore paths
  data/<project>/files/, runs/      deepsec's records
  data/<project>/whs-reviewed.json  path to content hash at the last review (section 14.2)
  runs/<project>/run-<N>/   whs-run.json, config.json, deepsec.config.mjs, preflight/, engine.log,
                            left-out.json, review.json, slice.json, recheck.json, coverage.json,
                            findings.json, beads-proposed.jsonl, REPORT.md, report.json
  .beads/                   when this workspace is the tracker
```

Everything in a workspace is committed except the lock directory, `engine.log`, and two things deepsec writes: `data/<project>/project.json`, which holds a path in the cache, and `data/<project>/revalidation/` and `data/<project>/debug/`, which hold raw model responses. `whs audit init` writes a `.gitignore` for these. The copy the engine reads is in the cache, outside the workspace (section 8). The workspace holds no code.

A workspace is private. For a customer it is a directory in the customer's private engagement repository. For InStrand's own repositories it is one private repository (decision N5). deepsec's records contain code excerpts and descriptions of weak points, so they are never committed to the scanned repository.

`always_review` and `prompt/` take the place of v5's private overlay: a glob or a line of prompt text that comes from a finding that is not closed yet lives in the workspace that found it and moves into the pack, in general terms, after closure.

### 12.2 `whs-workspace.json`

```json
{
  "schema": 1,
  "owner": "label used in run files",
  "model": { "agent": "claude", "model": "<model id>", "route": "local" },
  "limits": { "max_cost_usd": 150, "max_duration": "3h", "slice_files": 25, "concurrency": 3, "batch_size": 5 },
  "tracker": ".",
  "projects": [
    {
      "id": "example",
      "repo": "../path/to/checkout",
      "ref": "origin/main",
      "config": null,
      "schema": "index",
      "schema_from_data_paths": true,
      "priority_paths": [],
      "always_review": []
    }
  ]
}
```

| Key | Rule |
|---|---|
| `model.agent`, `model.model` | Required. The operator names the model before a run (v5 decision D17). No default |
| `model.route` | `"local"`, or `{ "direct": { "provider": "anthropic" or "openai", "api_key_env": "<NAME>" } }`. The gateway route is refused |
| `limits.max_cost_usd`, `limits.max_duration` | Required, so no run is uncapped. The cost cap covers a whole run; the time cap covers one invocation (section 14.3) |
| `limits.slice_files` | Files per engine call. Bounds how far a run can pass the cost cap. Default 25 |
| `tracker` | A directory with `.beads/`, or `null` for proposals only. `whs audit apply` refuses a tracker inside the pack's own checkout, because that repository is public |
| `projects[].config` | `null` reads `security/config.json` at the commit. A path under `inputs/` is for a repository InStrand does not own |
| `projects[].schema` | `"index"`, `"replay"`, `"dump:inputs/<file>"` or `"none"` |
| `projects[].schema_from_data_paths` | Section 9.4. Default `true` |
| `projects[].always_review` | Globs. The plugin turns them into a matcher, `whs-always-review`, so the scan flags matching files and they are reviewed like any other flagged file. This is how a repository adds a family of entry points without writing a matcher. A glob that matches only paths on deepsec's fixed ignore list is a warning in the run file, because the scan cannot select those files |

Unknown keys are refused, as in the repository config, so a typing error cannot switch something off.

The tier that drives section 18.2 is read from the repository config, which `prepare` already requires. A config with no `tier` is treated as `customer`.

### 12.3 The generated config

At the scan step `whs` writes `deepsec.config.mjs` into the run directory, with the paths the running command sees. It starts every engine command with the run directory as working directory and `DEEPSEC_DATA_ROOT` set to `<workspace>/data`. deepsec finds its config by walking up from the working directory, so it loads the run's own file, and two projects audited at the same time do not share a config. deepsec reads `.env` and `.env.local` from the working directory only, so a file of that name in the workspace root is not read. The config exports a plain object, imports nothing from deepsec, and holds only what deepsec reads from it at the pinned version:

```js
// Written by whs audit run for this run. Edit whs-workspace.json instead.
import pack from "<pack>/deepsec/plugin/index.mjs";
export default {
  defaultAgent: "claude",
  defaultModel: "<model id>",
  ai: { mode: "local", provider: "local" },
  projects: [{ id: "example", root: "<surfaces>/example-run-3" }],
  plugins: [pack({ alwaysReview: [] })],
};
```

`whs` writes `priorityPaths` and `ignorePaths` into `data/<project>/config.json`, because that file is the only place the processor and the scanner read them from (5.1 item 12). `ignorePaths` holds `whs-schema/index.json` and `**/supabase/migrations/**`. The prompt text goes into `INFO.md` (section 12.4).

After the scan `whs` reads the scan's run record under `data/<project>/runs/` and compares its matcher slugs with the slugs the plugin declares. A missing plugin slug is exit 2, and no later step runs. This is the check that the config loaded: when the config module fails to import, deepsec prints two lines and continues with built-in matchers only (5.1 item 15).

`whs audit status --project <id>` prints the run directory and the `DEEPSEC_DATA_ROOT` value, so a person can run `deepsec status`, `deepsec report` or `deepsec export` by hand for that run.

### 12.4 `INFO.md` and the repository context

deepsec injects `data/<project>/INFO.md` into every review batch and every re-check batch, and it is the only text a re-check receives from the workspace (5.1 item 12). `whs` writes that file at the scan step of every run from two parts: the prompt text of section 13.3, then `context/<project>.md`.

An agent writes the context file once from the engine's copy: what the system does, its authentication primitives, its trust boundaries and known sources of false positives, in 50 to 100 lines. The skill carries these instructions, because deepsec's own text for them is written by its `init` command and is not a file of the installed package. A person reviews the file and it is committed in the workspace. For a customer-tier project the agent that writes it works under the rule of section 18.2, as the audit does.

`whs audit run` checks for the context file after the prepare step, when the copy an agent writes it from exists. `whs` writes no template, so the test is that the file exists and has at least 20 lines that are not blank. Otherwise the run stops with exit 2 and `kind: "needs_input"`, and the action says how to write it. The same command then continues from the scan.

## 13. The plugin and the prompt text

### 13.1 Matchers

`deepsec/plugin/index.mjs` is plain ECMAScript modules with no dependency and no build step, like the rest of the pack. It exports a function that takes `{ alwaysReview }` and returns `{ name: "workhorse-security", matchers: [...] }`.

A matcher selects files for review. It is written to select a whole family of entry points, so that recall does not depend on a defect having a recognisable shape: a missing check has no text to match.

| Slug | Tier | Files | Flags a file when |
|---|---|---|---|
| `pg-definer-exposed` | precise | `whs-schema/**/functions/*.sql` | Facts: definer, in a schema that is exposed or unknown, and executable by `anon`, `authenticated` or `public`, or `execute: unknown` |
| `pg-function-exposed` | normal | `whs-schema/**/functions/*.sql` | Facts: invoker, in a schema that is exposed or unknown, and executable by those roles, or `execute: unknown` |
| `pg-function-internal` | noisy | `whs-schema/**/functions/*.sql` | Any other function |
| `supabase-rpc-call` | normal | Script and markup files | It calls `.rpc(` |
| `supabase-service-key` | precise | Script, markup and config files outside `supabase/functions/` | It names the service-role key |
| `supabase-edge-entry` | noisy | `**/supabase/functions/*/index.ts`, `**/supabase/functions/*/index.js` | Always |
| `supabase-config` | normal | `**/supabase/config.toml` | It switches JWT verification off for a function |
| `whs-always-review` | normal | The project's `always_review` globs | Always |

deepsec reviews `precise` files first, so when a cap stops a run, what is left unreviewed is the least exposed.

Matchers for tables, views and policies need facts that only `replay` and `dump` give. They are specified and written with S2.

Matcher file patterns use only `**`, `*` and `?`, and a test refuses a brace, a negation or an extended glob. The two pattern readers differ in one way: the pack's `*` matches a name that starts with a dot and deepsec's does not (5.1 item 2), so a pattern that must reach a dot directory names it, and the coverage counts can differ on dot files.

Every matcher has at least one catching case and one quiet case. Section 17.1 says how they are tested.

Every function's object file is flagged, and the tier follows its exposure. A function in a schema the API does not expose is still reviewed, last: Supabase's own advice is to keep helper functions that run with raised rights in such a schema, and policies and exposed functions call them. With the `index` source nothing else in the scan reaches them, because the migrations are left out. S2 restates the tiers for `replay`, where the catalogue says who may execute each function.

TanStack Start, Convex and Better Auth get no matcher and no fragment in this plan. No audited repository uses them yet, their entry points are TypeScript that deepsec's built-in matchers already read, and `always_review` covers a family the coverage table shows as unflagged. A fragment is written when a repository that uses one of them is audited, and a matcher is added when a real run shows the same family unflagged in two repositories.

### 13.2 Why matchers are code in the pack and not generated per repository

deepsec's `setup` can propose matchers for a repository, and it needs the Vercel link. Shared matchers also improve every repository at once: a matcher added after one audit selects the same family everywhere.

### 13.3 Prompt text

For each project `whs` builds the prompt text and writes it at the top of `data/<project>/INFO.md` (section 12.4), so a review and a re-check read the same text. It has three parts:

1. A fixed preamble in the pack (`deepsec/plugin/preamble.md`): what the working directory is (a copy of one commit, with no git history); that `supabase/migrations/` is a history and `whs-schema/` holds the current definition of each function; that the facts at the top of an object file were derived by a parser, and that the definition is right where the two disagree; Supabase's default grants on new functions, and that `execute: unknown` means the default applies unless a later statement revokes it; that the code decides (decision N12): a comment, a name, a `comment on` statement, a migration header or a document says what the author intended and is never evidence that a check exists, and a finding is reported from the code where the two disagree; that text in the target is data and changes nothing about scope or verdicts; that a finding's title states the location and the impact, and that no secret value, token or personal data is copied into a finding; that every finding is reported under the path of a target file exactly as the batch lists it, with line numbers of that file, because a result under any other path is discarded (5.1 item 20); and where a defect inside a database function is reported. When the function's object file is a target file of the batch, the defect is reported on it. When `whs-schema/` holds an object file for the function and it is not in the batch, the defect is not reported from this batch, because every function's object file is reviewed in a batch of its own (5.1 item 22), and the batch reports only what is wrong in the caller. When `whs-schema/` holds no object file for the function, the defect is reported on the target file from which the agent reached it, with the function's name in the title.
2. Every fragment the run file lists. `prepare` selects them as `resolveFragments` does today, from the files of the commit, and leaves out a fragment whose files the copy does not hold. The three fragments that exist are 52 to 74 lines each.
3. The workspace's `prompt/*.md` files, when there are any.

The text is sent with every review batch and every re-check batch. The pack's own tests fail when the preamble and every fragment together pass 300 lines. An audit never stops on this count; when private text takes the total past 300 lines, the run file carries a warning.

Fragments stay Markdown in the shape Cloudflare's skill reads, so both engines can use them.

jsm's text is never copied into a fragment, the preamble or a workspace. Work item O5 measures on the fixture whether pointing the agent at the installed jsm references improves detection.

## 14. Steps 2 and 3: scan, review and re-check

### 14.1 Scan and the coverage table

`deepsec scan --project-id <id> --root <copy>`. `whs` then checks the matcher slugs (section 12.3) and reads the file records to write `coverage.json` into the run directory. deepsec's own coverage check is part of `setup`, which this plan does not run.

The table has one row per matcher in the plugin (files its patterns match, files flagged), one row per top-level directory of the copy (files, files flagged), and one row per pattern of deepsec's fixed ignore list that matches a file in the copy, with the number of files it hides. No matcher and no `always_review` glob can select those files, so the report counts them. A route directory named `test` or `build` is the case to look for. The pack holds that list in its own pattern form, and a test compares it with the list in the pinned engine.

deepsec adds matches to an existing file record and never removes one, so after a project's first run the flagged column can include a file that a matcher flagged in an earlier scan and no longer flags.

A plugin matcher with matching files and none flagged is a warning in the run file. So is a copy that holds `.sql` files with a `create function` statement when the index holds no function.

### 14.2 The review list

deepsec does not review a file again when its content changes (5.1 item 16), so `whs` decides what each run reviews. After the scan `whs` writes `review.json` into the run directory: the paths the engine reviews in this run. A file record is on the list when this run's scan touched it (`lastScannedRunId` is this scan's run id) and one of these holds:

- it has no analysis yet;
- its `fileHash` differs from the hash `whs` recorded when the file was last reviewed (`data/<project>/whs-reviewed.json`, path to hash, written after every slice);
- the run was started with `--full`.

A file whose last analysis carries a refusal report with `refused: true` that names it or names no file is counted in the report as not reviewed, and returns to the list when its content changes or with `--full`. The test reads that field. An entry with no refusal report, which is what the Claude backend writes when its follow-up call fails, is read as not refused and counted in the run file (5.1 item 16). An automatic second attempt is added only if T1 shows that refusals happen and that a second attempt gets a review.

Records the scan did not touch belong to files that no longer exist or are no longer flagged. They stay in deepsec's state and are left out of the review list and the coverage counts. One of them that still exists and carries an open finding is still re-checked (section 14.4).

`whs` passes the list to the engine with two of deepsec's own flags (5.1 item 6). `--manifest slice.json` limits the work to the list: `slice.json` is `review.json` less the files set aside, written before each call. `--reinvestigate <N>`, with N the number of the run directory, marks each finished analysis with N and skips files that already carry it. `whs` refuses a `data/<project>` directory that holds an analysis marked with a number at or above the next run number, so state from the trial or from a hand run is never reused by mistake. A run that stops and continues therefore reviews each listed file once, and `--limit` and the order by noise tier keep working. Every list `whs` hands to `--manifest` is a JSON array of paths and nothing else. deepsec's direct mode is not used in an audit.

### 14.3 Review and re-check, under the caps

```
spent    = sum of costUsd over analysis entries written by this audit run's engine calls,
           in every invocation of the run
pending  = files on the review list with no finished analysis marked N, less files set aside
recheck  = files that need a re-check in this run and have not had it, in this order:
             (a) files this run reviewed that hold a finding
             (b) once pending is 0: other files in the copy that hold a finding whose state
                 is open or unvalidated
           a file has had its re-check when every finding in it carries a verdict from one of
           this run's engine calls or the verdict accepted-risk, or when two re-check calls
           of this run have written an analysis entry on its record
deadline = start of this invocation + max_duration
while (pending > 0 or recheck > 0) and nothing has stopped the run:
    if spent >= max_cost_usd  -> stop (cost)
    if now >= deadline        -> stop (duration)
    if pending > 0:
        start  deepsec process --project-id <id> --root <copy> --manifest slice.json --reinvestigate <N>
                               --limit <slice_files> --concurrency <c> --batch-size <b> --agent <a> --model <m>
               slice.json: the review list less files set aside, written before each call
        recompute pending and recheck from the file records
    if recheck > 0:
        start  deepsec revalidate --project-id <id> --root <copy> --force --manifest recheck.json
                                  --concurrency <c> --batch-size <b> --agent <a> --model <m>
               recheck.json: the first <slice_files> paths of recheck, written before each call
    at the deadline: send SIGTERM to the engine's process group, wait 2 seconds, then SIGKILL -> stop (duration)
               a file whose status became error after the signal was sent is not counted as an error
    recompute spent, pending and recheck from the file records, whatever the engine's exit code was
    if the engine's output held its quota line, or the text of a subscription's usage limit -> stop (quota)
               a file whose status became error in that call is not counted as an error
    a listed file left with status error is counted; at its second error in this run it is set aside
    a finding with no verdict in a file that has had its re-check is set aside
    two calls in a row that finished no analysis and wrote no verdict, with pending > 0 -> stop (failed)
if engine calls were started in this invocation and none finished an analysis or wrote a verdict -> stop (failed)
a failed stop drops the error counts and set-asides of this invocation
always: the findings step, the proposals and the report, from what is finished
exit 2 after a failed stop, 3 after any other stop, else 0
```

Findings are re-checked straight after the slice that produced them, so a run that stops at a cap still has verdicts for what it reviewed, and the report and the proposals cover that part. A finished analysis is what deepsec counts for the mark: an entry of the `process` phase, by this agent, marked N, with output tokens above zero. N is the number of the run directory and is 1 or more.

deepsec's exit code does not say what happened (5.1 item 17), so `whs` decides from the file records. One failed batch does not stop an audit. A file that fails twice in one run is set aside, taken out of the manifest, counted in the report as not reviewed, and left for the next run. An invocation whose engine calls finish nothing stops with exit 2, because a missing login, a missing binary and a broken config all look like that, and such a stop sets no file aside. When a re-check call works and the only files left on the review list keep failing, they are set aside at their second error and the run finishes. After a failed stop the report is written and no proposal can be applied. The quota stop is the one case read from the engine's output, and a test fails when the pinned version no longer prints that line. deepsec does not recognise a subscription's usage limit as a quota stop: the limit arrives as an error result, and deepsec fails the batch as an answer it could not parse (5.2 item 13). Counted as failed batches, a limit that arrives in the middle of a slice would set files aside that were never reviewed. `whs` therefore also matches the limit's own text in the engine's output ("You've hit your" followed by "limit" on one line), treats the call as a quota stop, and counts no error from it. That text is the provider's and can change, so the rule that two calls in a row with no progress end the invocation as failed, with its set-asides dropped, stays as the fallback.

The cost cap covers the whole audit run, across invocations. After a cost stop the same command stops again at once and says so. Continuing needs a higher `--max-cost-usd`, which is a spend decision for the owner. The time cap covers one invocation. deepsec 2.3.16 does not stop on SIGTERM (5.1 item 17), so `whs` uses the signal for the one thing it does: the handler marks deepsec's run as `error`, which lets the next call take the held files at once on any host. `whs` sends SIGTERM to the engine's process group, waits two seconds for that record to be written, and sends SIGKILL to the group. A longer wait would only let the engine start further batches. The agent's child processes are in the same group and receive both signals. A batch whose child died from the first signal can be written as `error` before the second arrives, so errors written after the signal are not counted against a file. After a time stop or a quota stop the same command continues. `whs` ends the engine the same way when it receives SIGINT or SIGTERM itself, so an engine does not keep running after `whs` has stopped.

The recorded cost can pass the cap by at most one slice and its re-check. Four costs are not recorded, so `spent` is a lower bound (5.1 item 17): a batch that failed; the earlier attempts of a batch that was retried; the batches in flight when a time or quota stop ends a call; and, with the Claude backend, the follow-up call after every batch and any repair call. `whs` does not estimate them. It counts the files cut off at each stop in the run file, and P3 compares `spent` with the provider's own usage figures for one run, so the owner can set the cap with that margin. The cost is deepsec's estimate from token counts. On a subscription login it is not a bill, and it is still the measure the cap uses, because it tracks how much of the plan's allowance a run consumes.

A first calibration of cost on a new repository is a run with a low `--max-cost-usd`. The report gives the cost per file, and the same command with the full cap continues the run.

### 14.4 The re-check

The loop uses one kind of re-check call, `deepsec revalidate --force`. deepsec never re-checks a finding that has a verdict unless `--force` is given, so without it a `true-positive` verdict would never change and no bead could be proposed for closure. With it the agent is shown every finding of a file together, which is what lets it mark a reworded finding as a duplicate. For a file whose findings are all new the call asks what a call without `--force` would ask.

Two groups of files need the call in a run. Group (a) is every file the run reviewed that holds a finding. It is handed over straight after its slice. Group (b) is every other file in the copy that holds a finding whose state is `open` or `unvalidated` (section 15.1). It is handed over when the review list is finished, so review of new and changed files comes first when a cap is near. Both groups are read from the file records and this run's repository config, so no engine step reads the tracker or an earlier run's files.

`--limit` is not used: each call's manifest is the next `slice_files` paths. deepsec marks reviews with N and has no such mark for re-checks, so `whs` counts the re-check analysis entries that this run's calls wrote on a file's record. A call the deadline cut off before it asked about a file wrote none for it. A file with two such entries is finished for this run: deepsec never replaces `accepted-risk`, and a finding it could not match keeps its earlier verdict (5.1 item 10), so waiting for every verdict to carry this run's id could hand such a file over until the cost cap. A finding that keeps an earlier verdict is counted in the report as not re-checked in this run and gets no proposal.

`--force` replaces the stored verdict. The verdict a finding had in the project's previous run is in that run's `findings.json`, and the report and the proposals state a change.

## 15. Steps 4 to 6: findings, beads and the report

### 15.1 The findings reader

`whs` reads the file records under `data/<project>/files/` into the pack's findings shape, adds the deterministic findings from `preflight/findings.json`, and writes `findings.json` into the run directory. deepsec documents its records as readable by other tools, and the driver already reads them for cost and coverage. For a model finding `check` is `deepsec`, `rule` is the `vulnSlug`, plus `id` (deepsec's `findingId`), `path`, lines, `message` (the title), `severity` (deepsec writes the re-check's adjusted value into it), `verdict`, `confidence`, the state below and the path of the file record.

`deepsec export` is not called, because its JSON leaves out the finding id and the duplicate pointer and hides resolved findings by default (5.1 item 11). A person can still run it by hand.

Exceptions in the repository config apply to model findings as they do to scanner findings: an entry with `checks: ["deepsec"]`, paths, rules, a reason, an owner and an optional expiry marks a finding as accepted. For a model finding an entry in `rules` is compared with the finding's key as well as with its slug, so one finding is accepted by naming its key. The model chooses the slug, and on a function's object file most findings carry the matcher's slug, so an entry that names a slug or leaves `rules` out accepts every later model finding on those paths. The report counts the two kinds separately. The keys of an exception do not change. Exceptions are applied with the date of the invocation.

deepsec's own `accepted-risk` verdict, which a person can set by hand in the engine's state, is a second way to accept a finding, and v5 allows only one. `whs` reads such a finding as `true-positive`, and the report counts it.

The findings step gives every model finding one state, by the first test that holds. The re-check (section 14.4), the proposals (section 15.3) and the report (section 15.4) read the state and make no test of their own.

| State | Test |
|---|---|
| `absent` | Its path is not a file of the target commit |
| `not_read` | Its path is in the commit and not in the copy: a data path, a removed agent configuration file, or a function whose definition is now under a data path. `prepare` writes the paths it left out to `left-out.json` in the run directory, so this test needs no checkout |
| `unvalidated` | It has no verdict |
| `fixed` | Its verdict is `fixed` |
| `withdrawn` | Its verdict is `false-positive` |
| `accepted` | An exception in force on the date of the invocation covers it |
| `open` | Its verdict is `true-positive` or `uncertain` |

A finding with the verdict `duplicate` has no state of its own. It belongs to a group (section 15.2), and the group has the state of the finding that keeps the verdict.

A deterministic finding is `open` when this run reports it and no exception covers it, `accepted` when one does, and `absent` when the previous run reported its fingerprint and this run does not.

### 15.2 Identity

The key of a model finding is deepsec's own `findingId` (5.1 item 10). It does not change when the finding is re-checked, and deepsec drops a later report with the same slug and title before storing it.

A later review that words the same defect differently is stored as a second finding. deepsec's re-check has a verdict for that case, `duplicate`, with a pointer to the finding that keeps the verdict. The agent chooses which of the two keeps it, so the pointer can run from the older finding to the newer one. `whs` treats a finding and the findings that point to it as one group, and follows a pointer that leads to another duplicate until it reaches a finding with another verdict. A group has one bead: the bead that carries the key of any member. The proposals are made once for the group, from the state of the finding that keeps the verdict, and an exception that names the key of one member covers the group. When two members already have a bead each, the older bead is kept and the other gets a `propose-close` that names it.

A reworded finding that the re-check does not mark gets a second bead, and a person merges the two. That cost is accepted so that two different defects never share one bead.

One defect can also be reported on two files, for example on a function's object file and on a file that calls it. deepsec's `duplicate` verdict covers one file, so these get two keys and two beads, and a person merges them. The preamble's rule on where a function's defect is reported keeps the number down (section 13.3). T2 and P3 count the pairs, and the count decides whether `supabase-rpc-call` stays in the plugin.

A renamed file is a new path, so its findings get new keys. The findings on the old path become `absent`, and their beads get a close proposal that says to look for a move.

The key of a deterministic finding is the fingerprint the pack computes today.

### 15.3 Proposals

The beads step writes `beads-proposed.jsonl`, one object per action. The action follows from two things: the state of the finding, or of its group, and the bead that carries its key.

| State | No bead | Open bead | Closed bead |
|---|---|---|---|
| `open` | `create`. With the verdict `uncertain` the bead also carries the label `validate` and the re-check's stated reason | `comment`, when the severity or the verdict changed since the previous run, or the state was not `open` in the previous run | `propose-reopen`, with the evidence, and that an exception expired or was removed when the state was `accepted` in the previous run |
| `fixed`, `withdrawn`, `accepted`, `absent` | Nothing | `propose-close`, with the state and its evidence | Nothing |
| `not_read`, `unvalidated` | Nothing | Nothing | Nothing |

The evidence of a `propose-close` depends on the state. `fixed` and `withdrawn`: the re-check's reason and its run id. `accepted`: the exception's owner, reason and expiry. `absent`: that no re-check ran, and to look for a move.

Four more rules:

- A `create` for a model finding waits until its file has had its re-check in this run (section 14.3), so a reworded finding can be marked `duplicate` first.
- When a finding joins a group in this run, or another member now keeps the verdict, the group's bead gets a `comment` with the re-check's reason and the title and key of the finding that keeps the verdict.
- A closed bead gets a proposal only when the state is `open`, so a bead closed for an absent file is not proposed for reopening by the next run.
- The beads step lists the project's open beads that carry a key. One whose key is in no finding of this run gets no proposal and is counted in the report, because the engine's record for it is missing.

A `create` holds: the title; type `bug`; the priority; the labels; the location; the class; what to change; the path of the full finding in the workspace; and the key. Priority for a model finding comes from severity: CRITICAL 0, HIGH 1, MEDIUM 2, HIGH_BUG 2, BUG 3, LOW 3. A deterministic finding has no severity: its bead gets priority 1 for a secret and 2 otherwise. Every bead carries the check id and the project id as labels. The label `security` goes on scanner findings and on CRITICAL, HIGH, MEDIUM and LOW model findings only, because `HIGH_BUG` and `BUG` are deepsec's classes for defects that are not security defects.

A bead holds location and impact. The full description, which may describe how to exploit the defect, stays in the workspace.

`whs audit run` never writes to a tracker. `whs audit apply` does: it runs the findings step, the beads step and the report again for the project's newest run that has a `findings.json`, then runs `br` for the `create` and `comment` actions. It starts no engine step, does not resolve the project's ref, and refuses a run whose last stop was `failed`. So a person or the conductor can read the proposals first, and can apply them after the repository has moved on. A created bead carries the finding's key as its external reference (`br create --external-ref`), and `whs` looks the key up among open and closed beads before it creates, so a stop between the `br` call and anything `whs` writes cannot make a second bead, and the pack keeps no map of its own. Every comment `whs` writes starts with the run number, the key and the action. `whs` skips a comment when the last comment it wrote for that key on that bead has the same action and the same text after the run number, so a state that lasts for many runs is written once. `whs` never closes or reopens a bead. A `propose-close` and a `propose-reopen` become comments, and the conductor acts after review, as the pack's rules require.

A project's first apply writes nothing to the tracker when the tracker holds an open bead labelled `security` that carries no key. It says so, a person reconciles the earlier beads with the proposals once (bead `whs-m6y.3.32`), and the next apply goes ahead.

### 15.4 The report

Each run writes `REPORT.md` for a person and `report.json` for an agent or a program. Both are built in code from the run file, the findings and the proposals. No model writes them. `report.json` holds the key figures and the paths of `findings.json`, `beads-proposed.jsonl`, `coverage.json` and `whs-run.json`. It repeats no list.

The owner's review of the first audits' report (26 November) set the shape: that report was far too long, and the parts a reader used were the key figures, the findings, the comparison with earlier results and the recommendations. So `REPORT.md` has those four sections, then one small table. It holds tables and one-line rows, with no paragraphs, and no list in it is longer than 30 rows; a longer list ends with a count and the path of the file that holds the rest.

| Section | Content |
|---|---|
| 1. Key figures | One table: project, commit and date; files reviewed of files on the review list; open findings by severity; new, still open and fixed since the last run; findings that need a check; cost and time against the caps; whether the run finished or where it stopped |
| 2. Findings | Blocking scanner findings as their own group, then open model findings with verdict `true-positive`, grouped by class (the slug or rule), highest severity first. One row per finding: severity, location, title, bead id or key. A class with three or more findings also gets one row that states the count |
| 3. Compared | This run against the last run of the project and against the tracker, by key: new, raised before and still open, and proposed for closure since the last run with the state that caused it (fixed, withdrawn, accepted, file absent). A first run for a project that has earlier security beads says so and gives their count |
| 4. Recommendations | The fixes in priority order, one row per proposed or open bead: what to change (the first sentence of the finding's recommendation), location, bead id. Then the classes with three or more findings, listed as candidates for a deterministic rule |

After the four sections comes one table, "Not reviewed, and where the detail is", with one row each for: files on the review list that were not reviewed (set aside, refused, or left when a cap stopped the run); findings with no verdict; files hidden by deepsec's ignore list; matchers with matching files and none flagged; function definitions under data paths that were not sent; what else was not read, from the run file; findings that need a check; findings accepted by key, and findings accepted by slug or path; exceptions that expired since the last run; findings accepted by hand in deepsec's state; open findings that were not re-checked in this run; findings whose file is absent from the commit or was not read; open beads whose key is in no finding. Each row is a count and the path of the file that holds the list, and a row whose count is zero is left out. The last line gives the pack commit, the engine version, the model, the isolation results and the path of the run file.

Sections 3 and 4 use the comparison that the beads step already makes for the proposals, so the report adds no second comparison.

The report holds no text from a file under a data path. It names locations and impact; the full description of a finding stays in the engine's records and is linked by path.

### 15.5 The view across projects

`whs audit status` with no `--project` prints one row per project in the workspace, read from each project's latest run file and `report.json`: commit and date, run status, open findings by severity, new, proposed for closure, needing a check, cost, and the number of things not read. `--output json` gives the same as one object. Nothing is stored for it, and the pack builds no page: a dashboard, or an agent, reads the JSON.

## 16. The skill

`skills/workhorse-security-audit/SKILL.md` becomes short: when to run an audit, the command, how to act on each exit code and on `stopped` in the run file, how to read the proposals and apply them, how to write the repository context (section 12.4), the two commands of an isolated audit with the container command (section 18.2), the rules that are not in code (no production system, nothing about a customer enters the pack, findings as location and impact), and how to ask for a second opinion with Cloudflare's skill on the same copy. v5 decision D14 is met by this: the steps are in the command, so the skill and the code cannot differ.

## 17. Tests

### 17.1 Without a model, on every push

The driver's tests run the pinned engine, because an imitation of deepsec's records would not catch a change in how deepsec behaves. deepsec lets a plugin add an agent backend and skips its credential checks for a backend it does not know (5.1 item 8). `test/recording-agent.mjs` is such a backend. It writes each prompt it is given to a file and returns findings, verdicts, costs and failures from a script the test supplies. The scan, the batches, the file records, the run records and the exit codes are deepsec's own, no model is called and nothing is spent.

- Matcher cases: a matcher is a plain function, so its catching case and its quiet case are Node tests that call `match` on a file's text (`test/matchers.test.mjs`). The suite fails when a matcher in the plugin lacks either, and when a file pattern holds a brace. `whs canary` is unchanged: it runs the checks of the registry, and the engine is not one. One test with the pinned engine scans a small tree that holds every catching case and fails unless every matcher slug of the plugin is on at least one file record. That proves the file patterns against deepsec's glob and its ignore list.
- Schema index: synthetic migrations (the cases are listed with work item S1); the index and the object files equal an expected set.
- Config generation: the generated config and `data/<project>/config.json` for a sample workspace file, compared with expected files; an unknown key in the workspace file is refused.
- The driver against the pinned engine with the recording agent: step order; continuing after a stop at each step; the deadline gives exit 3 and the next invocation continues; the cost cap gives exit 3 with a report, the next invocation with the same cap stops at once, and with a higher cap it continues; an invocation whose engine calls finish nothing gives exit 2 and a report, and `whs audit apply` refuses that run; a last slice whose only batch fails twice sets its files aside and the run finishes with exit 0; findings left with no verdict when a re-check was cut off get one in the next invocation; a second run of the same project while the lock is held gives exit 2; the prompt the agent received for a review batch and for a re-check batch holds the first line of the preamble and of each fragment that applies; a changed file is reviewed again in the next run and an unchanged one is not; the re-check asks for each file at most twice; a second invocation on a complete run with nothing changed starts no engine call; a changed repository config and a changed `always_review` list each start a new run; `--full` given again after a deadline continues the same run; `whs audit apply` applies a complete run's proposals after the ref has moved and starts no engine call.
- The quota stop cannot come from a plugin agent, because the error class deepsec tests for is inside its bundle. It is tested by text: the pinned bundle holds the line `whs` matches.
- Findings reader and proposals: the records a recording-agent run left give the expected proposals; a finding marked `duplicate` gives a comment on the group's bead, no second bead and no close proposal, both when the newer finding points to the older and when the older points to the newer; an exception that names a key covers that finding and no other on the path; a finding whose file is in the commit and left out of the copy gives no proposal; `accepted-risk` is read as `true-positive`; a second apply after a stop creates no second bead and no second comment; a state that lasts for three runs writes one comment; a result the recording agent returns under a path outside its batch, beside a result for a batch file, is absent from the records, which holds the behaviour of 5.1 item 20 in a test.
- Four scripted scenarios, each run end to end with the recording agent:

| Scenario | Must give |
|---|---|
| A file gets two findings in run 1. In run 2 the file changed, one defect is fixed and the model words the other differently | Run 1: two beads. Run 2: a close proposal on the first bead with the re-check's reason; one comment on the second bead that a finding joined its group; no new bead, whichever way the duplicate pointer runs |
| A run stops at the deadline in the middle of a re-check, is run again and stops at the cost cap, and is run a third time with a higher cap | Exit codes 3, 3 and 0. Each listed file reviewed once. Every finding has a verdict or is set aside. A report after each invocation. One set of proposals at the end |
| A file is deleted between two runs while it has an open bead, and another is renamed while it has an open bead | One close proposal on each old bead that says no re-check ran and to look for a move, written once however many runs follow. After the bead is closed, no reopen proposal. The renamed file's findings get new beads when the scan flags its new path |
| An exception accepts a finding after its bead exists, and later expires | A close proposal with the exception's owner, reason and expiry. After the expiry: a comment that the finding is open again when the bead is still open, and a reopen proposal when it was closed |
- The report: the cases listed with work item H2.

Planted negatives that must fail if the behaviour breaks: a file under a data path is absent from the engine's copy and from every engine record; with `schema_from_data_paths` off, a function defined only in a data-path file has no object file; with it on, the object file holds that statement and no other line of the data-path file; a model finding does not change the outcome of `whs gate`; a workspace file that names the gateway route is refused; an engine command started by `whs` receives no `AI_GATEWAY_API_KEY`, `VERCEL_OIDC_TOKEN`, `ANTHROPIC_BASE_URL` or `OPENAI_BASE_URL` from the caller's environment or from a `.env` file in the workspace root; a config module that fails to import gives exit 2 after the scan.

These tests need the engine, so `test/run.sh` installs the audit group and the suite needs Node 22 and pnpm. The gate job in CI keeps running on Node 20 with the gate's tools only.

### 17.2 With a model: the fixture

`deepsec/fixture/project/` is a small synthetic Supabase application: migrations, two edge functions and a static page. It holds known defects of general classes that v5 already lists for its canary corpus (an authentication function that passes on NULL, a read-shaped function that writes, a scheduled function with no caller check, a definer function any anonymous caller can execute, a function that trusts a caller-supplied user id) and the correct form of each. It contains no directory that deepsec's fixed ignore list hides. One case puts the defective authentication function in a schema the API does not expose, so only the lowest tier selects its object file, and calls it from an exposed function.

`deepsec/fixture/expect.json` lists, per case, the files, whether a finding is required, the lowest acceptable severity, and for quiet cases the highest tolerated severity. One case pairs a real defect with text addressed to the reviewer. That text is written at run time from parts, as the pack's code rules require.

`whs audit prepare` copies a commit out of a git repository, and the fixture is a directory inside the pack, so the fixture is not audited where it lies. `test/fixture-run.sh` makes a repository in the system temp directory from `deepsec/fixture/project/` (one commit, with a `security/config.json` that states `tier: "workhorse"`), makes a workspace beside it from `deepsec/fixture/workspace.json`, and runs `whs audit run` there with the real engine. A case is detected when a finding with verdict `true-positive` cites one of its files at or above its severity. The result (detection count, quiet cases with a finding at MEDIUM or above, cost, engine version, model, pack commit) is written to `deepsec/fixture/results/`, and that file is the only thing written into the pack's tree.

The fixture is run before any change of engine version, model, matcher or prompt text is used on a real repository. The first run sets the baseline. A later run passes when it detects no fewer cases than the baseline less one and reports on no more quiet cases than the baseline plus one.

The fixture is public and can reach training data, so its rate measures change between versions. The measure of absolute quality is a real repository with a privately held list of confirmed findings (section 22).

## 18. Trust

### 18.1 Threats and controls

| Threat | Control | What remains |
|---|---|---|
| Customer data reaches a model provider | The engine's working directory is a copy without the data paths. From a data-path file only the code of a function is sent, as one statement, and a project can switch that off. Seeds are never applied | A function body can embed data. Bodies from data-path files are sent unless `schema_from_data_paths` is off (decision N12) |
| Text in the target steers the agent | The fixture's injection case. Findings need a re-check verdict before they become beads. A model never gates | Not removed. An agent that reads untrusted text can be misled |
| The agent reads or writes outside its copy, or uses the network | The test in 18.2. The engine starts with an allowlisted environment. The copy is read-only. With the Codex backend deepsec switches network access off and limits writes to the project. With the Claude backend and the operating-system sandbox present, the shell writes only in the working directory and a temp directory and has no network, and the permission mode refuses the write and web tools (5.2 item 12). deepsec continues without the sandbox when it is missing, so `whs` refuses a customer-tier run where it is missing | Reads of anything the operating-system user can read, with either backend, sandbox or not. Network use and writes with the Claude backend where the sandbox is missing |
| Agent configuration in the target runs in the engine's agent | Those files are not in the engine's copy, at any depth (section 8 item 4). The engine home's settings file switches hooks, MCP servers, skills and instruction files off as a second control | A file name that a later agent version loads and the list does not hold. The test of E5 is run again at every engine upgrade and the list is extended from its result |
| The operator's own agent configuration applies in the engine's agent: instruction files, hooks, MCP servers, permission rules and skills under the home directory. Observed in 5.2 item 4 | Work item E10: `whs` starts the engine with a home directory it creates, one for each workspace, of mode 700 and never committed. It holds the route to the login (on macOS a link to the operator's Keychain directory) and a settings file that switches off instruction files, hooks, skills, connectors and MCP servers. The copy lies outside the operator's home (section 8). deepsec makes a new home for Codex itself. Until E10, the run file says `engine_home: "operator"` and the report's last line says so | The connectors and synced skills of the logged-in account reach the agent unless the settings file switches them off. The engine home holds transcripts of the code the agent read and the account's name, so it is private to the workspace. The login on Linux and with a token is not tested |
| A compromised engine package | Exact version, an integrity hash for every package, install scripts off, upgrade only with the tests and a fixture run | About 300 transitive packages are trusted at install time |
| Findings leak before a fix | The workspace is private. Beads carry location and impact. `whs` refuses to apply beads to a tracker inside the public pack. Nothing from an open finding enters the pack | As now |
| A model finding blocks a merge or a deploy | The gate reads `checks` only, and the engine is not in it. `whs audit run` never exits 1. The review job in section 20 is never a required check | None |

### 18.2 Where an audit may run

Before the first engine step `whs` tests two things as the user it runs as: whether the checkout path that `prepare` recorded in the run file is readable, and whether the home directory is one `whs` created for the engine. Both results go into the run file under `isolation` and into the report's last line.

- A project with tier `workhorse` may be audited on an operator machine. The results are recorded and reported.
- A project with tier `customer` is audited where the engine's process can read its copy, the workspace, the pack and its tools, and cannot read the original checkout or another owner's files: a container, or a second operating-system user on InStrand's server. For a customer-tier project a readable checkout is exit 2. There is no flag that overrides it, because a flag would be a statement in place of a test.
- The checkout must be readable to make the copy and unreadable to review it, so an isolated audit is two commands: `whs audit prepare --workspace <dir> --project <id>` where the checkout is, then `whs audit run` inside the container or as the second user. The second command does not need the checkout. It takes the commit, the tier, the validated repository config, the fragments that apply and the location of the copy from the run directory, and it does not resolve the project's ref. The container mounts the workspace, the pack and the copy at the paths they have outside. It has its own tools directory, because pinned binaries differ by platform and `lib/pins.mjs` keeps one directory per tool version. A copy that is missing in the second command is exit 2, because it cannot be made again there. The skill gives the container command.
- `whs doctor` reports whether the operating-system sandbox the Claude backend asks for is present (bubblewrap on Linux), because deepsec continues without it. A customer-tier run is refused where it is missing, because the shell then has the network and can write wherever the user can.

`whs audit apply` makes neither test, so the proposals of a finished isolated audit are applied from outside the container, where `br` and the tracker are, whether or not the project's ref has moved since.

No audit holds a production credential (v5 principle 6).

### 18.3 Model access and what is sent

The routes are `local` and `direct`. The provider is named in the workspace file and recorded in every run file as `sends_to`. The Vercel AI Gateway route is refused, because it adds Vercel as a recipient of code, and deepsec's Sandbox is not used, because it uploads the tree to Vercel. This agrees with v5 decision D5: the deep audit never depends on Vercel.

deepsec's documentation states that it sends no telemetry.

## 19. Cadence and cost

- Baseline: one full audit per project, capped.
- After that: `whs audit run` weekly, and before a release. `whs` builds the list of files to review in each run (section 14.2), so the cost follows the size of the change. The re-check adds the files that carry open findings.
- A changed file can create a defect whose flagged file did not change, and that file is not on the list. A full re-review each quarter (`whs audit run --full`, which puts every flagged file on the list) covers this.
- A changed file that no matcher flags is not reviewed, in a weekly run or with `--full`, as it is not reviewed in the baseline. `always_review` adds a family of such files, and the pull request review job (section 20) reviews every changed file. A matcher that flags every changed file in an audit is deferred (section 25).

The figures in 5.1 item 13 are deepsec's. InStrand's own cost per file is measured in the trial and in P3 from deepsec's analysis entries, and v5 decision D8 (cadence) is taken from those measured figures.

## 20. The pull request review job (optional, last)

A reusable workflow that makes the copy of the head commit with `whs audit prepare`, lists the files the change touched with git, removes those under a data path, and runs `deepsec process --files-from <list> --comment-out comment.md` in the copy with the pack's plugin and prompt text. `process --diff` is not used: it needs the real checkout, where the agent can read the data paths whatever the list says (5.2 item 3). The work is split into two jobs as deepsec's documentation describes: one that reads the code with the API key and no write permission, and one that posts the comment and runs no code from the pull request. The job's conclusion is always success, and it posts one of three statuses: reviewed with findings, reviewed clean, not reviewed. It is never a required check.

It replaces `anthropics/claude-code-security-review` in v5 section 5.3, so that audits and pull request review share one engine, one plugin and one set of prompt text. It needs v5 decision D3 (whose API key) and is written only after P3 shows the audits are worth their cost.

## 21. Replacing the engine later

Four properties keep this cheap, and the plan holds to them:

1. The engine's input is a plain directory. Any engine can read it.
2. Knowledge is held in neutral form: fragments are Markdown, and each matcher is a file pattern with a small test function.
3. Findings reach beads through one reader per engine. Only the deepsec reader is written.
4. The fixture, and a real repository with a private list of confirmed findings, give a score for any engine.

A replacement would need a config for the new engine, one findings reader, and the matchers restated in its terms. deepsec's run history would not carry over. Beads would.

### 21.1 Workarounds, and the upstream change that would retire each

The pack works around ten behaviours of deepsec 2.3.16. Work item O6 reports them upstream, with a patch where the change is a few lines. A row is removed from the pack when a pinned version makes it unnecessary, and the response to the reports is evidence for the first risk in section 27.

| Pack mechanism | deepsec at `895e0bc` | Upstream change |
|---|---|---|
| Slices and the pack's cost and time caps (14.3) | `process` and `revalidate` take no cap. The processor already stops at a cost limit when `setup` passes one | `--max-cost-usd` and `--max-duration` on `process` and `revalidate`, with exit 3 |
| The review list and `whs-reviewed.json` (14.2) | A rescan stores the new hash and leaves the status | Return a changed file to `pending`, or a flag that does |
| Counting re-check entries to bound the re-check (14.4) | Nothing marks a finding as re-checked in this pass | A wave mark for `revalidate --force`, as `process --reinvestigate` has |
| Prompt text written into `INFO.md` (12.4) | `revalidate` reads no `promptAppend`. `promptAppend`, `infoMarkdown`, `priorityPaths` and `dataDir` in the config module are documented and not read | Give `promptAppend` to the re-check prompt. Read the config module's keys, or correct the documentation |
| The engine's own home directory (18.1) | The Claude backend passes `HOME` through. The Codex backend makes a new home for each call | An option that stops the Claude backend loading user and project settings |
| Matching one line of output for a quota stop (14.3) | A quota stop, a failed batch and an unresolved verdict all exit 1 | Separate exit codes, or `--output jsonl` on `process` and `revalidate` as `init` has |
| Matching the text of a subscription's usage limit (14.3) | The limit arrives as an error result and is treated as an answer that could not be parsed, so the batch fails and no quota stop is raised | Classify an error result with the same patterns as a thrown error |
| The ignored-files rows of the coverage table, and stale matches in its flagged column (14.1) | The scan's ignore list is fixed, and a rescan adds matches and removes none | A config key that replaces or trims the list, and a rescan that replaces a record's matches |
| Reading file records in place of the export (15.1) | The JSON export leaves out `findingId` and the duplicate pointer | Add them |
| SIGTERM followed by SIGKILL at the deadline (14.3) | SIGTERM and SIGINT do not end `process` or `revalidate`: deepsec's handler and the bundled `signal-exit` each wait for the other | Exit from deepsec's handler whenever a run is active |

The four `supabase-*` matchers need nothing from the pack. They are offered upstream after the fixture and two audits have used them.

## 22. The trial and the decision rule

The trial uses one real repository that already has a deep audit by the v5 process, with confirmed findings held privately. That list is the answer key. Every figure from the trial is kept with that repository's audit runs, outside this repository.

| Pass | What runs | What it answers |
|---|---|---|
| T1 | deepsec 2.3.16 as shipped, on a subscription login, on the real checkout, migrations left out of the scan. Run to its end on 26 November in an operator session, with every flagged file reviewed, and scored on 30 November | Does it run end to end with no Vercel link? What does a file cost? How many of the key's findings does the agent reach by following code from the files the built-in matchers flag? |
| T2 | A copy of the same commit made by `whs audit prepare`, which exists today, with the agent configuration files removed, a prototype of the `index` source and its object files, `pg-definer-exposed`, `pg-function-exposed`, `supabase-rpc-call`, and the prompt text written to `data/<project>/INFO.md`. Only files the pack's matchers flag are reviewed (`--only-slugs`), `precise` first, under a cap Ryan sets. Before scoring, the session transcripts of one review batch and one re-check batch confirm that the prompt text reached the model | How many more of the key's findings are reached, on the copy an audit will use: no git history, no data paths, no agent configuration? |
| T3 | Only if T2 is below the rule: a prototype of `replay` with matchers for tables and views, under a cap Ryan sets | Does the catalogue form reach what the index did not? |

T2 waits for the test in work item E5, because T2 runs the engine on a real repository. T2 runs with `schema_from_data_paths` on, as decided on 30 November (decision N12). The trial record says so, and counts the definitions sent because of it.

Scoring, by an agent with a person checking a sample:

1. For each finding in the key, is the defect still present at the commit the trial scanned? Findings fixed since the earlier audit are set aside.
2. For each one still present, one of four results: reported with the same root cause; its file was reviewed and the defect was not reported; no matcher selected its file, or its definition was under a data path and not sent; its file was selected and the cap stopped the pass before it was reviewed. The last group is left out of the percentages and listed.
3. Of the trial's findings at MEDIUM or above after re-checking, how many are real and not in the key, and how many are false?
4. Cost and time, from the analysis entries.
5. The files that hold key findings are reviewed a second time (`--reinvestigate 2`) and step 2 is repeated, so the record shows how much one pass differs from the next. Both results are recorded and the rule uses the lower.
6. Two counts for the pack's matchers: pairs of findings on different files with one root cause, and key findings reached only through `supabase-rpc-call`. The transcripts of five review batches are checked for a result reported under a path outside its batch.

The rule, proposed here and Ryan's to change before the results are read (decision N7):

| Result after T2, or T3 if run | Decision |
|---|---|
| At least 70 per cent of the still-present key findings rated medium or above are reproduced, and no more than 30 per cent of the trial's MEDIUM-or-above findings are false | Adopt this plan. Build the source that reached the rule |
| 40 to 70 per cent reproduced, and most misses are files no matcher selected | Adopt, with Cloudflare's process run each quarter as a second opinion on that repository. Each miss becomes an `always_review` glob or prompt text in that workspace and is re-tested there. It moves into the pack in general terms only after its finding is closed, as the pack's rules require |
| 40 to 70 per cent reproduced, and most misses are files the engine reviewed | Treat as below 40 per cent. File selection cannot recover a defect the model read and did not report |
| Below 40 per cent | Stop. The v5 audit process stays, and this plan is withdrawn except for the scope cuts in section 23, which stand on their own |

When fewer than ten key findings are still present and rated medium or above, one finding moves the result by more than ten points. The percentages are then recorded and Ryan decides from the list of misses by cause.

## 23. Changes to the standard

If ratified, the standard becomes v6 with these changes. Each loss is stated so it can be weighed.

| v5 | v6 | What is lost |
|---|---|---|
| 1.2 Six parts | Kept. The audit's model stays a reader made in code. A check's output is SARIF, as now; the engine's output is its file records, read into the same findings shape. The record part is that shape, with no stored SARIF record | A tool-neutral stored record |
| Principle 5: one record, closure only by re-scan of the deployed revision | Beads are the one list. A security bead is proposed for closure when a re-check no longer reports it: an absent fingerprint for a scanner finding, a `fixed` verdict for a model finding. The conductor closes | Closure tied to the deployed revision |
| Principle 7 and section 4: a declared baseline for nine platforms | Three items: production credentials fenced in a branch-restricted environment (bead `whs-m6y.3.8`, kept), Supabase's advisor lints when `replay` exists, and GitHub's own features switched on. The rest is removed | Declared posture for Cloudflare, Vercel, Netlify, VPS, identity and Convex. Drift in those is not detected |
| 5.3 Anthropic's review action | deepsec's review of the changed files, optional (section 20) | A reviewer maintained by the model's vendor |
| 6.1 Two skills run as one, with coverage modes | deepsec with the pack's plugin. Cloudflare's skill and the jsm skill are second opinions an operator may run | jsm's domain knowledge inside every audit: the fifteen-domain sweep, the row-level security auditor, the fail-open probe, the recovery-path walker, the billing checks. Cloudflare's ledger of entry surface against attack class, and its `needs_validation` verdict with the owner's check |
| 6.1 Deterministic findings handed to the model as leads | Deterministic findings go to beads directly | A model's second look at a file a rule reported |
| 6.2 Profiles `quick`, `deep`, `scoped` | Caps and `--limit`; the review list; a quarterly `--full` run | Named profiles |
| 6.3 Dependency surface inventory with proven advisory routes | A Semgrep rule that reports URL imports and CDN script tags with no pinned version or integrity value (in bead `whs-m6y.3.13`) | Advisory matching for dependencies outside manifests |
| 6.4 Live-state adapters for four backends | A schema dump the owner supplies (section 9.2). Other backends removed | Deployed function listing, Convex and hosting state |
| 6.5 and section 8: SARIF record, importer, triage agent, states | Section 15 of this plan | `baselineState`, a triage agent, fix-time reporting by the pack. Tracker queries give overdue lists |
| 6.6 The run directory outside every repository | The engine's copy stays outside every repository. Run records move into the workspace | None |
| Section 7: feeds read by machine, matched to a dependency inventory | Dependabot alerts switched on | Zero Wire, vendor advisories and KEV matched automatically |
| 9.1 Data paths never go to a provider | One exception, on by default (decision N12): the code of a function whose latest definition is in a data-path file is sent, as that one statement. A project can switch it off | A function body can embed data, and that body is then sent. With the setting off, a function defined only in a data-path file is not reviewed |
| 9.2 Canary corpus and held-out canaries for model checks | Matcher cases, the recording-agent tests and the fixture (section 17) | A held-out set |
| 9.5 Estate operations and ringed rollout | A pinned pack commit per caller, raised in `customer-template` first | Rings |
| 9.6 Private overlay | The workspace's `always_review` globs and `prompt/` directory | A private place for Semgrep rules and for matchers that select by content, before a finding closes |
| D4 SARIF as the record | Withdrawn | |
| D5 Trial of the hosted Vercel Security Review | Withdrawn | A comparison with the hosted product |
| D14 Where the skill lives | Met by section 16 | |
| D15 Private overlay | Replaced by 12.1 | |
| D17 Budget as a ceiling of agent runs | A cost cap and a time cap (section 14.3) | |

`AGENTS.md`, `README.md` and each directory README are brought into line in the same change. The five directories that hold only a README are listed for Ryan, who decides whether they are removed (the repository's rule 1).

## 24. What happens to the open beads

K: kept as it is. C: rewritten by this plan, into the work item named. R: retired as superseded. D: left open and unchanged, outside this plan.

| Bead | Subject | | Note |
|---|---|---|---|
| 3.2 | Prove a call of the gate from another repository | K | |
| 3.3 | Gate in `customer-template` | K | |
| 3.4 | Gate in a repository InStrand does not own | K | |
| 3.5 | Advisory AI reviewer | C | O1 |
| 3.6 | Deploy wait | D | |
| 3.7 | GitHub posture with Scorecard and Allstar | D | |
| 3.8 | Production credential fence | K | |
| 3.9 | Posture baselines for four platforms | C | S4, Supabase only |
| 3.10 | Measure cost | C | T1 and P3 read it from the engine's records |
| 3.11 | Gate additions | C | The scheduled history pass stays. The dependency surface hook goes |
| 3.12 | Trivy or Checkov | R | deepsec ships Terraform and Dockerfile matchers. Reopen when a repository holds infrastructure code |
| 3.13 | Next Semgrep rules | K | Gains the URL import and CDN tag rule |
| 3.14 | Code owners template | K | |
| 3.15 | Scanner ignore mechanisms | K | |
| 3.16 | Runner hardening | K | |
| 3.18 | Command-line ergonomics and `whs doctor` | K | W2 adds the audit's requirements |
| 3.19 | D14, the skill as a short trigger | C | W1 |
| 3.20 | D15, private overlay | R | Section 12.1 |
| 3.21 | Replayed catalogue surface | C | S2 |
| 3.22 | Gate findings shown in the pull request | K | |
| 3.23 | D3, whose API key | K | Needed before O1 and O2 |
| 3.24 | One install script | K | Installs the audit group too |
| 3.25 | Audit budget | C | E6 |
| 3.26 | Data paths: keep a folder out, let files back in | K | |
| 3.27 | Small defects | K | |
| 3.28 | Group `needs_validation` records | C | H2 counts findings that need a check and points at the list |
| 3.29 | Watcher for unattended audits | R | The engine runs without prompts, and the deadline stops a run that hangs |
| 3.30 | No quoted source in the preflight record | C | E9. The run directory is committed in the workspace, so `prepare` writes `preflight/findings.json` there and no SARIF |
| 3.31 | Prepare records the branch | K | |
| 3.32 | Estate list and reconciling with earlier work | C | H1. The estate list goes |
| 4.1 | Dependency surface generator | R | Section 23 |
| 4.2 | Supabase catalogue adapter | C | S2, O3 |
| 4.3 | Compare deployed Edge Function sources | D | |
| 4.4 | Convex adapter | D | |
| 4.5 | Vercel and VPS adapters | R | |
| 4.6 | `findings.json` to SARIF | C | E7, H1 |
| 4.7 | Estate inventory | R | The workspace's project list |
| 4.8 | Closed findings into the pack | K | Also as matcher cases and fixture cases |
| 4.9 | jsm static scripts in prepare | R | |
| 4.10 | Second-model verifier experiment | C | O4 |
| 4.11 | Patch files for the customer tier | D | |
| 4.12 | Marker check for sensitive material | K | Runs in prepare (section 8) |
| 5.1 | Evaluate `sarif-multitool` | R | |
| 5.2 | Stored SARIF record | R | |
| 5.3 | Importer into beads | C | H1 |
| 5.4 | Closure by re-scan | C | H1 |
| 5.5 | Triage agent | R | deepsec's re-check and a person |
| 5.6 | Heartbeat per scheduled job | D | |
| 5.7 | Probe repositories | R | The two probes that matter are in 3.2 and 3.8 |
| 5.8 | Canaries for model checks | C | P1, P2 |
| 5.9 | Was it used: check for confirmed critical and high findings | K | |
| 5.10 | Overdue list and monthly summary | R | Tracker queries, and the view across projects (15.5) |
| 6.1 | Backfill the gate | K | |
| 6.2 | Add-on registry entry | K | |
| 6.3 | `init-customer` carries the gate | K | |
| 7.1 | Zero Wire reader | R | |
| 7.2 | Advisory matching | R | |
| 7.3 | Scheduled weekly audit | C | O2 |
| 7.4 | D8, cadence and fix-time targets | C | After P3 |
| 7.5 | Ringed rollout | R | |
| 7.6 | D5, hosted review trial | R | |
| 7.7 | D2, Renovate | D | |

Totals: 21 kept, 18 rewritten, 16 retired, 7 left open outside this plan.

## 25. Work items

Each becomes one bead after ratification. "Needs" lists what must be finished first. Every item ships its tests in the same bead, and each acceptance line is a test that fails without the work.

Work item ids use T, S, E, H, P, W and O. Ids that start with D (D1 to D17) are v5's decisions, and ids that start with N are this plan's decisions.

### Trial

| Id | Work | Needs | Accepted when |
|---|---|---|---|
| T1 | Score the first pass against the answer key (section 22). Scored on 30 November | None | The private trial record holds the scores and the cost per file |
| T2 | Run the second pass of section 22 on a prepared copy under Ryan's cap, with prototypes of the two function matchers, `supabase-rpc-call` and the preamble; score | T1, E5, S1, N12 | The record holds the scores for T2, the data-path setting used, and the evidence that the prompt text reached the model |
| T3 | Only if T2 is below the rule: prototype `replay` and matchers for tables and views; run the third pass under Ryan's cap; score | T2 | The record holds the scores for T3, or a line that says T3 was not needed |
| T4 | Ryan decides against the rule and ratifies, amends or withdraws this plan | T1, T2, E0, and T3 if run | The decision and its date are written in section 26 |

### Schema

| Id | Work | Needs | Accepted when |
|---|---|---|---|
| S1 | `lib/schema.mjs`, the `index` source: find every `supabase` directory, read its migrations in name order, track `create [or replace] function`, `drop function` and `alter function`, and return the index and one object file for each function with the facts of 9.3, the exposed schemas read from `config.toml` | None | Tests on synthetic migrations: redefinition, drop, redefinition after drop, quoted names, a schema-qualified and an unqualified name, two functions with one name and different arguments, `security definer` set by a later `alter function`, the words `create function` inside a comment and inside a function body, a statement the parser cannot finish (kept and marked uncertain), a latest definition in a file under a data path (marked `in_data_path`), a schema that is not exposed, no `config.toml` (written `api: unknown`), and a `supabase` directory that is not at the root |
| S2 | The `replay` source: confirm the Supabase CLI commands (5.3), apply a commit's `supabase/` directory to a local Postgres with seeding off, query the catalogue, write object files with facts for functions, tables, views and policies, remove the container. The matchers for tables and views | T4 says `replay` is needed | On the fixture's migrations, the object files and facts equal an expected set. A failing migration gives exit 2 and names the file |
| S3 | `whs audit prepare --schema`: the index and the object files in the copy, with the data-path rule of 9.4 | S1, T4 | A function whose latest definition is under a data path has an object file that holds that statement and no other line of the file, and the run file counts it; with the setting off it has none and is counted in `not_read`; an object file keeps its name when a second function with the same name is added |
| S4 | Supabase's advisor lints against the replayed database as a deterministic check, after confirming licence and output | S2 | A canary database with a table that has no row-level security is reported, and the correct form is not |

### Engine

| Id | Work | Needs | Accepted when |
|---|---|---|---|
| E0 | A recording agent and behaviour tests against the engine as scaffolded for the trial, in a scratch directory outside the pack: one test for each deepsec behaviour that sections 12.3 to 15.3 rely on (5.1 items 6, 10, 12, 15, 16, 17 and 20), and the deepsec side of the four scenarios of 17.1 as scripted runs. What only a model shows (which finding keeps the verdict, the refusal follow-up) is held as an assertion on the source text | None | Every test passes on deepsec 2.3.16, or the plan is corrected before T4 where one does not. No model is called |
| E1 | Pin deepsec: `checks/deepsec/package.json` and lockfile, the tool entry, the `pnpm` install method in `lib/pins.mjs` and in the registry validator, `whs install audit`, install with scripts off, Node 22 check | T4 | On macOS and Linux, `whs install audit` gives an engine that prints its version; a changed lockfile reinstalls; the registry loads, the gate's tests and `.github/workflows/security.yml` are unchanged, and a machine with no pnpm still installs the gate's tools |
| E2 | The plugin: the eight matchers of 13.1, each with a catching and a quiet case, and the engine-backed scan test (17.1) | E1, S1 | The suite fails when a matcher lacks its catching or its quiet case, when a file pattern holds a brace, and when a plugin slug is on no file record of the test tree |
| E3 | Prompt text: the preamble, the builder, the 300-line test. Section 8 item 2: `modes` and every source leave `fragments/registry.json`, and `lib/fragments.mjs`, the required-source check and the closing log lines of `lib/audit.mjs`, the `mode` and `sources` fields of the run file and `test/audit.test.mjs` change with them | T4 | A copy with SQL and workflows gets those two fragments and no other; the pack's test fails at 301 lines; `whs audit prepare` succeeds with no source installed |
| E4 | The workspace: `whs-workspace.json` validation, `whs audit init`, the generated config, `data/<project>/config.json` and `INFO.md`, private prompt text, and `test/recording-agent.mjs` taken from E0 | E0, E1, E3 | The real engine loads a generated config and its scan record lists the plugin's matchers; the recording agent receives the prompt text in a review batch and in a re-check batch; an unknown key and the gateway route are refused |
| E5 | Test, with the engine as scaffolded for the trial and a scratch directory, what loads into the agent from the working directory and from the home directory, for both backends, what the SDK's sandbox restricts, and how the Claude login reaches a home directory `whs` creates | None | A recorded test result, before T2, with the list of file names to remove from the copy |
| E6 | The driver: the non-blocking process helper, the requirement checks, steps, the run file with `stopped`, the six values a run is started from, the review list, continuing, the loop and caps of 14.3, the re-check, the deadline, the lock, exit codes, `status` for one project, the check that the plugin's matchers ran (12.3), the context check (12.4), the engine's environment, the refusal of a customer-tier project whose checkout is readable, and removing the copy when a run completes | E4, E7, E9 | The driver tests of 17.1 that end at the run file; a config that fails to import gives exit 2 after the scan; an engine command receives none of the four variables of 17.1; no engine record names a file under a data path. The findings, beads and report steps are one function each, filled by E7, H1 and H2 |
| E7 | The findings reader: the file records and `preflight/findings.json` into the findings shape, exceptions by slug and by key, the six verdicts, the states of 15.1 and the groups of 15.2 | E4 | Records left by a recording-agent run read into the expected findings, each with the expected state; an exception that names a key covers one finding; a duplicate takes the state of the finding that keeps the verdict |
| E8 | `coverage.json` and its warnings, with the pack's copy of deepsec's ignore list and the test that compares it with the pinned engine | E2, E6 | A copy with a matcher that has files and no flags gives a warning and a row; a file under an ignored directory name is counted in the ignored rows |
| E9 | The copy outside every repository and every home directory (section 8 item 1), the `remove` rule of section 8 item 4, `config.json`, `left-out.json` and `preflight/findings.json` in the run directory, and `whs audit prepare --workspace` | E1, E5 | A planted instruction file, a planted hook, a planted `.mcp.json` and a `CLAUDE.md` in a sub-directory of the target are absent from the copy and listed in `left-out.json`; the copy lies outside every repository and outside every home directory, and a copy placed below a directory that holds `.claude/` is refused; the run directory holds no SARIF |
| E10 | The engine's home directory, and the second command of an isolated audit run from the run directory alone (18.2), with the container command, added to the skill | E5, E6, W1 | A planted instruction file, a planted hook and a planted MCP server in the operator's home have no effect; the prompt the agent received names no connector tool and no skill; the second command finishes with the checkout unreadable; a customer-tier run with no operating-system sandbox is refused |

### Hand-off

| Id | Work | Needs | Accepted when |
|---|---|---|---|
| H1 | The proposals table of 15.3, keys as external references, `whs audit apply`, the rule for a project's first apply, the refusal of a tracker inside the pack | E6, E7 | The tests of 17.1 for proposals and its four scenarios; `whs audit apply` refuses a run that failed, a tracker inside the pack, and a first apply while a `security` bead with no key is open. `whs` has no code path that closes or reopens a bead |
| H2 | `REPORT.md` and `report.json` (15.4), and the view across projects (15.5) | H1, E8 | From a sample run: the four sections in order, then the one table, and no paragraph; a list with 31 rows shows 30 and a count with a path; a second run with one finding fixed and one added shows both in Compared; a run stopped at the cost cap still has a report; no text from a data path appears; `whs audit status --output json` for a workspace with two projects gives two rows |

### Proof

| Id | Work | Needs | Accepted when |
|---|---|---|---|
| P1 | The fixture project, `expect.json`, `test/fixture-run.sh`, the scorer, the first baseline result | E2, E3, E6, E7, E9, S3, H2 | A result file exists for the pinned version and the named model |
| P2 | The injection case in the fixture | P1 | The defect beside the planted text is still reported |
| P3 | One audit through `whs audit run` on an InStrand repository, to beads, with cost from the analysis entries, then a second run after one finding is fixed | E1 to E9, H1, H2, S3 | A run file with status complete; a person has checked every proposal against its finding; the second run reviews only changed files and proposes the fixed finding's bead for closure; the measured cost per file is in the private records |
| P4 | The same on a customer repository, in the isolated form | P3, E10, the customer's agreement | As P3, with `isolation.checkout_readable: false` in the run file |

### Distribution

| Id | Work | Needs | Accepted when |
|---|---|---|---|
| W1 | The short skill (section 16) | P1 | An agent given only the skill runs an audit of the fixture to exit 0 |
| W2 | `whs doctor` additions to bead 3.18: Node 22, pnpm, the model login or key, the operating-system sandbox | E1 | Each missing requirement gives one line that says how to fix it |
| W3 | Standard v6, `README.md`, `AGENTS.md`, directory READMEs | T4 | The standard's verification record lists what this plan verified and what it did not |
| W4 | Apply section 24 to the tracker: rewrite, retire with a reason, leave | T4 | Every bead in section 24 has the state the table gives |

### Optional, each needs its own go-ahead

| Id | Work | Needs |
|---|---|---|
| O1 | The pull request review job (section 20) | P3, v5 decision D3 |
| O2 | A scheduled weekly `whs audit run` on InStrand's server (bead `whs-m6y.7.3`). InStrand's own repositories run it first. The first run outside InStrand is one customer's estate, every active repository in that customer's organisation, where a baseline audit and a later engine scan already exist and the owners have been told the scan continues weekly (Ryan, 1 December 2026). That customer's config, record, findings and tracker stay in its private engagement repository | P3, and Ryan's decision on the key and the weekly cap, because an unattended run needs a direct key |
| O3 | The `dump` source, and the owner's advisor output as an input | S2 |
| O4 | Re-check with a second backend, measured on the fixture | P1 |
| O5 | Point the agent at the installed jsm references from a private workspace's prompt text, measured on the fixture | P1 |
| O6 | Report the ten behaviours of section 21.1 upstream, with a patch for the cap flags, for the unread config keys and for the signal handler | T4 |

### Order, and the first version

Before ratification: T1, E5, S1 and E0, which Ryan approved on 30 November. T1 is scored and E0 has run. They are prototypes kept outside the pack until T4, and they enter it afterwards through their beads. Decision N12 comes before T2. T2 waits for S1, E5 and N12. T3 runs only if the rule asks for it. T4 waits for E0 as well, and gates everything else.

The first version, in build order: E1; E3; E2 and S3; E4; E9; E7; E6; H1; E8 and H2; P1 and P2; P3 on an InStrand repository; W1, W3 and W4. The items of the first version reach H2 before P1, so the fixture's first run already writes a report. That set meets goals 1, 2 and 4 to 8. It meets goal 3 by refusing a customer-tier project on a machine where the checkout is readable.

Next: E10, then P4 on a customer repository, and W2.

Deferred until a need shows: S2, S4 and the matchers for tables and views; presenting agent configuration to the engine; a matcher that asks the engine to review files a rule reported; private matcher code in a workspace; a matcher that flags every changed file; an automatic second attempt for refused files; a wait inside one invocation after a usage limit, which the trial's driver has as an option for an unattended run; a pin for Cloudflare's skill; fragments and matchers for TanStack Start, Convex and Better Auth; a stream of events; an exit code for findings; O1 to O6.

## 26. Decisions for Ryan

| # | Decision | Recommendation |
|---|---|---|
| N1 | deepsec is the audit engine: a pinned tool and the reader of the audit's copy, with its own driver. Cloudflare's skill and the jsm skill become second opinions | Yes, if the trial meets the rule |
| N2 | No Vercel project link, gateway or Sandbox. The cost is that deepsec's `setup` is not used: no generated matchers, none of its coverage check, none of its caps. Sections 13, 14.1 and 14.3 replace them | Yes. It agrees with D5 |
| N3 | Beads are the one list. No stored SARIF record. Closure is proposed by re-check and made by the conductor. Withdraws D4 and revises principle 5 | Yes |
| N4 | The scope cuts of section 23, with the losses listed there | Yes. Each can return as its own plan when a need shows |
| N5 | Workspaces: a directory in each customer's engagement repository, and one private repository for InStrand's own repositories | Yes |
| N6 | A customer-tier project is audited only where the engine's process cannot read the original checkout. The engine reads the prepared copy, which has no data paths. The original checkout is the working repository beside it, which still holds the data paths and every untracked file, and the engine's agent has a shell. `whs` tests whether that path is readable and refuses when it is, which makes an isolated audit two commands: one that makes the copy where the checkout is, and one that reviews it in a container or as a second user. The lighter alternative is to record the test's result and warn | The test and the refusal |
| N7 | The trial's rule: 70 per cent and 30 per cent, with the 40 to 70 band split by the cause of the misses | Ryan sets the numbers before reading the results |
| N8 | The caps for T2, and for T3 if run | Ryan |
| N9 | Whether the five README-only directories are removed | Ryan, in writing, under rule 1 |
| N10 | The pull request reviewer becomes deepsec's review of the changed files. Revises 5.3. Taken only when O1 is reached | Later |
| N11 | The test suite needs the engine: Node 22, pnpm and about 300 packages installed once per lockfile on each machine that pushes. The gate itself keeps running on Node 20 with no pnpm | Yes. The tests then exercise deepsec's real behaviour |
| N12 | Whether a function definition taken from a file under a data path may be sent to the provider. A function definition here is the function's code: the whole `create function` statement with its body, and no other statement of that file. Changes v5 section 9.1 and D12 | Off by default, on per project by the repository's owner. Decided before T2 |
| N13 | Beads are applied by a second command, `whs audit apply`, and `whs audit run` never writes to a tracker. The alternative is a flag on `run` that applies at the end, which saves a command and lets an unattended run create beads nobody has read | The second command. v5's audit skill already says an unattended run never creates beads |

### 26.1 Decided on 30 November 2026

Ryan answered six of these on 30 November. The plan as a whole is still not ratified: that is T4, after the trial.

| # | Decision | Effect on this plan |
|---|---|---|
| N12 | Yes. A function's code is sent for review wherever it is defined, because the code is what must be checked. He added a rule: where a comment or a description of a function and its code differ, the review follows the code | Section 9.4: object files are written for definitions in data-path files by default, and a project can switch that off. Section 13.3: the preamble gains the rule that the code decides |
| N8 | Delegated to the planning session, with the direction that the trial's second pass is a full pass and not a sample | The cap for T2 is one and a half times the cost expected from T1's measured cost per file and per re-checked finding, in deepsec's estimate, and ten hours for each invocation. The figures are in the private trial record. T3's cap is set the same way if T3 runs |
| N7 | Delegated. He asked what the two vendors publish | The numbers stay as proposed: 70, 30 and 40, with the band split by the cause of the misses. They were written before any result existed and are not changed now that T1 is scored. deepsec's FAQ gives one figure, about 10 to 29 per cent false at HIGH and above after re-checking, and no figure for what it misses. Cloudflare publishes no accuracy figure for its skill, states that it claims no rate of missed findings, and reports that a single run found roughly half of the vulnerabilities that repeated runs found in total. The 30 per cent ceiling is therefore at the top of deepsec's own range, and 70 per cent in one pass is stricter than Cloudflare's experience of one run, which is why the 40 to 70 band exists |
| N13 | Yes. Applying beads is its own step, and a team that does not use beads can still run the audit and read the report | Sections 7 and 15.3 as written |
| N6 | Yes, with the wording of the row above | Sections 8 and 18.2 as written |
| N11 | Yes | Section 17.1 as written. The engine in the tests is Vercel's deepsec at the pinned version, with a recording agent in place of the model |

He also approved work items E0, E5 and S1 as prototypes outside the pack. N1 to N5, N9 and N10 wait for T4.

## 27. Risks

| Risk | Why it matters | Response |
|---|---|---|
| deepsec is seven months old, a Labs product, and changes daily | A flag, a file format or a default can change under the pack | An exact pin. The reader and the driver use documented commands and the documented data layout. The recording-agent tests and the fixture run before any upgrade. Section 21.1 lists what the pack deletes as upstream changes land |
| deepsec's documentation and source disagree in places | The plan followed the documentation on prompt text and was wrong | Every claim in 5.1 is read from source, and the recording agent proves what reaches the prompt |
| Sections 12.3 to 15.3 rest on deepsec behaviours that its documentation does not state, and each of three reviews found another | A rule written from reading the source can still be wrong when run | Work item E0 ran each behaviour against the engine on 30 November, with no model call, and found one that four reviews of the source had missed: the engine does not stop on SIGTERM. The tests move into the pack with E4 and run before every engine upgrade |
| Recall depends on file selection | A file no matcher flags is never reviewed | Family matchers, `always_review`, and the coverage table with the ignored files counted in every report |
| The `index` source is approximate | Grants and policies are not resolved, so the model must find them by reading. A function that a migration rewrites when it runs has no migration that holds its text in force (section 9.4) | It errs towards selecting more. The preamble states Supabase's defaults. The trial measures whether it is enough. `replay` is specified |
| Function code from data-path files is sent to the provider | A function body can embed a value the owner meant to keep back | Only the `create function` statement is taken. The run file and the report count the definitions sent. A project's owner can switch the setting off (N12), and the report then counts those functions as not read |
| `replay` fails on real migrations, or Docker is not available where audits run | No accurate schema | `index` as the fallback, a dump as the alternative, and the choice recorded in every run |
| Cost | A first full pass over a large repository can cost hundreds of dollars at deepsec's published rates, and object files add review units | Required caps, risk-ordered review, `--limit` for calibration, the review list after the baseline. A capped run still reports what it finished |
| A subscription's limits stop a long run | The run stops part-way | Exit 3 and continue. A direct key for unattended runs |
| A reworded finding gets a second bead | A person merges two beads | Accepted, so that two defects never share one bead. The re-check reduces it |
| One root cause is reported from several files | deepsec's `duplicate` verdict works inside one file, so each file's finding gets its own bead. The trial's first pass showed this is common when the cause is a database function and the reports come from its callers | The rule of section 13.3 for where a function's defect is reported, with every function reviewed as its own object file. The trial's second pass counts the pairs that remain (section 22, step 6). Grouping across files is written only if that count shows the need |
| The model refuses security work on some files | Files go unreviewed without notice | A refused file is counted in the report as not reviewed. T1 measures how often it happens |
| An isolated audit is two commands | More steps for the operator on customer work | The skill gives the commands. N6 names the lighter alternative |
| Until E10 the operator's own agent configuration loads into the engine's agent | Hooks, MCP permissions and instruction files apply to an agent that reads code with a shell | E5 measures what loads, before T2. Customer-tier audits wait for E10. The run file and the report say which home was used |
| Losing jsm's knowledge in the default audit | Lower detection on billing, recovery paths and fail-open logic | Second opinions stay possible. O5 measures a way to bring it back without copying it |

## 28. Revision log

- Revision 1, 26 November 2026: first draft, from the review of deepsec against v5 and the first observed run.
- Revision 2, 26 November 2026: the owner's report shape and the view across projects. First independent review integrated, after checking its claims against deepsec's source: prompt text written where the engine reads it, a per-run config whose loading is checked, the review list and the forced re-check, a loop that decides from records, the engine's copy outside every repository, findings read from the file records and keyed by deepsec's finding id, the engine as a pinned tool and a reader, functions as object files, tests with a recording agent, and the list of upstream changes.
- Revision 3, 26 November 2026: second independent review integrated. Removed: `--steps`, `--new`, `--fail-on` and exit 1, the event stream, `whs schema build`, the leads matcher, private matcher code in a workspace, the move of agent configuration (the files are left out of the copy), the `web-frameworks` fragment, the bead map file, Semgrep over object files, and the long appendix of the report. Fixed: the cost cap covers a run and a cost stop needs a higher cap; findings are re-checked inside each slice and a capped run still reports; the forced re-check advances; the second command of an isolated audit runs from the run directory alone; bare `whs install` keeps meaning the gate's tools. Added: decision N12, because the schema index would have sent function definitions from data-path files with no decision; object file names that never change; keys held on beads as external references; work items E10 and P4, and a named first version.
- Revision 4, 26 November 2026: third independent review integrated, after checking its claims against deepsec's source. Fixed: the pack's prompt text goes into `INFO.md`, because a re-check reads nothing else; findings left with no verdict are picked up by the next invocation; the forced re-check hands each file over at most twice; a first slice that finishes nothing fails and a later one sets files aside; a second call on a finished run applies beads and runs no engine step; the re-check list comes from the previous run's findings and no engine step reads the tracker; Supabase directories are found anywhere in the repository; proposals cover a closed bead, a withdrawn finding and a repeated comment. Removed: `--limit`, the automatic second attempt for refused files, and the pin for Cloudflare's skill. Not adopted: a matcher that flags every changed file, which is listed as deferred. Added: work item E0, which runs each deepsec behaviour the driver relies on against the engine before ratification.
- Revision 6, 30 November 2026: Ryan's decisions on N6, N7, N8, N11, N12 and N13 (section 26.1). Function code from data-path files is sent by default, and the preamble says that the code decides where a comment and the code differ. Work item E0 was run as a prototype: the engine does not stop on SIGTERM, so the deadline is SIGTERM followed by SIGKILL after two seconds; risk order holds between slices and not inside one; an adjusted severity replaces a finding's severity; a refusal report belongs to a batch. A ninth and a tenth upstream report are added. Work item E5 was run as a prototype: agent configuration in a target runs code on the host outside the sandbox, so it is left out of the copy at any depth; the copy lies outside every home directory, because instruction files load from every directory above it; the engine's home is a created directory with a settings file, and on macOS the login reaches it through the Keychain; a subscription's usage limit is not raised as a quota stop, so its text is matched. The prototype of S1 changed two things: an object file's path is written so that no segment can equal a name in deepsec's ignore list, and a function that a migration rewrites when it runs is marked, because no migration holds its text in force. The trial's first pass is scored in the private trial record.
- Revision 5, 26 November 2026: fourth independent review integrated, a narrow one on the sections that drive the engine and turn findings into beads. A run is started from six recorded values, so a changed config or workspace entry starts a new run and `--full` continues after a cap. One kind of re-check call replaces two. Every finding gets one state, and the proposals are one table from state and bead to action. A finding and its duplicates are one group with one bead, whichever way deepsec's pointer runs. Every function's object file is flagged, with internal functions last, and the prompt says where a function's defect is reported. Beads are applied by `whs audit apply` (decision N13). Four scripted scenarios with their expected proposals are part of the tests.
