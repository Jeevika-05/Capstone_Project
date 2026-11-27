# ADR-0002: npm-workspaces monorepo with a TypeScript 6.0 toolchain

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Software Engineering lead (owner), all roles consulted

## Context

The system has five apps and five shared packages that must share protocol types and crypto code exactly. The environment has Node 24.16 and npm 11.13. pnpm, Yarn, Docker and Rust are **not** available, and global installs need approval.

Version check on 2026-11-27:

* The latest `typescript` is **7.0.2**, the native Go port.
* `typescript-eslint` 8.74 declares the peer dependency `typescript >=4.8.4 <6.1.0`, so **TS 7 is not yet supported by the lint toolchain**.

## Decision

1. **Single repository with npm workspaces** (`apps/*`, `packages/*`, `e2e`). All tools are installed as devDependencies at the root; nothing is installed globally. Scripts run via `npm run …` / `npx`.
2. **TypeScript `~6.0.3`, pinned.** Revisit when typescript-eslint supports 7.x; a superseding ADR will record that.
3. **Strict compiler settings** in `tsconfig.base.json`:
   * `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noFallthroughCasesInSwitch`, `verbatimModuleSyntax`;
   * `module`/`moduleResolution` = `NodeNext`; `target` = `ES2023`.
4. **ESM everywhere** (`"type": "module"`).
5. Packages build with `tsc -b` (project references) into `dist/`, exposed via `exports` with `types`. A `"source"` export condition lets Vite, Metro, Vitest and tsx consume the TS sources directly during development, so there is no build step in the inner loop. M0 finalises and verifies this; Metro's workspace resolution is the main risk.
6. **Lint and format:**
   * ESLint 10 flat config with `typescript-eslint` `strictTypeChecked` + `stylisticTypeChecked`;
   * `@typescript-eslint/no-explicit-any: error` — any exception needs an inline `// eslint-disable-next-line … -- <justification>`;
   * `eslint-plugin-security` and `eslint-plugin-react-hooks` where relevant;
   * Prettier 3 for formatting; `.editorconfig`.
7. **Line endings:** `.gitattributes` with `* text=auto eol=lf`, so Windows and CI agree. This matters for hash-based test vectors.
8. **Root scripts:** `lint`, `format`, `format:check`, `typecheck`, `test`, `test:coverage`, `build`, `dev`, `db:setup`, `db:migrate`, `keys:generate`, `seed`, `demo`, `e2e`.

## Alternatives considered

| Option | Pros | Cons |
|--------|------|------|
| pnpm / Turborepo / Nx | Faster installs, task caching | pnpm is not installed (a global install needs approval); Nx/Turbo add complexity a 4-person team does not need |
| TypeScript 7.0 | Roughly 10× faster type-checking | Not supported by typescript-eslint yet; Expo/Metro/Vite compatibility untested |
| Polyrepo | Independent releases | Protocol types drift; harder atomic changes; CI duplication |
| CommonJS | Wider legacy compatibility | noble v2 is ESM-only; ESM is the platform default |

## Consequences

* Contributors only need Node + npm.
* npm workspaces lack task caching, so CI may be slower. That is acceptable at this scale.
* Expo + npm workspaces + `"source"` conditions need careful Metro configuration (`watchFolders`, `unstable_enablePackageExports`). M0/M6 must prove it works on this machine.
