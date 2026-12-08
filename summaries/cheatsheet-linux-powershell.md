# Cheat Sheet — Linux (bash) and PowerShell

Grows lab by lab. Add a row when a lab teaches a new command.
Rule of thumb: Linux commands are short lowercase (`ls`, `ss`); PowerShell commands are `Verb-Noun` (`Get-ChildItem`) and parameters are `-Name`.

---

## 1. Reading options (both worlds)

| Pattern | Meaning | Example |
|---|---|---|
| `-x` | short option, can be combined | `ss -tlnH` = `-t -l -n -H` |
| `--name` | long option, readable | `ss --tcp --listening` |
| `-x value` / `--name=value` | option that takes a value | `cut -d= -f1`, `ssh -L 5433:...` |
| `-Name value` | PowerShell parameter | `Test-NetConnection -Port 5433` |

Help: `cmd --help`, `man cmd` (inside man: `/text` search, `n` next, `q` quit) — PowerShell: `Get-Help cmd -Examples`.

---

## 2. Navigation and files

| Task | Linux | PowerShell |
|---|---|---|
| Where am I | `pwd` | `Get-Location` (`pwd`) |
| List files | `ls`, `ls -l` (details), `ls -la` (incl. hidden) | `Get-ChildItem` (`ls`, `dir`) |
| Change folder | `cd dir`, `cd ..`, `cd ~`, `cd -` (previous) | `Set-Location dir` (`cd dir`) |
| Make folder | `mkdir dir`, `mkdir -p a/b/c` | `New-Item -ItemType Directory -Force a\b\c` |
| Create empty file | `touch file` | `New-Item file -ItemType File` |
| Copy | `cp src dst`, `cp -r dir dst` | `Copy-Item src dst -Recurse` |
| Move / rename | `mv old new` | `Move-Item old new` |
| Delete file | `rm file` | `Remove-Item file` |
| Delete folder | `rm -r dir` (careful) | `Remove-Item dir -Recurse` |
| Find file by name | `find . -name "*.yml"` | `Get-ChildItem -Recurse -Filter *.yml` |

`ls -l` first character: `-` file, `d` directory, `l` symlink.

---

## 3. Viewing and editing text

| Task | Linux | PowerShell |
|---|---|---|
| Show whole file | `cat file` | `Get-Content file` (`cat`) |
| First / last lines | `head -n 5 file`, `tail -n 5 file` | `Get-Content file -TotalCount 5` / `-Tail 5` |
| Follow a log live | `tail -f file` | `Get-Content file -Wait -Tail 20` |
| Edit in terminal | `nano file` (Ctrl+O save, Ctrl+X exit) | `notepad file` |
| Write file (quoted heredoc, no `${}` expansion) | `cat > f <<'EOF'` ... `EOF` | here-string `@' ... '@` |
| Replace text in place | `sed -i 's/old/new/' file` | `(Get-Content f) -replace 'old','new' \| Set-Content f` |
| Show a column | `cut -d= -f1 file`, `awk '{print $2}' file` | `Select-Object`, `-split` |
| Show hidden characters | `cat -A file` | — |

---

## 4. Search and pipes

| Task | Linux | PowerShell |
|---|---|---|
| Pipe output into next command | `a \| b` | `a \| b` (passes objects, not text) |
| Keep matching lines | `grep text`, `grep -i` (ignore case), `grep -n` (line no.), `grep -r text dir` | `Select-String text` |
| Count lines | `wc -l file` | `(Get-Content f).Count` |
| Sort / unique | `sort`, `sort \| uniq` | `Sort-Object`, `Get-Unique` |
| Filter objects | — | `Where-Object { $_.Port -eq 5433 }` |

---

## 5. Permissions (Linux)

Digits: r=4, w=2, x=1; three groups: owner / group / others.

| Mode | Meaning | Use for |
|---|---|---|
| `600` (`-rw-------`) | owner read+write | secrets: `.env`, private keys |
| `644` (`-rw-r--r--`) | owner rw, others read | normal files |
| `400` (`-r--------`) | owner read only | read-only secrets |
| `700` (`drwx------`) | owner everything | private folders (`~/.ssh`) |
| `755` (`drwxr-xr-x`) | owner all, others read+enter | normal folders, scripts |

On directories: `r` = list, `w` = create/delete inside, `x` = enter (`cd`).
Commands: `chmod 600 file`, `chown user:group file`, `ls -l` to check.

---

## 6. Processes, system, disk

| Task | Linux | PowerShell |
|---|---|---|
| List processes | `ps aux`, `top`, `htop` | `Get-Process` |
| Process by id | `ps -p 3492` | `Get-Process -Id 3492` |
| Kill process | `kill PID`, `kill -9 PID` (force) | `Stop-Process -Id PID` |
| Disk free | `df -h` | `Get-PSDrive` |
| Folder size | `du -sh dir` | `(Get-ChildItem dir -Recurse \| Measure-Object Length -Sum).Sum` |
| Memory | `free -h` | `Get-CimInstance Win32_OperatingSystem` |
| Who am I | `whoami` | `whoami` |
| Run as admin | `sudo cmd` | "Run as administrator" |
| Services | `systemctl status svc`, `sudo systemctl restart svc` | `Get-Service` |
| OS info | `uname -a`, `cat /etc/os-release` | `Get-ComputerInfo` |
| Env variable | `echo $JAVA_HOME`, `export X=1` | `echo $env:JAVA_HOME`, `$env:X = '1'` |
| Persist env var (Windows) | — | `setx NAME value` (new terminals only) |
| Which program runs | `which java` | `(Get-Command java).Source` |

---

## 7. Network

| Task | Linux | PowerShell |
|---|---|---|
| Who listens on a port | `ss -tlnH \| grep 5433` (`-t` tcp, `-l` listening, `-n` numeric, `-H` no header) | `Get-NetTCPConnection -LocalPort 5433 -State Listen` |
| With process names | `sudo ss -tulnp` | `Get-NetTCPConnection ... \| Select OwningProcess` |
| Can I reach host:port | `nc -zv host 5433` | `Test-NetConnection host -Port 5433` |
| Download | `curl -O url`, `curl -i url` (show headers) | `Invoke-WebRequest url` (`curl` is an alias) |
| Ping | `ping -c 4 host` | `Test-Connection host` |
| Firewall (Ubuntu) | `sudo ufw status` | — |

`refused` = nobody listening; `timeout` = no answer (network/VPN).

---

## 8. SSH, tunnel, copy

| Task | Command |
|---|---|
| Connect | `ssh veronica` (alias from `~/.ssh/config`) or `ssh user@host` |
| Tunnel (laptop opens 5433 → VM 127.0.0.1:5433) | `ssh -N -L 5433:127.0.0.1:5433 veronica` (`-N` = no shell; keep terminal open) |
| Copy file to VM | `scp local.txt veronica:~/labs/` |
| Copy folder | `scp -r folder veronica:~/labs/` |
| Copy from VM | `scp veronica:~/file.txt .` |

`-L [bind:]laptop_port:target_host:target_port` — target host is as seen **from the VM**.

---

## 9. Docker and Compose (run Compose commands in the folder with `compose.yml`)

| Task | Command |
|---|---|
| Start in background | `docker compose up -d` |
| Stop, keep data | `docker compose down` |
| Stop and DELETE volumes | `docker compose down -v` |
| Status | `docker compose ps` (compose folder) / `docker ps` (anywhere) |
| Logs | `docker compose logs -f service` |
| Validate file | `docker compose config --quiet` |
| Run command in container | `docker compose exec postgres psql -U veronica` / `docker exec -it lab-postgres bash` |
| List volumes | `docker volume ls` |
| Restart one service | `docker compose restart service` |

---

## 10. PostgreSQL queries on the VM (via `psql` in the container)

Run from `~/labs/infra` (needs the compose folder). `-U` = user, `-d` = database, `-c` = run one command and exit.
Our user is `veronica`; databases: `catalog_db`, `order_db`, `inventory_db`, `audit_db`, `keycloak_db`.

**One-off command (no interactive session):**

| Task | Command |
|---|---|
| List databases | `docker compose exec postgres psql -U veronica -c '\l'` |
| Run a SQL query | `docker compose exec postgres psql -U veronica -d catalog_db -c 'SELECT now();'` |
| List tables | `docker compose exec postgres psql -U veronica -d catalog_db -c '\dt'` |
| Run a SQL file | `docker compose exec -T postgres psql -U veronica -d catalog_db < file.sql` |
| From any folder | `docker exec lab-postgres psql -U veronica -d catalog_db -c 'SELECT 1;'` |

**Interactive session** (type many queries, leave with `\q`):

```bash
docker compose exec postgres psql -U veronica -d catalog_db
```

Then inside `psql`:

```sql
CREATE TABLE smoke_test (id int, note text);
INSERT INTO smoke_test VALUES (1, 'hello');
SELECT * FROM smoke_test;
DROP TABLE smoke_test;
```

**psql meta-commands** (start with `\`, not SQL, no `;`):

| Command | Does |
|---|---|
| `\l` | list databases |
| `\c dbname` | switch database |
| `\dt` | list tables |
| `\d tablename` | describe a table |
| `\du` | list users/roles |
| `\x` | toggle expanded (vertical) output |
| `\q` | quit |

Notes:
- SQL statements end with `;`. Without it `psql` waits (prompt shows `-#`); type `;` to finish.
- Quote the `-c` text with single quotes in bash. In PowerShell over `ssh`, quote carefully or use the interactive session.
- Typo seen in Lab 00: `select * from smoke test` (space) → `relation "smoke" does not exist`. Table names have no spaces.
- From the laptop through the tunnel you can use DBeaver/IntelliJ on `localhost:5433` instead, same queries.
- `psql -U veronica` without `-d` connects to the database named like the user (`veronica`).

---

## 11. Git

| Task | Command |
|---|---|
| State | `git status -sb`, `git log --oneline -10` |
| Stage and commit | `git add file` / `git add -A`, `git commit -m "msg"` |
| Branches | `git branch -vv`, `git switch name`, `git switch -c new` |
| Push | `git push origin branch` |
| Tags | `git tag lab-00-done`, `git tag -l` |
| Two folders, two branches | `git worktree add ../folder branch`, `git worktree list` |
| What changed | `git diff`, `git diff --staged` |

---

## 12. Java and Maven (from Lab 01)

| Task | Command |
|---|---|
| Java version | `java -version` |
| Maven wrapper version (and Java it uses) | `./mvnw -v` (Linux/Git Bash) / `.\mvnw.cmd -v` (PowerShell) |
| Build | `./mvnw clean package` |
| Run tests | `./mvnw test` |
| Run Spring Boot app | `./mvnw spring-boot:run` |

---

## 13. Quick shortcuts

| Keys | Does |
|---|---|
| `Ctrl+C` | stop the running command (also ends an SSH tunnel) |
| `Ctrl+L` / `clear` | clear screen |
| `Tab` | autocomplete |
| `↑` | previous command |
| `Ctrl+R` (bash) | search command history |
| `!!` (bash) | repeat last command |
