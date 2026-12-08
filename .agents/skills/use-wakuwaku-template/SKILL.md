---
name: use-wakuwaku-template
description: Start a project from the wakuwaku template, fill in what its skeleton leaves empty (binaries, protobuf build, local services, first module), merge later template changes into such a project, or change the template itself.
---

# Use the wakuwaku template

The template is a skeleton: the workspace layout, the conventions
(`AGENTS.md` and the skills beside this one), and one module, `base`, whose
layers hold doc-comment examples instead of code. This skill covers starting
a project from it and taking its later changes. Writing module code is the
`write-wakuwaku-module` skill.

## 1. Create the project

Clone the template and keep it as a second remote, so its history is shared
and later merges are ordinary:

```sh
git clone https://github.com/suitsu31-club/wakuwaku-template.git <project>
cd <project>
git remote rename origin template
gh repo create <owner>/<project> --private --source . --remote origin --push
```

GitHub's **Use this template** button
(`gh repo create <owner>/<project> --template suitsu31-club/wakuwaku-template --private --clone`)
also works, but starts the project from one commit with no history in
common with the template: the first merge then needs
`--allow-unrelated-histories` and conflicts in every file both sides have
([Merging template changes](#4-merging-template-changes)).

## 2. Make it yours

- **Names.** Change the root `package.json` `name`, the `[workspace.package]`
  metadata in `Cargo.toml`, `LICENSE` and `README.md`. Keep the crate names
  `base`, `app_protobuf`, `app-server` and `manage-tool` and the TypeScript
  package `app-protobuf`: the conventions, the skills and
  `generate-proto.sh` name them.
- **`AGENTS.md`.** Replace its first paragraph with what the project is.
  Keep the rules. Record each decision the project makes that the template
  leaves open (the module dependency list, the checks to run, who may call
  what, how migrations are numbered across teams) in `AGENTS.md` or the
  skill it belongs to, in the change that makes the decision.
- **Labels.** GitHub copies no labels: run "Syncing labels to a new
  repository" of the `manage-github-issues` skill.

## 3. What the skeleton leaves to you

| Place | In the template | Yours to write |
|---|---|---|
| `bin/app-server/src/main.rs` | a stub | the wiring its README describes: settings, the PostgreSQL pool, Redis and Iggy clients, the `ServiceBuilder`, the workers |
| `bin/manage-tool/src/main.rs` | a stub | `clap` subcommands its README describes: migrations, config seeding, the Iggy stream and topics |
| `lib/app_protobuf` | no `build.rs`, no modules | the `build.rs` listing every `.proto`, and a `pub mod` per package |
| `modules/base` | the layers with doc-comment examples; `error.rs` is real | what every module shares; the config storage (its table, its Redis cache, the trait binding a struct to its key) |
| `migrations/`, `proto/` | empty | the schema and the API |
| Local services | none | PostgreSQL, Redis and Iggy (a compose file), and `DATABASE_URL`, `REDIS_URL`, `IGGY_URL` in an untracked `.env` |
| Checks and CI | none | workflows running the checks of `AGENTS.md` |
| `typescript/` | `app-protobuf` only | the frontend packages |

A workable order:

1. **Local services and `.env`.** The `sqlx::query!` macros check every
   query against the database `DATABASE_URL` names while compiling. From the
   first query on, the workspace builds only against a migrated database (or
   with committed `.sqlx/` data and `SQLX_OFFLINE=true`).
2. **Migrations.** Until `manage-tool` runs them, sqlx-cli does:
   `cargo sqlx migrate run`. The first table follows the `add-postgre-entity`
   skill.
3. **`app_protobuf`'s `build.rs`**, with the first `.proto`:

   ```rust
   const PROTOS: &[&str] = &["../../proto/base/example.proto"];

   fn main() -> std::io::Result<()> {
       println!("cargo:rerun-if-changed=../../proto");
       tonic_prost_build::configure()
           .build_server(true)
           .build_client(true)
           .compile_protos(PROTOS, &["../../proto"])
   }
   ```

   It needs `protoc` on `PATH`. Then `bun install` once and
   `bun run generate:proto` for the TypeScript side.
4. **The first module**, from the inside out, as `write-wakuwaku-module`
   says.
5. **`manage-tool`**: migrations, config seeding, and the Iggy stream and
   main topics. wakuwaku creates only the `retry_<topic>` topics; publishing
   to or consuming a topic nobody created fails.
6. **`app-server`**: one `ServiceBuilder` holding the shared dependencies,
   each module's services, gRPC servers, consumers and cron jobs built from
   it, and the worker chosen at startup.

When wiring Redis: `Db<RedisSource, _>` holds wakuwaku's default
`redis::aio::MultiplexedConnection`, which does not reconnect after Redis
restarts or drops the connection. A long-running server builds its handle
over `redis::aio::ConnectionManager` instead (`redis` feature
`connection-manager`): declare
`pub type RedisDb<Cap> = Db<RedisSource<ConnectionManager>, Cap>;` once in
`base::entities::redis`, take that alias in every service and hook, and say
so in the `write-wakuwaku-module` skill.

Keep one copy of each crate wakuwaku shares with the workspace: after
changing a version of `wakuwaku`, `kanau`, `sqlx`, `redis` or `tonic`,
`cargo tree -i sqlx` (and likewise for the others) lists a single version.

## 4. Merging template changes

Once, unless the project was cloned as in step 1:

```sh
git remote add template https://github.com/suitsu31-club/wakuwaku-template.git
```

Each time:

```sh
git fetch template
git merge template/main     # the first merge of a "Use this template" project: add --allow-unrelated-histories
```

Merge; never rebase history that is pushed. Resolve conflicts by the kind of
file:

| File | Resolution |
|---|---|
| `Cargo.toml` (members, workspace dependencies), root `package.json` | keep both sides: the template's lines, then yours |
| `Cargo.lock` | take the template's (`git checkout --theirs Cargo.lock`), then `cargo check` adds your crates back |
| `bun.lock` | take the template's, then `bun install` |
| `typescript/app-protobuf/src/generated/` | never merged by hand: `bun run generate:proto` |
| `AGENTS.md`, `.agents/skills/` | keep the project's own rules and take the template's change to a shared one. Where both changed the same rule, the project decides: ask, don't pick silently |
| `bin/`, `lib/app_protobuf`, `modules/base` | keep your code. The template's side is a changed example or doc comment: read it for a convention to adopt |
| `README.md`, `LICENSE` | yours |

After the merge:

```sh
cargo check --workspace --all-targets   # also updates Cargo.lock
bun install && bun run generate:proto
```

then the checks of `AGENTS.md`.

What keeps the next merge small:

- In a file the template also owns (`Cargo.toml`, `AGENTS.md`, a copied
  skill), keep your lines together and after the template's, and add a
  section instead of rewording a template sentence.
- A procedure of the project's own is a new skill, not an edit to a copied
  one.
- Code goes in new modules. `base` holds only what every module needs.

## 5. Changing the template itself

In the template's own repository:

- It holds only what every wakuwaku project needs. Nothing names a project,
  a feature module, a product decision, a host, a port or a credential.
- `AGENTS.md` and the skills refer only to files, commands and types the
  template has. A convention that needs code the template lacks is described
  as work for the project (section 3), not as something to call.
- A convention learned in a project comes back as a change to a skill or to
  `AGENTS.md`, with the project's names replaced by neutral ones.
