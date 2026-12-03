# Lab 00 — Foundation: dev machine, VM, Docker, Postgres

> Status: ☐ not started  |  Est: ~1 week (6 h)  |  Tag: `lab-00-done`
> Depends on: nothing

## 1. Goal
Your Windows machine builds Java 21 + Maven projects, your Ubuntu VM (`veronica`) is hardened and runs Docker, and a Postgres container on the VM is reachable from your laptop through an SSH tunnel — with the repo initialised for the next labs.

## 2. Why this matters
Every later lab runs on this base. Junior-to-mid developers who can also set up, secure and debug a Linux box stand out. "It works on my machine" is not enough anymore.

## 3. Concepts to understand first
- **SSH key auth** — Why is a key safer than a password? What is `~/.ssh/authorized_keys`?
- **SSH tunnel (local forward)** — What does `-L 5432:localhost:5432` actually do, and why is it better than opening port 5432 to the network?
- **Docker image vs container vs volume** — What happens to data when you `docker rm` a container with / without a volume?
- **Docker Compose** — What do `depends_on`, `healthcheck`, `restart` do?
- **Firewall (ufw)** — Default deny incoming: what must you allow *before* enabling it so you don't lock yourself out?

## 4. Architecture for this lab
```
Windows laptop                          Ubuntu VM "veronica"
┌───────────────┐   ssh -L 5433   ┌──────────────────────────────┐
│ IntelliJ/psql │ ───────────────▶│ sshd ─▶ 127.0.0.1:5433       │
│ localhost:5433│                 │        └ Docker: postgres:17 │
└───────────────┘                 │           (volume pgdata)    │
                                  └──────────────────────────────┘
```

## 5. Prerequisites

> **VM status (inventoried 2026-12-02):** Ubuntu 24.04, Docker 29 + Compose v5 already installed, key-only SSH and firewall already set up by you → **Parts B (inventory), C and D are done; just verify them quickly.** The VM already runs other containers (`veronica-postgres`, `veronica-hermes`, `veronica-9router`, `cloudflared`). **Never touch those.** Our lab database is a separate container `lab-postgres` on port **5433**, own volume, own folder `~/labs/infra/`.
- Windows 11 (you have it), admin rights
- VPN access to reach the VM — **tell the mentor when you reach Part B**
- GitHub/git identity configured

## 6. Steps

### Part A — Windows toolchain (no VM yet)
1. Install **JDK 21** (Temurin). Set `JAVA_HOME`.
   - ✅ `java -version` → `21.x`
2. **Maven: no separate install.** IntelliJ bundles Maven and every start.spring.io project ships the Maven Wrapper (`mvnw`). **Do fix `JAVA_HOME`** (it must point to JDK 21, not 8) and set IntelliJ *Project Structure → SDK = 21*.
   - ✅ `echo $env:JAVA_HOME` → JDK 21 path (new terminal). `.\mvnw -v` (in any Spring project, from Lab 01) shows Java 21.
3. Install **Git**, **IntelliJ IDEA** (Community is fine), **Postman** or use `curl`, a DB client (DBeaver or IntelliJ Database tab).
   - ✅ `git --version`
4. Configure git identity if not done.
   ```powershell
   git config --global user.name "Jhiro"
   git config --global user.email "<your email>"
   ```
5. *(Optional)* Install Docker Desktop later only if you want local containers; our main infra runs on the VM.

### Part B — Meet the VM (**mentor asks for VPN first**)
6. Switch VPN on, then tell the mentor "VPN on". Connect: `ssh veronica`.
   - ✅ You get a shell prompt.
7. Take inventory and **write the numbers in `LEARNING_LOG.md`**:
   ```bash
   lsb_release -a        # Ubuntu version
   lscpu | head -20      # CPU cores
   free -h               # RAM / swap
   df -h                 # disk
   ip -br a              # IP addresses
   uptime
   ```
   - ✅ You know cores, RAM, free disk. (This decides how much infra we can run at once.)
