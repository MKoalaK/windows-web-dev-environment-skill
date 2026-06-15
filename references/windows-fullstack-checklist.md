# Windows Full-Stack Web Development Checklist

## Baseline Audit

Run in PowerShell:

```powershell
Get-Command git,node,npm,pnpm,nvm,gh,python,py,docker,docker-compose,ssh,scp,code -ErrorAction SilentlyContinue | Select-Object Name,Source
Get-ExecutionPolicy -List
git config --global --get user.name
git config --global --get user.email
git config --global --get init.defaultBranch
```

Check common installed applications:

```powershell
Get-ChildItem 'C:\Program Files','C:\Program Files (x86)',"$env:LOCALAPPDATA\Programs" -Directory -ErrorAction SilentlyContinue |
  Where-Object { $_.Name -match 'Docker|DBeaver|GitHub CLI|Git|nodejs|Microsoft VS Code' } |
  Select-Object FullName
```

## Git

Install Git for Windows, then configure:

```powershell
git config --global user.name "YOUR_NAME"
git config --global user.email "YOUR_EMAIL"
git config --global init.defaultBranch main
```

Verify:

```powershell
git --version
git config --global --get user.name
git config --global --get user.email
git config --global --get init.defaultBranch
```

## SSH Key

Generate an Ed25519 key:

```powershell
ssh-keygen -t ed25519 -C "YOUR_EMAIL" -f "$env:USERPROFILE\.ssh\id_ed25519"
```

Copy the public key:

```powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub"
```

Add it to GitHub: Settings -> SSH and GPG keys -> New SSH key.

Verify:

```powershell
ssh -T git@github.com
```

Expected success text includes:

```text
You've successfully authenticated, but GitHub does not provide shell access.
```

## PowerShell Script Policy

Allow local npm/pnpm PowerShell shims:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
Get-ExecutionPolicy -List
```

Expected:

```text
CurrentUser    RemoteSigned
```

## nvm-windows and Node.js LTS

Use nvm-windows for Windows Node version management.

Recommended sequence:

1. Install nvm-windows from the official GitHub release.
2. If prompted to manage existing Node.js, choose yes.
3. Restart PowerShell.
4. Install current LTS.

Commands:

```powershell
nvm version
nvm install 24.16.0
nvm use 24.16.0
node -v
npm -v
```

Install pnpm for the active Node version:

```powershell
npm config set registry https://registry.npmmirror.com
npm install -g pnpm
pnpm -v
```

If PowerShell blocks npm or pnpm, use:

```powershell
npm.cmd -v
pnpm.cmd -v
```

Then fix policy with `Set-ExecutionPolicy`.

## WSL2 and Ubuntu

Install from Administrator PowerShell:

```powershell
wsl --install
```

If download fails:

```powershell
wsl --install --web-download
wsl --install -d Ubuntu --web-download
```

After reboot, open Ubuntu and create a Linux user.

Verify:

```powershell
wsl --status
wsl -l -v
```

Expected Ubuntu version should be `2`.

## Docker Desktop

Install Docker Desktop for Windows AMD64 on normal Intel/AMD x64 PCs.

During setup:

- Use WSL2 backend.
- Open Docker Desktop -> Settings -> Resources -> WSL Integration.
- Enable default WSL distro integration.
- Enable Ubuntu integration.

Verify:

```powershell
docker --version
docker compose version
docker info
docker run --rm hello-world
```

## PostgreSQL and Redis via Docker Compose

Create `docker-compose.yml`:

```yaml
name: local-dev-db

services:
  postgres:
    image: postgres:16-alpine
    container_name: local-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: app_dev
      POSTGRES_USER: app_user
      POSTGRES_PASSWORD: app_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app_user -d app_dev"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: local-redis
    restart: unless-stopped
    command: ["redis-server", "--appendonly", "yes"]
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
  redis_data:
```

Start:

```powershell
docker compose up -d
```

Verify:

```powershell
docker compose ps
docker exec local-postgres pg_isready -U app_user -d app_dev
docker exec local-postgres psql -U app_user -d app_dev -c "select current_database(), current_user, version();"
docker exec local-redis redis-cli ping
```

## DBeaver

Install DBeaver Community.

PostgreSQL connection:

```text
Host: 127.0.0.1
Port: 5432
Database: app_dev
Username: app_user
Password: app_password
```

Download the PostgreSQL JDBC driver when prompted.

## GitHub CLI

Install GitHub CLI from the official GitHub release MSI.

Verify:

```powershell
gh --version
gh auth status
```

Login:

```powershell
gh auth login
```

Use GitHub.com, HTTPS or SSH as appropriate, and complete browser authentication.

## Optional Enhancements

Install these only when the selected stack needs them:

- Visual Studio Build Tools: native npm modules requiring `cl` or `msbuild`
- Java JDK + Maven/Gradle: Spring Boot
- Go: Go backend services
- Rust: Rust backend or native tooling
- PHP + Composer: Laravel/PHP projects
- Chrome: manual browser testing preference; Edge is usually enough

## Cloud Deployment Prerequisites

For production deployment, prepare separately:

- Cloud server, usually Ubuntu LTS
- Domain and DNS
- SSH access and deploy key
- Docker and Docker Compose on server
- Nginx or Caddy
- HTTPS certificates
- Firewall allowing only required ports
- Environment variable strategy
- Database backup and restore strategy
- CI/CD, often GitHub Actions + SSH
