# Lab 00 — Summary (Foundation)

- Date done: 2026-12-08
- Tag: `lab-00-done`

## 1. What we built
A dev environment split across two machines: a Windows laptop (IntelliJ, Java 21, Maven wrapper, Git) and an Ubuntu VM (`ssh veronica`) running Docker. On the VM, Docker Compose runs `lab-postgres` (Postgres 17) with five databases (`catalog_db`, `order_db`, `inventory_db`, `audit_db`, `keycloak_db`). The laptop reaches it through an SSH tunnel at `localhost:5433`. The repo is split into `dev/doc` (docs only) and `dev/code` (code only) using `git worktree`.

## 2. Big picture
```
DBeaver / IntelliJ
   │  localhost:5433           (LAPTOP; opened by the `ssh` process)
   ▼
SSH tunnel (encrypted) ──────▶ sshd on VM
                                  │  127.0.0.1:5433   (VM loopback only)
                                  ▼
                           container lab-postgres :5432
                                  │
                           volume lab_pgdata (data lives here)
```

## 3. Key concepts
- **JPA vs Flyway:** JPA maps objects and queries; Flyway versions the schema. Use `ddl-auto=validate` with Flyway.
- **Three Java settings:** `PATH` (what `java` runs in the shell), `JAVA_HOME` (read by `mvnw`/Maven), IntelliJ *Project SDK* (IDE's own). They can disagree.
- **No separate Maven install:** projects from start.spring.io ship `mvnw`.
- **Compose file** = Compose Specification: fixed keywords (`services`, `volumes`, `ports`, `healthcheck`) plus names you choose. YAML indentation is structure (spaces, never tabs).
- **`.env`** is read from the folder next to `compose.yml`. Precedence: shell > `--env-file` > `.env` > defaults. `.env` is git-ignored; `.env.example` is committed.
- **Port binding:** `"5433:5432"` = all interfaces (and Docker's iptables can bypass `ufw`). `"127.0.0.1:5433:5432"` = reachable only from inside the VM. We choose the second.
- **Volumes:** container is disposable, volume holds the data. `down` keeps the volume; `down -v` deletes it and the init script reruns on the empty data directory. Init scripts run only on first start.
- **SSH tunnel:** `ssh -N -L 5433:127.0.0.1:5433 veronica`. `-L` makes the **laptop** listen on 5433 and forward through SSH to `127.0.0.1:5433` on the VM. `-N` = no remote shell. Closing the terminal kills only the tunnel, not the container.
- **Linux permissions:** r=4, w=2, x=1, for owner / group / others. `600` = owner rw only, `644` = rw / r / r, `400` = owner read only.
- **Git:** `dev/doc` never merges to `main`; `git worktree` gives two folders for two branches; `.gitignore` entry `.env` ignores `.env` but not `.env.example`.

### Compose file explained line by line (`infra/compose.yml`)
- `name: veronica-labs` — project name; prefixes created resources (volume becomes `veronica-labs_lab_pgdata`).
- `image: postgres:17` — full name is `docker.io/library/postgres:17` (registry / namespace / repository : tag). Pinned tag, not `latest`.
- `container_name: lab-postgres` — name of this running container; unique per Docker host (not the image name).
- `restart: unless-stopped` — restart after crash/reboot unless stopped by hand.
- `environment:` — `POSTGRES_USER`/`POSTGRES_PASSWORD` filled from `.env` (`${...}`, substituted by Compose on the host).
- `ports: "127.0.0.1:5433:5432"` — `host_ip:host_port:container_port`; loopback only.
- `volumes:` inside the service ("what to mount here"):
  - `lab_pgdata:/var/lib/postgresql/data` — **named volume**, Docker-managed, holds the database files (survives `down`).
  - `./postgres/init:/docker-entrypoint-initdb.d:ro` — **bind mount** of a real folder next to `compose.yml`; `*.sql` inside run only on first start with an empty data dir; `:ro` = read-only.
- `healthcheck:` — Docker runs `pg_isready -U ${POSTGRES_USER}` inside the container (`CMD-SHELL`); exit 0 = healthy. `interval: 5s` (every 5 s), `timeout: 3s` (one check max), `retries: 10` (10 failures in a row → `unhealthy`). Status goes `starting` → `healthy`/`unhealthy`; later labs wait with `depends_on: condition: service_healthy`.
- top-level `volumes: lab_pgdata:` — declares the named volume (empty value = defaults). It is a *different level* from the service's `volumes:`; indentation tells them apart, and the name must match exactly in both places (a typo creates a new empty volume).
- Image name resolution: `postgres:17` → registry `docker.io`, namespace `library`, tag `17`. Pulled once, then cached on the VM.
- Docs: https://docs.docker.com/reference/compose-file/ · https://compose-spec.io · https://hub.docker.com/_/postgres

## 4. Commands worth remembering
| Command | What it does |
|---|---|
| `docker compose up -d` / `down` / `down -v` | start / stop keep data / stop and delete data |
| `docker compose ps` | container status (run in the compose folder) |
| `docker compose config --quiet` | validate the compose file |
| `docker compose exec postgres psql -U veronica -c '\l'` | list databases (`-U` = user) |
| `docker exec <container> ...` | works from any folder |
| `docker compose exec postgres psql -U veronica -d catalog_db -c 'SELECT now();'` | run one SQL query on the VM |
| `docker compose exec postgres psql -U veronica -d catalog_db` | interactive SQL session (`\dt` tables, `\c db` switch, `\q` quit) |
| `chmod 600 .env` | owner-only read/write |
| `ss -tlnH \| grep 5433` | is anything listening on 5433? (`-t` tcp, `-l` listening, `-n` numeric, `-H` no header; `\|` pipes output into `grep`, which keeps matching lines) |
| `Test-NetConnection localhost -Port 5433` | laptop-side check that the tunnel works (PowerShell) |
| `Get-NetTCPConnection -LocalPort 5433 -State Listen` | which process listens on 5433 on the laptop |
| `ssh -N -L 5433:127.0.0.1:5433 veronica` | open the tunnel |
| `sed -i 's/old/new/' file` | in-place text replacement |
| `cut -d= -f1 .env` | show field 1 split by `=` (delimiter must be one character) |

More commands (Linux + PowerShell side by side): see [cheatsheet-linux-powershell.md](cheatsheet-linux-powershell.md).

## 5. Mistakes made and how they were fixed
| Symptom | Cause | Fix |
|---|---|---|
| `mvnw`/Maven used Java 8 while `java -version` said 21 | `JAVA_HOME` pointed to JDK 8 | set `JAVA_HOME` to JDK 21 |
| Container could not start / wrong env | typo `POSTGRESS_PASSWORD` in `.env` | `sed -i` fix; verify names after typing |
| `keycloak_db` created with wrong name | typo `keycloack_db` in init SQL | fixed before first `up` |
| `L2.C10 mapping values are not allowed` | compose YAML indentation off by one | rewrite with a quoted heredoc; `config --quiet` |
| `DBeaver: Connection refused` on `localhost:5433` while container healthy | SSH tunnel not running on the laptop | start the tunnel; prove with `Test-NetConnection` → `True` |
| `git worktree add` refused | branch already checked out in main folder | `git switch` another branch first |

## 6. Must-remember facts
- A healthy container does not prove the whole path works: trace hop by hop (DBeaver → laptop 5433 → tunnel → VM 127.0.0.1:5433 → container).
- `refused` = nobody listening; `timeout` = no answer (network/VPN).
- The tunnel's port is opened on the **laptop**, by the `ssh` process.
- Data survives `down`, not `down -v`.
- DB is bound to `127.0.0.1` on the VM so it is never exposed to the network.
- Secrets live in `.env` (mode 600, git-ignored), never in committed files.
- The VM needs the VPN; always confirm VPN before `ssh veronica`.

## 7. Self-check questions
1. A client says `Connection refused` on `localhost:5433` but `docker compose ps` is healthy. List the hops and one command per hop.
2. Why `"127.0.0.1:5433:5432"` instead of `"5433:5432"`?
3. What happens to your data after `down`, and after `down -v`? Why?
4. `java -version` says 21, `./mvnw -v` says 8. Where do you look?
5. Which machine opens port 5433 for the SSH tunnel, and which process owns it?
6. What number is `-rw-r--r--`? What does `chmod 600` mean digit by digit?
