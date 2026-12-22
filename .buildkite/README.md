# Buildkite CI

This pipeline runs the project's standard checks on every pull request and push.
All steps run on a Buildkite-hosted Linux agent (`linux-small` queue) using the
Node.js toolchain that ships with the hosted agent image.

| Step | Command | What it checks |
| --- | --- | --- |
| Lint | `npm run lint` | ESLint (airbnb + typescript-eslint + prettier) over `.js,.cjs,.ts,.tsx` |
| Type check | `npm run typecheck` | `tsc --noEmit` |
| Tests | `npx vitest run` | Vitest unit tests (single run, not watch mode) |
| Build | `npm run build` | `tsc && vite build` production build |

Each step installs dependencies with `npm ci` against the committed
`package-lock.json`, so builds are reproducible. No credentials or secrets are
required for any step.
