---
name: quality-gate
description: Run formatting, static analysis, tests and dependency checks before saying code is done. Use at the end of every code change and when setting up a new project.
---

# Quality gate

Do not say the work is done until the project's checks have run. Report each as passed, failed or not run.

## Run
1. Format check
2. Compile and static analysis
3. Tests
4. Lint and type check for the frontend
5. `hadolint Dockerfile` and `docker compose config -q`

Maven: `mvn -B verify`. Frontend: `npx tsc --noEmit`, `npx eslint .`, `npm test`.

## Set up if missing (ask before adding tools)
See [references/tooling.md](references/tooling.md). Do not silence a warning without stating why.
