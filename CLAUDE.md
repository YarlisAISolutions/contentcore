# contentcore

ContentCore: schema-driven content for React. A Bun 1.4.0 monorepo (`packageManager`; Node.js 20 or later per `engines`) with three public npm packages under the `@contentcore` org (MIT):

- `packages/core`: `@contentcore/core`. No React and no runtime dependencies, so it must stay server-safe.
- `packages/react`: `@contentcore/react`. Its build adds `"use client"`, and it re-exports core.
- `packages/editor`: `@contentcore/editor` (ContentCore Studio). It is client-only, with `@contentcore/react` and React as peer dependencies.
- `@contentcore/core/fs`: the Node-only file store. It is a subpath and must never be imported from core's main entry, which has to stay edge-safe.
- `examples/*`: not workspaces. Each one consumes the packed tarballs:
  - `vite-app` runs in `verify-pack` and `verify-browsers`.
  - `nextjs-app` runs in `verify-next`.
  - `studio` runs in `verify-browsers`, in both modes.
  - `node-server` and `edge-worker` run in `verify-pack`.
- `docs/`: the user guides. Update them in the same PR as any API change.

Read `docs/ARCHITECTURE.md` before changing contracts.

## Commands

```bash
bun install
bun run check            # build → typecheck → bun test → verify-pack (publint, attw, Node/Bun/Deno, edge VM)
bun run verify:browsers  # Chromium/Firefox/WebKit via Playwright
bun run verify:next      # Next.js build + start
bun run bench
bun run verify:all       # check + verify:browsers + verify:next (before a release)
```

`verify-pack` runs Deno only when `deno` is on the PATH. CI (`.github/workflows/ci.yml`, every pull request and push to `main`) runs `check`, a build + `bun test` + `verify-pack --runtimes=node,bun` matrix on Ubuntu, macOS and Windows with Node 20, 22 and 24, the tests against React 18.3, `verify:browsers` and `verify:next`.

## Rules

- `PageDocument` is stored data. Never change its shape in place: bump `CURRENT_SCHEMA_VERSION` and add a step to `BUILTIN_MIGRATIONS`, with tests.
- Core keeps zero runtime dependencies. Validation libraries come in through Standard Schema types only.
- Pages returned by sources are deep-frozen and shared, so never mutate them.
- The HTML renderer sanitises by default, and a new element or attribute that can run script must be opt-in. Add a test for every sanitiser change.
- Keep the defaults for cache, retries and timeouts documented in `packages/react/README.md` and in sync with the code.

## Release

Releases publish from CI: bump the versions in a PR and merging it publishes them.

1. Bump the version in all three `packages/*/package.json`.
   - Also bump core's range in react's dependencies, and the `@contentcore/react` peer range in the editor.
   - Also bump the example ranges.
   - Update `CHANGELOG.md`.
2. Run `bun run verify:all`, and make sure every CI job is green.
3. Merge the PR. `.github/workflows/release.yml` builds, then publishes core, react and editor (in that order) through npm trusted publishing (OIDC, with provenance), skipping any version already on npm. There is no npm token: each package has a trusted publisher on npmjs.com for this repo and `release.yml`, with no environment and "Allow npm publish" enabled (new trusted publishers default to `npm stage publish` only, and expire if unused for two days).
4. Tag `v<version>` and push.
