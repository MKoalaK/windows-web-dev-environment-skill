---
name: windows-web-dev-environment
description: Audit, install, and document a Windows full-stack web development environment for modern web projects. Use when the user wants to check whether a Windows machine can support complete Web development, set up tools such as Git, SSH, Node.js, nvm-windows, pnpm, WSL2, Docker Desktop, PostgreSQL, Redis, DBeaver, GitHub CLI, VS Code, or produce a reusable machine setup checklist for local development and cloud-deployable projects.
---

# Windows Web Dev Environment

## Goal

Prepare or audit a Windows machine for complete Web development: frontend, backend, database, containers, Git/GitHub workflow, and cloud-server deployment readiness.

Default target stack:

- Node.js LTS with nvm-windows
- npm and pnpm
- Git with SSH authentication
- WSL2 + Ubuntu
- Docker Desktop with WSL integration
- PostgreSQL and Redis via Docker Compose
- DBeaver for database inspection
- GitHub CLI
- VS Code and a modern browser

Read `references/windows-fullstack-checklist.md` when the user asks for exact commands, install order, verification commands, or a reusable setup document.

## Audit First

Before installing anything, check what is already present. Prefer read-only commands first:

```powershell
Get-Command git,node,npm,pnpm,nvm,gh,python,py,docker,ssh,scp,code -ErrorAction SilentlyContinue
Get-ExecutionPolicy -List
git config --global --get user.name
git config --global --get user.email
docker --version
docker compose version
```

If Docker is installed, verify the engine:

```powershell
docker info
docker run --rm hello-world
```

If PostgreSQL/Redis are expected, verify containers and health:

```powershell
docker compose ps
docker exec local-postgres pg_isready -U app_user -d app_dev
docker exec local-redis redis-cli ping
```

## Recommended Install Order

Use this order unless the user's machine already has later steps configured:

1. Git
2. Git username, email, and default branch
3. SSH key for GitHub/Gitee/cloud servers
4. GitHub SSH test
5. PowerShell execution policy: `RemoteSigned`
6. nvm-windows
7. Node.js current LTS, then npm/pnpm
8. WSL2 + Ubuntu
9. Docker Desktop with WSL2 backend and Ubuntu integration
10. PostgreSQL and Redis via Docker Compose
11. DBeaver or another database GUI
12. GitHub CLI
13. Optional: Visual Studio Build Tools, Chrome, Java, Go, Rust, PHP depending on stack

## Configuration Rules

- Prefer Node.js LTS for long-running projects. Keep non-LTS Node only for testing.
- Use nvm-windows to manage Node versions on Windows.
- Reinstall global npm tools, such as pnpm, after switching Node versions because nvm versions do not share global packages.
- Use Docker for local database services instead of native Windows database services unless the project specifically requires native installation.
- Keep database defaults obvious for local development, then require project-specific secrets for real projects.
- Use `npm.cmd` or `pnpm.cmd` only as a fallback when PowerShell still blocks `.ps1` shims.
- Verify each installation with an actual command before moving on.

## Standard Local Database

Use Docker Compose for local PostgreSQL and Redis:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: app_dev
      POSTGRES_USER: app_user
      POSTGRES_PASSWORD: app_password
    ports:
      - "5432:5432"
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
```

Connection defaults:

- PostgreSQL: `127.0.0.1:5432`, database `app_dev`, user `app_user`, password `app_password`
- Redis: `127.0.0.1:6379`, no password for local-only development

## Completion Criteria

Consider the machine ready for mainstream full-stack Web development when these pass:

```powershell
git --version
node -v
npm -v
pnpm -v
nvm list
docker info
docker compose version
gh --version
python --version
ssh -T git@github.com
```

And local services pass:

```powershell
docker run --rm hello-world
docker exec local-postgres pg_isready -U app_user -d app_dev
docker exec local-redis redis-cli ping
```

## Report Format

When reporting an audit, group results into:

- Ready
- Needs setup
- Optional enhancements
- Deployment-stage prerequisites

Call out practical blockers first, especially:

- Node not LTS
- npm/pnpm blocked by PowerShell policy
- Docker engine not running
- WSL installed but no Ubuntu distro
- Git configured but SSH missing
- GitHub CLI installed but not authenticated
- Databases installed but not reachable
