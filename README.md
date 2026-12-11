# LinuxWebsitesBackup

Self-hosted backup system for Linux web servers → **Synology NAS**, with a
central **web dashboard** that controls all your servers from one place.

```
┌────────────┐   SSH    ┌──────────────┐   rsync/SSH   ┌──────────────┐
│  Dashboard │ ───────► │ Web server 1 │ ────────────► │              │
│  (browser  │ ───────► │ Web server 2 │ ────────────► │ Synology NAS │
│   control) │ ───────► │ Web server N │ ────────────► │  WebBackups/ │
└────────────┘          └──────────────┘               └──────────────┘
```

**Supported server setups (auto-detected, no configuration needed):**

| Setup | Websites found in | Extras backed up |
|-------|------------------|------------------|
| Plain nginx / Apache | roots from the web-server config + `/var/www`, `/srv/www`, `/home/*/public_html`, XAMPP `htdocs` | web server + PHP configs, SSL certs, crontabs |
| **HestiaCP** | `/home/<user>/web/<domain>/public_html` (one archive per site) | HestiaCP panel config & user data (`/usr/local/hestia/conf`, `data`, `ssl`) |
| **CloudPanel** | `/home/<site-user>/htdocs/<domain>` (one archive per site) | CloudPanel's own database (`/home/clp/htdocs/app/data`) |

MySQL/MariaDB and PostgreSQL databases are dumped per-database on all setups
(both panels use standard MySQL — on CloudPanel, root credentials from
`/root/.my.cnf` are picked up automatically).

**Two components:**

| Component | Folder | Runs on | What it does |
|-----------|--------|---------|--------------|
| **Agent** (`webbackup`) | `agent/` | Every web server | Auto-detects websites, MySQL/MariaDB + PostgreSQL databases and server configs, archives them, ships snapshots to the NAS, rotates old ones. Works standalone too (CLI + admin menu). |
| **Dashboard** | `dashboard/` | One server you choose | Web panel: link servers with one password prompt (SSH keys created & installed automatically, agent deployed & configured automatically), run backups/restores with a click, change schedules & retention and push them to selected servers, watch live job logs. |

## Quick start

### 0. Synology NAS — one-time (~5 min)

1. Control Panel → **User & Group** → create user `vpsbackup` (not admin)
2. Control Panel → **Shared Folder** → create `WebBackups`, give `vpsbackup` Read/Write
3. Control Panel → **Terminal & SNMP** → enable **SSH**
4. Control Panel → **File Services → rsync** → enable **rsync service**
5. Control Panel → **User & Group → Advanced** → enable **User Home** service
6. Reachability for remote VPSes: **DDNS + router port-forward** to the NAS SSH
   port, or install **Tailscale** on NAS + servers (recommended, no open ports).
   QuickConnect does *not* work for rsync/SSH.
7. Recommended: Control Panel → Security → Protection → enable **Auto Block**

> DSM note: if key login fails for the backup user, SSH to the NAS as admin once and run
> `chmod 755 /var/services/homes/vpsbackup; chmod 700 /var/services/homes/vpsbackup/.ssh; chmod 600 /var/services/homes/vpsbackup/.ssh/authorized_keys`

### 1. Install the dashboard (on your control server)

```sh
git clone https://github.com/YOURNAME/LinuxWebsitesBackup.git
cd LinuxWebsitesBackup/dashboard
sudo bash install.sh
```

The installer sets up Python (if missing), a private virtualenv, the
dashboard's SSH key, your admin login, and a systemd service. Then open
`http://your-server:8800`.

### 2. In the browser

1. **Settings** → enter the NAS address, port, backup user and folder + your
   default schedule/retention → Save
