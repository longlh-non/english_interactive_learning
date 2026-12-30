# English Interactive Learning

A frontend-only React web app for learning English interactively. There is no
backend. Built with Vite, React, TypeScript, Vitest and Testing Library, and
linted with oxlint.

## Setup

Needs Node.js 20.19 or later. In a fresh checkout run `npm ci`. There are no env
files to copy.

Vitest stays on 4.x and jsdom on 27.x because later majors need Node 22.

## Commands

- Dev server: `npm run dev -- --port <port> --strictPort`
- Lint: `npm run lint`
- Typecheck: `npm run typecheck`
- Tests: `npm test` (one file: `npm test -- src/App.test.tsx`)
- Build, including the typecheck: `npm run build`

`factory/checks.sh` runs `npm ci`, then lint, tests and build.

## Conventions

- `src/main.tsx` mounts `src/App.tsx`. Put shared components in
  `src/components/` and each larger feature in `src/features/<name>/`; create
  the folders when they are first needed.
- Tests sit next to the code as `<name>.test.tsx`. Query by role and visible text.
- Styling is plain CSS. Use the design tokens in `src/index.css`; add a token
  there rather than hard-coding a repeated value.
- Relative imports include the file extension, e.g. `./App.tsx`.
- Add a dependency only when the feature needs it.

## Software factory

`/factory run` builds every open GitHub issue labeled `factory` through
intake → spec → build → gate → review → approve, one PR per issue. State is in
`factory/jobs/` (gitignored); `factory/bin/job` is its only writer. Checks:
`factory/checks.sh`. Dashboard: `cd factory && python3 -m http.server`, then
open http://localhost:8000/dashboard.html.

Each job works in its own git worktree, a full checkout of the repo at
`.worktrees/<job-id>` (gitignored). A tool run from the repo root that doesn't
read `.gitignore` sees those copies too; exclude `.worktrees/` in its config.
