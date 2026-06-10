# AGENTS.md

Guidance for AI agents working in this repository.

## Repository status

This repository (`luisprimecore/main`) currently contains only a placeholder `README.md`. There is no application source code, package manifests, Docker configuration, CI workflows, or test suites yet.

## Cursor Cloud specific instructions

### Services

No services are defined. There is nothing to start for local development until application code is added.

### Lint / test / build

No lint, test, or build commands exist yet. When a stack is added (for example Node, Python, or Docker), document the standard commands here and keep the VM update script limited to dependency refresh only.

### VM update script

The update script is a no-op (`true`) until dependency manifests exist (for example `package.json`, `requirements.txt`, or `pyproject.toml`).

### Available tooling on the VM

The Cloud Agent VM includes Node.js (via nvm) and Python 3.12. Use the package manager and runtime that match whatever is added to this repository.

### Git

- Default branch: `main`
- Remote: `origin` → `https://github.com/luisprimecore/main`