8. Update the system:
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y curl git htop ufw unattended-upgrades ca-certificates
   ```

### Part C — Basic hardening (do carefully — keep a second SSH session open!)
9. Make sure you have an SSH **key** on Windows and copy it to the VM (skip if `ssh veronica` already uses a key):
   ```powershell
   ssh-keygen -t ed25519 -C "jhiro-labs"
   type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh veronica "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
   ```
   - ✅ Open a *new* terminal: `ssh veronica` logs in **without** a password prompt.
10. Firewall — allow SSH **first**, then enable:
    ```bash
    sudo ufw default deny incoming
    sudo ufw default allow outgoing
    sudo ufw allow OpenSSH
    sudo ufw enable
    sudo ufw status verbose
    ```
    - ✅ Status active; a new SSH session still connects.
11. *(Only after step 9 works)* Disable password login: edit `/etc/ssh/sshd_config.d/` (or `sshd_config`): `PasswordAuthentication no`, `PermitRootLogin no`, then `sudo sshd -t && sudo systemctl reload ssh`.
    - ✅ Existing session alive; new session works with key; keep the old session open until verified.
12. *(Optional)* `sudo apt install fail2ban`.

### Part D — Docker on the VM
13. Install Docker Engine + Compose plugin from Docker's **official apt repository** (follow docs.docker.com "Install on Ubuntu" — don't use the random `curl | sh` from blogs; read what you run).
14. Let your user run docker without sudo: `sudo usermod -aG docker $USER`, then log out/in.
    - ✅ `docker run --rm hello-world` and `docker compose version` work.
15. Understand what you did: run `docker ps -a`, `docker images`, `docker volume ls`. Delete the hello-world image.

### Part E — Postgres in Compose
16. Create on the VM: `~/labs/infra/` with three files.

    `.env` (never committed; `chmod 600 .env`):
    ```
    POSTGRES_USER=veronica
    POSTGRES_PASSWORD=<generate a long random one>
    ```
    `compose.yml`:
    ```yaml
    name: veronica-labs            # separate Compose project, won't clash with your other stacks
    services:
      postgres:
        image: postgres:17
        container_name: lab-postgres
        restart: unless-stopped
        environment:
          POSTGRES_USER: ${POSTGRES_USER}
          POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
        ports:
          - "127.0.0.1:5433:5432"      # loopback ONLY; 5433 on host (5432 may be used by others)
        volumes:
          - lab_pgdata:/var/lib/postgresql/data
          - ./postgres/init:/docker-entrypoint-initdb.d:ro
        healthcheck:
          test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
          interval: 5s
          timeout: 3s
          retries: 10
    volumes:
      lab_pgdata:
    ```
    `postgres/init/01-databases.sql`:
    ```sql
    CREATE DATABASE catalog_db;
    CREATE DATABASE order_db;
    CREATE DATABASE inventory_db;
    CREATE DATABASE audit_db;
    CREATE DATABASE keycloak_db;
    ```
17. `docker compose up -d` then `docker compose ps`.
    - ✅ postgres is `healthy`.
    - ✅ `docker compose exec postgres psql -U veronica -c '\l'` lists the 5 databases.
18. **Persistence test:** `docker compose down` (no `-v`) → `up -d` → data still there. Then think: what would `down -v` do?

### Part F — Tunnel from Windows
19. Add to `C:\Users\<you>\.ssh\config` (tunnel only when you need it):
    ```
    Host veronica-db
      HostName <same as veronica>
      User <same user>
      LocalForward 5433 127.0.0.1:5433
    ```
    (Or simply `ssh -N -L 5433:127.0.0.1:5433 veronica`.)
20. In your DB client connect to `localhost:5433`, user `veronica`, db `catalog_db`.
    - ✅ You can `SELECT now();`.
21. From the Windows side, confirm the DB is **not** reachable directly: `Test-NetConnection <vm-ip> -Port 5433` should fail. That's the point.

### Part G — Repo skeleton
22. In `D:\My labs\mini_project_labs` (the project root; the plan and lab files are already here): create folders `services/`, `common/`, `infra/`, `docs/`; copy `compose.yml` to `infra/` (placeholder for password: use `.env.example` with fake values).
23. Add `.gitignore` (Java/Maven/IntelliJ + `.env`, `target/`, `*.log`).
24. Commit, tag:
    ```powershell
    git add . ; git commit -m "lab-00: repo skeleton and infra compose"
    git tag lab-00-done
    ```

## 7. Done when
- [ ] `java -version` = 21, `mvn -v` OK on Windows
- [ ] VM: key-only SSH, ufw enabled (only SSH open), Docker + Compose installed
- [ ] Postgres container healthy, 5 databases exist, data survives `down/up`
- [ ] Connected from Windows via tunnel; port 5433 NOT reachable publicly
- [ ] `.env` is not in git; `.env.example` is
- [ ] VM specs written in `LEARNING_LOG.md`
- [ ] Lab test passed (section 7b)

## 7b. Lab test (gate to Lab 01)
Closed book. Mentor grades. Pass: written ≥ 4/5 **and** both practical tasks done.

**Written (5)**
1. What does permission `600` mean, digit by digit, and why use it on `.env`?
2. What is the difference between publishing `5433:5432` and `127.0.0.1:5433:5432`? Which do we use and why?
3. What is the difference between `docker compose down` and `docker compose down -v`?
4. Why can `java -version` show Java 21 while a tool using `JAVA_HOME` runs Java 8? Which setting does IntelliJ use?
5. Explain `ssh -N -L 5433:127.0.0.1:5433 veronica`: what listens where, and who connects to what?

**Practical**
- **P1 Build:** on the VM, create a table `smoke_test`, insert one row, run `docker compose down` then `up -d`, and show the row survived. Then explain what would have happened with `down -v`.
- **P2 Break-fix:** mentor gives a symptom (for example "I can connect on the VM but not from my laptop"). Find the cause using `ss -tlnH`, `docker compose ps`, and the tunnel, and fix it.

**Explain it:** 2 minutes, "why is our database on the VM and reached through a tunnel?"

Result: ☐ passed  ☐ retry — date: ____  Weak topics: ____

## 8. If you're stuck
- **L1:** Locked out of SSH? Do you still have the old session open? What did you change last?
- **L2:** Check `journalctl -u ssh -n 50`, `sudo ufw status`, `docker compose logs postgres`.
- **L3:** Ask the mentor for the sshd/ufw skeleton or compose skeleton.
- **L4:** Mentor walks through it live (with your permission to SSH in).

## 9. Common mistakes
- Enabling `ufw` before allowing SSH → lockout.
- Publishing `5432:5432` (binds 0.0.0.0) instead of `127.0.0.1:5432:5432`.
- Changing `POSTGRES_PASSWORD` after the volume exists — it has **no effect** (init runs only on an empty volume).
- Init SQL only runs on first start with empty `pgdata`.
- Committing `.env`.

## 10. Explain it (2-minute self-test)
1. Why a tunnel instead of opening the DB port?
2. Difference between `docker compose down` and `down -v`?
3. What does `restart: unless-stopped` do after a VM reboot?
4. Why bind to `127.0.0.1`?

## 11. Interview questions this prepares
- How do you secure SSH on a server?
- Container vs VM? Volume vs bind mount?
- How do you connect to a private database safely?

## 12. Stretch
- Automate Part C/D with a small bash script (idempotent).
- Schedule `pg_dump` backups with cron to `~/backups`, keep 7 days.
- Add swap file if RAM is low.

## 13. Reflection
- What was harder than expected?
- What would I do differently?
- One thing I'll remember a year from now:
