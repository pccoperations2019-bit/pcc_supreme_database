---
name: supreme-prod-deploy
description: Review and locally smoke-test PRs, deploy merged PRs to SUPREME CBED production, or roll back a production release on 192.168.146.11. Trigger when asked to check/review/pull/smoke-test a PR, deploy/reflect a PR or main to prod, roll back a prod release, or log a production deployment with database changes.
---

Workflow for operating the **SUPREME CBED** CI/CD pipeline (`pccoperations2019-bit/pcc_supreme_database` -> `https://supremecbed.pcc.gov.ph`).

## Environment & Operating Rules

- **Repository**: `https://github.com/pccoperations2019-bit/pcc_supreme_database` (protected `main` is the single source of truth; direct server edits on `192.168.146.11` are overwritten on deploy).
- **Production server**: `192.168.146.11`, live folder `C:\laragon\www\supreme-cbed-poc`, backups root `C:\ProgramData\SUPREME-Backups\`, deploy workspace `C:\ProgramData\SUPREME-Deploy\`.
- **Self-hosted runner**: `supreme-prod` (labels `[self-hosted, windows, supreme-prod]`, service `actions.runner.pccoperations2019-bit-pcc_supreme_database.supreme-prod`, running as `NT AUTHORITY\SYSTEM`).
- **Runtimes on prod server**: PHP 8.4.27 (`C:\laragon\bin\php\php-8.4.27-nts-Win32-vs17-x64\php.exe`), Composer (`C:\ProgramData\ComposerSetup\bin\composer.phar`), pinned Node `v22.23.0` (`C:\ProgramData\SUPREME-Deploy\runtime\node-v22.23.0`), Chrome (`C:\Program Files\Google\Chrome\Application\chrome.exe`).
- **NSSM worker services**: `LaravelQueueListener`, `LaravelQueueListener2`, `StorageCleanupScheduler`.
- **GitHub accounts**:
  - `pccoperations2019-bit`: repository owner/admin.
  - `ajeonsu`: secondary maintainer and required reviewer on GitHub `production` environment.
  - `eyronarenas`: developer (Aaron Christian Arenas) who opens feature/fix PRs.
- **Branch protection on `main`**: requires 1 non-author approving review (`dismiss_stale_reviews: true`, `enforce_admins: true`) and all 6 checks passing: `build-and-test`, `lint (8.4)`, `rector`, `test-release-tools (windows-2022)`, `test-release-tools (ubuntu-24.04)`, `validate-context`.
- **Approval gate constraint**: do **not** run `gh pr review --approve` or `POST .../pending_deployments` from agent tool calls (pre-tool security policy hooks block automated approvals). Always hand the user a ready-to-paste local PowerShell block for approvals/merges/environment gates.
- **Windows PowerShell 5.1**: use `; if ($LASTEXITCODE -eq 0) { ... }` (never `&&` or `||`).
- **Git hygiene**: stage only intended task files; leave `.env`, `*.sql`, `aj/`, `package-lock.json` drift, and untracked `docs/plans/*.txt` out of commits.

---

## Branch 1: Review & Locally Smoke-Test a PR

Use when the user asks to check, pull, review, or smoke-test a PR (e.g., from `eyronarenas`).

1. **Inspect PR metadata, checks, and diff**:
   ```powershell
   gh pr view <PR> --json number,title,body,state,headRefName,baseRefName,author,commits,files,reviewDecision,mergeStateStatus,url
   gh pr checks <PR>
   gh pr diff <PR>
   ```
   Check specifically for:
   - Whether `database/migrations/` is touched (if yes: check `down()` reversibility, flag destructive ops like `dropColumn`/`renameColumn`/`dropIfExists`/`truncate`, and note `allow_migrations=true` will be required at deploy time).
   - Center Admin / role authorization scoping (backend controllers must enforce `$user->isCenterScoped()` / `$user->center_id` rather than trusting query params).
   - Form validation, payload compatibility, and related views/controllers across the codebase.
   - CI test summary in `build-and-test` (`gh run view <RUN_ID> --log | Select-String -Pattern "Tests:\s+\d+ passed|Duration:"`).

2. **Check out the PR branch locally**:
   ```powershell
   git fetch origin <headRefName>
   if ($LASTEXITCODE -eq 0) { git checkout -B <headRefName> origin/<headRefName> }
   ```

3. **Run local smoke verification & build assets**:
   - Run `npm run test:frontend; if ($LASTEXITCODE -eq 0) { npm run build }` so `public/build` reflects the PR for local browser testing.
   - Run targeted PHP syntax (`php -l`) or reflection/unit checks for changed PHP files.
   - Run relevant PHPUnit tests (`php artisan test --filter=<TestName>`) if local MySQL (`mysqld`) is running; if MySQL is stopped, state that clearly and remind the user to start Laragon (Apache/Nginx + MySQL) before browser testing.

4. **Completion criterion**: report (a) CI 6/6 status and exact test/assertion counts, (b) migration/dependency impact, (c) thorough code/logic audit with any non-blocking caveats, (d) local smoke-test checklist tailored to the PR, and (e) the Branch 2 ready-to-paste PowerShell block for once their smoke test passes.

---

## Branch 2: Deploy a PR to Production

Production deploys run via `.github/workflows/deploy-prod.yml` (`workflow_dispatch` on `refs/heads/main` only) -> `scripts/deploy/deploy.ps1 -BackupFirst`.

1. **Choose the non-author PR reviewer**:
   - PR authored by `eyronarenas`: `pccoperations2019-bit` approves & merges PR, `ajeonsu` approves the `production` gate.
   - PR authored by `pccoperations2019-bit`: `ajeonsu` approves PR, `pccoperations2019-bit` merges PR, `ajeonsu` approves the `production` gate.
   - PR authored by `ajeonsu`: `pccoperations2019-bit` approves & merges PR, `ajeonsu` approves the `production` gate.

2. **Give the user this ready-to-paste local PowerShell block** (adjust `<PR>`, `<APPROVER>`, `<MERGER>`, and add `-f allow_migrations=true` to `gh workflow run` only after explicit DB migration review):
   ```powershell
   gh auth switch --user <APPROVER>
   gh pr review <PR> --approve
   gh auth switch --user <MERGER>
   gh pr merge <PR> --merge --delete-branch
   gh workflow run deploy-prod.yml --ref main
   Start-Sleep -Seconds 5
   $runId = (gh run list --workflow=deploy-prod.yml --limit 1 --json databaseId | ConvertFrom-Json)[0].databaseId
   Write-Output "Triggered Deploy Production run: $runId"
   gh auth switch --user ajeonsu
   $pending = gh api "repos/pccoperations2019-bit/pcc_supreme_database/actions/runs/$runId/pending_deployments" | ConvertFrom-Json
   if ($pending) {
       $envIds = @($pending | ForEach-Object { $_.environment.id })
       $body = @{ environment_ids = $envIds; state = 'approved'; comment = 'Approved deployment for PR #<PR>' } | ConvertTo-Json -Compress
       $body | gh api -X POST "repos/pccoperations2019-bit/pcc_supreme_database/actions/runs/$runId/pending_deployments" --input - | Out-Null
       Write-Output "Approved production environment gate for run $runId"
   }
   gh auth switch --user pccoperations2019-bit
   gh run watch $runId --exit-status
   ```
   *(If `deploy-prod.yml` includes a `database/migrations/` change, remind the user to confirm whether `php artisan migrate --force` needs to be run on `192.168.146.11` since `deploy.ps1` gates and syncs files without auto-running migrations.)*

3. **Verify completion after the run finishes**:
   - Inspect `gh run view <RUN_ID> --log | Select-Object -Last 65` to confirm:
     - `databaseBackupRun: true` and `snapshotCreated: true` (record the exact `backupPath`).
     - `Phase 2c` passed, all 3 NSSM services stopped/started, `status: "deployed"`, `smokeTestPassed: true`, `rolledBack: false`.
     - `Tagged and pushed production release: prod-YYYY-MM-DD-HHMM`.
   - Confirm zero lag:
     ```powershell
     git fetch origin --tags
     git tag -l "prod-*" --points-at origin/main
     git log --oneline -n 1 origin/main
     ```

4. **Record the deploy locally**:
   - If `docs/plans/production-deployment-log.txt` exists, append the release entry (tag, date, PR/SHA, workflow run URL, `Pre-DeployDir`, `DB Changes: YES/NO`, exact `database/migrations/*.php` paths, schema impact, and exact `migrate:rollback --path=...` commands when `DB Changes = YES`).
   - If `docs/plans/cicd-monitoring-checklist.txt` exists, update its header (`Last Updated`, `Merged Commit`, `Live Release`).

---

## Branch 3: Roll Back a Deployed PR

- **Automatic during failed deploy**: `deploy.ps1` automatically restores `app-snapshot` (preserving `.env` and `storage/`) and restarts the 3 NSSM workers if sync, cache clear, worker restart, or the smoke test fails.
- **Code-only PR (`DB Changes = NO`)**: click **Revert** on the merged PR in GitHub (or `git revert -m 1 <MERGE_SHA>`), merge the Revert PR after CI passes, and run `deploy-prod.yml` on `main`.
- **Database-changing PR (`DB Changes = YES`)** — run migrations back **before** reverting code so the `down()` files are still on disk:
  1. Take a fresh safety DB backup on `192.168.146.11` (`C:\ProgramData\SUPREME-Deploy\controller\New-ProductionDatabaseBackup.ps1 -NoSchemaChangesConfirmed`).
  2. Put live app in maintenance mode (`php.exe artisan down` in `C:\laragon\www\supreme-cbed-poc`).
  3. Roll back ONLY the target migrations in reverse order:
     `C:\laragon\bin\php\php-8.4.27-nts-Win32-vs17-x64\php.exe artisan migrate:rollback --path=database/migrations/<file>.php --force`
  4. Revert the PR(s) in GitHub -> merge to `main` -> run `deploy-prod.yml` on `main`.
  5. Run `php.exe artisan up` and verify `https://supremecbed.pcc.gov.ph`.
  - Reserve full `pcc.sql` restore strictly for immediate outages with no newly encoded user data after that deploy (full SQL restore wipes rows entered after the backup timestamp).
  - Never disable `-BackupFirst`.

---

## Known Pipeline Gotchas (Do Not Reintroduce)

- **Avoid `config:cache` in `deploy.ps1`**: `Invoke-ArtisanOptimization` runs only `optimize:clear`. Creating `bootstrap/cache/config.php` breaks `scripts/deployment/ProductionDatabase.Common.php` on future backups and breaks runtime `env()` calls in `app/Services/BrowserShotEnvironmentService.php`.
- **PowerShell 5.1 `stderr` handling**: wrap native PHP/Composer/Artisan calls in `Invoke-NativePhpCommand` (temporarily setting `$ErrorActionPreference = 'Continue'` around `2>&1` and checking `$LASTEXITCODE`) so informational stderr lines do not throw `NativeCommandError`.
- **NSSM service array unrolling**: `Stop-WorkerServices` returns `$installedServices` (without unary comma `,`) so `$servicesToRestart = @(Stop-WorkerServices)` stays a flat `[string[]]` rather than a space-joined string.
- **Runner caching**: `deploy-prod.yml` uses `clean: false`, `PUPPETEER_SKIP_DOWNLOAD=true`, lockfile SHA256 stamp files (`vendor\.composer-lock.sha256`, `node_modules\.package-lock.sha256`), and `git checkout -- package-lock.json` after `npm install` so `New-Release.ps1`'s clean-source check passes.
- **Browsershot Node path**: `BrowserShotEnvironmentService` resolves `C:\ProgramData\SUPREME-Deploy\runtime\node-v22.23.0` directly and handles Windows `.cmd`/`.bat`/`.exe` executability checks.
- **Never package `.agents/` into prod**: `scripts/deployment/New-Release.ps1` only packages app runtime paths (`app`, `config`, `database`, `resources`, `routes`, `public`, etc.), so docs/skill PRs never need a production deploy.
