# JumpServer PAM Lab — Portable Setup

A self-contained privileged-access-monitoring lab: JumpServer CE (the PAM
bastion) plus one Linux target asset. Copy this folder to any machine with
Docker and it comes up identically.

```
pam-lab/
├── docker-compose.yml      # defines JumpServer + the target
├── target/
│   └── Dockerfile          # the reproducible Linux target image
└── README.md               # this file
```

The three layers to keep straight (this is what causes 90% of errors):

    User  →  Account  →  Asset
    (dev)    (labadmin)   (demo-linux)

- **User** = a login inside JumpServer (the person being audited).
- **Account** = a REAL OS login on the target. Its username + secret must
  match a real Linux user + password on the target, or you get
  "Permission denied". The target image already contains labadmin / LabPass123!.
- **Asset** = the target machine (the target-linux container).

---

## A. Bring the lab up (any machine)

```powershell
cd pam-lab
docker compose up -d --build      # first run builds the target image
docker compose ps                 # both containers should be running
docker logs -f jms_all            # wait ~2-3 min until it settles, then Ctrl+C
```

Verify the target's OS user exists:

```powershell
docker exec target-linux sh -c "grep labadmin /etc/passwd"
```

---

## B. Configure JumpServer (one-time, via web UI)

The container definitions are portable, but the JumpServer database config
(asset/account/user) is set once through the UI. Do these five steps:

1. **Login** — http://localhost → `admin` / `ChangeMe` (or `admin`/`admin`)
   → set a new password when prompted.

2. **Register the asset** — Console → Assets → Host → Create → Linux
   - Name: `demo-linux`
   - IP/Host: `target-linux`   (the container name)
   - Protocol: SSH, port **22**
   - Nodes: `/DEFAULT`

3. **Add the account** — on the asset's Accounts tab → Create
   - Username: `labadmin`
   - Secret: Password → `LabPass123!`
   - Then run **Test Connectivity** → should go GREEN.

4. **Create ONE user** — Console → Users → Users → Create
   - Username: `dev`  (the SSH login handle)
   - Password: choose **Set password** and type one (do NOT use email reset).

5. **Authorize** — Console → Permissions → Authorizations → Create
   - Users: `dev`
   - Assets: `demo-linux`
   - Accounts: `labadmin`   (or "All")
   - Protocols: include SSH

> Tip: to test immediately without steps 4–5, just use `admin` — it can
> already reach the asset.

---

## C. Connect and generate activity

```powershell
ssh -p 2222 dev@localhost
```

Pick `demo-linux` → pick `labadmin` → then run:

```bash
whoami
id
ls -la /etc
cat /etc/os-release
echo "aGVsbG8gd29ybGQ=" | base64 -d
python3 -c "import random,string;print(''.join(random.choices(string.ascii_letters,k=40)))"
cat /etc/passwd
ps aux
ss -tulpn
dd if=/dev/zero of=/tmp/bigfile bs=1M count=20
ls -la /tmp
exit
```

---

## D. View / extract the logs

Web UI:
- Audit → Session Records  (with replay)
- Audit → Command Records  (the command stream)
- Audit → Login Logs
- Audit → File Transfer / FTP Logs

JSON (browsable API, logged in as admin):
```
http://localhost/api/v1/terminal/commands/     # command stream
http://localhost/api/v1/terminal/sessions/
http://localhost/api/v1/audits/login-logs/
http://localhost/api/v1/audits/ftp-logs/
```
(Confirm exact paths against your live /api/v1/ root; they vary by version.)

---

## E. Moving to another PC

Option 1 — clean rebuild (recommended, most reliable):
1. Copy the `pam-lab/` folder (you can exclude `jms/data` to start fresh).
2. `docker compose up -d --build`
3. Redo section B (5 quick UI steps).

Option 2 — carry the JumpServer config too:
- Copy the folder INCLUDING `jms/data`. This brings the DB (users, assets,
  permissions) with you. Requirements: same `jms_all` image version and the
  same SECRET_KEY / BOOTSTRAP_TOKEN (already fixed in docker-compose.yml).
  This is more fragile than Option 1 — if anything looks off, fall back to
  Option 1.

---

## F. Reset / rebuild cheatsheet

```powershell
# restart target (keep changes)
docker restart target-linux

# rebuild target image + recreate
docker compose up -d --build target-linux

# reset labadmin password on target, THEN update the secret in JumpServer UI
docker exec target-linux sh -c "echo 'labadmin:LabPass123!' | chpasswd"

# full wipe of the lab (also deletes JumpServer DB via -v + folder delete)
docker compose down -v
Remove-Item -Recurse -Force .\jms

# nuke and start clean
docker compose up -d --build
```

Remember: a password must match in TWO places — the OS user on the target
AND the account secret stored in JumpServer. `docker exec` only fixes the first.
