# PRD: bunmono v1.0

## Product Requirements Document

**Product Name:** bunmono  
**Version:** 1.0  
**Type:** CLI scaffolding tool  
**Tagline:** "API-first monorepo scaffolding for the modern stack"

---

## Table of Contents

1. [Overview](#1-overview)
2. [Core Principles](#2-core-principles)
3. [Technical Architecture](#3-technical-architecture)
4. [Features](#4-features)
5. [Technology Stack](#5-technology-stack)
6. [Generated Example Code](#6-generated-example-code)
7. [Config File Format](#7-config-file-format)
8. [CI/CD](#8-cicd-github-actions)
9. [Non-Goals](#9-non-goals-v1)
10. [Success Metrics](#10-success-metrics)
11. [Open Questions](#11-open-questions)
12. [Future Roadmap](#12-future-roadmap-v2)

---

## 1. Overview

### 1.1 Problem Statement

Setting up a production-ready monorepo with proper tooling, type safety, and API-first design requires significant boilerplate and configuration. Developers waste hours configuring Turborepo, TypeScript, linting, OpenAPI tooling, and ensuring types flow correctly between packages.

### 1.2 Solution

`bunmono` is an interactive CLI that scaffolds a complete monorepo with:

- **Bun** as the runtime and package manager
- **Turborepo** for build orchestration
- **Biome** for linting/formatting
- **OpenAPI spec-first design** with generated TypeScript clients
- **Optional integrations** (auth, database, i18n, etc.)

### 1.3 Target Audience

- Solo developers bootstrapping new projects
- Small teams (2-10) at startups
- Enterprise teams wanting consistent project structure
- Anyone who values type safety and API-first development

### 1.4 Key Decisions Summary

| Category | Decision |
|----------|----------|
| **CLI Name** | `bunmono` |
| **Structure** | `apps/` + `packages/` |
| **App Types** | Web, API, Mobile (Expo), CLI, Docs, Admin |
| **Shared Packages** | @{name}/shared, api-client, config, db |
| **OpenAPI** | Spec-first (YAML), `hey-api/openapi-ts`, path-based versioning |
| **OpenAPI Validation** | `@apidevtools/swagger-parser` |
| **Web Frameworks** | SvelteKit, React+Vite, Next.js, Astro |
| **API Frameworks** | Hono or Elysia |
| **Database** | Drizzle with PostgreSQL or SQLite, optional docker-compose |
| **Auth** | better-auth with email/password |
| **i18n** | Paraglide.js |
| **Query** | TanStack Query with framework-specific hooks |
| **CLI Framework** | clack |
| **Presets** | `--preset=full`, `--preset=minimal` |
| **Testing** | Bun test |
| **CI/CD** | GitHub Actions |
| **Git Hooks** | Husky |
| **Env** | @t3-oss/env-core + Zod |
| **Workspaces** | Turborepo (default), Bun workspaces supported |
| **OS Support** | macOS, Linux, Windows |

---

## 2. Core Principles

1. **API-First**: OpenAPI specification is the source of truth
2. **Type Safety End-to-End**: Types flow from spec → API → client → UI
3. **Minimal Lock-in**: Standard tools, easy to eject
4. **Fast by Default**: Bun + Turborepo for maximum speed
5. **Convention over Configuration**: Sensible defaults, escape hatches available

---

## 3. Technical Architecture

### 3.1 Generated Monorepo Structure

```
my-project/
├── apps/
│   ├── api/                    # Hono/Elysia API server
│   │   ├── src/
│   │   │   ├── routes/
│   │   │   │   ├── users.ts
│   │   │   │   └── todos.ts
│   │   │   ├── middleware/
│   │   │   │   └── auth.ts
│   │   │   └── index.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── web/                    # SvelteKit/React/Next/Astro
│   │   ├── src/
│   │   │   ├── routes/         # or pages/ for Next.js
│   │   │   ├── lib/
│   │   │   └── components/
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── mobile/                 # (optional) Expo React Native app
│   │   ├── app/
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── admin/                  # (optional) Admin dashboard
│   │   └── ...
│   │
│   ├── docs/                   # (optional) Documentation site
│   │   └── ...
│   │
│   └── cli/                    # (optional) CLI tool package
│       └── ...
│
├── packages/
│   ├── shared/                 # @{name}/shared
│   │   ├── src/
│   │   │   ├── types/
│   │   │   │   └── index.ts
│   │   │   ├── utils/
│   │   │   │   └── index.ts
│   │   │   └── constants/
│   │   │       └── index.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── api-client/             # @{name}/api-client (generated)
│   │   ├── src/
│   │   │   ├── client.ts       # Type-safe fetch client
│   │   │   ├── schemas.ts      # Generated Zod schemas
│   │   │   ├── types.ts        # TypeScript interfaces
│   │   │   └── hooks/          # TanStack Query hooks
│   │   │       ├── index.ts
│   │   │       ├── useUsers.ts
│   │   │       └── useTodos.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── config/                 # @{name}/config
│   │   ├── tsconfig/
│   │   │   ├── base.json
│   │   │   ├── app.json
│   │   │   └── package.json
│   │   ├── biome.json
│   │   ├── env.ts              # @t3-oss/env-core setup
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   └── db/                     # @{name}/db (if Drizzle selected)
│       ├── src/
│       │   ├── schema/
│       │   │   ├── users.ts
│       │   │   ├── todos.ts
│       │   │   └── index.ts
│       │   ├── migrations/
│       │   └── client.ts
│       ├── drizzle.config.ts
│       ├── package.json
│       └── tsconfig.json
│
├── specs/
│   └── openapi.yaml            # Source of truth for API
│
├── scripts/
│   ├── generate.ts             # OpenAPI code generation
│   └── new-route.ts            # Route scaffolding
│
├── turbo.json                  # Turborepo configuration
├── biome.json                  # Biome linting config (extends packages/config)
├── package.json                # Root package.json with workspaces
├── bun.lockb                   # Bun lockfile
├── bunmono.config.yaml         # Project configuration
├── .env.example                # Environment variable template
├── .gitignore
├── .github/
│   └── workflows/
│       └── ci.yml              # GitHub Actions CI
└── README.md                   # Setup instructions
```

### 3.2 Package Naming Convention

All packages use scoped naming based on project name: `@{project-name}/*`

**Example for project `myapp`:**
- `@myapp/shared` - Shared types, utilities, constants
- `@myapp/api-client` - Generated API client and hooks
- `@myapp/config` - Shared configuration (tsconfig, biome, env)
- `@myapp/db` - Database schema and client

### 3.3 Dependency Graph

```
                    ┌─────────────────┐
                    │  specs/openapi  │
                    │     (YAML)      │
                    └────────┬────────┘
                             │ generates
                             ▼
                    ┌─────────────────┐
                    │ @name/api-client│
                    │  types, client  │
                    │  schemas, hooks │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         ▼                   ▼                   ▼
   ┌──────────┐       ┌──────────┐       ┌──────────┐
   │ apps/web │       │ apps/api │       │apps/admin│
   └────┬─────┘       └────┬─────┘       └────┬─────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
       ┌────────────┐           ┌────────────┐
       │@name/shared│           │  @name/db  │
       └────────────┘           └────────────┘
              │                         │
              └────────────┬────────────┘
                           ▼
                    ┌────────────┐
                    │@name/config│
                    └────────────┘
```

---

## 4. Features

### 4.1 CLI Interface

#### Invocation

```bash
# With Bun (recommended)
bunx bunmono my-project

# With npm
npx bunmono my-project

# With preset (skip interactive prompts)
bunx bunmono my-project --preset=full
bunx bunmono my-project --preset=minimal

# With config file (fully non-interactive)
bunx bunmono my-project --config=bunmono.config.yaml

# Show help
bunx bunmono --help

# Show version
bunx bunmono --version
```

#### Interactive Prompt Flow

Prompts are grouped by category for better UX (using `clack`):

```
┌  bunmono v1.0
│
◆  Project name: my-project
│  (validates: lowercase, no spaces, valid npm package name)
│
├── Core Setup ─────────────────────────────────────────
│
◆  Web framework?
│  ● SvelteKit (recommended)
│  ○ React + Vite
│  ○ Next.js
│  ○ Astro
│  ○ None (API only)
│
◆  API framework?
│  ● Hono (recommended)
│  ○ Elysia
│
├── Database & Auth ────────────────────────────────────
│
◆  Add database with Drizzle?
│  ● PostgreSQL (recommended)
│  ○ SQLite
│  ○ None
│
◇  Include docker-compose for local PostgreSQL?
│  ● Yes
│  ○ No
│
◆  Add authentication with better-auth?
│  ● Yes (email/password)
│  ○ No
│
├── Extras ─────────────────────────────────────────────
│
◆  Additional features? (space to toggle)
│  ◻ i18n (Paraglide.js)
│  ◻ TanStack Query (auto-generated hooks)
│
├── Additional Apps ────────────────────────────────────
│
◆  Additional apps to scaffold? (space to toggle)
│  ◻ Mobile (Expo)
│  ◻ Admin dashboard
│  ◻ Documentation site
│  ◻ CLI tool
│
├── Creating Project ───────────────────────────────────
│
◇  Scaffolding project structure...
◇  Installing dependencies...
◇  Generating API client from OpenAPI spec...
◇  Initializing git repository...
│
└  Done! Created my-project

   Next steps:
   cd my-project
   bun run dev
```

#### Presets

| Preset | Description | Includes |
|--------|-------------|----------|
| `minimal` | Quick start with essentials | Web (SvelteKit) + API (Hono) + shared packages |
| `full` | Complete setup with all features | Everything: Drizzle (PostgreSQL), better-auth, i18n, TanStack Query |

#### Post-Scaffold Actions

Automatically performed after scaffolding:
- `bun install` - Install all dependencies

NOT automatically performed (user runs manually):
- `git init` - User may want to use existing repo
- Open in VS Code - Varies by editor preference

### 4.2 OpenAPI Spec-First Workflow

#### Philosophy

The OpenAPI specification (`specs/openapi.yaml`) is the **single source of truth** for the API contract. All TypeScript types, validation schemas, and client code are generated from this spec.

#### Generation Pipeline

```
specs/openapi.yaml
       │
       │  bun run generate
       ▼
┌──────────────────────────────────────────────┐
│  hey-api/openapi-ts                          │
│                                              │
│  Generates:                                  │
│  ├── TypeScript interfaces                   │
│  ├── Type-safe fetch client                  │
│  ├── Zod validation schemas                  │
│  └── TanStack Query hooks (if enabled)       │
│      ├── useQuery hooks (GET)                │
│      ├── useMutation hooks (POST/PUT/DELETE) │
│      └── useInfiniteQuery hooks (pagination) │
└──────────────────────────────────────────────┘
       │
       ▼
packages/api-client/src/
├── client.ts        # Type-safe fetch wrapper
├── schemas.ts       # Zod schemas for validation
├── types.ts         # TypeScript interfaces/types
└── hooks/
    ├── index.ts     # Re-exports all hooks
    ├── useUsers.ts  # User-related queries/mutations
    └── useTodos.ts  # Todo-related queries/mutations
```

#### Regeneration Commands

```bash
# Manual regeneration (recommended for CI)
bun run generate

# Watch mode (auto-regenerate on spec changes during dev)
bun run generate:watch

# Included in turbo pipeline
turbo run generate
```

#### Pre-commit Hook Integration

A pre-commit hook ensures types are always in sync:

```bash
# Using Husky (configured automatically)
# .husky/pre-commit
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

# Regenerate types if OpenAPI spec changed
if git diff --cached --name-only | grep -q "specs/.*\.yaml"; then
  bun run generate
  git add packages/api-client/src
fi

# Run lint-staged
bunx lint-staged
```

#### API Versioning

Path-based versioning is used:

```
/v1/users
/v1/todos
/v2/users  (future)
```

This is reflected in the OpenAPI spec:

```yaml
servers:
  - url: http://localhost:3000/v1
    description: API v1
```

### 4.3 Turborepo Configuration

#### turbo.json

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build", "generate"],
      "outputs": ["dist/**", ".next/**", ".svelte-kit/**", "build/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true,
      "dependsOn": ["generate"]
    },
    "lint": {
      "dependsOn": ["^lint"]
    },
    "typecheck": {
      "dependsOn": ["^typecheck", "generate"]
    },
    "test": {
      "dependsOn": ["^build"]
    },
    "generate": {
      "inputs": ["../../specs/**/*.yaml", "../../specs/**/*.json"],
      "outputs": ["src/client.ts", "src/schemas.ts", "src/types.ts", "src/hooks/**"]
    }
  }
}
```

#### Available Commands

```bash
# Development
bun run dev              # Run all apps in parallel (turbo dev)
bun run dev --filter=web # Run only web app
bun run dev --filter=api # Run only API

# Building
bun run build            # Build all packages and apps
bun run build --filter=web

# Code Quality
bun run lint             # Lint with Biome
bun run lint:fix         # Lint and auto-fix
bun run typecheck        # TypeScript type checking
bun run format           # Format with Biome

# Testing
bun run test             # Run all tests (Bun test)
bun run test --filter=api

# Code Generation
bun run generate         # Generate types from OpenAPI
bun run generate:watch   # Watch mode for development

# Visualization
turbo graph              # Open dependency graph in browser
```

### 4.4 Code Generators (Post-Scaffold)

After initial project creation, developers can use generators to scaffold new code:

#### New API Route

```bash
bun run new:route products

# Creates:
# apps/api/src/routes/products.ts (route handlers)
# Updates specs/openapi.yaml with placeholder endpoints
```

#### New Database Model

```bash
bun run new:model Product

# Creates:
# packages/db/src/schema/products.ts (Drizzle schema)
# packages/db/src/migrations/xxxx_add_products.sql
```

#### New UI Component

```bash
bun run new:component ProductCard

# Creates (based on web framework):
# apps/web/src/components/ProductCard.svelte (SvelteKit)
# apps/web/src/components/ProductCard.tsx (React/Next.js)
```

### 4.5 Environment Variables

Using `@t3-oss/env-core` with Zod for type-safe environment variables:

#### packages/config/src/env.ts

```typescript
import { createEnv } from "@t3-oss/env-core";
import { z } from "zod";

export const env = createEnv({
  server: {
    NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
    DATABASE_URL: z.string().url(),
    API_SECRET: z.string().min(32),
    PORT: z.coerce.number().default(3000),
  },
  client: {
    PUBLIC_API_URL: z.string().url(),
  },
  clientPrefix: "PUBLIC_",
  runtimeEnv: process.env,
  emptyStringAsUndefined: true,
});
```

#### .env.example

```bash
# Server
NODE_ENV=development
DATABASE_URL=postgresql://user:password@localhost:5432/myapp
API_SECRET=your-secret-key-min-32-characters-long
PORT=3000

# Client (exposed to browser)
PUBLIC_API_URL=http://localhost:3000/v1
```

### 4.6 Development Server

Running `bun run dev` starts all applications in parallel via Turborepo:

```
┌────────────────────────────────────────────────────────┐
│  bun run dev                                           │
│                                                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │   apps/api  │  │   apps/web  │  │  generate   │    │
│  │   :3000     │  │   :5173     │  │   (watch)   │    │
│  └─────────────┘  └─────────────┘  └─────────────┘    │
│                                                        │
│  All running in parallel with hot reload               │
└────────────────────────────────────────────────────────┘
```

---

## 5. Technology Stack

### 5.1 Core (Always Included)

| Tool | Purpose | Version |
|------|---------|---------|
| **Bun** | Runtime, package manager, test runner | Latest stable |
| **Turborepo** | Monorepo build orchestration | ^2.0 |
| **TypeScript** | Static type checking | ^5.0 |
| **Biome** | Linting & formatting (replaces ESLint + Prettier) | ^1.0 |
| **Zod** | Runtime schema validation | ^3.0 |
| **hey-api/openapi-ts** | OpenAPI to TypeScript generation | Latest |
| **@apidevtools/swagger-parser** | OpenAPI spec validation | Latest |
| **Husky** | Git hooks manager | ^9.0 |

### 5.2 Web Framework Options

| Option | Description | When to Choose |
|--------|-------------|----------------|
| **SvelteKit** | Full-stack Svelte framework (default) | Modern, performant, great DX |
| **React + Vite** | React SPA with Vite | Simple SPA without SSR needs |
| **Next.js** | React with SSR/SSG/ISR | SEO-critical apps, complex routing |
| **Astro** | Content-focused with islands | Documentation, marketing sites |

### 5.3 API Framework Options

| Option | Description | When to Choose |
|--------|-------------|----------------|
| **Hono** | Lightweight, Web Standards API (default) | Most use cases, Cloudflare Workers |
| **Elysia** | Bun-native, end-to-end type safety | Maximum performance on Bun |

### 5.4 Optional Integrations

| Integration | Package | Description |
|-------------|---------|-------------|
| **Database** | Drizzle ORM | Type-safe SQL with PostgreSQL or SQLite |
| **Auth** | better-auth | Email/password authentication |
| **i18n** | Paraglide.js | Compiler-based internationalization |
| **Data Fetching** | TanStack Query | Caching, background updates, mutations |

### 5.5 Database Options (when Drizzle is selected)

| Database | Description | Use Case |
|----------|-------------|----------|
| **PostgreSQL** | Full-featured relational DB (default) | Production applications |
| **SQLite** | File-based, zero config | Local development, small apps |

---

## 6. Generated Example Code

When "Full example (users/todos API)" is selected, the following example code is generated:

### 6.1 OpenAPI Specification

**specs/openapi.yaml:**

```yaml
openapi: 3.1.0
info:
  title: My Project API
  description: API-first monorepo example
  version: 1.0.0
  contact:
    name: API Support
servers:
  - url: http://localhost:3000/v1
    description: Local development

tags:
  - name: Users
    description: User management
  - name: Todos
    description: Todo management

paths:
  /health:
    get:
      operationId: healthCheck
      summary: Health check endpoint
      responses:
        '200':
          description: Service is healthy
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/HealthResponse'

  /users:
    get:
      operationId: listUsers
      summary: List all users
      tags: [Users]
      parameters:
        - $ref: '#/components/parameters/LimitParam'
        - $ref: '#/components/parameters/OffsetParam'
      responses:
        '200':
          description: List of users
          content:
            application/json:
              schema:
                type: object
                required: [data, total]
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/User'
                  total:
                    type: integer

    post:
      operationId: createUser
      summary: Create a new user
      tags: [Users]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserInput'
      responses:
        '201':
          description: User created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '400':
          $ref: '#/components/responses/BadRequest'

  /users/{id}:
    get:
      operationId: getUser
      summary: Get user by ID
      tags: [Users]
      parameters:
        - $ref: '#/components/parameters/UserIdParam'
      responses:
        '200':
          description: User details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '404':
          $ref: '#/components/responses/NotFound'

    patch:
      operationId: updateUser
      summary: Update user
      tags: [Users]
      parameters:
        - $ref: '#/components/parameters/UserIdParam'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateUserInput'
      responses:
        '200':
          description: User updated successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '404':
          $ref: '#/components/responses/NotFound'

    delete:
      operationId: deleteUser
      summary: Delete user
      tags: [Users]
      parameters:
        - $ref: '#/components/parameters/UserIdParam'
      responses:
        '204':
          description: User deleted successfully
        '404':
          $ref: '#/components/responses/NotFound'

  /todos:
    get:
      operationId: listTodos
      summary: List all todos
      tags: [Todos]
      parameters:
        - $ref: '#/components/parameters/LimitParam'
        - $ref: '#/components/parameters/OffsetParam'
        - name: userId
          in: query
          schema:
            type: string
          description: Filter by user ID
        - name: completed
          in: query
          schema:
            type: boolean
          description: Filter by completion status
      responses:
        '200':
          description: List of todos
          content:
            application/json:
              schema:
                type: object
                required: [data, total]
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/Todo'
                  total:
                    type: integer

    post:
      operationId: createTodo
      summary: Create a new todo
      tags: [Todos]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTodoInput'
      responses:
        '201':
          description: Todo created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Todo'

  /todos/{id}:
    get:
      operationId: getTodo
      summary: Get todo by ID
      tags: [Todos]
      parameters:
        - $ref: '#/components/parameters/TodoIdParam'
      responses:
        '200':
          description: Todo details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Todo'
        '404':
          $ref: '#/components/responses/NotFound'

    patch:
      operationId: updateTodo
      summary: Update todo
      tags: [Todos]
      parameters:
        - $ref: '#/components/parameters/TodoIdParam'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateTodoInput'
      responses:
        '200':
          description: Todo updated successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Todo'

    delete:
      operationId: deleteTodo
      summary: Delete todo
      tags: [Todos]
      parameters:
        - $ref: '#/components/parameters/TodoIdParam'
      responses:
        '204':
          description: Todo deleted successfully

components:
  schemas:
    # Common
    HealthResponse:
      type: object
      required: [status, timestamp]
      properties:
        status:
          type: string
          enum: [healthy]
        timestamp:
          type: string
          format: date-time

    Error:
      type: object
      required: [code, message]
      properties:
        code:
          type: string
        message:
          type: string
        details:
          type: object

    # Users
    User:
      type: object
      required: [id, email, name, createdAt, updatedAt]
      properties:
        id:
          type: string
          format: uuid
        email:
          type: string
          format: email
        name:
          type: string
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time

    CreateUserInput:
      type: object
      required: [email, name]
      properties:
        email:
          type: string
          format: email
        name:
          type: string
          minLength: 1
          maxLength: 100

    UpdateUserInput:
      type: object
      properties:
        email:
          type: string
          format: email
        name:
          type: string
          minLength: 1
          maxLength: 100

    # Todos
    Todo:
      type: object
      required: [id, title, completed, userId, createdAt, updatedAt]
      properties:
        id:
          type: string
          format: uuid
        title:
          type: string
        description:
          type: string
        completed:
          type: boolean
        userId:
          type: string
          format: uuid
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time

    CreateTodoInput:
      type: object
      required: [title, userId]
      properties:
        title:
          type: string
          minLength: 1
          maxLength: 200
        description:
          type: string
          maxLength: 1000
        userId:
          type: string
          format: uuid

    UpdateTodoInput:
      type: object
      properties:
        title:
          type: string
          minLength: 1
          maxLength: 200
        description:
          type: string
          maxLength: 1000
        completed:
          type: boolean

  parameters:
    UserIdParam:
      name: id
      in: path
      required: true
      schema:
        type: string
        format: uuid
      description: User ID

    TodoIdParam:
      name: id
      in: path
      required: true
      schema:
        type: string
        format: uuid
      description: Todo ID

    LimitParam:
      name: limit
      in: query
      schema:
        type: integer
        minimum: 1
        maximum: 100
        default: 20
      description: Maximum number of items to return

    OffsetParam:
      name: offset
      in: query
      schema:
        type: integer
        minimum: 0
        default: 0
      description: Number of items to skip

  responses:
    BadRequest:
      description: Bad request
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'

    NotFound:
      description: Resource not found
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
```

### 6.2 Database Schema (Drizzle)

**packages/db/src/schema/users.ts:**

```typescript
import { pgTable, uuid, varchar, timestamp } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: uuid("id").primaryKey().defaultRandom(),
  email: varchar("email", { length: 255 }).notNull().unique(),
  name: varchar("name", { length: 100 }).notNull(),
  createdAt: timestamp("created_at").notNull().defaultNow(),
  updatedAt: timestamp("updated_at").notNull().defaultNow(),
});

export type User = typeof users.$inferSelect;
export type NewUser = typeof users.$inferInsert;
```

**packages/db/src/schema/todos.ts:**

```typescript
import { pgTable, uuid, varchar, text, boolean, timestamp } from "drizzle-orm/pg-core";
import { users } from "./users";

export const todos = pgTable("todos", {
  id: uuid("id").primaryKey().defaultRandom(),
  title: varchar("title", { length: 200 }).notNull(),
  description: text("description"),
  completed: boolean("completed").notNull().default(false),
  userId: uuid("user_id").notNull().references(() => users.id, { onDelete: "cascade" }),
  createdAt: timestamp("created_at").notNull().defaultNow(),
  updatedAt: timestamp("updated_at").notNull().defaultNow(),
});

export type Todo = typeof todos.$inferSelect;
export type NewTodo = typeof todos.$inferInsert;
```

### 6.3 API Routes (Hono)

**apps/api/src/routes/users.ts:**

```typescript
import { Hono } from "hono";
import { zValidator } from "@hono/zod-validator";
import { db } from "@myapp/db";
import { users } from "@myapp/db/schema";
import { createUserInputSchema, updateUserInputSchema } from "@myapp/api-client/schemas";
import { eq } from "drizzle-orm";

const app = new Hono()
  .get("/", async (c) => {
    const limit = Number(c.req.query("limit") ?? 20);
    const offset = Number(c.req.query("offset") ?? 0);

    const data = await db.select().from(users).limit(limit).offset(offset);
    const [{ count }] = await db.select({ count: sql<number>`count(*)` }).from(users);

    return c.json({ data, total: count });
  })
  .post("/", zValidator("json", createUserInputSchema), async (c) => {
    const input = c.req.valid("json");
    const [user] = await db.insert(users).values(input).returning();
    return c.json(user, 201);
  })
  .get("/:id", async (c) => {
    const id = c.req.param("id");
    const [user] = await db.select().from(users).where(eq(users.id, id));

    if (!user) {
      return c.json({ code: "NOT_FOUND", message: "User not found" }, 404);
    }

    return c.json(user);
  })
  .patch("/:id", zValidator("json", updateUserInputSchema), async (c) => {
    const id = c.req.param("id");
    const input = c.req.valid("json");

    const [user] = await db
      .update(users)
      .set({ ...input, updatedAt: new Date() })
      .where(eq(users.id, id))
      .returning();

    if (!user) {
      return c.json({ code: "NOT_FOUND", message: "User not found" }, 404);
    }

    return c.json(user);
  })
  .delete("/:id", async (c) => {
    const id = c.req.param("id");
    const [deleted] = await db.delete(users).where(eq(users.id, id)).returning();

    if (!deleted) {
      return c.json({ code: "NOT_FOUND", message: "User not found" }, 404);
    }

    return c.body(null, 204);
  });

export default app;
```

---

## 7. Config File Format

For non-interactive/repeatable project creation, use a YAML config file:

**bunmono.config.yaml:**

```yaml
# bunmono configuration file
# Use with: bunx bunmono my-project --config=bunmono.config.yaml

# Project name (required)
name: my-project

# Use a preset (optional, overrides individual settings)
# preset: full | minimal

# Web framework configuration
web:
  # framework: sveltekit | react-vite | nextjs | astro | none
  framework: sveltekit

# API framework configuration
api:
  # framework: hono | elysia
  framework: hono

# Database configuration
database:
  # enabled: true | false
  enabled: true
  # provider: postgresql | sqlite
  provider: postgresql
  # Include docker-compose.yml for local development
  docker: true

# Authentication configuration
auth:
  # enabled: true | false
  enabled: true
  # providers (only email supported in v1)
  providers:
    - email

# Additional features
features:
  # Internationalization with Paraglide.js
  i18n: true
  # TanStack Query with auto-generated hooks
  tanstackQuery: true

# Additional apps to scaffold
apps:
  # Expo React Native app
  mobile: false
  # Admin dashboard
  admin: false
  # Documentation site
  docs: false
  # CLI tool package
  cli: false

# Post-scaffold actions
postScaffold:
  # Run bun install (default: true)
  install: true
  # Initialize git repo (default: false)
  git: false
```

---

## 8. CI/CD (GitHub Actions)

**.github/workflows/ci.yml:**

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    name: Build, Lint, Test
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Bun
        uses: oven-sh/setup-bun@v2
        with:
          bun-version: latest

      - name: Install dependencies
        run: bun install --frozen-lockfile

      - name: Generate types from OpenAPI
        run: bun run generate

      - name: Lint
        run: bun run lint

      - name: Type check
        run: bun run typecheck

      - name: Run tests
        run: bun run test

      - name: Build
        run: bun run build
```

---

## 9. Non-Goals (v1)

The following are explicitly **out of scope** for version 1.0:

| Non-Goal | Rationale |
|----------|-----------|
| **Deployment configurations** | Too many deployment targets; users have varying preferences (Vercel, Railway, Fly.io, Docker, etc.) |
| **Plugin/extension system** | Adds complexity; focus on core functionality first |
| **Template marketplace** | Requires infrastructure; consider for v2 |
| **GUI/web interface** | CLI-first approach; web UI can be added later |
| **Monorepo scaling tools** | Nx-style affected commands are complex; Turborepo handles basics |
| **Multiple OpenAPI specs** | Start simple with single spec; splitting can be added later |

---

## 10. Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Time to first running app** | < 5 minutes | From `bunx bunmono` to `bun run dev` working |
| **Generated project quality** | 100% pass | `bun run lint && bun run typecheck` passes on fresh scaffold |
| **Cross-platform support** | 3 OS | Works on macOS, Linux, Windows |
| **CLI package size** | < 10MB | Published npm package size |
| **Interactive prompt completion** | < 2 minutes | Time to answer all prompts |

---

## 11. Resolved Decisions

The following technical decisions have been made:

### 11.1 Technical Decisions

| Question | Decision | Notes |
|----------|----------|-------|
| **Bun workspaces vs Turborepo** | Support both, default to Turborepo | Bun workspaces supported but Turborepo works out of the box |
| **TanStack Query adapters** | Framework-specific | Generate `@tanstack/svelte-query` for SvelteKit, `@tanstack/react-query` for React/Next.js |
| **OpenAPI validation** | `@apidevtools/swagger-parser` | Validate spec before generation to catch errors early |
| **Git hooks manager** | Husky | Industry standard, well-documented |

### 11.2 User Experience

| Question | Decision | Notes |
|----------|----------|-------|
| **Error recovery** | Ask the user | Prompt whether to clean up partial project or leave for debugging |
| **Upgrade path** | `bunmono upgrade` command | CLI command to update existing projects to latest templates (v1.1+) |

---

## 12. Future Roadmap (v2+)

### v1.1 - Polish & Upgrade
- `bunmono upgrade` command to update existing projects
- Improved error messages and recovery
- More example templates (e-commerce, SaaS starter)
- VSCode workspace settings generation

### v2.0 - Extensibility
- Plugin system for community integrations
- Multiple OpenAPI spec support (split by domain)

### v2.1 - Ecosystem
- Template marketplace / registry
- Community-contributed templates
- Deployment integrations (Vercel, Railway, Fly.io)

### v3.0 - Enterprise
- Monorepo scaling tools
- Custom generator definitions
- Team/org configuration sharing

---

## Appendix A: CLI Implementation Details

### A.1 Package Structure

```
bunmono/
├── src/
│   ├── cli.ts              # Entry point, argument parsing
│   ├── prompts/            # Clack prompt definitions
│   │   ├── index.ts
│   │   ├── core.ts         # Project name, web/api framework
│   │   ├── database.ts     # Drizzle, docker-compose
│   │   ├── auth.ts         # better-auth options
│   │   ├── extras.ts       # i18n, TanStack Query
│   │   └── apps.ts         # Additional apps
│   ├── generators/         # Template generators
│   │   ├── base.ts         # Common files (turbo.json, etc.)
│   │   ├── web/
│   │   │   ├── sveltekit.ts
│   │   │   ├── react-vite.ts
│   │   │   ├── nextjs.ts
│   │   │   └── astro.ts
│   │   ├── api/
│   │   │   ├── hono.ts
│   │   │   └── elysia.ts
│   │   ├── packages/
│   │   │   ├── shared.ts
│   │   │   ├── api-client.ts
│   │   │   ├── config.ts
│   │   │   └── db.ts
│   │   └── apps/
│   │       ├── mobile.ts
│   │       ├── admin.ts
│   │       ├── docs.ts
│   │       └── cli.ts
│   ├── templates/          # EJS/Handlebars templates
│   │   └── ...
│   ├── utils/
│   │   ├── fs.ts           # File system helpers
│   │   ├── git.ts          # Git operations
│   │   └── validate.ts     # Input validation
│   └── config.ts           # Config file parsing
├── templates/              # Static template files
├── package.json
└── tsconfig.json
```

### A.2 Dependencies

```json
{
  "dependencies": {
    "@clack/prompts": "^0.7.0",
    "commander": "^12.0.0",
    "picocolors": "^1.0.0",
    "yaml": "^2.4.0",
    "ejs": "^3.1.0",
    "validate-npm-package-name": "^5.0.0"
  }
}
```

---

## Appendix B: Generated Package.json Examples

### B.1 Root package.json

```json
{
  "name": "my-project",
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "scripts": {
    "dev": "turbo dev",
    "build": "turbo build",
    "lint": "turbo lint",
    "lint:fix": "biome check --write .",
    "format": "biome format --write .",
    "typecheck": "turbo typecheck",
    "test": "turbo test",
    "generate": "turbo generate",
    "generate:watch": "bun run --filter=@my-project/api-client generate:watch",
    "new:route": "bun run scripts/new-route.ts",
    "new:model": "bun run scripts/new-model.ts",
    "new:component": "bun run scripts/new-component.ts"
  },
  "devDependencies": {
    "@biomejs/biome": "^1.9.0",
    "turbo": "^2.0.0",
    "typescript": "^5.5.0"
  },
  "packageManager": "bun@1.1.0"
}
```

### B.2 apps/api/package.json

```json
{
  "name": "@my-project/api",
  "version": "0.0.0",
  "private": true,
  "scripts": {
    "dev": "bun run --hot src/index.ts",
    "build": "bun build src/index.ts --outdir=dist --target=bun",
    "start": "bun run dist/index.js",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@my-project/api-client": "workspace:*",
    "@my-project/config": "workspace:*",
    "@my-project/db": "workspace:*",
    "@my-project/shared": "workspace:*",
    "@hono/zod-validator": "^0.2.0",
    "hono": "^4.0.0"
  },
  "devDependencies": {
    "@types/bun": "latest",
    "typescript": "^5.5.0"
  }
}
```

---

*Document Version: 1.0*  
*Last Updated: 2026-02-09*  
*Status: Ready for Implementation*