2. **Servers → + Add a server** — two ways:

   **Option A (recommended): one command on the server.** The Add-server page
   shows a ready-made command like

   ```sh
   curl -fsSL http://PANEL:8800/enroll.sh | sudo bash -s -- http://PANEL:8800 <token>
   ```

   Paste it on any web server: it downloads the agent *from your panel*
   (servers don't need git; the installer adds Python 3), installs it, registers the server with
   the panel and authorizes the panel's SSH key. The server appears on the
   Servers page as **enrolled** — open it, click **Complete setup**, enter the
   NAS user's password once (not stored), and the panel configures the NAS
   target, creates & authorizes the server's NAS key, sets the schedule and
   runs a live test.

   **Option B: link with a root password.** Enter the server's IP + root
   password in the form (used once, never stored) and the panel does all of
   the above itself, including the agent install.
3. Done — the server backs up on schedule. Repeat step 2 for each server.

### Everyday use

| Where | What you can do |
|-------|-----------------|
| Servers page | See all servers with last-backup status at a glance; select servers → **push schedule/retention** to all of them at once |
| Server page | **Backup now** · **Test NAS connection** · **Refresh status** · change this server's schedule · browse snapshots · **Restore** (downloads a snapshot to the server with instructions — never overwrites) · edit the server's config file directly |
| Jobs | Live output of every backup/restore/link with success/failure |
| Settings | NAS connection + defaults for new servers |

### Restore selected website files

1. Open a snapshot and click **Browse & select** beside the website's domain.
2. Browse `public_html` (HestiaCP), or the website's document root. The browser
   receives a file index. **Download** beside a regular file saves its original
   contents to your device. The NAS scans the compressed archive up to that
   file, or the dashboard does the scan over SSH if the NAS lacks Python 3.
3. Click **Restore** beside a file to review just that file. For several items,
   check files or folders as you browse and click **Review selected restore**.
   Check the destination and confirm **Replace selected files on server**.
   The server fetches the website archive and restores the reviewed selection.

Only selected regular files are replaced. Missing selected files/folders are
created, and other live files remain in place. Folder selections include their
regular files and subfolders; symbolic links and special files are skipped.
The restore rejects path traversal and destinations that cross symbolic links,
stages selected contents before changing live files, and retains saved file
permissions, ownership and modification times on Linux.

After updating the dashboard, click **Update backup agent** on each server once.
Open **Server → Maintenance → Update backup agent** and wait for its job to
complete before restoring selected files. Updating the dashboard updates its
local agent bundle; linked servers need their own agent update.
Agent v1.5.0 adds Python 3, the archive helper, domain-based filenames (for example
`wordpress.areviewsapp.com.tar.gz`), and file indexes for faster browsing. Older
path-named archives are still supported and are indexed on demand. Direct
restores require the snapshot's original `files/PATHS.txt` mapping; snapshots
without that mapping can be browsed and downloaded for a manual restore.

Snapshot pages show a separate backup size for each website and each database
dump, including database dumps stored inside a bundle. These are the compressed
download sizes, not live website or database disk usage. Sizes are read from
existing backup files, so older snapshots do not need to be recreated.

For an older snapshot without a file index, the dashboard builds an index on
the NAS when Python 3 and write access are available. It creates a sidecar
`.index.json` file atomically and keeps existing indexes. The archive itself is
unchanged. NASes without these capabilities use the original streaming scan,
which can take several minutes for large backups.

### Dashboard updates and recovery

Job pages update their output and final status automatically every two seconds
without reloading the page. The log follows new output while you are at the
bottom and keeps your place when you scroll up. Interrupted connections retry
automatically; completed jobs stop requesting updates.

Upload the full project to the **Project folder on this server** shown under
**Settings → Dashboard updates**, including `agent/archiveops.py`, templates,
and static assets. Then click **Apply project update**. The updater checks
required files and Python syntax before applying the update and installs the
new entry point after its helper and assets. The one-click updater stages the
files first and rolls them back if replacement fails. Config, database, login,
and SSH keys are kept.

If the panel is offline, log in to the dashboard server as **root** and run
from the uploaded project folder (no sudo is needed in a root session):

```sh
bash update.sh
systemctl status webbackup-dashboard --no-pager -l
journalctl -u webbackup-dashboard -n 50 --no-pager
```

An old one-click updater can miss `archiveops.py` on the first upgrade. The
dashboard now stays online and shows an update notice when that helper is
missing. Apply the complete project again using the new updater. To recover
an already installed version that crashes with `No module named 'archiveops'`,
run `bash update.sh` from the complete project folder.

### nginx / CloudPanel reverse proxy

Use `dashboard/nginx-dashboard.conf.example` inside the dashboard's existing
nginx server block. Replace its existing `location /` block and keep TLS and
certificate-validation rules. Match all example ports to `PORT` in
`/etc/webbackup-dashboard/dashboard.conf`; the default is `8800`, while the
current `serverbackup.areviewsapp.com` deployment uses `8090`.

The explicit `location ^~ /static/` serves the dashboard's CSS and JavaScript.
The explicit `location ^~ /servers/` forwards archive browser pages, downloads,
and restore actions to Flask, including URLs ending in `.tar.gz`. CloudPanel's
generic static-extension rule otherwise returns an nginx 404 before Flask
can handle those pages. Flask still performs authentication and validation.

After saving the nginx configuration, validate and reload it from a root
session:

```sh
nginx -t && systemctl reload nginx
```

Then hard-refresh the dashboard with **Ctrl+F5**. These nginx changes are
separate from the dashboard update button; retain them when editing the site's
CloudPanel vhost.

### Using the agent standalone (no dashboard)

```sh
cd LinuxWebsitesBackup/agent
sudo bash install.sh     # runs an interactive setup wizard
webbackup menu           # admin menu on the server itself
```

See `agent/` — the agent is fully usable by itself; the dashboard just drives
the same commands over SSH.

### Backup resource limits

Scheduled backups, dashboard jobs and manual runs use a default
`BACKUP_CPU_QUOTA="50"` in the agent. On systemd hosts this caps the backup
processes at half of one CPU core, with lower CPU and disk priority. On
other hosts the agent uses lower priority, with no hard CPU quota.

Adjust `BACKUP_CPU_QUOTA` in `/etc/webbackup/webbackup.conf` if needed. Set it
to `0` to disable these controls. To limit network upload separately, set
`BWLIMIT="2048"` for 2 MiB/s. An existing `BWLIMIT="0"` leaves upload speed
unlimited. Hestia's own backup jobs use their separate settings.

## Snapshot layout on the NAS

```
WebBackups/<server-hostname>/<YYYY-MM-DD_HHMM>/
├── files/       <domain>.tar.gz per website; path-based names for system roots
│                <domain>.index.json, PATHS.txt (parent map), ROOTS.txt (root map)
├── databases/   mysql_<db>.sql.gz, pgsql_<db>.sql.gz
├── configs/     etc-configs.tar.gz, packages.txt, root-crontab.txt
└── manifest.txt
```

Every snapshot is self-contained; retention (e.g. 7 recent + 4 weekly +
6 monthly) is applied automatically after each successful upload.

## Security notes

- The dashboard can run commands on your servers — treat it like a master
  key. Firewall its port to your own IP and/or put it behind an HTTPS
  reverse proxy (nginx + Let's Encrypt).
- Server and NAS passwords are used once during linking and never stored;
  afterwards everything is SSH-key based.
- Downloading a snapshot does not change live files. Website/database restores
  and selected-file restores replace live contents only after confirmation.

## Requirements

- **Servers:** any systemd-based Linux with bash (Debian/Ubuntu, RHEL/Alma/
  Rocky; Alpine works for the agent). Root SSH access.
- **Dashboard server:** same — Python 3.8+ (installed automatically).
- **NAS:** Synology DSM 6/7 with SSH + rsync enabled.
