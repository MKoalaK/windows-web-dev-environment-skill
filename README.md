# Windows Web Dev Environment Skill

Codex Skill for auditing and setting up a Windows full-stack web development environment.

It covers a practical Windows setup for mainstream Web projects:

- Git and SSH keys
- GitHub CLI
- nvm-windows
- Node.js LTS
- npm and pnpm
- PowerShell script policy
- WSL2 and Ubuntu
- Docker Desktop with WSL integration
- PostgreSQL and Redis via Docker Compose
- DBeaver
- VS Code and browser checks
- Cloud deployment prerequisites

## Install

Copy this folder into your Codex skills directory:

```powershell
Copy-Item -Recurse .\windows-web-dev-environment-skill "$env:USERPROFILE\.codex\skills\windows-web-dev-environment"
```

If you clone the repository directly, use:

```powershell
git clone https://github.com/YOUR_USER/windows-web-dev-environment-skill.git "$env:USERPROFILE\.codex\skills\windows-web-dev-environment"
```

Restart Codex after installing the skill.

## Usage

Ask Codex:

```text
Use $windows-web-dev-environment to audit this Windows machine for full-stack Web development.
```

Or:

```text
Use $windows-web-dev-environment to configure a new Windows machine for Web development step by step.
```

## Contents

```text
SKILL.md
agents/openai.yaml
references/windows-fullstack-checklist.md
```

## Notes

The skill is designed for Windows machines and favors Docker-based local databases over native Windows database services.

It intentionally does not include personal credentials, SSH keys, tokens, or machine-specific secrets.
