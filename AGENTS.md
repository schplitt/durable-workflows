# AGENTS.md

## Project Overview

This repo is a **pnpm monorepo** (modeled on the [iso4](https://github.com/schplitt/iso4) repo, releases via [changesets](https://github.com/changesets/changesets)) containing two published packages:

- **`durable-workflows`** — a composable durable workflow library, actively inspired by [Cloudflare Workflows](https://developers.cloudflare.com/workflows/) and built on top of [`iso4`](https://github.com/schplitt/iso4). Workflows run inside a sandbox with a step-based API whose results are persisted, enabling suspend/resume, retries, and event-driven continuation. It consumes `durable-isolates` (`workspace:*`). Three layers ship: the **authoring surface** — two preloaded virtual modules, `durable-workflows:workflow` (author-facing `defineWorkflow({ run })` + `step.do(id, fn)`) and `durable-workflows:internal` (the shim-facing wrapper over the kernel, for plugin authors) — the **execution host** `durableWorkflowHost` (`prepare({ workflow, plugins, limits })` mounts a definition with the core auto-injected — plugins are shim sources keyed by specifier, their globals are passed per run as the kernel's `durableGlobals`; `runner.execute({ input, cache, globals, limits })` runs one replay turn, input baked into a generated entry as JSON), and the **engine runtime** `durableWorkflows({ store, plugins, alias, limits, onEvent })` — the full instance lifecycle (`create`/`get`/`continueWorkflow`/`terminate`/`evict`/`restart`/`dispose`/`pendingPromises`) over a `WorkflowStore` adapter. The store is ONE persistent world: instances, boundary-cache blobs, and READ-ONLY definition access (`getDefinition(name, version?)` — instances pin the version they were created on; a handed-out `(name, version)` must stay fetchable and byte-identical). Writing definitions (upload/versioning/rollback) is deliberately app-layer, not engine scope. Plugin globals get `DurableGlobalInput` (`{ instanceId, workflow, run, stepId, payload }`); the `operation` shim forwards its boundary key as the leading arg so the engine can recover `stepId` (the engine's kernel wrapper drops the kernel's `call` context for now; using `call.key`/`call.wait` is open for the durable-workflows round), and `payload` is the full forwarded argument list. `memoryStore()` is the reference store adapter (with a `deploy` seeding helper standing in for the app's deploy layer).
- **`durable-isolates`** — the replay kernel `durable-workflows` builds on: durably execute one isolate program over a **keyed cache** of boundaries. Implemented as a **memoize-by-key router** — `prepare({ imports, globals, durableGlobals, limits })` takes iso4's `imports` and `globals` AS THEY ARE (plain: a string import is a sandbox module, an object import is an iso4 host module of plain functions/data, a global is a plain function on `globalThis` — nothing recorded, raw V8 values, rebound per run via `execute({ imports, globals })` handed to iso4 as given; the kernel never touches plain functions, so a `SuspendIsolate` thrown from one is just an error in the program) plus `durableGlobals`, the durable registry a shim reaches through `durableCall` (rebound per run via `execute({ durableGlobals })`), plus `durableImports` — host-function modules the kernel GENERATES the shim for (`mount.ts` `toDurableImports`: each leaf `specifier.path` becomes `export const path = (...args) => durableCall(nextKey('specifier.path'), 'specifier.path', ...args)` and a registry entry under that dotted name; nested objects nest; per-run overrides flatten to the same names; generated on every call, never memoized, so the functions passed this time are the ones used). `di.run({ code, cache, imports, globals, durableGlobals, durableImports, limits })` runs one turn as an iso4 one-off (`sandbox.run`: a fresh isolate, no prefix, no per-run overrides, no `globalThis` carryover — the call for untrusted or independent programs; a prefix is 8–20x faster but iso4 documents it as the trust boundary). Both paths drive `execute.ts` `executeRun` through a `start(bridges, limits, signal)` callback (prefix rebinds the bridges, one-off declares them via `toPrepareGlobals(globals, bridges)`); in-sandbox shims form a `key` and call the primitives from `durable-isolates:internal`: `durableCall(key, name, …args)` (host-global work), `durableLookup`/`durableCommit` (sandbox-side checkpoints) and the nestable `boundary(key, fn)`/`nextKey(name)` sugar over them. The ambient boundary scope is carried through iso4's `AsyncLocalStorage`, so nested boundaries key deterministically whether they run sequentially or in parallel (`Promise.all`). The host answers a boundary from the cache by `key` or dispatches the `name` global; every record a dispatch writes (completed/failed/waiting) stores the call's `name` + `args`, while commit records from `durableCommit`/`boundary()` carry neither. **Every durable function (`durableGlobals` + `durableImports`) gets `call: DurableCallContext` as its FIRST argument** (`execute.ts` `dispatch`; plain iso4 `globals`/`imports` untouched): a fresh frozen `{ key, wait }` per dispatch. `key` is the record key (sandbox-formed, so not a credential: a program calling `__di_call` directly with any fresh key reaches any mounted durable function, there is no per-run allowlist). `wait` is a kernel-minted wait token (`crypto.randomUUID()`), a getter that on a first dispatch mints when read, and always when the call suspends; a re-dispatch of a waiting record gets the record's stored `wait`; a dispatch that suspends stores its token on the waiting record (`WaitingBoundary.wait`) and on `PendingOperation.wait`, and a resumed call that suspends again KEEPS its token (the token stays until the wait ends, so an answer given while the instance re-ran is not lost; only deleting the record mints a new one; a call that reads an answer and then suspends for a second one must key that stage itself, e.g. `${call.wait}:2`); a waiting record from an older kernel without `wait` gets one on resume the first time `call.wait` is read, or when it suspends again (then stored). The sandbox never sees `wait` (a lookup hits only completed records, divergence `recorded` is built field by field, the fast path skips waiting records). A global throwing `SuspendIsolate` suspends the run (waiting record + abort); resume is always **re-execution** (the waiting boundary re-dispatches and the global looks the answer up under `call.wait` in the caller's own store — there is no delivery API, nothing is injected into the cache; at-least-once, and only a re-run of a waiting record gets the same `call.wait` (a first dispatch that does not suspend stores no token), so the action an answer allows should be idempotent on `call.wait`, one process per instance at a time); `handle.suspend()` suspends externally (drains in-flight global IO into the cache, for server teardown). When a durable call suspended, `pending` holds one or more entries in no fixed order (after `handle.suspend()` it can be empty, or hold suspensions from dispatches that finished during the drain), and a round does not promise every parallel wait (the run stops at the first suspension; calls that had not reached the host yet show up in a later round, nothing is lost), so callers loop until the outcome is no longer `suspended`. **Values cross as JSON**: every value entering the cache (call args, a global's return/throw, a committed value) is written with `JSON.stringify` and read back with `JSON.parse` before anyone sees it, already on the first run — sandbox values are stringified IN THE SANDBOX by the shim (`__di_text`, on the program's real object, so `toJSON`/getters behave as under `JSON.stringify`) and cross the bridge as text; host values are stringified in `execute.ts` `admit`. So a Date is its ISO string everywhere, `undefined` is dropped in objects / `null` in arrays, class instances flatten, functions vanish (codemode's model); thrown `Error`s are reduced to `name` + `message`. What JSON cannot write (bigint, cycle, a throwing `toJSON`/getter) REJECTS the run: terminal `outcome: 'rejected'` with a `rejection` discriminated on `reason` (`'non-json'` → `source: 'args' | 'result' | 'error' | 'commit'`, `key`, the serializer's `detail`, author-facing `message` with no program text), aborted like a suspension (uncatchable in-sandbox), nothing recorded at the violating key, in-flight dispatches drained. `durableCommit` resolves with the value as recorded, which `boundary()` returns. **Divergence detection**: every durable call and `boundary()` carries an issue position `scope` + `order` (the shim's per-scope counter `__di_position`, incremented synchronously at issue — source order, stable under `Promise.all`; a boundary body counts in its own scope so a cache hit skips the subtree consistently; recorded on every record). On replay the host checks position first (`keyAtPosition` map: a recorded key must sit at its recorded position, a new key must not take a position another key holds), then at a recorded key a `durableCall`'s `name` and `stableStringify(args)` (`json.ts`, object keys sorted) — else `reason: 'divergence'` (`mismatch: 'order' | 'name' | 'args' | 'kind'`, `recorded` incl. the owning `key`, `attempted`; `kind` = call vs checkpoint), history untouched. A new key at a free position just runs. Raw `durableLookup`/`durableCommit` carry no position and are outside the check. A pre-0.3 cache (records without `name`/`args`/`scope`/`order`) is rejected on its first replay as `mismatch: 'order'` — old instances cannot be resumed, only restarted. A forged bridge payload (non-text, non-array args, missing position) is `reason: 'protocol'`. **History rules** (`execute.ts` `usedKeys`): a key names one operation per run and a record is written once (`reason: 'duplicate-key'`, `detail: 'used twice in this run' | 'already recorded'`); a call to a `name` with no mounted global is `reason: 'unknown-global'` (nothing recorded, a waiting record survives) instead of a failed "no global" record. The caller owns storage, retry/eviction (cache surgery), and reacting to pending operations. Every execute result also carries `run`, iso4's `RunResult` for the turn passed through verbatim (arm follows `outcome`: completed → `RunSuccess`, failed → `RunFailure`, suspended → normally the aborted arm, iso4's own arm if the program finished without awaiting the suspending call), for per-run metrics; its `bridgeCalls` include the kernel's own `__di_*` entries, named by the exported `KERNEL_BRIDGE_GLOBALS`. `maxBridgeCalls` (kernel default 1000) counts replayed and new calls alike: a replay costs one bridge call per recorded durable call it reaches and one per `boundary()` it enters (a finished boundary skips its body, so records inside it cost nothing; a boundary that had started but not finished has no record yet and still costs its lookup; a new `boundary()` costs 2 plus its body; each raw `durableLookup` costs 1), so the record count is a safe upper bound for the recorded part and callers size it as `budget + Object.keys(cache).length`, `budget` being the bridge calls allowed for work not recorded yet (new calls, 2 per new boundary, 1 lookup per started-but-unfinished boundary, 1 per raw lookup), and a breach is `outcome: 'failed'` with `error.code === 'ERR_BRIDGE_CALL_LIMIT_EXCEEDED'` whose returned cache reruns with a higher limit. Durable calls inside iso4 `waitUntil` work are documented as unsupported (they run after `execute` returned and would write into an already-returned cache) — not enforced. **Names and setup errors** (`mount.ts`): a plain `globals` name is refused (`prepare`/`run` throw) unless the exported `isValidGlobalName` accepts it: iso4's `isValidGlobalName` (from `@iso4/sandbox/utils`) and not in the exported `RESERVED_GLOBALS` (iso4 `SANDBOX_GLOBALS` + `KERNEL_BRIDGE_GLOBALS` — built-ins like `Date` cannot be overwritten); non-identifier names like `my-tool` are allowed (`globalThis['my-tool']`). `durableImports` top-level names use iso4's `isValidExportName` minus `default` and the `__di` prefix (the generated source is `export const <name>`). iso4 setup errors (a bad per-run override, a disposed prefix; iso4 throws them) reject `handle.result`/`suspend()`, never an `outcome`; `executeRun` marks `result` handled so a late `await` is never an unhandled rejection.

The project uses ESM modules, Vitest for testing, ESLint for code quality, and tsdown for builds. Node `>=26`.

> Note: design notes live in the git-ignored `internal/` directory (e.g. `internal/thoughts.md`, `internal/durable-isolates.md`) — design content is intentionally not committed yet.

## Architecture

```
packages/
  durable-workflows/      # Published as `durable-workflows`
    src/
      index.ts            # Public entry — types + durableWorkflows + durableWorkflowHost + memoryStore + specifier constants
      types.ts            # Engine/store/plugin/outcome public type surface
      engine.ts           # durableWorkflows(): instance lifecycle over a WorkflowStore, per-version runner cache, global wrapping
      memory-store.ts     # memoryStore(): in-memory WorkflowStore + `deploy` seeding helper (tests)
      host.ts             # durableWorkflowHost: prepare({ workflow, plugins, limits }) → runner.execute({ input, cache, globals, limits })
      shim.ts             # Source of the two virtual modules + coreModules bundle (internal)
      internal.ts         # `./internal` export — shim-facing types (operation/boundary) for plugin authors
      workflow.d.ts        # `./workflow` export — ambient `declare module 'durable-workflows:workflow'` (copied to dist)
    tests/authoring-surface.test.ts  # Authoring surface + host, against the real kernel
    tests/engine.test.ts  # Engine lifecycle end-to-end (memory store + real sandbox)
    __snapshots__/tsnapi/ # tsnapi public-API snapshots (index, internal)
    package.json          # workspace:* dep on durable-isolates
    tsconfig.json         # standalone (no root base)
    tsdown.config.ts      # entries: index, internal; copies workflow.d.ts; tsnapi plugin
    vitest.config.ts
  durable-isolates/       # The replay kernel (published as `durable-isolates`)
    src/
      index.ts            # Public entry — re-exports types + durableIsolates + SuspendIsolate
      durable-isolates.ts # Factory: binds one lazy iso4 sandbox; prepare() → runner (prefix, per-run rebind) and run() (one-off, fresh isolate) both drive executeRun through a `start` callback
      execute.ts          # One replay turn — three bridge globals (__di_call/__di_lookup/__di_commit), JSON admission + rejection, drain, suspend()
      json.ts             # stableStringify (sorted-key JSON for the divergence compare) + the values-cross-as-JSON rationale
      mount.ts            # assertPrepareOptions (all prepare rules, up front; RESERVED_GLOBALS, iso4 name rules from @iso4/sandbox/utils) + pass iso4 imports/globals through with the kernel shim and bridges + toDurableImports (generated durable modules)
      shim.ts             # In-sandbox `durable-isolates:internal` source (ALS-backed scope) + bridge-global names
      internal.ts         # Shim-facing types (the `./internal` export: durableCall/lookup/commit/boundary/nextKey)
      suspend-isolate.ts  # `SuspendIsolate` — thrown by a global to suspend the run
      types/index.ts      # Kernel public type surface
      types/iso4.ts       # Re-exports the @iso4/sandbox type surface
    tests/kernel.test.ts  # Kernel test suite
    package.json          # @iso4/sandbox dependency lives here
    tsconfig.json         # standalone (no root base)
    tsdown.config.ts
    vitest.config.ts
eslint.config.js          # Shared flat ESLint config (lints the whole repo)
pnpm-workspace.yaml       # `packages/*` + dependency catalog
.changeset/               # changesets config + release docs
```

`durable-workflows` public exports: `.` (types + `durableWorkflows` + `durableWorkflowHost` + `memoryStore` + `INTERNAL_SPECIFIER`/`WORKFLOW_SPECIFIER`), `./internal` (shim-facing types), and `./workflow` (author-facing ambient `.d.ts`). The core shim sources and `coreModules` are internal — the host mounts them; callers never do.

Each package owns its own `src/` (public API exported from `src/index.ts`), a standalone `tsconfig.json` (no shared root base), `tsdown.config.ts`, and `vitest.config.ts`. Shared root config is just ESLint and the pnpm catalog.

Dependency layering: `@iso4/sandbox` is a dependency of **`durable-isolates`** only, which re-exports its type surface at `durable-isolates/types/iso4`. `durable-workflows` depends solely on `durable-isolates` (`workspace:*`) and imports the iso4 types from that re-export — it never depends on `@iso4/sandbox` directly. Because these are compiled packages, `durable-workflows`'s cross-package type imports resolve against `durable-isolates`'s built `dist`, so **`build` must run before `typecheck`** (CI does this; run `pnpm build` before `pnpm typecheck` locally).

## Development

Run from the repo root — the root scripts fan out recursively across `packages/*`:

```sh
pnpm install    # Install dependencies
pnpm test:run   # Run all package tests (recursive, no watch)
pnpm build      # Build all packages with tsdown (recursive)
pnpm lint       # Lint the whole repo with ESLint
pnpm lint:fix   # Lint and auto-fix
pnpm typecheck  # Type-check all packages (recursive)
pnpm changeset  # Add a changeset for the next release
```

Root scripts use `pnpm -r --filter="./packages/*"`; `lint`/`lint:fix` run ESLint once over the whole repo. You can also `cd packages/<pkg>` and run that package's own scripts directly.

## Code Style

- ESM only (`"type": "module"`)
- TypeScript strict mode enabled
- Uses `tsdown` for building
- Uses `@schplitt/eslint-config` for linting
- Uses `vitest` for testing

## Testing

- Each package has its own `vitest.config.ts`; put tests inside that package's `tests/` directory (or alongside source under `src/`) — both are covered by the package `tsconfig.json` `include`, so tests are type-checked against the same config as source
- Use the `*.test.ts` file naming convention
- Run `pnpm test:run` from the root for all packages (no watch), or run it inside a single package
- Both packages have real suites (`durable-isolates/tests/kernel.test.ts`, `durable-workflows/tests/authoring-surface.test.ts` + `tests/engine.test.ts`) and neither sets `passWithNoTests`. The `durable-workflows` suites mount the real shims on a `durable-isolates` runner (via `durableWorkflowHost` directly, and via the full engine with a `memoryStore`), so they exercise the whole chain (engine → workflow → `:workflow` → `:internal` → `durable-isolates:internal` → host → globals)

Example test structure:

```ts
import { expect, test } from 'vitest'
import { myFunction } from '../src'

test('should do something', () => {
  expect(myFunction()).toBe(expectedValue)
})
```

## Maintaining Documentation

When making changes to the project:

- **`AGENTS.md`** — Update with technical details, architecture, and best practices for AI agents
  - Project architecture and file structure
  - Internal patterns and conventions
  - Development workflows
  - Testing strategies
  - Build/deployment processes
  - Code organization principles
  - Tool configurations and quirks

- **`README.md`** — Update with user-facing documentation for end users:
  - ✅ New exported utilities or functions from the package
  - ✅ New configuration options users can set
  - ✅ New CLI commands or features
  - ✅ Changes to existing API behavior
  - ✅ Environment variables users can set
  - ✅ Any feature users can configure, use, or interact with
  - ✅ Installation or setup instructions
  - ✅ Usage examples and code snippets

## Agent Guidelines

When working on this project:

1. **Run tests** after making changes: `pnpm test:run` (runs once, no watch mode)
2. **Run linting** to ensure code quality: `pnpm lint`
3. **Run type checking** before committing: `pnpm typecheck`
4. **Update this file** when adding new modules, APIs, or changing architecture
5. **Keep exports in each package's `src/index.ts`** — a package's public API should be exported from its own entry point
6. **Add tests** for new functionality inside the relevant package
7. **Record learnings** — When the user corrects a mistake or provides context about how something should be done, add it to the "Project Context & Learnings" section below if it's a recurring pattern (not a one-time fix)
8. **Notify documentation changes** — When updating `README.md` or `AGENTS.md`, explicitly call out the changes to the user at the end of your response so they can review and don't overlook them
9. **Use available workflow tools first** — When the user asks for branch/commit/PR workflow, use the available MCP/devtools first. Only fall back to `gh` CLI when those tools are not available.
10. **Use conventional naming for git workflow** — Branch names should use conventional prefixes where appropriate, such as `feat/`, `fix/`, `chore/`, `docs/`, `refactor/`, `test/`, `build/`, `types/`, `style/`, `perf/`, `examples/`, and `ci/`. Commit subjects and PR titles should use conventional-commit style with the most appropriate type.
11. **Default PR behavior** — If the current branch already contains the related work, assume the PR should be opened from the current branch to `main` unless the user explicitly asks to isolate only part of the work or use a different base branch.
12. **Always include a PR body** — PRs created for the user must include a body. If a related issue identifier is known, include the appropriate GitHub-style reference.
13. **Prefer autofix first** — Strongly prefer running `pnpm lint:fix` before manually fixing lintable issues by hand. For automated validation, prefer this order: `pnpm build` → `pnpm test:run` → `pnpm lint:fix` → `pnpm typecheck`. `build` comes first because `durable-workflows`'s cross-package type imports resolve against `durable-isolates`'s built `dist` (there is no `paths` mapping), so `typecheck` needs an up-to-date build.
14. **Ask when requirements are unclear** — If requirements are ambiguous, ask a focused clarifying question instead of implementing a guessed solution.
15. **Prefer simple inline logic over trivial helpers** — Do not introduce tiny one-line helper/utility functions or throwaway `parse*` helpers for trivial one-off logic. Inline simple normalization or branching unless there is real reuse or a clear API boundary.

## Project Context & Learnings

This section captures project-specific knowledge, tool quirks, and lessons learned during development. When the user provides corrections or context about how things should be done in this project, add them here if they are recurring patterns (not a one-time fix).

> **Note:** Before adding something here, consider: Is this a one-time fix, or will it come up again? Only document patterns that are likely to recur or are notable enough to prevent future mistakes.

### Tools & Dependencies

- Use `pnpm test:run` in automated/agent workflows. Do not use `pnpm test` there because it starts watch mode.
- Prefer `pnpm lint:fix` before spending time on manual lint/style cleanup.
- Releases are changesets-based: a PR changing a published package should include a changeset (`pnpm changeset`). On merge to `main`, `changesets/action` opens a "Version Packages" PR; merging that publishes to npm. Do not add bumpp/changelogithub — those were the old single-package flow.
- To hold a package back from a release, add it to `ignore` in `.changeset/config.json` — but its pending changesets must then be parked in `.changeset-held/` (see its README), NOT left in `.changeset/`: `changesets/action` doesn't account for the ignore list when deciding version-PR vs publish, so leftover ignored-package changesets produce an empty Version PR that errors and blocks publishing. They can't go in a `.changeset/` subdirectory either (changesets treats directories there as its legacy v1 format and crashes). To release the held package later, move its changesets back and remove it from `ignore` in the same PR.
- Run root scripts from the repo root; they fan out over `packages/*`. Per-package work can be done with `cd packages/<pkg>`.

### Patterns & Conventions

- Use conventional branch prefixes and conventional-commit style commit subjects / PR titles.
- Prefer simple, clean, reusable solutions over ad-hoc implementations.
- Keep trivial one-off normalization and branching inline instead of extracting tiny helper functions too early.
- If requirements are ambiguous, ask a focused clarifying question before implementing.

### Common Mistakes to Avoid

- Do not commit changes before the user has reviewed them — make the edits, report, and wait for the user's go-ahead to commit.
- Do not use `pnpm test` in automation.
- Do not create tiny helper/utility functions or `parse*`/`normalize*` wrappers for trivial one-off logic.
- Do not guess when the requested behavior or scope is unclear.
