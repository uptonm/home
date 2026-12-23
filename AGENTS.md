# Working on home

`home` is a Bun monorepo for a homelab CLI, its documentation site, and shared brand assets.

- `apps/home` contains the TypeScript CLI. Start at `src/index.ts` for the command tree, `src/commands/` for root commands, and `src/core/` for shared behavior.
- For `apps/site`, read [the site guide](apps/site/AGENTS.md) first. The Next.js app publishes Fumadocs pages from `apps/site/content/docs/`.
- `packages/brand` owns the canonical assets. Follow [the brand guide](packages/brand/README.md) when updating copies in the site.

## Commands

Run from the repository root. Use Bun 1.3.14 to match CI. The local CLI build also uses Bash, Node.js, and Git.

| Task | Command |
| --- | --- |
| Install from the lockfile | `bun install --frozen-lockfile` |
| Run the CLI from source | `bun run home:dev -- --version` |
| Start the site | `bun run site:dev` |
| Compile the CLI to `apps/home/dist/home` | `bun run home:build` |
| Build the site | `bun run site:build` |
| Typecheck both apps | `bun run typecheck` |
| Lint and check formatting with Biome (site only) | `bun run site:lint` |
| Run CLI tests | `bun run test` |
| Run one test file relative to `apps/home` | `bun run home:test -- src/__tests__/configure-seam.test.ts` |
| Preview E2E scenarios offline | `bun run home:e2e -- --dry-run` |

`bun run ci` runs typechecks, CLI tests, site lint, then the site build. Run the CLI build separately for packaging changes.

Use the test script for the full suite. It starts a process per file because Bun's `mock.module()` leaks between files in a single `bun test` run. Live E2E uses real credentials and can change services. Keep `--dry-run` unless live testing is intended.

## Changing the CLI

- Define services in `apps/home/src/modules/<name>/index.ts` and register each `ModuleManifest` in `src/registry.ts`. Edit manifest metadata and examples to update generated skills. Installation overwrites `SKILL.md`.
- Follow `src/core/types.ts`. Set each command's `effect` accurately because the E2E harness uses it to select safe reads. Return a `RunResult` and let `src/core/output.ts` handle formatting and exit codes. Reserve stdout for payloads.
- Add regression tests under `src/__tests__/`. Keep credentials and local configuration out of fixtures and commits.

## Documentation and releases

Read [docs/README.md](docs/README.md) before changing specs or plans. Maintain `docs/specs/` and retain numbered plans in `docs/plans/`. New plans start at `NEEDS APPROVAL` and require individual approval before execution. Check the code for current behavior wherever a spec says `PLANNED` or `REMOVING`.

Use Conventional Commits such as `docs: clarify setup` or `fix(site): prevent overflow`. Release Please manages the CLI version and changelog under `apps/home`. Leave release bumps to its PR.
