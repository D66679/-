# CI discovery and safe-guard workflow

What this is

- A conservative, non-invasive GitHub Actions workflow: `.github/workflows/ci-discovery.yml`.
- It runs on PRs and only detects common build files (package.json, pyproject.toml, requirements.txt, go.mod, Cargo.toml, pom.xml, etc.) and prints suggested verification commands.

Why this is safe

- The workflow performs no dependency installs and does not run tests or builds. It only inspects the repository tree and prints suggestions. That avoids adding side-effects or introducing failures.

Assumptions made

- We do not know the project's language or CI system. This file is a lightweight helper until `docs/dev-setup.md` is filled by maintainers.

How maintainers should proceed

1. Fill `docs/dev-setup.md` with: main language/runtime, local & CI build commands, test commands, environment variables, and external services.
2. Replace or extend `.github/workflows/ci-discovery.yml` with a project-specific workflow that installs dependencies and runs the real build/test steps.

Rollback and removal

- To remove this discovery workflow, delete the file `.github/workflows/ci-discovery.yml` and close any open PRs that depend on it. The change is small and safe to revert.

Next steps for agents

- After maintainers fill `docs/dev-setup.md`, an agent may propose a follow-up PR that adds a full CI workflow (install -> lint/test -> build) based on the exact commands provided.
