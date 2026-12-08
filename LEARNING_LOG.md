# Learning Log

Short entry after every lab. Be honest — future-you will thank you.

## Environment facts
| Item | Value |
|---|---|
| VM OS | Ubuntu 24.04.5 LTS, kernel 6.8 (host `jserver`, user `jfaran`) |
| VM CPU cores | 2 cores, AMD A4-9125 (weak) |
| VM RAM / swap | 7.2 GiB (≈4.4 GiB available at idle) / 19 GiB swap |
| VM free disk | 13 GB free of 57 GB (77% used) |
| Docker | 29.8.1, Compose v5.5.1 already installed |
| Already running on VM | veronica-postgres, veronica-hermes, veronica-9router, cloudflared (2 months uptime) |
| Network | LAN 192.168.0.185 (ethernet), Tailscale 100.77.154.40; only SSH listens publicly |
| `unduh-mantu` container | Stopped by owner, no longer used |
| Local LLM (Ollama) | Not used, not planned |
| VPN needed? | yes |
| Inventory taken | 2026-12-02 (read-only) |

## Entries

### Lab 00 — Foundation
- Date started: 2026-12-02
- Date done: 2026-12-08 (test gate passed: written ~4/5 on 3rd attempt, break-fix P1+P2 passed, explain-it passed)
- Learned (2026-12-02):
  - Flyway vs JPA: JPA maps objects/queries, Flyway versions the schema. Use `ddl-auto=validate` + Flyway.
  - `JAVA_HOME` vs PATH: tools like Maven/`mvnw` read `JAVA_HOME`; IntelliJ uses its own Project SDK. Fixed `JAVA_HOME` → `C:\Program Files\Java\jdk-21.0.11`.
  - No separate Maven install: IntelliJ bundles it and start.spring.io projects ship `mvnw`.
  - `chmod 600` = owner read+write, nobody else (digits are r=4, w=2, x=1; each digit 0–7).
  - `cut -d= -f1` splits on a single-character delimiter and shows field 1; `awk` is better for irregular spaces.
  - `cat` views files, `nano` edits them, `mv` moves and renames.
  - Compose file = Compose Specification: fixed keywords (`services`, `volumes`, `ports`…) + names I choose. YAML indentation is the structure (2 spaces, never tabs).
  - Heredoc `cat > file <<'EOF'` writes a file in one paste; quoted `'EOF'` stops the shell from expanding `${VARS}`.
- Stuck on (and how I solved it):
  - Typos in names (`POSTGRESS_PASSWORD`, `keycloack_db`): silent until later. Fixed with `sed -i`. Lesson: always verify names after typing.
  - YAML indentation off by one → `docker compose config --quiet` caught it; fixed by rewriting with a heredoc.
  - Test gate: `Connection refused` on `localhost:5433` while container healthy. Cause: SSH tunnel not running on the laptop. Lesson: trace the path hop by hop (DBeaver → laptop 5433 → tunnel → VM 127.0.0.1:5433 → container), one check per hop (`Test-NetConnection`, `ss -tlnH | grep 5433`, `docker compose ps`).
- Learned (2026-12-08):
  - `|` pipes one command's output into the next; `grep` keeps only lines containing a pattern; `ss -tlnH` = TCP, listening, numeric, no header.
  - Options: `-x` short (combinable), `--name` long; PowerShell parameters are `-Name`. Use `--help` / `man` / `Get-Help`.
  - Permission digits: r=4, w=2, x=1 (owner, group, others). `600` = rw only for owner. `644` = rw / r / r. `400` = owner read only.
  - `ssh -N -L 5433:127.0.0.1:5433 veronica`: the **laptop** opens `5433` (proof: `Get-NetTCPConnection` shows the `ssh` process listening); traffic goes through SSH to the VM's `127.0.0.1:5433`. Closing the terminal kills the tunnel only; the container keeps running.
  - `down` keeps the volume; `down -v` deletes it and the init script runs again on the empty data dir.
  - Three Java settings: `PATH` (shell `java`), `JAVA_HOME` (`mvnw`/Maven), IntelliJ Project SDK.
- Still fuzzy: `-L` direction (reversed 3 times before the experiment); permission digits (swapped r/w once). Re-check in Lab 01 when running `mvnw`.

#### Lab 00 final status (2026-12-08)
- ✅ All parts + test gate passed. Next: tag `lab-00-done` on the code branch, then Lab 01 (not generated yet).

#### Resume point (updated 2026-12-07, superseded by status above)
- ✅ Done: Part A (Windows; check IntelliJ *Project SDK = 21*), VM inventory/hardening/Docker, Part E (`lab-postgres` healthy on `127.0.0.1:5433`, 5 databases created, `keycloak_db` typo fixed before first start), persistence test passed (data survives `down`/`up`), Part F (SSH tunnel + DB client works).
- ⬜ Remaining: Part G (repo skeleton on `dev/code`: folders, `.gitignore`, `infra/compose.yml`, `.env.example`), Lab 00 test (section 7b), tag `lab-00-done`.
- Learned also: `docker compose exec` needs the compose folder, `docker exec <container>` works anywhere; `-U` = user; git worktree keeps `dev/doc` and `dev/code` in two folders.
- VPN needed for the VM.
- Branches: docs only on `dev/doc` (folder `mini_project_labs_docs`), code only on `dev/code` (folder `mini_project_labs`); `dev/doc` never merges to `main`.
