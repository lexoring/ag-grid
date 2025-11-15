# CLAUDE.md - AG Grid Codebase Guide for AI Assistants

**Last Updated:** 2025-11-15
**Repository:** ag-grid/ag-grid
**Version:** 33.1.1

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Project Structure](#project-structure)
3. [Tech Stack](#tech-stack)
4. [Development Setup](#development-setup)
5. [Build System](#build-system)
6. [Testing](#testing)
7. [Code Quality & Standards](#code-quality--standards)
8. [Development Workflows](#development-workflows)
9. [Key Conventions](#key-conventions)
10. [Common Tasks](#common-tasks)
11. [Important Directories](#important-directories)
12. [Tips for AI Assistants](#tips-for-ai-assistants)

---

## Repository Overview

AG Grid is a fully-featured, highly customizable JavaScript Data Grid library. This is a **monorepo** managed with:

- **Package Manager:** Yarn 1.22.21+ (Yarn Workspaces)
- **Build Orchestration:** Nx 20.3.1
- **License:** MIT (community) + Commercial (enterprise)
- **Node Version:** ^20.11.1

### Two Main Products

1. **ag-grid-community**: Free MIT-licensed core features
2. **ag-grid-enterprise**: Commercial advanced features (charting, grouping, pivoting, etc.)

### Framework Support

- React (v16.8+ through v19.0+)
- Angular (v17+)
- Vue 3 (v3.5.0+)
- Vanilla JavaScript/TypeScript

---

## Project Structure

```
ag-grid/
├── packages/                          # Framework-specific packages
│   ├── ag-grid-community/             # Core grid library (~55K lines TS)
│   ├── ag-grid-enterprise/            # Enterprise features
│   ├── ag-grid-react/                 # React wrapper
│   ├── ag-grid-angular/               # Angular wrapper (v17)
│   └── ag-grid-vue3/                  # Vue 3 wrapper
├── community-modules/                 # Shared community assets
│   ├── styles/                        # CSS themes (Alpine, Balham, Material, Quartz)
│   └── locale/                        # i18n localization files
├── documentation/                     # Documentation site (Astro-based)
│   ├── ag-grid-docs/                  # Main docs site
│   └── update-algolia-indices/        # Search indexing
├── testing/                           # Test suites
│   ├── behavioural/                   # Vitest + React Testing Library
│   ├── module-size/                   # Bundle size tests
│   └── module-size-angular/           # Angular size tests
├── scripts/                           # Build & deployment scripts
├── plugins/                           # Nx plugins for codegen
│   ├── ag-grid-generate-code-reference-files/
│   ├── ag-grid-generate-example-files/
│   └── ag-grid-task-autogen/
├── external/                          # External subrepo utilities
│   ├── ag-shared/                     # Shared utilities
│   └── ag-website-shared/             # Website utilities
├── patches/                           # npm patch-package patches
├── .github/workflows/                 # CI/CD (GitHub Actions)
└── nx.json                            # Nx workspace configuration
```

### Workspace Packages (17 total)

See `package.json` workspaces for the complete list. Key packages:

- `ag-grid-community` - Core grid
- `ag-grid-enterprise` - Enterprise features
- `ag-grid-react`, `ag-grid-angular`, `ag-grid-vue3` - Framework wrappers
- `ag-grid-docs` - Documentation site
- `behavioural` - Behavioral tests

---

## Tech Stack

### Core Languages

- **TypeScript 5.2.2** (strict mode enabled)
  - Target: ES2020
  - Strict null checks, no implicit any
  - Module: CommonJS + ESM dual output
  - Decorators enabled (for Angular)

### Build Tools

- **Nx 20.3.1** - Monorepo orchestration with build caching
- **ESBuild 0.19.2** - Primary bundler (ESM/CommonJS)
- **Webpack 5** - Legacy UMD builds
- **Vite 5** - Vue 3 development
- **Gulp** - CSS compilation (via scripts/build-css.ts)

### Bundling Outputs

Projects are built in multiple formats for maximum compatibility:

- **ESM** (`.mjs`) - Modern JavaScript modules
- **CommonJS** (`.cjs.js`) - Node.js compatibility
- **UMD** (`.js` + `.min.js`) - Browser global variables
- **TypeScript Declarations** (`.d.ts`) - Type definitions

### Testing Frameworks

- **Jest 29.7.0** - Primary unit testing (per-package configs)
- **Vitest 2.0.5** - Modern testing (behavioural tests)
- **Cypress 5.6.0** - E2E and component testing (React)
- **@testing-library/react** - React component testing
- **@testing-library/dom** - DOM testing utilities

### Styling

- **SCSS** - Source stylesheets
- **PostCSS** with plugins:
  - autoprefixer (browser compatibility)
  - cssnano (minification)
  - postcss-import (file combining)
  - postcss-rtlcss (RTL language support)
  - postcss-url (asset handling)

### Code Quality Tools

- **ESLint 9** (flat config format) - Linting
- **Prettier 3.2.5** - Code formatting
- **Stylelint 16** - CSS linting with strict specificity rules

### Documentation

- **Astro** - Static site generator for docs
- **Algolia** - Search indexing

---

## Development Setup

### Prerequisites

```bash
# Required versions
node --version  # Should be 20.11.1 or higher
yarn --version  # Should be 1.22.21 or higher
```

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/ag-grid/ag-grid.git
cd ag-grid

# Install dependencies (uses custom registry)
yarn bootstrap
# OR standard install:
yarn install

# Note: postinstall automatically runs:
# 1. patch-package (applies patches from /patches)
# 2. build-generators (builds Nx plugins)
# 3. CSS build
```

### Environment Variables

The project uses these environment variables:

```bash
NX_REJECT_UNKNOWN_LOCAL_CACHE=0
NX_NO_CLOUD=true
SHARP_IGNORE_GLOBAL_LIBVIPS=true
YARN_REGISTRY="http://52.50.158.57:4873"  # Internal registry (optional)
```

---

## Build System

### Nx Configuration

The build system uses **Nx** for:

- **Task orchestration** - Running builds, tests, lints in parallel
- **Computation caching** - Caching build outputs locally
- **Affected command** - Only building/testing changed packages
- **Named inputs** - Tracking dependencies for cache invalidation

Key Nx concepts:

```bash
# Build only affected packages
nx affected -t build

# Build specific package
nx build ag-grid-community

# Build all packages
nx run-many -t build --all

# Clear cache
nx reset
```

### Build Targets (from nx.json)

- **build** - Main build (depends on `^build`)
- **build:types** - TypeScript declarations
- **build:package** - Package build
- **build:umd** - UMD bundles (depends on build:package)
- **build:styles** - CSS compilation
- **test** - Run tests
- **lint** - Run ESLint
- **pack** - Create npm package tarball

### CSS Build System

CSS is built via a custom script:

```bash
# Build CSS for all packages
yarn build:css

# Build CSS with debug output
yarn build:css-debug

# Build CSS for specific package
yarn build:css --package ag-grid-community
```

**CSS Build Process:**

1. Source SCSS files in `community-modules/styles/`
2. PostCSS processing (imports, RTL, autoprefixer, minification)
3. Output to `packages/*/styles/` directories
4. Both normal and minified versions (`.css` + `.min.css`)

### Themes

Four themes, each with light/dark modes:

- **Quartz** (modern, default)
- **Alpine** (compact)
- **Balham** (classic)
- **Material** (Material Design)

---

## Testing

### Test File Patterns

```
**/*.spec.ts      # Jest/Vitest unit tests
**/*.test.ts      # Jest/Vitest unit tests
**/cypress/**     # Cypress E2E tests
**/__tests__/**   # Test directories
```

### Running Tests

```bash
# Run tests for affected packages
nx affected -t test

# Run tests for specific package
nx test ag-grid-community

# Run behavioural tests (Vitest)
nx test behavioural

# Run tests in CI mode with coverage
nx test ag-grid-community --configuration=ci
```

### Test Configuration

- **Jest preset:** `{workspaceRoot}/jest.preset.js`
- **Vitest config:** `vitest.workspace.ts`
- **Cypress config:** Per-package `cypress.json`

### Test Environment

- **Jest:** JSDOM environment for DOM testing
- **Vitest:** Browser-like environment with happy-dom
- **Coverage:** Collected via Jest's built-in coverage

---

## Code Quality & Standards

### TypeScript Standards

**tsconfig.base.json settings:**

- Strict mode enabled
- ES2020 target
- CommonJS module output
- Strict null checks
- No implicit any
- No implicit this
- Source maps enabled
- Import helpers from tslib

**Path Aliases:**

```typescript
"ag-grid-community" -> "packages/ag-grid-community/src/main.ts"
"ag-grid-enterprise" -> "packages/ag-grid-enterprise/src/main.ts"
```

### ESLint Rules (eslint.config.mjs)

**Key Rules:**

- `@typescript-eslint/consistent-type-imports: error` - Separate type imports
- `@typescript-eslint/no-explicit-any: off` - any is allowed
- `@typescript-eslint/no-this-alias: off` - this aliasing allowed
- `@typescript-eslint/no-unused-vars: error` - Except `_` prefixed vars
- `import-x/consistent-type-specifier-style: error` - Consistent import syntax
- `no-undef: warn` - Warn on undefined variables
- `no-undef: off` - Disabled in test files (Cypress globals)

**Ignored Patterns:**

- `node_modules/`
- `dist/`
- `.astro/`
- `**/env.d.ts`

### Prettier Configuration

**.prettierrc settings:**

- Tab width: **4 spaces** (2 for JSON/config files)
- Print width: **120 characters**
- Single quotes: **true**
- Trailing commas: **ES5 compatible**
- **Import order:** ag-grid packages first, then local imports
- Import sorting enabled
- Plugins: `@trivago/prettier-plugin-sort-imports`, `prettier-plugin-astro`

**Format checking:**

```bash
# Check formatting
nx format:check

# Fix formatting
nx format:write
```

### Stylelint Rules (.stylelintrc.js)

**Critical CSS Rule: Specificity Limit**

- **Max specificity: 0,1,0** (one class selector maximum)
- Goal: All CSS rules use single class selector (e.g., `.ag-header`)
- For parent-child relationships: Use `:where(.ag-parent) .ag-child` to reduce specificity
- State selectors allowed: `:hover`, `:focus`, `.ag-disabled`, `.ag-selected`, etc.

**Why?** This ensures themes can easily override styles without specificity wars.

**Disallowed:**

- `[class^='ag-']` selectors (unless absolutely necessary and scoped)
- Reason: Customer apps may have `ag-` prefixed classes

**CSS Naming Convention:**

- All AG Grid classes: `.ag-*` prefix
- State modifiers: `.ag-disabled`, `.ag-selected`, `.ag-checked`, etc.

### Running Linters

```bash
# Lint all code
nx lint

# Lint affected packages
nx affected -t lint

# Check CSS
stylelint "**/*.css"
```

---

## Development Workflows

### CI/CD Pipeline (GitHub Actions)

**File:** `.github/workflows/github-actions.yml`

**Triggers:**

- Push to specific branches
- Pull requests
- Manual workflow dispatch

**Jobs:**

1. **build_lint** - Build all packages, run linting, format checking
2. **test matrix** - Dynamically sharded parallel test execution
3. **E2E tests** - (Currently commented out)

**Key Features:**

- Shallow git checkout (fetch-depth: 1)
- Nx caching enabled (local cache only, NX_NO_CLOUD=true)
- Affected commands based on git diff
- Parallel test sharding via `scripts/test/calculate-shards.js`
- Custom setup action: `.github/actions/setup-nx`

### Standard Workflow

```bash
# 1. Pull latest changes
git pull origin latest

# 2. Create feature branch
git checkout -b feature/my-feature

# 3. Install dependencies (if package.json changed)
yarn install

# 4. Make changes...

# 5. Run affected tests
nx affected -t test

# 6. Run affected builds
nx affected -t build

# 7. Check formatting
nx format:check

# 8. Run linter
nx affected -t lint

# 9. Commit changes
git add .
git commit -m "feat: add my feature"

# 10. Push changes
git push origin feature/my-feature
```

### Nx Affected Commands

Nx tracks changes and only runs tasks on affected projects:

```bash
# See affected projects
nx affected:graph

# Build affected
nx affected -t build

# Test affected
nx affected -t test --base=latest

# Lint affected
nx affected -t lint

# Everything affected
nx affected -t build test lint
```

**Base Branch:** The affected comparison uses `latest` as the default base (see `nx.json`).

---

## Key Conventions

### Module Structure (ag-grid-community)

The core community package is organized by feature:

```
src/
├── alignedGrids/          # Aligned grids feature
├── api/                   # Public API
├── clientSideRowModel/    # Client-side row model
├── columnAutosize/        # Column auto-sizing
├── columnMove/            # Column moving
├── columnResize/          # Column resizing
├── columns/               # Column management
├── components/            # UI components
├── csvExport/             # CSV export
├── dragAndDrop/           # Drag & drop
├── edit/                  # Cell editing
├── entities/              # Data entities
├── filter/                # Filtering
├── gridApi/               # Grid API
├── headerRendering/       # Header rendering
├── rendering/             # Cell rendering
├── rowNodes/              # Row node management
├── selection/             # Row/cell selection
├── sortAndFilter/         # Sort & filter
├── styling/               # Styling/theming
├── undoRedo/              # Undo/redo
├── utils/                 # Utilities
├── validation/            # Validation
├── widgets/               # UI widgets
├── main.ts               # Main entry point
└── events.ts             # Event definitions (~55K lines)
```

### File Naming

- **TypeScript sources:** camelCase (e.g., `gridApi.ts`, `columnController.ts`)
- **Test files:** `*.spec.ts` or `*.test.ts`
- **Component files:** PascalCase for classes, camelCase for files
- **CSS files:** kebab-case (e.g., `ag-theme-alpine.css`)

### Import Conventions

**Import Order (enforced by Prettier):**

1. ag-grid packages (e.g., `ag-grid-community`)
2. Third-party packages
3. Local relative imports

**Type Imports:**

Always use separate type imports:

```typescript
// Correct
import type { GridOptions } from 'ag-grid-community';
import { createGrid } from 'ag-grid-community';

// Incorrect (ESLint error)
import { GridOptions, createGrid } from 'ag-grid-community';
```

### Git Commit Messages

Follow conventional commits format (inferred from recent commits):

```
<type>: <subject>

Types:
- feat: New feature
- fix: Bug fix
- docs: Documentation
- refactor: Code refactoring
- test: Test changes
- chore: Maintenance
- AG-XXXX: Jira ticket reference

Examples:
- "feat: add dark mode support"
- "fix: resolve column resize bug"
- "AG-14237: Improve framework buttons placement"
```

### Package Exports

Packages use modern `exports` field in package.json:

```json
{
  "exports": {
    ".": {
      "import": "./dist/package/main.esm.mjs",
      "types": "./dist/types/src/main.d.ts",
      "require": "./dist/package/main.cjs.js",
      "default": "./dist/package/main.cjs.js"
    },
    "./styles/ag-theme-quartz.css": "./styles/ag-theme-quartz.css"
  }
}
```

This ensures:

- ESM imports get `.mjs` files
- CommonJS requires get `.cjs.js` files
- TypeScript gets proper type definitions
- CSS can be imported directly

---

## Common Tasks

### Adding a New Feature

1. Identify target package (community vs enterprise)
2. Create feature directory in `src/`
3. Implement feature with tests
4. Export public API in `main.ts`
5. Update TypeScript types
6. Add tests (`*.spec.ts`)
7. Update documentation (if user-facing)

### Modifying Styles/Themes

1. Edit source SCSS in `community-modules/styles/`
2. Run `yarn build:css` or `yarn build:css-debug`
3. Test changes in all four themes
4. Verify RTL support if applicable
5. Check CSS specificity (max 0,1,0)
6. Run Stylelint

### Updating Dependencies

```bash
# Update a dependency
yarn workspace ag-grid-community add some-package@latest

# Update all dependencies (careful!)
yarn upgrade-interactive

# Apply patches after updating
yarn patch-package
```

**Note:** Patches in `/patches` directory are auto-applied on install.

### Creating a New Package

1. Create directory in `packages/` or appropriate location
2. Add to `package.json` workspaces array
3. Create `package.json` with name, version, dependencies
4. Create `project.json` for Nx targets
5. Add to `tsconfig.base.json` paths (if needed)
6. Run `yarn install` to link workspace

### Debugging Build Issues

```bash
# Clear all caches
nx reset
rm -rf node_modules
yarn install

# Verbose build
nx build ag-grid-community --verbose

# Skip cache
nx build ag-grid-community --skip-nx-cache

# Build with dependencies
nx build ag-grid-community --with-deps
```

### Running Examples/Documentation Locally

```bash
# Start docs development server
nx serve ag-grid-docs

# Build docs
nx build ag-grid-docs
```

---

## Important Directories

### `/packages`

Main framework-specific packages. Each has:

- `src/` - TypeScript source code
- `dist/` - Build output (gitignored)
- `package.json` - Package metadata
- `project.json` - Nx build configuration
- `tsconfig.json` - TypeScript config
- `jest.config.ts` - Jest config (if tests)

### `/community-modules`

Shared community assets:

- `styles/` - Source SCSS for all themes
- `locale/` - i18n translations

### `/scripts`

Build and deployment automation:

- `build-css.ts` - CSS compilation script
- `calculate-next-version.js` - Versioning
- `test/calculate-shards.js` - Test sharding for CI
- `deployments/` - Deployment scripts
- `package/` - Packaging scripts

### `/plugins`

Nx plugins for code generation:

- `ag-grid-generate-code-reference-files/` - Generate code references for docs
- `ag-grid-generate-example-files/` - Generate example files
- `ag-grid-task-autogen/` - Auto-generate Nx tasks

### `/testing`

Test suites:

- `behavioural/` - Behavioral tests (Vitest + React Testing Library)
- `module-size/` - Bundle size tests
- `module-size-angular/` - Angular bundle size tests

### `/external`

External shared utilities (subrepo):

- `ag-shared/` - Shared utilities across projects
- `ag-website-shared/` - Website-specific utilities

### `/documentation`

Documentation site:

- `ag-grid-docs/` - Astro-based documentation site
- `update-algolia-indices/` - Search indexing tool

---

## Tips for AI Assistants

### Understanding the Codebase

1. **This is a monorepo** - Changes often span multiple packages
2. **Nx manages everything** - Use Nx commands, not direct npm scripts
3. **Build order matters** - Nx handles dependencies via `^build` syntax
4. **Strict TypeScript** - No implicit any, strict null checks enforced
5. **Multiple output formats** - Code is bundled as ESM, CommonJS, and UMD

### Making Changes

**DO:**

- Use `nx affected` commands to test/build only changed code
- Follow existing file/folder structure patterns
- Add tests for new features (`*.spec.ts`)
- Check TypeScript types compile (`nx build:types`)
- Verify CSS specificity stays at 0,1,0 for themes
- Use consistent import order (ag-grid packages first)
- Run formatters before committing (`nx format:write`)
- Reference Jira tickets in commits when applicable

**DON'T:**

- Don't use `npm` commands (use `yarn`)
- Don't increase CSS specificity above 0,1,0 without good reason
- Don't use `[class^='ag-']` selectors unless scoped
- Don't commit without running linters
- Don't modify generated files in `dist/` directories
- Don't skip the type import separation rule
- Don't use `any` excessively (even though allowed)

### Common Gotchas

1. **Postinstall runs generators** - `yarn install` rebuilds Nx plugins and CSS
2. **CSS is generated** - Don't edit CSS in `packages/*/styles/`, edit SCSS in `community-modules/styles/`
3. **Nx cache can be stale** - Run `nx reset` if builds seem wrong
4. **Tests can run sharded** - CI uses dynamic sharding for parallel execution
5. **Some dependencies are nohoisted** - Vue packages can't be hoisted (see `package.json`)
6. **Internal registry** - Team uses internal npm registry (http://52.50.158.57:4873)
7. **Shallow checkout in CI** - Only 1 commit fetched, affects git-based tools

### Code Review Checklist

Before suggesting code changes, verify:

- [ ] TypeScript compiles without errors
- [ ] Tests pass (`nx affected -t test`)
- [ ] Linting passes (`nx affected -t lint`)
- [ ] Formatting is correct (`nx format:check`)
- [ ] CSS specificity rules followed (if CSS changed)
- [ ] Import order is correct (ag-grid first, then relative)
- [ ] Type imports are separated
- [ ] No console.log or debugger statements
- [ ] Documentation updated (if public API changed)
- [ ] Bundle size impact considered (for new features)

### Finding Code

**Use these patterns to locate code:**

```bash
# Find all files related to a feature
nx affected:graph

# Find TypeScript interfaces/types
grep -r "interface ColumnDef" packages/ag-grid-community/src/

# Find where a class is used
nx graph

# Find test files
find . -name "*.spec.ts" | grep -i "column"

# Find CSS rules
grep -r ".ag-header" community-modules/styles/
```

### Performance Considerations

- **Nx caching** - First build is slow, subsequent builds are cached
- **Parallel builds** - Nx runs builds in parallel when possible
- **Affected only** - Use `affected` to minimize work
- **Module size tests** - Check bundle size impact in `testing/module-size/`

### Documentation

- **User docs:** `documentation/ag-grid-docs/`
- **API reference:** Auto-generated from TypeScript
- **Examples:** Auto-generated via Nx plugin
- **Search:** Algolia index updated via `update-algolia-indices/`

### Getting Help

When stuck:

1. Check `nx.json` for task configurations
2. Check `project.json` in specific package
3. Look at recent commits for similar changes
4. Review CI workflow (`.github/workflows/github-actions.yml`)
5. Check Nx documentation: https://nx.dev
6. Check AG Grid docs: https://ag-grid.com/documentation

---

## Quick Reference

### Essential Commands

```bash
# Install
yarn install

# Build all
nx run-many -t build --all

# Build affected
nx affected -t build

# Test
nx affected -t test

# Lint
nx affected -t lint

# Format
nx format:write

# Clear cache
nx reset

# CSS
yarn build:css

# See what's affected
nx affected:graph
```

### File Locations

```
Main source:           packages/ag-grid-community/src/
Enterprise source:     packages/ag-grid-enterprise/src/
React wrapper:         packages/ag-grid-react/src/
Angular wrapper:       packages/ag-grid-angular/projects/ag-grid-angular/src/
Vue wrapper:           packages/ag-grid-vue3/src/
Styles source:         community-modules/styles/
Styles output:         packages/*/styles/
Tests:                 **/*.spec.ts, **/*.test.ts
Docs:                  documentation/ag-grid-docs/
CI/CD:                 .github/workflows/
Scripts:               scripts/
Nx config:             nx.json
TS config:             tsconfig.base.json
ESLint:                eslint.config.mjs
Prettier:              .prettierrc
Stylelint:             .stylelintrc.js
```

### Key Packages

```json
{
  "ag-grid-community": "Core grid (MIT)",
  "ag-grid-enterprise": "Advanced features (Commercial)",
  "ag-grid-react": "React integration",
  "ag-grid-angular": "Angular integration",
  "ag-grid-vue3": "Vue 3 integration",
  "ag-grid-docs": "Documentation site"
}
```

---

## Conclusion

AG Grid is a sophisticated, production-grade data grid library with:

- **Enterprise-level architecture** - Modular, testable, maintainable
- **Multi-framework support** - React, Angular, Vue, Vanilla JS
- **Comprehensive tooling** - Nx, TypeScript, modern build tools
- **Strict quality standards** - Linting, formatting, testing, CSS specificity
- **Professional workflow** - CI/CD, automated testing, code generation

When making changes, always consider:

1. Which packages are affected
2. Whether changes need tests
3. CSS specificity implications
4. Bundle size impact
5. Framework compatibility
6. Documentation updates

This guide should help AI assistants navigate the codebase efficiently and make high-quality contributions that align with the project's standards and conventions.

---

**For questions or updates to this guide, please modify this file and submit a PR.**
