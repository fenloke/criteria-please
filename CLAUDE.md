# CLAUDE.md: Criteria Please

## What this project does

**Criteria Please** is a static web tool that generates **accessibility acceptance criteria** for UI components.
The user picks a component type (modal, accordion, tabs, combobox, date picker, ...) and gets:

- the applicable WCAG 2.2 success criteria
- the expected keyboard interaction
- focus management rules
- a testable checklist, exportable as Markdown or as ticket text

**Problem it solves:** tickets say "must be accessible" and nobody knows what that means in
practice. This turns a component type into concrete, testable criteria a developer can build
against and a tester can verify.

**Audience:** developers, designers, testers and product owners who write or pick up tickets.

**Scope for v1:** 6-8 component types. Out of scope: auditing live sites, user accounts,
backend, saving data on a server, automated testing of other people's pages.

## Tech stack and why

- **TypeScript (strict) + Vite + React.** Fast setup, typed data model, builds to plain static files.
- **Vitest + Testing Library** for tests.
- **ESLint + Prettier** for linting and formatting.
- **axe-core and eslint-plugin-jsx-a11y** in CI. An accessibility tool must not fail accessibility checks.
- **GitHub Pages via GitHub Actions** for deployment. Static hosting means no server to run or pay for.
- **No backend and no database.** Everything runs in the browser.

## Code conventions

- Format with Prettier (default settings). Lint with ESLint; fix warnings, do not silence them.
- TypeScript `strict` on. Explicit types on all exported functions. No `any`.
- Naming: `camelCase` for functions and variables, `PascalCase` for components and types,
  `kebab-case` for file names.
- Short doc comment on every exported function. If a function needs a comment to explain
  what it does, split it.

## Architecture principles

- **Content is data, not code.** Criteria per component live in typed data files
  (`src/data/components/`). UI components never hardcode WCAG text.
- **Generation is pure.** `generateCriteria(component, options)` takes data and returns data.
  No DOM, no I/O, no side effects. Formatting (`toMarkdown`, `toTicket`) is a separate pure layer.
- **All I/O in `src/io/`.** Clipboard, file download and URL handling live there. `src/core/` never touches the browser.
- **Explicit error handling.** Never swallow errors. Show the user a clear message when something fails.
- **Tests alongside implementation,** not after.
- **Thin UI.** React components render data and call pure functions. No business logic in components.
- **No global mutable state.**
- **One job per function.** Small, named, typed. No `any`.
- **Every criterion is traceable.** It references its WCAG success criterion number and level, and
  links to the W3C source. Keyboard rules reference the matching WAI-ARIA Authoring Practices pattern.
- **The tool itself meets WCAG 2.2 AA:** semantic HTML, full keyboard operation, visible focus,
  sufficient contrast. A failing axe check fails the build.

## Content accuracy

- Never invent success criteria, numbers or levels. Check against the W3C WCAG 2.2 spec and the
  WAI-ARIA Authoring Practices Guide.
- Paraphrase W3C text and link to it. Do not paste it verbatim.
- If unsure, write `TODO(verify)` in the data file. Do not guess.

## Do NOT

- Add dependencies without asking first.
- Change framework, build tool, test runner or hosting.
- Add a backend, database, accounts, analytics or tracking.
- Delete or weaken tests, or disable axe or lint rules, to make a check pass.
- Rewrite whole files when a targeted edit will do.
- Change the CI or deploy workflow without asking.
- Commit directly to `main`. Work in feature branches and merge via pull request.
- Add features outside the v1 scope above.
- Invent WCAG criteria or quote W3C text from memory.

## Working agreement

- Small, focused commits with clear messages.
- Run tests and lint before saying something is done.
- When a requirement is ambiguous, ask instead of assuming.
- Explain what changed and why in a few sentences.

## Project structure (planned)

```
/
├── CLAUDE.md
├── src/
│   ├── data/components/   # criteria per component, typed data
│   ├── core/              # pure logic: generateCriteria, formatters
│   ├── io/                # clipboard, download
│   ├── ui/                # React components
│   └── main.tsx
├── tests/
├── .github/workflows/     # CI and Pages deploy
├── package.json
└── README.md
```

## Setup, run, test (once scaffolded)

```
npm install
npm run dev        # dev server
npm test           # tests
npm run lint       # ESLint + a11y lint
npm run build      # production build
```
