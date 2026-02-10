# bunmono v1.0 Implementation Plan

<!-- AGENT INSTRUCTIONS: Mark each checkbox [x] when the task is completed. Do not proceed to dependent tasks until prerequisites are checked off. Before marking a task complete, verify it satisfies any related acceptance criteria in the Verification section. COMMIT after completing each task using the `git-commit` skill to format the message. -->

## Overview
Build the `bunmono` CLI scaffolding tool described in `docs/PRD.md`, including interactive prompts, config/preset support, monorepo generators, OpenAPI pipeline, optional features, and CI/Husky integration.

## Public APIs / Interfaces
- CLI: `bunx bunmono <project>` with `--preset` and `--config` flags.
- Config file: `bunmono.config.yaml` schema and precedence rules.
- Generated scripts: `bun run generate`, `bun run generate:watch`, `bun run new:route`, `bun run new:model`, `bun run new:component`.

## Prerequisites
- [ ] Create `plans/` and save this plan as `plans/PRD-implementation-plan.md`
- [ ] Confirm runtime/tooling availability: Bun, Node, and Git in PATH

## Phase 1: CLI Foundation

### Task 1.1: CLI Entry Point and Command Parsing
- [ ] Implementation: Create CLI entry at `src/cli.ts` with `--help`, `--version`, args parsing, and project name validation
- [ ] Unit Test: `tests/cli/parse.test.ts` validates argument parsing, help/version output, and invalid name errors

### Task 1.2: Interactive Prompt Flow
- [ ] Implementation: Implement prompt modules in `src/prompts/*.ts` using clack and return a normalized config object
- [ ] Unit Test: `tests/prompts/flow.test.ts` validates prompt defaults and normalization with stubbed answers

### Task 1.3: Config File and Preset Resolution
- [ ] Implementation: Implement config parsing and merging in `src/config.ts` supporting `--preset` and `--config`
- [ ] Unit Test: `tests/config/merge.test.ts` covers precedence rules and invalid configs

## Phase 2: Scaffolding Engine and Base Templates

### Task 2.1: Filesystem Utilities and Project Init
- [ ] Implementation: Implement `src/utils/fs.ts` helpers (mkdir, copy, render templates, safe overwrite) and `src/utils/validate.ts`
- [ ] Unit Test: `tests/utils/fs.test.ts` verifies deterministic output in a temp directory

### Task 2.2: Base Monorepo Generator
- [ ] Implementation: Implement `src/generators/base.ts` to create root structure and core files
- [ ] Unit Test: `tests/generators/base.test.ts` asserts expected files and package.json scripts exist

### Task 2.3: Web App Generators
- [ ] Implementation: Add web generators in `src/generators/web/*.ts` for SvelteKit, React+Vite, Next.js, Astro, and `none`
- [ ] Unit Test: `tests/generators/web.test.ts` validates template selection and expected entry files

### Task 2.4: API App Generators
- [ ] Implementation: Add API generators in `src/generators/api/*.ts` for Hono and Elysia with basic routes
- [ ] Unit Test: `tests/generators/api.test.ts` ensures route files and package.json dependencies match framework

### Task 2.5: Shared Packages Generators
- [ ] Implementation: Implement generators for `packages/shared`, `packages/config`, `packages/api-client`, and optional `packages/db`
- [ ] Unit Test: `tests/generators/packages.test.ts` verifies package naming and tsconfig references

## Phase 3: OpenAPI Workflow and Codegen

### Task 3.1: OpenAPI Spec Template and Validation
- [ ] Implementation: Add `specs/openapi.yaml` template and validation via `@apidevtools/swagger-parser`
- [ ] Unit Test: `tests/openapi/validate.test.ts` validates the template spec passes parsing

### Task 3.2: Code Generation Scripts
- [ ] Implementation: Add `scripts/generate.ts` and `scripts/generate:watch` wiring to `hey-api/openapi-ts`
- [ ] Unit Test: `tests/openapi/generate.test.ts` runs generation in fixture repo and asserts output files exist

### Task 3.3: TanStack Query Hook Generation Toggle
- [ ] Implementation: Implement optional hook generation based on config flag
- [ ] Unit Test: `tests/openapi/hooks-toggle.test.ts` verifies hooks output only when enabled

## Phase 4: Optional Features and Apps

### Task 4.1: Database (Drizzle + Docker) Integration
- [ ] Implementation: Add `packages/db` generator with schema, drizzle config, and optional `docker-compose.yml`
- [ ] Unit Test: `tests/features/db.test.ts` verifies schema and compose file when enabled

### Task 4.2: Auth (better-auth) Integration
- [ ] Implementation: Add auth scaffolding to API and env defaults when enabled
- [ ] Unit Test: `tests/features/auth.test.ts` validates files and env entries are created

### Task 4.3: i18n (Paraglide.js) Integration
- [ ] Implementation: Add i18n files and wiring in web app generator
- [ ] Unit Test: `tests/features/i18n.test.ts` validates config and locale files

### Task 4.4: Additional Apps (Mobile, Admin, Docs, CLI)
- [ ] Implementation: Add generators in `src/generators/apps/*.ts` for optional apps
- [ ] Unit Test: `tests/generators/apps.test.ts` verifies app directories and entry files

### Task 4.5: Environment Variable Handling
- [ ] Implementation: Implement `packages/config/src/env.ts` using `@t3-oss/env-core` and Zod
- [ ] Unit Test: `tests/config/env.test.ts` checks schema defaults and required fields

## Phase 5: Tooling and CI

### Task 5.1: Turborepo Pipeline
- [ ] Implementation: Add `turbo.json` tasks with generate dependencies and outputs
- [ ] Unit Test: `tests/tooling/turbo.test.ts` validates required task graph entries

### Task 5.2: Biome Config and Husky Hooks
- [ ] Implementation: Add `biome.json` and Husky pre-commit hook to run generate when spec changes
- [ ] Unit Test: `tests/tooling/husky.test.ts` validates hook content includes spec check

### Task 5.3: GitHub Actions CI
- [ ] Implementation: Add `.github/workflows/ci.yml` matching PRD steps
- [ ] Unit Test: `tests/tooling/ci.test.ts` validates workflow contains required steps

## Verification
- [ ] All unit tests pass via `bun test`
- [ ] CLI smoke: `bunx bunmono demo --preset=minimal` creates a runnable project
- [ ] Generated project passes `bun run lint` and `bun run typecheck`
- [ ] OpenAPI codegen runs successfully and outputs client files

## Assumptions and Defaults
- Repository currently contains only `docs/PRD.md` and `LICENSE`; all source files will be created.
- Use Bun’s test runner (`bun test`) for unit tests and smoke checks.
- Use EJS templates for file generation unless a better template system already exists in the repo.
