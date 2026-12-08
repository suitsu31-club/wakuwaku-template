# AGENTS.md

A template for a Rust backend built on [wakuwaku](https://www.wakuwaku.rs/en),
plus a Bun workspace for the frontend. Every module looks the same, so code
can be navigated mechanically.

## Core idea

**Everything is a `Processor`**: state plus an async function.

```text
Processor = State + async fn(Input) -> Result<Output, Error>
```

Each business operation, query, event handler, and cron job is an input type
plus a `Processor` impl on a struct that owns its dependencies. Use wakuwaku's
layers built on this idea; do not invent parallel abstractions. The wakuwaku
docs at <https://www.wakuwaku.rs/en> cover the details.

## Workspace layout

```
bin/              # Rust binaries: wiring only, no business logic
  app-server/     # runs modules behind pluggable workers (gRPC, consumer, cron, ...)
  manage-tool/    # CLI: migrations, config seeding, admin tasks
lib/
  app_protobuf/   # generated gRPC/protobuf types + shared conversions (Rust)
modules/          # business logic, one crate per feature; `base` is the template
proto/            # protobuf definitions, the single source of truth for the API
migrations/       # SQLx migrations for every module
typescript/       # Bun workspace: all TypeScript packages
  app-protobuf/   # generated gRPC/protobuf TypeScript code (shared)
```

- Binary crates live under `bin/`, never at the repository root.
- Inside a module: `rpc → services → entities/events/config`.
- Across modules, a layer uses only the **same layer** of another module
  (`services` ↔ `services`, `entities/db` ↔ `entities/db`, cross-module
  foreign keys allowed). Calls between two modules go one way only: if module
  A calls a `Processor` of module B, nothing in B calls back into A, including
  through a trait or generic parameter that `app-server` injects. `hooks` may
  consume any module's `events`; events are the only asynchronous channel
  between modules. `base` is usable from every layer and depends on no
  feature module.
- Keep the crate-level `clippy::unwrap_used`, `expect_used`, and `panic`
  denies. No panics on the request path.
- Never hand-edit generated code. After changing `proto/`, register new files
  in `app_protobuf`'s `build.rs` and run `bun run generate:proto`.

## Skills

Task-specific procedures live in `.agents/skills/<name>/SKILL.md`. Read the
matching skill before starting the task:

|Task|Skill|
|---|---|
|Start a project from this template, fill in its skeleton, merge later template changes, or change the template itself|`use-wakuwaku-template`|
|Write or change code in a module, or add a module|`write-wakuwaku-module`|
|Anything with SQL: queries, migrations, or their tests|`write-and-test-sql`|
|Add or change a table and its entity|`add-postgre-entity`|
|File, label, triage, or close GitHub issues / PRs; create or sync labels|`manage-github-issues`|

## Modules

- `base` is the shared module and the layout every module copies. It holds
  what more than one module needs, and the `Error` services and hooks return.
- Every feature is a crate of its own under `modules/`. List each module's
  dependencies here when it is added, each arrow reading "depends on":

  ```text
  <feature> → base
  ```

  Nothing a module depends on depends back on it.
- Migrations: one `migrations/` directory, four-digit versions. Up is
  lossless, down may be lossy; a merged migration is never edited.

## Checks

Run the ones your change touches before pushing:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

After a change to `proto/`, `bun run generate:proto` and commit what it
rewrote.

## Test guideline

- Prefer unit tests over integration tests.
- Test small units. Prove large parts correct by construction with traits
  and/or `wakuwaku::proof` (`Proven<T, P>`), then test the unit that grants the
  proof, not every caller that relies on it.
- Don't test code whose correctness is evident from its semantics: plain
  delegation, wiring, field mapping, derived impls.
- Don't test simple SQL (defined in the `write-and-test-sql` skill).

## Frontend / TypeScript

- All TypeScript lives under `typescript/` as one Bun workspace. Use Bun for
  everything (install, scripts, running), never npm or pnpm, and never create
  standalone projects.
- `typescript/app-protobuf` holds only the code generated from `proto/` into
  `src/generated/` (rewritten on every run). Packages depend on it with
  `"app-protobuf": "workspace:*"` and import by subpath mirroring the proto
  tree (`import { GreeterDefinition } from "app-protobuf/sample/hello";`);
  they never run protoc themselves.
- Shared TypeScript (clients, helpers) goes in its own workspace package, so
  each concern has one home.
