---
title: "Updating a Unit"
url: /docs/deployment/updating-a-unit/
translationKey: docs-deployment-updating-a-unit
docs_section: deployment
source: docs/developers/updating_a_unit.qmd
---

***

This guide is for whoever manages a unit. It covers units on 0.4.0 or later: how to update one, what to do when an update fails, how to roll back, and how to set up the offsite copy and the link to Fisqua. Do not follow it on a unit that runs an earlier release: that unit needs steps that are not described here.

For an ordinary update you need steps 1, 2 and 10. Steps 3 to 6 are for a unit that has volumes without a file name stem, or no offsite copy yet, or whose images are already in the bucket but were not put there by Captua. Step 5 is also for a unit with RAW previews captured before Captua recorded their digests (5.5). **On a unit whose images are already in the bucket but were not put there by Captua, create the upload hold (4.0) before step 2:** otherwise Captua can upload an image again under a second name before step 5 records the first. A short version for a new unit is at the end.

The commands assume a unit installed as `scripts/captua.service` ships: the checkout at `/home/pi/captua`, the service running as `pi`. Run them over SSH as `pi`.

Settings are named `CAPTUA_<X>` in this guide. The older `DTK_<X>` names are still read; the files on a unit (`.env` and `/var/lib/captua/offsite.env`) carry the `CAPTUA_` names. When both names are set, the `CAPTUA_` name wins.

---

## 1. Before the update {#before-the-update}

### 1.1 Check the version and the branch {#note-the-current-revision}

```bash
cat /home/pi/captua/VERSION
git -C /home/pi/captua rev-parse HEAD
sudo cat /var/lib/captua/backups/last-deployed-SHA
git -C /home/pi/captua rev-parse --abbrev-ref --symbolic-full-name '@{u}'
git -C /home/pi/captua status --porcelain --untracked-files=no
```

- `VERSION` must be 0.4.0 or later.
- The two commits must be the same. `update.sh` records the commit in `last-deployed-SHA` as the rollback target, and returns to it if the update fails before the new version is started (7.1). `/var/lib/captua/backups/` is root's alone (mode 0700), so reading it needs `sudo`.
- The fourth command must print `origin/main`. Units run `main`, which moves only at releases, and `update.sh` fetches from the branch's upstream.
- The last command must print nothing. If it lists files, someone changed the code on the unit: find out why before you update. `update.sh` sets such changes aside (2.3).

### 1.2 Check free space {#check-free-space}

```bash
df -h / /var/lib/captua
```

`update.sh` rebuilds the frontend image, reinstalls the backend environment, and writes a compressed database dump to `/var/lib/captua/backups/`. It keeps the five newest dumps and deletes older ones.

### 1.3 The database backup {#the-database-backup}

You do not need to take a backup by hand. `update.sh` takes two `pg_dump`s to `/var/lib/captua/backups/pre-update-<YYYYmmdd-HHMMSS>.sql.gz`. The first is a trial while the unit still serves, which checks `pg_dump` and free space before any downtime. The second is taken after the backend has stopped, so nothing saved before the stop is missing from it; once it is verified, the trial is deleted. Each is refused if it is under 100 bytes. The dumps hold every account's password hash, so they are written mode 0600 in a root-only directory. The dumps already on the unit:

```bash
sudo ls -lt /var/lib/captua/backups/
```

---

## 2. Run the update {#run-the-update}

### 2.1 Run `update.sh` outside the SSH session {#run-update.sh-outside-the-ssh-session}

Make sure nobody captures while `update.sh` is running: it stops the service part-way. Only one update or rollback runs at a time: both take the locks `/run/dtk-update.lock` and `/run/captua-update.lock`, and a second run is refused with the holder's process id.

```bash
sudo systemd-run --unit=captua-deploy --collect /home/pi/captua/scripts/update.sh --yes
```

The script fetches `main` and fast-forwards to it, so the unit needs the internet.

Never run `update.sh` directly in an SSH session. If the connection is lost, the shell sends the script SIGHUP and it stops part-way. Under `systemd-run` it runs as its own transient unit and continues whatever happens to the connection.

`--yes` is required here. `update.sh` asks for confirmation when the update may need internet access, and with no terminal and no `--yes` it aborts.

### 2.2 Install code that is already checked out {#when---no-pull-refuses}

With `--no-pull`, `update.sh` fetches nothing and installs whatever is checked out. Use it only when you have fetched and checked out the code by hand. It skips git only: the script can still need the internet for the backend's environment, the frontend image and the package `avahi-utils`. On a unit with no network at all, add `--offline`: the script then does not try to install that package.

```bash
sudo systemd-run --unit=captua-deploy --collect /home/pi/captua/scripts/update.sh --yes --no-pull
```

It checks the checkout first. Each refusal comes before the script changes anything, and each message ends with the commands that show and fix the problem.

| The message begins | Meaning | Fix |
|---|---|---|
| `✗ --no-pull: tracked files are marked assume-unchanged or skip-worktree` | A tracked file carries a flag that hides its changes, and the message lists the files. If it lists none, git could not read the index. | For each file: `git -C /home/pi/captua update-index --no-assume-unchanged --no-skip-worktree <file>`. Then look at what `git status --short` reports. |
| `✗ --no-pull: the checkout has modified tracked files (changed or staged),` | Tracked files are changed or staged, or git could not check. | Run `git status --short` first. If git gives an error, fix it and discard nothing. If it lists files, copy aside anything worth keeping, commit it, or discard it. The message gives the `reset --hard HEAD` commands that discard every local change to tracked files. |
| `✗ --no-pull: the code checked out (<commit>) does not descend from the version` / `this unit last deployed (<commit>).`, or `✗ --no-pull: could not check whether the code checked out (<commit>)` / `descends from the version this unit last deployed (<commit>).` | The checkout does not descend from the commit in `last-deployed-SHA`, or Git could not check it. Installing it could put code incompatible with the deployed version’s migrations over the database. | To go back to an earlier version, use the rollback (step 8). To install a newer version, check out a commit that contains the deployed one. |

Each refusal says `Nothing has been changed.` The script prints its git commands with `sudo -u pi`; as `pi`, leave that prefix out. The last prints `sudo /home/pi/captua/scripts/rollback-update.sh`.

It also refuses, with nothing changed, when `last-deployed-SHA` is absent, empty, or names a commit that is not in the checkout.

### 2.3 What `update.sh` does {#what-update.sh-does}

In order:

1. Records what is running: the last deployed commit, the frontend image (kept under a `pre-update-<timestamp>` tag), and the backend's `pixi.lock`. These are what it puts back if the update fails.
2. Without `--no-pull` only: fetches the branch's upstream and fast-forwards to it. It refuses a branch that cannot be fast-forwarded. Locally modified tracked files are copied to `/var/lib/captua/local-mods-<timestamp>/` before they are reset; untracked files are never deleted.
3. Rebuilds the frontend image and runs `pixi install --locked` for the backend. The containers and the backend keep running, but the code and the pixi environment on disk are already the new ones.
4. Runs `provision-chdk-usb.sh`, `provision-rclone.sh --advisory`, and `provision-hostname.sh --prepare --advisory`. The second installs the pinned rclone if needed and keeps what `offsite.env` already records. Under `--advisory` it never writes a read key. The third installs what the rename needs (2.5).
5. Takes the trial dump while the unit serves (1.3), and records the rollback target in `/var/lib/captua/backups/pre-update-SHA`.
6. Stops `captua` and checks that no backend process is left, then renames a `digitool` unit to `captua` (2.5).
7. Starts the database alone and takes the dump with the backend stopped.
8. Writes the unresolved record (7.2) and applies the migrations with `pixi run db-upgrade`, then stops the database.
9. Starts `captua` and waits up to 300 seconds for the backend to answer `/health`.
10. Writes the new commit to `last-deployed-SHA`, removes the unresolved record, and relaunches the kiosk: it ends the browser on the unit's own screen, which starts again with the new version.

What `update.sh` does when one of these steps fails is in step 7.

nginx serves the update page while Captua is stopped. Before it stops `captua` (step 6), `update.sh` copies the installed update page to `/run/captua-nginx-page`, which the nginx container mounts read-only. While the page is there and nothing answers behind nginx, nginx answers a page request with the update page, and a request under `/api` with 503 and `{"status":"unavailable","detail":"Captua is stopped for an update."}`. `update.sh` removes the page once the backend answers `/health` (step 9), or when the script ends in any other way. `rollback-update.sh` does the same.

### 2.4 Follow it {#follow-it}

```bash
journalctl -u captua-deploy -f
```

The script has finished when it prints `Update complete!` or one of its failure messages. With `--collect`, systemd removes the transient unit when the script ends; `journalctl -u captua-deploy` still reads its log.

`Update complete!` is printed only after the backend has answered `/health` (step 9 above). Read its start as well:

```bash
curl -s http://localhost:8000/health
journalctl -u captua --since "15 min ago" | grep -E "Volume layout:|Cannot start|Traceback"
```

When the backend dies on a fatal signal, as a crash in a camera library does, Python writes a stack trace of every thread to the journal. Read it with `journalctl -u captua`. `start.sh` sets this (`PYTHONFAULTHANDLER=1`).

`/health` answers `{"status":"ok"}` only once the backend has finished its start; through nginx the same route is `http://localhost/api/health`. `Cannot start: database schema is out of date` or `Cannot start: the database is unreachable` means the backend refused to serve. For the `Volume layout:` lines, see 3.4.

### 2.5 A unit still called digitool {#the-unit-name-digitool-becomes-captua}

Units set up before 0.1.0-beta were called `digitool`. An update renames such a unit to `captua` and keeps `digitool.local` answering. By 0.4.0 most have been renamed: run `hostname` to see. A unit with any other name keeps it.

`update.sh` renames the unit only when its hostname is exactly `digitool` and `.env` has `HOST_IP=digitool.local`. It needs `avahi-utils`, which it installs from apt; when it cannot, the log says `The rename to captua waits for avahi-utils` and the unit keeps its name until a later update. When the rename fails, the log gives the reason on a line that begins with `✗` and then says `(advisory: the unit keeps working under its current name; exit status 0)`; the update goes on. A rollback does not change the name back.

- **Tailscale** takes the machine's name from its hostname unless the name is set. On a unit you reach by its Tailscale name, set that name before the update:

  ```bash
  tailscale status --self
  sudo tailscale set --hostname=<the unit's current Tailscale name>
  ```

- **Two units on one network** cannot both become `captua`: the second finds `captua.local` answering from the first and keeps the name `digitool`. Give it its own name by hand, as in [SD Card Distribution](/docs/deployment/sd-card-distribution/), troubleshooting.

---

### 2.6 The update to 0.5.0: collections become volumes {#the-update-to-0.5.0}

What the interface calls a volume, the database and the API called a collection until 0.4.x. From 0.5.0 they call it a volume too.

**What the update changes.** The update renames the table `collections` to `volumes`, and seven columns: `parent_collection_id` in that table becomes `parent_volume_id`, and `collection_id` becomes `volume_id` in the six tables that refer to a volume. It renames the table's sequence, and the constraints and indexes named after the table and the columns, the same way. It also removes the column `collection_type`, and keeps any value that column held in the volume's archival metadata, under the key `collection_type`. Apart from that value, the update rewrites no stored value: past entries of the activity log, the manifests Captua sends to Fisqua and the volumes' archival metadata keep the word "collection" where they hold it.

**Run it** as any other update (2.1). It needs no extra step.

**If it refuses.** Before it changes anything, the migration compares the objects in the database whose names contain `collection` with the ones the earlier releases create. When they differ, it stops with this message, followed by the list of differences:

```text
Cannot upgrade: the database's objects named after a collection are not the ones this revision expects, so it changes nothing. Differences:
```

The migration runs in one transaction, so a refusal leaves the database as it was. `update.sh` then puts the previous version back and starts it, as in 7.1. Keep the line that contains `Differences:`. This command prints it:

```bash
journalctl -u captua-deploy | grep 'Differences:'
```

A second refusal begins `Cannot upgrade: collection_type is to be kept in archival_metadata before it is dropped` and names the volumes whose archival metadata cannot take the value; as the message says, correct those rows, then upgrade.

**Afterwards.**

- **A page left open from before the update cannot save anything.** The backend refuses every change sent from a page of another version, and answers with this message, followed by its Spanish version:

  ```text
  This page is from an earlier version of Captua, and nothing was changed. Reload the page and try again.
  ```

  Reload the page.
- **Bookmarks and links.** An address of a volume's page under `/dashboard/projects/<project>/collections/<volume>/` is redirected to the same page under `/dashboard/projects/<project>/volumes/<volume>/`. The capture screen and the records to retake still read a volume named with `?collectionId=`. Both are kept until 0.6.0.
- **Scripts that call the API.** The API's volume routes are under `/volumes`, and `/collections` answers `404`. Until 0.6.0, a request that carries `collection_id`, `parent_collection_id` or `target_collection_id` as a query parameter, or `collection_id`, `parent_collection_id` or `collection_type` at the top level of a JSON body, is refused with `400`, and nothing is written. A request that can change something (any method but `GET`, `HEAD` and `OPTIONS`), other than signing in and signing out, is also refused with `400` unless its header `X-Captua-Interface-Version` gives the release the backend runs; the backend gives that release in the header `X-Captua-Backend-Version` of each answer. Change any script of your own that calls the API ([API Reference](/docs/developers/api-reference/)).
- **Exports.** A new export is named `volume_<id>_<timestamp>.zip`. Exports made before the update, named `collection_<id>_<timestamp>.zip`, are still downloaded and pruned. In a new export, `metadata.json` is at schema version 4: the object that describes the volume is named `volume`, and has no `collection_type`.

## 3. Give each volume its stem, then restart {#give-each-volume-its-stem-then-restart}

This step is only for volumes created without a file name stem. When every volume has one, go on to step 4. If the offsite copy is already set up, go on to step 5 if the unit needs it, and otherwise to step 10.

### 3.1 Set the stems {#set-the-stems}

In the interface, open the project, edit each volume (**Edit Volume**) and fill in **FILE NAME STEM**. The rules:

- Lowercase letters and digits joined by single hyphens, at most 27 characters.
- The stem equals the volume's reference code in Fisqua. A stem that differs from the volume's recorded reference code is refused. In **Edit Volume** the message is `The stem has to be the volume's Fisqua reference code, "<code>"; "<stem>" is different. Use "<code>" as the stem.` A `PATCH` to the volume gets `409` with `The reference code '<code>' is not the file name stem '<stem>'; a volume's reference code is its file name stem.` An import rejects the item with `filename_stem_differs_from_reference_code` ("The filenameStem is not the same as the referenceCode.") and goes on with the rest.
- Unique on the unit, and not the directory name of a project.
- Refused while `<projects root>/<stem>/` already holds files that are not this volume's.
- A volume with no stem can be given one at any time, including after it has captured. Once a volume has a stem and has captured, the stem cannot be changed or cleared.

On a volume that already has images, the stem is fixed the moment it is saved. Check each stem against the volume's reference code in Fisqua before you save it.

Setting a stem moves no file. The backend writes new captures into the volume to `<stem>/captures/` at once. Do not capture into a volume that has a rename map until its `adopt-map` and `raise-capture-counter` have been applied (5.1, 5.3): until then the backend can give a capture a number the bucket already holds.

### 3.2 Preview the move (optional) {#preview-the-move-optional}

`python -m app.core.volume_layout --dry-run` prints, as JSON, what the next start would move, and writes nothing. It needs the database up and the backend stopped, so stop `captua`, start the database alone, run it, and stop the database again:

```bash
sudo systemctl stop captua
sudo docker compose -f /home/pi/captua/docker-compose.yml -f /home/pi/captua/docker-compose.pi.yml up -d db
sudo docker compose -f /home/pi/captua/docker-compose.yml -f /home/pi/captua/docker-compose.pi.yml exec -T db pg_isready
cd /home/pi/captua/backend
pixi run python -m app.core.volume_layout --dry-run > ~/volume-layout-dry-run.json
sudo docker compose -f /home/pi/captua/docker-compose.yml -f /home/pi/captua/docker-compose.pi.yml down --remove-orphans
```

Repeat `pg_isready` until it reports that the server is accepting connections. The command exits with `1` when `failed` is not empty and with `2` when it refuses (a journal it cannot complete). Do not start `captua` again here; 3.3 does.

### 3.3 Restart so the backend moves the files {#restart-so-the-backend-moves-the-files}

```bash
sudo systemctl restart captua
```

Do not restart until every stem is right: from this start on, the files of each volume with a stem are in `<stem>/`, and rolling back no longer returns the unit to a usable state (8.3).

At every start, before it serves, the backend moves the existing files of each volume with a stem from the name-based layout into `<stem>/captures/`, `<stem>/previews/`, and `<stem>/thumbnails/`. It works one volume at a time, through a journal in `/var/lib/captua/volume-layout.journal`, and completes an interrupted batch at the next start. Once every volume with a stem is in place, it moves nothing.

### 3.4 Read the `Volume layout:` lines {#read-the-volume-layout-lines}

```bash
journalctl -u captua --since "15 min ago" | grep "Volume layout:"
```

The summary line is written only when something was moved, adopted, or completed. A restart after giving stems to volumes with files, with no summary line, needs checking.

| Line | Meaning |
|---|---|
| `moved N image(s) and pointed M row(s) at files already in volume directories under <root>` | The summary. `M` counts rows whose old path was gone and whose file was found in `captures/` with the capture-time sha256. |
| `image N not moved, left at <path>: <error>` | The backend could not move that file. It left the file and its row as they were and went on with the next image. The row is still out of place, so the backend tries again at its next start. |
| `image N not moved (<reason>): <path>` | The plan skipped the image. Reasons below. |
| `<dir> already holds what is not volume N's, so its files are not moved there: [...]` | `<stem>/` holds entries that belong to no image of the volume. None of the volume's files are moved until those entries are removed. |
| `<root>/<stem> or one of its directories resolves outside the projects root <root>; ...` | A link under `<stem>/` points outside the projects root. Nothing of that volume is moved. |
| `sidecar not yet beside its master, still at <path>` | The backend moved a RAW master but not its preview. It tries the preview again at every start. |
| `file no record references, left where it is: <path>` | A file no row names, in a volume directory or one files were moved out of. Nothing deletes it. Inside `<stem>/`, it blocks later moves of that volume (`stem_dir_occupied`) until it is removed. |
| `temporary file of an interrupted write, left where it is: <path>` | Left in place; it does not block the move. |
| `generated thumbnail no row references, left where it is: <path>` | Left in place; it does not block the move. |
| `no capture checksum is held for image N at <path>; no relocation record is written for its move to <path>` | The file was moved, but the manifest has no checksum for it, so the rename is not recorded there. |
| `no manifest holds a capture record for capture(s) [...] of volume N` | The volume's own manifest lacks capture records that no other manifest holds either. |
| `copied N missing record(s) into volume N's manifest` | Missing capture records were copied in from other manifests. |
| `completing the interrupted batch of volume N` | A batch interrupted by a crash or power loss was finished. |
| `not run, the projects root is not usable: ...` | Nothing was moved. The backend serves. |
| `refusing to serve` | A journal that names another projects root, or a journal or sidecar list that cannot be read. The backend does not start until it is resolved. For another root, activate that storage again and restart. |
| `failed` | An unexpected error. The backend serves unless the failure left a journal. |

The skip reasons:

| Reason | Meaning |
|---|---|
| `stem_dir_occupied` | `<stem>/` holds what is not the volume's (see the table above). |
| `stem_dir_is_project_tree` | `<stem>/` is a live project directory. |
| `stem_dir_outside_projects_root` | `<stem>/` resolves outside the projects root. |
| `no_stem` | The stored stem is not a valid stem. |
| `outside_storage`, `outside_projects_root` | The row's path is not under the active projects root. Uploads made before this layout, under `/var/lib/captua/uploads/`, stay there and are reported this way. |
| `missing` | The row's file is gone and no file in `captures/` matches its capture-time sha256. |
| `row_changed` | The row changed while the move was being planned. |

The journal also holds lines logged at INFO, such as the one for freed files pointed at their new names: the backend sends the INFO lines of its own `app.*` and `capture.*` loggers to stderr, which the journal records, as `<LEVEL> <logger>: <message>` (`app/core/logging_setup.py`). The level is set by `CAPTUA_LOG_LEVEL`, `INFO` by default.

---

## 4. Provision the offsite copy, without restarting {#provision-the-offsite-copy-without-restarting}

### 4.0 Create the upload hold {#create-the-upload-hold}

While `/var/lib/captua/offsite-hold` exists, nothing is sent offsite:

- the backend uploads and lists no image, and stops a run already under way after the object in progress;
- the backend takes no catalogue dump;
- freeing a volume from the card is refused. The free's dry run and restore are not held.

The backend checks for the file at the start of each run, so creating or removing it takes effect at the next run, with no restart. It also holds through a restart caused by a crash, a reboot, or a power cut. The commands in step 5 do not read it. Only the file's existence counts. Its path can be changed with `CAPTUA_OFFSITE_HOLD_FILE`. `GET /system/catalogue-backup` reports it as `held` and `hold_file`. The send to Fisqua and the Fisqua status poll are held too: each answers "held" at its start, with no call to Fisqua and no manifest built (9.3).

Create it before provisioning. On a unit whose offsite copy is already set up and that needs step 5, create it before step 2:

```bash
sudo touch /var/lib/captua/offsite-hold
```

Remove it as the last step (6.2).

### 4.1 The key file {#the-key-file}

Put the unit's key material in a file only root can read, with an editor:

```bash
sudo install -m 0600 /dev/null /root/captua-offsite-key
sudo nano /root/captua-offsite-key
```

with these lines:

```text
KEY_ID=...
APP_KEY=...
BUCKET=...
READ_KEY_ID=...
READ_APP_KEY=...
```

`provision-rclone.sh` prints the same file as a heredoc (`sudo sh -c 'cat > /root/captua-offsite-key' <<'END'`). Typed into an interactive shell, a heredoc's lines, keys included, are saved in that shell's history; an editor keeps them out of it.

| Key | What it is |
|---|---|
| `KEY_ID`, `APP_KEY` | The unit's write key, `captua-<n>-write`: `listBuckets`, `listFiles`, and `writeFiles`. No `readFiles` and no `deleteFiles`, so a stolen unit can neither download nor erase the archive. |
| `BUCKET` | The unit's bucket (table below). |
| `READ_KEY_ID`, `READ_APP_KEY` | Optional. The unit's read key, `captua-<n>-read`: `listBuckets`, `listFiles`, and `readFiles`. It must differ from the write key. Without it, restoring a freed volume is unavailable. |

Both keys are scoped to the unit's bucket and its tenant prefix. `provision-rclone.sh` asks only for `writeFiles` and `listFiles` on the write key and `listFiles` and `readFiles` on the read key; the units' keys also carry `listBuckets`. No key without it has been tried, so it is not known whether rclone needs it. The file's mode is 0600 and its owner root.

For the link to Fisqua, the same file holds `FISQUA_TOKEN=<token>`, the token Fisqua issued for this unit: exactly 64 lowercase hexadecimal characters (9.2).

#### Units and tenants {#units-and-tenants}

Each unit has its own tenant and its own pair of keys. Several units can share a bucket. Whoever manages the offsite storage records, for each unit:

| Unit | Tenant (`--tenant`) | Bucket (`BUCKET`) | Keys |
|---|---|---|---|
| `captua-<n>` | `<tenant>` | `<bucket>` | `captua-<n>-write`, `captua-<n>-read` |

Never print a key id or an application key in a log, a ticket, or this guide.

Never pass a key as an assignment in front of `sudo`: it becomes part of sudo's command line, which any local user can read from `/proc/<pid>/cmdline`.

### 4.2 Run the provisioning script {#run-the-provisioning-script}

```bash
sudo CAPTUA_OFFSITE_KEY_FILE=/root/captua-offsite-key \
    /home/pi/captua/scripts/provision-rclone.sh \
    --tenant <tenant> \
    --dump-recipient <age-recipient>
```

- `--tenant` is the prefix every object of the unit is keyed under, and the unit's slug in Fisqua. The script refuses a value that is not 1 to 63 lowercase letters, digits, and single hyphens, starting with a letter and not ending with a hyphen, or that is one of `platform`, `www`, `api`, `admin`, or `app`. Replacing a tenant already recorded also needs `--change-tenant`.
- `--dump-recipient` is the age public key the catalogue dumps are encrypted to, `age1` followed by 58 characters. Every unit uses the same recipient; whoever holds its private key gives it to you. The script refuses a private key. The private key never goes on the unit.
- `--fisqua-env production` or `--fisqua-env staging` turns on the link to Fisqua, with `FISQUA_TOKEN` in the key file (9.2).
- The tenant, the dump recipient, the Fisqua environment, and the Fisqua token are kept on later runs that do not give them, including the run inside every update.

Before it probes the bucket, the script checks that `api.backblazeb2.com` answers. Any HTTP answer counts, an error status included; only a connection that cannot be made skips the probes, and the script then says so. The probes are what test the credentials: the script lists the tenant prefix once with the write key and, when this run wrote a read key, once with the read key. A listing that fails prints a warning and does not stop the run. With no tenant recorded, the write probe lists the bucket and the read probe is skipped.

The script writes the rclone config at `/var/lib/captua/rclone.conf` (the upload remote, and `[b2read]` when a read key is given) and writes `/var/lib/captua/offsite.env` whole, both `0600` and owned by `pi`. It never replaces an existing credential. It does not start, stop, or restart `captua`.

If it reports `/var/lib/captua/rclone.conf already exists and was NOT replaced`, the key material was not used and `offsite.env` was not written, so nothing was recorded, the tenant and the recipient included. Resolve it before step 5: the script prints the command that moves the file aside. Then run the command in 4.2 again, with `--tenant` and `--dump-recipient`; the re-run line the script prints leaves both out, and nothing recorded them.

When the run has succeeded, remove the key file:

```bash
sudo rm /root/captua-offsite-key
```

### 4.3 Check what was recorded {#check-what-was-recorded}

```bash
sudo sed 's/^CAPTUA_FISQUA_TOKEN=.*/CAPTUA_FISQUA_TOKEN=(not shown)/' /var/lib/captua/offsite.env
```

The `sed` prints the file with the Fisqua token replaced, so the token does not reach the screen. The file records its keys under their `CAPTUA_` names. It holds `CAPTUA_RCLONE_BIN`, `CAPTUA_OFFSITE_REMOTE`, `CAPTUA_OFFSITE_TENANT`, and `CAPTUA_OFFSITE_DUMP_RECIPIENT`; `CAPTUA_OFFSITE_READ_REMOTE` when a read key was given; `CAPTUA_RCLONE_CONFIG` when the run established the rclone config's path; and `CAPTUA_FISQUA_TOKEN` and `CAPTUA_FISQUA_ENV` on a unit with the link to Fisqua (9.2).

### 4.4 Why nothing uploads yet {#why-nothing-uploads-yet}

The backend reads `.env` and `/var/lib/captua/offsite.env` once, when its settings are built at import; a key in `offsite.env` wins over the same key in `.env`. The upload and dump schedules are started at boot. The running backend therefore keeps the settings it started with, which have no tenant, and uploads nothing until it is restarted in step 6.

Each command in step 5 is a new process, which builds its settings at its own start and so reads the new `offsite.env`. That is what lets step 5 list the bucket and record keys before the first upload.

A backend restarted before step 6, by a crash, a reboot, or a power cut, reads the tenant. The hold (4.0) is what keeps it from uploading then.

### 4.5 Offsite bandwidth {#offsite-bandwidth}

The backend runs the image uploads, the catalogue dump uploads, and the restores of freed files under one bandwidth cap, `CAPTUA_OFFSITE_BWLIMIT`, passed to rclone as `--bwlimit`. Bucket listings and calls to Fisqua are not capped. The default is `750k`, 750 KiB/s, a setting in use over a link of about 12 Mbit/s. For another site, measure the uplink in Mbit/s, divide by 8 for MB/s, and take about half: an uplink of about 25 Mbit/s gives about 3 MB/s, and half of that is `1.5M`.

Set it in `/home/pi/captua/.env`, under the `CAPTUA_` name the unit's files keep; `provision-rclone.sh` does not write it:

```bash
CAPTUA_OFFSITE_BWLIMIT=1.5M
```

The backend reads it at start. If you are following steps 4 to 6, set it before step 6, and the restart in 6.1 applies it. Otherwise, restart captua: `sudo systemctl restart captua`.

### 4.6 From Settings, without a terminal {#from-settings}

An administrator can enter the offsite settings in **Settings › Offsite copy**, under "Offsite settings", in place of 4.1 to 4.3. This path does not fit the order of this guide:

- Captua refuses to save while the upload hold (4.0) exists: "The offsite copy is on hold on this unit. The settings can be saved once the hold is lifted."
- After a save, Captua restarts the backend, which then reads the new settings (4.4). When it cannot restart it at that moment, for example because someone started a capture during the save, it asks you to restart the unit.
- It writes no read key and no Fisqua token. A unit linked to Fisqua gets its settings from Fisqua (9.2), and Captua refuses the save there.

The card shows the saved bucket, tenant, key ID and catalog public key. It never shows the application key. There are two ways to enter the settings:

- **From a USB stick.** Click "Download the template" and fill it in on a computer. Save it as `captua-offsite.txt` at the top level of a USB stick formatted as FAT32 or exFAT. Plug the stick into the unit and mount it in **Settings › Storage**. Choose it under "USB stick" and click "Import from a USB stick". The file holds one `KEY=value` line for each of `BUCKET_NAME`, `APPLICATION_KEY_ID`, `APPLICATION_KEY`, `TENANT` and `CATALOGUE_PUBLIC_KEY`, each exactly once. Blank lines and lines that start with `#` are allowed. The file is at most 4096 bytes. Captua does not import a file it could not delete from the stick afterwards. After a successful save, Captua deletes the file and says so. If it cannot, it shows "Captua could not delete the file from the stick. Delete it yourself before the stick leaves the unit."
- **By hand.** Click "Enter by hand", fill in "Bucket", "Key ID", "Application key", "Tenant" and "Catalog public key", and click "Check and save".

Captua checks each value against the rule `provision-rclone.sh` applies to it, and refuses a value that contains an age private key. Before it writes anything, it lists `<bucket>/<tenant>` with the keys given. It then runs `provision-rclone.sh` as `pi`, checks that the unit's own saved configuration can list the bucket, and restarts the backend. While this runs, which can take several minutes, Captua shows "Checking the bucket…". When it ends, Captua shows "Saved. A restart of Captua is in progress; it takes about a minute. After the restart, Captua will use the new settings.", "Saved. Restart the unit to use the new settings.", or "These are already the unit's settings. Nothing was changed."

Captua refuses the save, and says why, when:

- the unit is linked to Fisqua;
- the tenant differs from the one the unit already writes under. The tenant cannot be changed here;
- the key ID differs from the one stored, unless "Replace the stored key" is checked;
- a capture, an offsite job or a link to Fisqua is in progress;
- the hold exists;
- the unit must be restarted first, after an earlier run of `provision-rclone.sh` from Captua.

The application key appears in no response, log or audit entry. Captua records each save in the system log as `offsite_settings_saved` or `offsite_settings_refused`.

---

## 5. One-time commands {#one-time-commands}

These commands are for a unit whose images were copied to the bucket, or removed from the card, by something other than Captua, and for RAW previews captured before Captua recorded their digests. On any other unit, go on to step 6. The upload hold (4.0) must exist before you begin.

Run each command first without `--apply`, which writes nothing and prints the report as JSON, and then with `--apply`. Run them as `pi`, from `backend/`, where the backend finds `../.env`:

```bash
cd /home/pi/captua/backend
pixi run python -m app.core.image_upload <command> ... [--apply]
```

Exit codes: `0` with the report; `2` with `error: <reason>`, or with a usage message for a mistyped command; `1` with a Python traceback for any other failure. The database must be up, so leave `captua` running.

The reports can be long. Send each to a file and read it there:

```bash
pixi run python -m app.core.image_upload adopt-map /path/to/map.json > ~/adopt-map-<stem>-dry.json
```

`adopt`, `adopt-map`, and `backfill-preview-digests` hash the files on the card in the dry run as well as with `--apply`, so both runs take time on a large volume, and an SSH disconnect stops them. Under `systemd-run` they survive a disconnect. Send the report to a file, truncated at each run, and errors to the journal:

```bash
sudo systemd-run --unit=captua-adopt --collect --uid=pi \
    --working-directory=/home/pi/captua/backend \
    --property=StandardOutput=truncate:/home/pi/adopt-map-<stem>.json \
    --property=StandardError=journal \
    /home/pi/.pixi/bin/pixi run python -m app.core.image_upload adopt-map /path/to/map.json --apply
journalctl -u captua-adopt -f
```

### 5.1 `adopt-map`, once per rename map {#adopt-map-once-per-rename-map}

Only if the archive's images were copied into the bucket under contract names. The rename map is the contract 1.1 JSON file that lists, for one volume, the key each capture and preview was copied to.

```bash
pixi run python -m app.core.image_upload adopt-map /path/to/map.json
pixi run python -m app.core.image_upload adopt-map /path/to/map.json --apply
```

Each entry that passes every check is recorded as the frozen key of its image, verified, with no upload, whether or not the file is still on the card. An entry that fails any check is listed under `refused`, with its reason, and nothing is recorded for it.

The whole map is refused, with `error: <reason>` and nothing written, when:

- the file cannot be read or is not JSON, or is not a JSON object;
- its `contract`, `version`, or `kind` is not `fisqua-captua-exchange`, `1.1`, and `rename-map`;
- it has no `volume` or `destination` object, or `entries` is not a list;
- no volume on the unit has both its `volume.captuaCollectionId` and its `volume.stem`;
- `CAPTUA_OFFSITE_REMOTE` is unset or not `<remote>:<bucket>`, or its bucket is not `destination.bucket`;
- `destination.root` is not a key prefix;
- `CAPTUA_OFFSITE_TENANT` is unset or invalid, or is not the first segment of `destination.root`;
- a bucket listing does not answer.

Read `refused` and `refused_counts` in the dry run. Resolve every refused entry whose image is still on the card before the backend starts uploading in step 6: the uploader would otherwise upload that file at a second key, its name on disk. Apply every map before 5.2, so that `adopt` does not record a key a map names differently.

### 5.2 `adopt <prefix>`, for objects not in a map {#adopt-prefix-for-objects-not-in-a-map}

```bash
pixi run python -m app.core.image_upload adopt <prefix>
pixi run python -m app.core.image_upload adopt <prefix> --apply
```

`<prefix>` is relative to `CAPTUA_OFFSITE_REMOTE`. The command lists it, hashes each image of a volume with a stem that has no key yet, and records a listed object as the image's key when exactly one object carries the same SHA1. Ambiguous matches and keys already held are reported, not recorded. It only matches files still on the card.

The command does not check the tenant, but give it a prefix under the tenant (`<tenant>/...`). A free lists each key's directory and lists nothing outside the tenant prefix, so a volume with a key adopted outside it can never be freed.

### 5.3 `raise-capture-counter <stem> <counterAfter>` {#raise-capture-counter-stem-counterafter}

For each volume whose map issued capture numbers outside the unit, raise the counter to the map's `volume.counterAfter`, so the next capture takes the number after it:

```bash
pixi run python -m app.core.image_upload raise-capture-counter <stem> <counterAfter>
pixi run python -m app.core.image_upload raise-capture-counter <stem> <counterAfter> --apply
```

The counter never decreases: a value below the current one is refused.

### 5.4 `mark-freed <stem>` {#mark-freed-stem}

For each volume whose files were removed from the card by hand:

```bash
pixi run python -m app.core.image_upload mark-freed <stem>
pixi run python -m app.core.image_upload mark-freed <stem> --apply
```

It marks as freed each absent file whose verified object a fresh listing shows with the same SHA1. It deletes nothing. An absent file the bucket does not account for is listed under `unaccounted` and left unmarked.

Run it only with the volume's storage mounted at the active projects root. The command judges a file absent when it is not at its path, so a volume on an external drive that is not mounted reads as entirely absent.

### 5.5 `backfill-preview-digests <stem>` {#backfill-preview-digests-stem}

For each volume with RAW masters:

```bash
pixi run python -m app.core.image_upload backfill-preview-digests <stem>
pixi run python -m app.core.image_upload backfill-preview-digests <stem> --apply
```

It records the sha256 of each RAW preview captured before previews were listed in the capture record, by appending a `preview_digest` record to the volume's `metadata/manifest.jsonl`. A free refuses a preview with no digest (`no_preview_digest`), so run this before the first free. The digest is computed from the file on the card: a preview removed before its digest was recorded is reported as `missing` (or `freed`) and cannot be backfilled.

---

## 6. Restart and check {#restart-and-check}

### 6.1 Restart {#restart}

```bash
sudo systemctl restart captua
```

The backend now reads the tenant and starts both schedules; they send nothing until the mode allows it (6.2a). The backend runs each one first `CAPTUA_OFFSITE_BACKUP_DELAY` seconds after the start (300 by default), and again `CAPTUA_OFFSITE_BACKUP_INTERVAL` seconds after each run ends (1800 by default).

### 6.2 Remove the hold {#remove-the-hold}

As the last step, remove the hold created in 4.0:

```bash
sudo rm /var/lib/captua/offsite-hold
```

The backend starts uploading at its next scheduled run, with no restart.

### 6.2a Set the unit's mode {#set-the-units-mode}

A unit runs in one of three modes: "Scanner only", in which nothing leaves the unit; "Offsite copy only", in which the images and the catalogue are copied to the bucket; and "Fisqua", which adds the link to Fisqua. The backend sets the mode once, at its first start, from what is configured then: "Offsite copy only" when the offsite copies of the images and of the catalogue, with its age recipient, are configured; "Fisqua" when the link to Fisqua is configured as well; and "Scanner only" otherwise. A unit started before its offsite copy was provisioned is therefore in "Scanner only", and stays in it after the restart in 6.1: the backend uploads nothing and sends nothing to Fisqua.

After 6.2, open **Settings › This unit** with an administrator account and choose "Offsite copy only" or "Fisqua". Captua refuses the switch, and names each missing item, while the offsite copy or the catalogue's offsite copy (with its age recipient) is not configured. For "Fisqua", Captua also refuses it while the link to Fisqua is not configured, while the offsite hold exists, and when Fisqua cannot be reached or does not accept the switch: Captua tells Fisqua of the switch before it makes it.

Captua keeps on the unit every volume created in "Scanner only" mode: it copies none of their images offsite and sends none of their manifests to Fisqua. When you switch the unit from "Scanner only" to another mode while it keeps such volumes, choose, under **Volumes Captua keeps on this unit**, **Include them** or **Keep them here**. Captua does not change the mode until you choose.

Once the mode is set, the check in 6.3 also requires `mode_allows` and `images.mode_allows` to be `true` in the modes "Offsite copy only" and "Fisqua", and `fisqua.mode_allows` in "Fisqua".

### 6.3 Check {#check}

- **Each volume's received indicator.** On the volume's page, the offsite line is `Uploading: N of M files verified, P pending` while the upload is under way, and `Stored offsite: N of N files verified` once every object is verified. `N files need attention` means objects were refused: the bucket holds a different file at the key (`remote_differs`), or the file's sha256 is not the one its capture record holds (`fixity`). A refused object is not retried. `GET /volumes/{id}/offsite` returns the same counts.
- **The unit's offsite state.** The **Settings** page's **Offsite copy** section and the indicator in the dashboard read `GET /system/catalogue-backup`. From the unit:

  ```bash
  read -rs -p "Password: " PW; echo
  TOKEN=$(PW="$PW" python3 -c 'import json,os; print(json.dumps({"username": "<admin>", "password": os.environ["PW"]}))' \
    | curl -s -X POST http://localhost:8000/auth/login -H "Content-Type: application/json" -d @- \
    | python3 -c 'import sys,json; print(json.load(sys.stdin)["access_token"])')
  unset PW
  curl -s http://localhost:8000/system/catalogue-backup -H "Authorization: Bearer $TOKEN"
  ```

  `read -rs` keeps the password off the screen and out of the shell history, and the request body goes through a pipe, so the password is never on a command line.

  `held` is `false`; `enabled` and `images.enabled` are `true`; `mode_allows` and `images.mode_allows` are `true` as well (6.2a); `images.misconfigured` is `null`; `last_verified_at` fills in once the first dump is verified. A missing or invalid dump recipient is not shown here: `enabled` stays `true` and `last_verified_at` does not advance, and each run writes `catalogue_backup_failed` to the system log.

### 6.4 Free one volume first {#free-one-volume-first}

Free nothing until a catalogue dump has been verified: `last_verified_at` in 6.3 is not `null`. Then choose one volume whose offsite line is `Stored offsite`. As an admin, open it, choose **Space on the SD card**, then **Free space on the SD card**. Captua first asks the backend for the dry run (`GET /volumes/{id}/offsite/free`) and lists in the dialog what would be freed, and each file that would stay on the card with its reason. The dry run changes nothing. Confirm with **Free space** only when that list is what you expect.

Before it removes any file, the backend recomputes the SHA1 of every file, then lists the bucket again, each key's directory once. A file that fails either check stays on the card and is listed with a reason. The thumbnails stay, so the volume can still be browsed. A freed file can be restored by an admin with **Restore to the SD card**, which needs the read key from 4.1.

---

## 7. If `update.sh` fails {#if-update.sh-fails}

### 7.1 What `update.sh` does on a failure {#what-update.sh-does-on-a-failure}

- **Before the service stop.** It puts the checkout, the frontend image, and the pixi environment back to the version still running, and does not restart the service. The database has not been touched.
- **After the stop, before the new version is started.** It puts back the code, the frontend image, and the pixi environment. If a migration had begun, it restores the database from the dump taken with the backend stopped, and from no other. It then starts the previous version and reports it online only once the backend answers `/health`. When the new commit is on no remote branch, it is kept as a local branch `failed-update/<timestamp>`.
- **After the new version has been started.** Nothing is restored automatically: the new version may have saved data. The script stops `captua`, leaves the unit stopped on the new code and the migrated database, writes the unresolved record, and prints the rollback command with its warning that everything written since the dump is discarded.

Reinstalling the previous pixi environment needs the conda registry when `pixi.lock` changed in the update, unless every package is still in pixi's cache. The script says so when it cannot.

After a restore, the local branch names the previous commit. Once the cause is fixed, run the update again as in 2.1.

### 7.2 The unresolved record {#the-unresolved-record}

When an update cannot leave code and database in agreement, `update.sh` writes `/var/lib/captua/backups/unresolved-deployment` and creates the flag `/etc/captua/unresolved-deployment`. A systemd drop-in, `/etc/systemd/system/captua.service.d/unresolved.conf`, makes `ConditionPathExists=!/etc/captua/unresolved-deployment` a start condition of `captua`, so systemd does not start `captua` while the flag exists, on a restart or a reboot. `install-service.sh` installs the drop-in, and `update.sh` installs it whenever it writes a record.

While the flag exists, `sudo systemctl restart captua` exits with `0` and does not start `captua`; `systemctl status captua` shows the start condition as unmet.

While the record exists, `update.sh` refuses to run. It prints the record, its age, and whether `captua` has been started since it was written, and names the way forward.

```bash
sudo cat /var/lib/captua/backups/unresolved-deployment
```

| `kind` | What happened | What to do |
|---|---|---|
| `started-failed` | `update.sh` failed when it was about to start the new version, or after it had started it. The code is the new version's and the database is migrated for it. | Either run the recorded rollback command, which returns code and database to the previous version and discards everything written since the dump, or, once the cause is fixed, `update.sh --resolve-forward` (7.3). If files have moved into `<stem>/captures/` since the dump (3.3), the stem guard refuses the rollback (8.0a); use `--resolve-forward`. |
| `migrated-not-restored` | `update.sh` failed after the migration began, and the code was not moved back, or only part-way. The database may be migrated or partly migrated. | The recorded rollback command, once whatever stopped the code from moving is cleared; or `--resolve-forward` if the code is exactly the failed commit and the database is at its head. |
| `restore-failed` | The database was dropped for a restore, and loading the dump failed or was cut off. The database may be empty or partly restored. Also written by a rollback cut off after its drop. | Only the recorded rollback command. `--resolve-forward` refuses this kind. |
| `restore-refused` | `update.sh` failed after the migration, and refused the restore before anything was dropped (a backend was running, or the start guard could not be put in place). The code is back on the previous commit; the database is as the migration left it. | Only the recorded rollback command. `--resolve-forward` refuses this kind. |

The record names the rollback command in its `rollback-command` line, beginning with `sudo`. Run it under `systemd-run`, as `update.sh` runs: drop the leading `sudo` and prefix the rest with `sudo systemd-run --unit=captua-rollback --collect`. The rollback ignores SIGHUP only from its database step on, so a lost SSH connection can stop it earlier. For example:

```bash
sudo systemd-run --unit=captua-rollback --collect \
    /var/lib/captua/rollback-update.sh --project-root=/home/pi/captua --yes /var/lib/captua/backups/pre-update-<YYYYmmdd-HHMMSS>.sql.gz
journalctl -u captua-rollback -f
```

A successful rollback removes the record and the flag. If the rollback refuses because the checkout has modified files, clear them first.

**A flag without a record.** `update.sh` refuses, and `captua` does not start. Find out which version the code is on and whether the database matches it (the failed run's output, `systemctl status captua`). When they agree, remove the flag: `sudo rm /etc/captua/unresolved-deployment`.

### 7.3 `update.sh --resolve-forward [--no-start]`

Use it to keep the version that failed, once the cause is fixed and you would rather not discard what it saved. Use the rollback (step 8) to return to the previous version.

```bash
sudo systemd-run --unit=captua-deploy --collect /home/pi/captua/scripts/update.sh --resolve-forward
```

It changes nothing until every check passes:

- `HEAD` is exactly the record's `failed-commit`;
- no tracked file is modified;
- `captua` and every backend process are stopped;
- with only the database container running, the database's `alembic_version` equals the migration head of the backend checked out.

Then it writes the commit to `last-deployed-SHA`, removes the record and the flag, starts `captua`, waits for `/health`, and relaunches the kiosk. With `--no-start` it records the version and leaves the unit stopped, so that a fixed commit can then be deployed with an ordinary update. It refuses the `restore-failed` and `restore-refused` kinds, and refuses to run when there is no record.

---

## 8. Rollback {#rollback}

### 8.0 Before you roll back {#before-you-roll-back}

If `/var/lib/captua/backups/unresolved-deployment` exists, run the rollback command it records, under `systemd-run` as in 7.2: the rollback refuses any other commit or dump while the record exists. Otherwise:

```bash
sudo ls -lt /var/lib/captua/backups/
sudo cat /var/lib/captua/backups/pre-update-SHA
journalctl -u captua-deploy | grep -A1 "Backing up the database with the backend stopped, to:"
```

The last command gives the dump this update took with the backend stopped. Check that it is in the listing and that `pre-update-SHA` names the commit `last-deployed-SHA` held in 1.1. Name that dump on the command line rather than relying on the newest one:

```bash
sudo systemd-run --unit=captua-rollback --collect \
    /home/pi/captua/scripts/rollback-update.sh --yes /var/lib/captua/backups/pre-update-<YYYYmmdd-HHMMSS>.sql.gz
journalctl -u captua-rollback -f
```

`--yes` is required for the same reason as in 2.1: with no terminal, the script aborts at its confirmation. With `--yes` it drops and restores the database without asking. The rollback takes the same lock as `update.sh` (2.1).

If the rollback stops part-way, run it again from the copy it keeps outside the checkout:

```bash
sudo systemd-run --unit=captua-rollback --collect \
    /var/lib/captua/rollback-update.sh --project-root=/home/pi/captua --yes /var/lib/captua/backups/pre-update-<YYYYmmdd-HHMMSS>.sql.gz
```

The rollback installs the pixi environment for the restored lock file itself, before it starts `captua` (8.1); that needs the network for any package that is not in pixi's cache. From 0.5.0, when the rollback cannot put back the frontend image recorded for the restored version, it builds the image from the restored code, which needs the npm registry (8.1).

### 8.0a The stem guard {#a-the-stem-guard}

Before the script changes anything, it checks whether the restored catalogue would point at files that are not there:

- It reads every image path in the backup and looks for the file on disk, resolving a relative path as the backend does, against `/home/pi/captua/backend`. A master freed to offsite storage is not counted. A volume with any image missing is at risk.
- It asks the current database for volumes with a stem, and counts only those whose stem directory exists. It looks under the projects root named in `/var/lib/captua/storage-override.json` and under the default root (`PROJECTS_ROOT`, or `<CAPTUA_DATA_DIR>/projects`); a relative root is resolved under `/home/pi/captua/backend`, as the backend resolves it. A volume with a stem directory that the backup does not have is at risk: it would be gone from the catalogue, its files left in the directory.
- If the backup's image or record rows cannot be read, every volume with a stem directory is listed, and the message says some of them may be safe.

If any volume is at risk, the script refuses with nothing changed and writes the list to `/var/lib/captua/backups/rollback-stems-at-risk`, root's and mode 0600. The file begins with `#` header lines (the dump, whether the loss was accepted, how the dump was checked), then a tab-separated table with the columns `id`, `name`, `filename_stem`, `images_missing`, `images_total`, and `example`. The message begins:

```text
✗ Restoring this backup may cut volumes off from their files:
```

and ends:

```text
  Nothing has been changed. To roll back anyway, accepting this, run the
  same command again with --accept-lost-stems.
```

With `--accept-lost-stems`, the script goes on, records `accepted: yes` in the list and `lost-stems-accepted:` with the list's path in the record it writes before dropping the database.

The script starts the database container itself if it is not running. It refuses when that fails or a query fails: `✗ Could not check the current database for volumes with a stem directory`. Make the database reachable and run it again: start `captua`, or, if the unresolved flag keeps `captua` from starting, start the database container alone (`sudo docker compose -f /home/pi/captua/docker-compose.yml -f /home/pi/captua/docker-compose.pi.yml up -d db`). Three states are not refusals: a database that does not exist, which an interrupted restore leaves, holds no volume; a database with no volumes table and no schema version (`alembic_version`) holds none either; and a schema from before stems has no stem directories. In each, the backup's own images are still checked. From 0.5.0, the script looks for the volumes table under both of its names: `volumes` from 0.5.0, `collections` before.

From 0.5.0, a database that has a schema version but neither a `volumes` nor a `collections` table is a refusal, with nothing changed:

```text
✗ The current database has a schema version (alembic_version) but neither
  a volumes nor a collections table, so this script cannot tell which
  volumes the restore would cut off from their files. The rollback is
  refused with nothing changed. Check the database by hand before running
  this again.
```

A rollback script from before 0.5.0 treats such a database as one with no volumes table.

No command recovers a volume after an accepted loss.

### 8.1 What it restores {#what-it-restores}

1. It checks that the checkout is clean and that the pre-update commit is present, and stops with the unit still running if not. It keeps a copy of itself at `/var/lib/captua/rollback-update.sh`.
2. It stops `captua`.
3. It checks out the commit in `/var/lib/captua/backups/pre-update-SHA`. With no recorded commit, the code is left as it is.
4. It drops the database and restores the newest `pre-update-*.sql.gz`, or the dump named on the command line.
5. From 0.5.0, it ends every sign-in session. Each account has a sign-in generation (`users.token_version`), and the backend refuses a session whose generation is not the account's current one. The restored database holds the backup's generations, so a session from before the rollback could be accepted again. The script raises every account's generation above any value such a session can carry, so everyone signs in again. A database restored from a version before 0.3.1 has no generation, and its sessions are left as they are. The summary reports the step on one of three lines:

   ```text
   Sign-in:   everyone has been signed out; every session from before the rollback is ended
   Sign-in:   everyone has been signed out, but sessions from before the rollback may still be valid (see above)
   Sign-in:   sessions NOT ended; sessions from before the rollback may still be valid (see above)
   ```

   The second means that the script could not read the generations the database held before the restore: a session from before this rollback stays valid only if, in an earlier rollback on this unit, the script gave the account the value this rollback sets. If the unit has been rolled back before, run the SQL statement printed in the warning after the script has finished the rollback. The third means that the restored database has no generation, or that the change failed. When the change failed, the warning above the summary says to have each person sign out, or to run the SQL statement it gives once the rollback has finished.
6. From 0.5.0, it removes files made for the database it replaced. The restored database gives the next images and volumes the ids given since the backup, so a reduced preview named by such an id would be shown for the new image, and an export so named offered for the new volume. The script empties `<projects root>/.captua-full-size/`, which holds full-size files fetched from the offsite copy for images of the replaced database; they can be fetched again. It removes each reduced preview, `<stem>/thumbnails/img<N>_1600.jpg`, whose `N` is above the restored database's last image id, and each export, `volume_<N>_*.zip` or `collection_<N>_*.zip`, whose `N` is above its last volume id. It prints:

   ```text
   ✓ Removed the full-size files fetched before the restore from <directory>.
   ✓ Removed <n> reduced preview(s) of images whose ids the restored database has not given yet (above <id>).
   ✓ Removed <n> export(s) of volumes whose ids the restored database has not given yet (above <id>).
   ```

   When the script cannot read a last id, it removes nothing of that kind and says so. When it cannot read a projects root, as when the drive named in the storage override is disconnected, it names the root and removes nothing in it; once the root can be read again, remove the reduced previews the message names by hand. A file the script cannot remove is reported, and the rollback goes on.
7. It puts back the frontend image recorded for the restored version, when the record names it and the image is still on the unit. From 0.5.0, when it cannot, and the code was rolled back, it builds the frontend image from the restored code, as `update.sh` builds it. The build needs the npm registry; when it fails, the image is left as it is.
8. When the code was rolled back, it runs `pixi install --locked` for the restored `backend/pixi.lock`, as the update does, unless the update's record shows that the restored lock file is the one the update installed. This needs the network for any package that is not in pixi's cache. A 0.4.x rollback script runs the install only when the record shows that the two lock files differ.
9. It removes the unresolved record and flag, starts `captua`, relaunches the kiosk, and waits up to 300 seconds for the backend to answer `/health`. It then reports, component by component, whether the pixi environment and the frontend image correspond to the restored version.

In the summary, the pixi environment's line reads `corresponds to the restored version (installed again for the restored backend/pixi.lock)` after step 8, or `does NOT correspond: the install for the restored backend/pixi.lock failed; it needs the network when packages are missing from pixi's cache.`, followed by the command to run. The frontend's line reads `corresponds to the restored version (the running frontend image is the one recorded when <commit> was deployed)` when step 7 put the image back, and `corresponds to the restored version (built again from the restored code)` after a build. When the build fails, the line begins `UNKNOWN:`, contains `the build from the restored code failed, and it needs the npm registry`, and is followed by the command to run once the unit can reach the registry. With a rollback script from before 0.5.0, when there is no record of the frontend image that served the restored version, the frontend's line reads `no record of which image was serving when <commit> was deployed; the image was left as it is.`; from 0.5.0, that text appears only after `UNKNOWN:`, when the build has failed too.

It does not touch `/var/lib/captua/offsite.env`, the rclone config or the bucket, nor the unit's name (2.5), `.env`, `/etc/hosts`, or avahi. Of the files Captua keeps for its volumes, it removes only those that step 6 names, from 0.5.0; a rollback script from before 0.5.0 removes none of them.

### 8.2 What it loses {#what-it-loses}

Everything written to the database after the dump: captures (their files stay on the card, named by no row), stems given in step 3, keys recorded by `adopt-map` and `adopt` in step 5, counter raises, uploads recorded in step 6, and freed state.

Never roll back after a volume has been freed. The freed files are no longer on the card, the restored database names them as present, and the records that would let an admin restore them from the bucket are gone.

Colour card shots taken after the dump are lost from the database in the same way, and their files stay in the volume's calibration folder, `<stem>/calibration/` under the projects root. In a volume where a colour card set was photographed or retaken after the backup, a file in that folder can have no row in the restored database, or a row made for an earlier shot. A version before 0.5.0 numbers the next set from the database and can replace a file already on disk. The rollback does not reconcile the folder with the database: look at the volume's calibration folder before you photograph the next set there. From 0.5.0, the rollback's closing output says so, and names the version put back when it is a release before 0.5.0.

### 8.3 When it is safe {#when-it-is-safe}

A rollback is safe when no image file has been moved into its volume's `<stem>/` folder, none has been freed from the card, and no volume has been created, since the dump. What was captured or decided since then is still lost (8.2). The update itself can move files: when the new version starts, the backend moves those of any volume that has a stem and whose files are still in the old folders. The `Volume layout:` lines (3.4) say whether it moved any.

Do not roll back after the restart in 3.3. From then on the files of each volume given a stem are in `<stem>/`, and the restored rows name their old paths. The earlier version cannot find the moved files, and nothing moves them back. The stem guard (8.0a) refuses such a rollback.

### 8.4 The next update {#the-next-update}

The rollback writes the restored commit to `last-deployed-SHA` and moves the local branch to it. The next update is an ordinary one (2.1). If you had done any of steps 3 to 6 after the dump was taken, do them again: the rollback discarded what they wrote to the database (8.2).

At its next start, the backend points a row whose old path is gone at the file of the same name in `<stem>/captures/`, for a volume whose stem is in the restored database, when the file's sha256 matches the capture-time checksum. A file with no such checksum is reported as `missing`. After a rollback accepted with `--accept-lost-stems`, giving a lost stem again is refused while `<stem>/` holds files that none of the volume's rows name.

---

### 8.5 Rolling 0.5.0 back {#rolling-0.5.0-back}

A rollback from 0.5.0 to 0.4.x puts back the database as the update's dump holds it, with the table `collections` (2.6).

- **Run it** as in 8.0. The 0.5.0 rollback script reads both a backup taken on 0.4.x, where the table is `collections`, and a database on 0.5.0, where it is `volumes`.
- **Everyone signs in again.** The rollback ends every sign-in session (8.1, step 5). After a rollback, close and reopen the browser on the unit, and expect everyone to sign in again. A 0.5.0 page left open on another device uses nothing from the answers of the 0.4.x backend, and Captua asks for the page to be reloaded.
- **One limit.** If you roll back twice and delete an account between the two rollbacks, a session that account had before the deletion may be valid again after the second rollback, until it expires, at most eight hours after it was last used. It can be valid only when the second rollback comes less than eight hours after the deletion. Have that person sign out.
- **What stays on the unit.** An export made on 0.5.0 (`volume_<id>_<timestamp>.zip`) of a volume that the backup has stays on disk. 0.4.x does not list it; 0.5.0 lists it again after the next update. The rollback removes the exports of volumes that the backup does not have (8.1, step 6).
- **Colour cards.** In a volume where a colour card set was photographed or retaken after the backup, look at the volume's calibration folder before you photograph the next set there: 0.4.x numbers the next set from the database and can replace a file already on disk (8.2).
- **The next update** to 0.5.0 is an ordinary update (2.1).

## 9. Fisqua {#fisqua}

### 9.1 When the link is on {#when-the-link-is-on}

The backend sends each handed-over volume's capture manifest to Fisqua, and asks Fisqua for the volume's status, when all three are set:

- `CAPTUA_FISQUA_ENV` is `production` or `staging`. Production calls `https://<tenant>.fisqua.org`; staging calls `https://<tenant>.staging.fisqua.org`.
- `CAPTUA_FISQUA_TOKEN` is 64 lowercase hexadecimal characters.
- `CAPTUA_OFFSITE_TENANT` holds a valid tenant.

Otherwise nothing is sent, and at start the journal has `INFO app.core.fisqua_outbox: Fisqua is not configured; no status poll started`.

The backend sends manifests only when `CAPTUA_OFFSITE_REMOTE` is also set: the send pass runs inside the image upload schedule, which the backend starts only with a remote and a valid tenant. With a tenant and no remote, the backend queues manifests and never sends them.

The link works only while the unit is in "Fisqua" mode (6.2a); in any other mode the backend sends nothing to Fisqua and does not poll it.

The backend reads these settings at start. During an update, set them before step 6, and the restart in 6.1 applies them; outside an update, apply a change with `sudo systemctl restart captua`. Every call goes over HTTPS with the unit's token. The backend never logs, stores, or returns the token; on the unit it is in `offsite.env`, and in the key file until you remove it.

The release number is in the file `VERSION` at the root of the checkout. The backend sends it in each manifest as `systemVersion`. A test build carries the same number as the release it started from, so `systemVersion` does not tell the two apart.

### 9.2 Provisioning {#provisioning}

Add the token to the key file of 4.1 and give the environment in 4.2:

```text
FISQUA_TOKEN=<64 lowercase hexadecimal characters>
```

```bash
sudo CAPTUA_OFFSITE_KEY_FILE=/root/captua-offsite-key \
    /home/pi/captua/scripts/provision-rclone.sh \
    --tenant <tenant> \
    --dump-recipient <age-recipient> \
    --fisqua-env production
```

- On a unit already provisioned in 4.2, the key file can hold the `FISQUA_TOKEN` line alone, since the original was removed there. The script then keeps the recorded remote and its credential and writes `offsite.env` again with the token and the environment.
- The script reads the token from the key file and from nowhere else, refuses one that is not 64 lowercase hexadecimal characters without printing it, and refuses it when no tenant or no environment is given or recorded.
- It writes `CAPTUA_FISQUA_TOKEN` and `CAPTUA_FISQUA_ENV` to `offsite.env`. Both are kept on later runs that do not give them. A changed value of either is applied with a note.
- Under `--advisory`, as `update.sh` runs it, the script does not take the token.
- The script makes no call to Fisqua. The backend learns of a wrong token at its first call: Fisqua answers `401`, and the backend stops sending and polling (9.4). The backend makes its first call to Fisqua only when the first handed-over volume is fully verified offsite, so a wrong token can go unnoticed for hours or days after provisioning.

The backend reads `offsite.env` at start. During an update, run the script before step 6, and the restart in 6.1 applies it. Outside an update, restart captua. Remove the key file once the script has run:

```bash
sudo rm /root/captua-offsite-key
```

Outside an update, restart captua as well:

```bash
sudo systemctl restart captua
```

### 9.3 What a handover does {#what-a-handover-does}

When an operator sends a volume for review, the backend queues a capture manifest for it in the same transaction, then wakes the image upload schedule, so that the backend starts an upload run at once instead of at the end of its interval. After each image upload run, the backend runs a send pass:

1. The backend holds a queued manifest until the volume is received: every object of the volume verified in the bucket.
2. The backend then builds the manifest, under a fixed manifest id, and sends it in the same pass.
3. From Fisqua's answer, the backend marks the manifest delivered or refused. After a transient failure the manifest becomes due again after `CAPTUA_FISQUA_RETRY_BASE` seconds (300), twice as long after each further failure, at most `CAPTUA_FISQUA_RETRY_MAX` (6 hours), and never before the time Fisqua's `Retry-After` gives. The backend sends it at the first send pass after that. The backend runs a send pass after each image upload run, and runs those every `CAPTUA_OFFSITE_BACKUP_INTERVAL` (30 minutes by default), or at once when a handover wakes the schedule. The backend does not stop retrying.

A volume whose recorded reference code is not its stem is refused at once, not sent, with the problem `reference_code_differs`. A volume the manifest builder refuses is refused with the builder's problems. Taking a volume back from review withdraws its unsent manifests; nothing is sent to Fisqua. A new handover replaces the volume's unsent manifests. While the hold exists (4.0), no manifest is built or sent.

In one test, on a test unit with the default cap of `750k` (4.5), the backend started the upload 2 seconds after the handover, verified its 12 objects in 5 minutes 43 seconds, and sent the manifest 0.08 seconds after the last verification. After a take-back and a new handover, Fisqua registered the new manifest within 3 seconds.

The backend first asks Fisqua for the status of its volumes `CAPTUA_OFFSITE_BACKUP_DELAY` seconds (300) after start, and then every ten minutes (`CAPTUA_FISQUA_POLL_INTERVAL`, 600). It asks about a volume while Fisqua has not given a final state for the volume's newest sent manifest, and while Fisqua offers a decisions set for the volume that the backend has not yet read (9.5). The final states are `published`, `refused`, and `superseded`.

### 9.4 The volume page {#the-volume-page}

In the volume view's top bar, under the offsite copy line, a line shows the delivery to Fisqua of the volume's newest manifest that was neither superseded nor withdrawn. When there is more to say (a configuration stop, an incident, problems, notes, earlier sends), selecting the line opens a panel. The texts of the line:

| Text | Meaning |
|---|---|
| `Not sent to Fisqua yet` | No manifest is queued for the volume, or every one was superseded or withdrawn. |
| `Waiting for the complete offsite copy before sending to Fisqua` | Queued; the volume is not yet received. |
| `Captua is sending the capture manifest to Fisqua` | Built and waiting for the next send pass (`ready`), or being sent (`sending`). During a configuration stop for `token`, `not_found`, or `redirect`, the line stays on this text, and the panel shows the warning. |
| `Captua could not send the capture manifest to Fisqua; it will try again <when>` | A transient failure; retried. |
| `Not sent to Fisqua: Captua cannot build the capture manifest` | Refused by the unit, with the problems listed. |
| `Fisqua refused the capture manifest` | Refused by Fisqua, with its problems. |
| `Sent to Fisqua; waiting for its status` | Delivered; no status yet. |

The panel's `Earlier sends (<n>)` list shows the volume's other manifests with the same texts. Two texts appear only there: `Not sent: a later send for review replaced it` for a superseded manifest and `Not sent: the volume was withdrawn from review` for a withdrawn one.

Once Fisqua answers, the line shows its status, from `Fisqua received the volume` to `Published in Fisqua`, or `Fisqua does not know this volume yet` (usually the manifest did not arrive; the backend keeps asking). The panel lists the problems and notes from Fisqua, with Fisqua's text prefixed `From Fisqua: `. Captua words four rules itself: `unlisted-object` and `missing-object` (when Fisqua names the object), `bad-request` and `payload-too-large`. `Fisqua could not find some files in the offsite copy that Captua had already verified there. An administrator has to check the offsite copy and find out what happened to them. The missing files are listed below.` is an incident: check the bucket for the keys listed.

**Configuration stops.** The backend stops sending and polling for the whole unit when Fisqua answers `401` or `403` (reason `token`), `404` (`not_found`) or any redirect (`redirect`). A `404` with rule `no-decisions` on a decisions read is not a stop (9.5). The backend also stops on a `400` whose problems say Fisqua cannot read the manifests this software writes (rules `version`, `envelope`, or `shape`, reason `version`); that manifest is refused for good. The journal has:

```text
ERROR app.core.fisqua_outbox: Fisqua answered HTTP <status> (<reason>) for this unit's configuration (fingerprint <8 hex>); sending and polling stop until CAPTUA_FISQUA_ENV, CAPTUA_FISQUA_BASE_URL or CAPTUA_FISQUA_TOKEN is changed
```

For reason `version` the backend writes this line instead; `<seconds>` is `CAPTUA_FISQUA_RETRY_MAX` (21600 by default):

```text
ERROR app.core.fisqua_outbox: Fisqua answered HTTP 400 (version) for this unit's manifests (fingerprint <8 hex>); sending and polling stop until the software is updated, or until a retest every <seconds> s finds that Fisqua reads its manifests
```

The volume page and the **Settings** page say why. For a token stop they read `Fisqua does not accept the token configured on this unit, so Captua has stopped sending volumes to Fisqua and checking their status. An administrator has to correct CAPTUA_FISQUA_TOKEN and restart Captua.` For reason `version` they read `Fisqua does not read the capture manifests this version of Captua writes, so Captua has stopped sending volumes to Fisqua and checking their status. An administrator has to update Captua, or ask for Fisqua to be updated.`

The stop is kept in `/var/lib/captua/fisqua-config-error.json` and survives restarts. The backend clears the stop when the environment, the tenant (through the base URL built from it, unless `CAPTUA_FISQUA_BASE_URL` is set), `CAPTUA_FISQUA_BASE_URL`, the token, or the installed code changes; the journal then has `INFO app.core.fisqua_outbox: The Fisqua configuration was changed since Fisqua refused it; sending resumes`. The backend reads `offsite.env` at start: during an update, the restart in 6.1 applies a change to it; outside an update, apply it with `sudo systemctl restart captua`. An update that changes the backend commit or the release also clears a token stop; if the token is still wrong, the backend's next call stops the unit again. The backend also removes a version stop after a retest that Fisqua reads (below).

**The version stop.** While it holds, the backend builds no manifest except the one a retest sends (below). Manifests already built but never sent when the refusal came are put back to be built again under new ids, so their line reads `Waiting for the complete offsite copy before sending to Fisqua`. The installed code, for this stop, is the backend commit and the release in `VERSION`: an update that changes either clears it, and an update that changes neither does not. When it cannot read its commit, the backend removes the stop at every restart. A change of environment, tenant, base URL, or token clears it too, and so does a retest that Fisqua reads (below). Once the stop is removed, the backend hands each volume whose newest manifest was refused for version over again under a new manifest id, as long as none of its records is captured, and logs `INFO app.core.fisqua_outbox: Volume <id> handed to Fisqua again under a new manifest id after a version refusal`.

**The retest.** While a version stop holds, the backend sends one manifest every `CAPTUA_FISQUA_RETRY_MAX` seconds (21600, six hours), counted from the time it recorded the stop or from the last retest, whichever is later. The backend sends the first retest six hours after it records the stop. The backend sends the retest at the first send pass after that time, and runs a send pass after each image upload run (9.3). A retest needs a volume handed over and received offsite: the backend takes, oldest first, a manifest waiting to be built or built and never sent, or a volume whose newest manifest was refused for version and none of whose records is captured, which it hands over again under a new manifest id. With no such volume, or no call left in the per-minute budget, the backend sends nothing and tries again at the next send pass. What the backend does next depends on Fisqua's answer:

- Fisqua accepts the manifest, or refuses it for its content rather than its version: the backend removes the stop. In the same pass it hands over again each volume whose newest manifest was refused for version, then builds and sends what is due, within the per-pass limit.
- Fisqua refuses it again for version: the backend records the stop again with the time of this refusal, so the next retest is one interval later.
- The send fails transiently: the stop holds. The backend sends the same manifest, under the same id, at the next retest, and never before the time Fisqua's `Retry-After` gives.
- Fisqua answers with a configuration error (`token`, `not_found`, or `redirect`): that stop replaces the version stop. The backend does not retest it; it holds until the configuration or the installed code changes (above).

When Fisqua is changed to read the manifests this software writes, the backend resumes sending within six hours plus the time to the next send pass, with nothing done on the unit, provided some volume is handed over and received offsite and none of its records is captured. Otherwise the stop holds until such a volume exists, or until an update or a configuration change removes it. The backend retests nothing while the offsite upload hold (4.0) exists. Removing `/var/lib/captua/fisqua-config-error.json` by hand is not needed. When an update or a configuration change removes the stop instead, the backend builds again, under the new code and new manifest ids, the manifests the retests built and never sent, and the last retest's manifest when its answer was lost or its send failed.

The **Settings** page's **Offsite copy** section has a **Fisqua** section with the environment, the last send, and the last status check. `GET /system/catalogue-backup` returns the same under `fisqua`: `configured`, `token_invalid`, `environment`, `config_error`, `held`, `last_send`, and `last_poll`.

### 9.5 Fisqua's decisions {#fisquas-decisions}

When Fisqua has decided a volume's records, the status poll reads the decisions and applies them, for the volume's current handover only:

- An approved record becomes `approved`; a rejected record becomes `rejected`, with Fisqua's reason and note. The reviewer recorded for either is `Fisqua: <decidedBy>`, or `Fisqua` when Fisqua names no one. Fisqua's decision replaces a local one.
- Fisqua's set replaces the rotation correction of each current image of a record it is applied to: an image the set gives no correction loses any local one. No file is touched.
- Skipped and reported, with nothing changed for that record: a record not in the volume, a record that is `captured` (the volume was taken back, or the record retaken), a record whose current images are not the ones the decided manifest listed (`images_changed`), a decision that is neither approved nor rejected (`invalid_decision`), and a rejection the local reject route would refuse (`note_too_long`, a reason not in the list, `other` with no note).
- A set for an earlier manifest is not applied. A set waits while a newer handover of the volume is not yet delivered.
- When Fisqua's status offers a set and Fisqua answers the read with `404` and rule `no-decisions`, the backend applies nothing, writes `INFO app.core.fisqua_outbox: Fisqua has no decisions to give for volume <id> yet; read again at the next poll`, and reads the set again at the next poll. The link is not stopped. Any other `404` is a configuration stop (9.4).

The backend also applies these decisions:

- An excluded record, one Fisqua says is not a page of the volume, becomes `excluded`, with the same reviewer; no rejection is written and no image changes. An exclusion with a reason or with rotations is skipped.
- A decision `missing_page`, with `side` `left` or `right`, marks a record captured with two cameras as missing that page; the current image of that side, if any, is superseded. A record in review or approved returns to captured, and the backend reopens a closed record. A record captured with one camera is skipped (`missing_page_single_record`).
- A set can also carry requests of kind `missing_opening`: for each, the backend adds placeholder records after the record the request names (one, or the request's `count`, from 1 to 50). A request already applied is skipped.
- When applying the set marked a page missing or added a placeholder, and the volume was handed over before and holds no captured record other than those still missing a page, and no record waiting for a retake, the backend hands the volume over again.
- Rotation corrections apply only to approved and rejected records, and `invalid_decision` covers a decision that is not approved, rejected, excluded or missing_page.

### 9.6 The journal lines {#the-journal-lines}

The backend writes one line per run that did something, as `<LEVEL> <logger>: <message>`:

```text
INFO app.core.image_upload: Image upload run done: uploaded=<n> already_present=<n> unverified=<n> refused=<n> conflicts=<n> skipped=<n>
INFO app.core.fisqua_outbox: Fisqua outbox pass done: promoted=<n> not_exportable=<n> delivered=<n> refused=<n> failed=<n> waiting=<n>
INFO app.core.fisqua_outbox: Fisqua accepted manifest <manifest id> of volume <id>: <state>
INFO app.core.fisqua_outbox: Fisqua status poll done: asked=<n> calls=<n> answered=<n> changed=<n> recovered=<n> decisions_fetched=<n> decisions_applied=<n> decisions_stale=<n>
INFO app.core.fisqua_decisions: Fisqua decisions <id> applied to volume <id>: approved=<n> rejected=<n> excluded=<n> unchanged=<n> skipped=<n> rotations=<n> rotations_skipped=<n> missing_pages=<n> placeholders=<n> requests_skipped=<n> reopened=<n>
INFO app.core.fisqua_outbox: Fisqua has no decisions to give for volume <id> yet; read again at the next poll
```

During a version stop (9.4), the backend writes a line when it sends each retest, and one for its outcome; `<seconds>` is `CAPTUA_FISQUA_RETRY_MAX`:

```text
INFO app.core.fisqua_outbox: Fisqua version stop retest: sending manifest <manifest id> of volume <id>
INFO app.core.fisqua_outbox: Fisqua version stop retest: manifest <manifest id> accepted; the stop is cleared and sending resumes
INFO app.core.fisqua_outbox: Fisqua version stop retest: manifest <manifest id> refused for its content, not its version; the stop is cleared and sending resumes
INFO app.core.fisqua_outbox: Fisqua version stop retest: manifest <manifest id> refused again for version; the stop holds and the next retest is in <seconds> s
INFO app.core.fisqua_outbox: Fisqua version stop retest: sending manifest <manifest id> failed; the stop holds and the next retest is in <seconds> s
INFO app.core.fisqua_outbox: Fisqua version stop retest: manifest <manifest id> was answered with a configuration error (<reason>); that stop replaces the version stop
INFO app.core.fisqua_outbox: Fisqua retest manifest of outbox row <row id> is built again under the updated software
```

A retest refused again for version is also preceded by `Fisqua refused manifest <id> of volume <id>` and the `ERROR` line of the version stop (9.4); a failed one by `Sending manifest <id> of volume <id> to Fisqua failed (attempt <n>): <error>`. After a failed send the next retest waits for Fisqua's `Retry-After` when that is later than `<seconds>`. The last line is written at the first send pass after an update or a configuration change has removed the stop, for the last retest's manifest when its answer was lost or its send failed.

The accepted line ends `no state given` when Fisqua's answer names no state.

The word after `run`, `pass`, or `poll` is how the run ended. The levels:

- An image upload run is written at `WARNING` when it refused an object or ended `aborted` or `failed`; `done`, `stopped`, and `held` stay at `INFO`.
- A send pass is written at `WARNING` when it refused or failed a manifest, or ended `error` or `config_error`; `done`, `stopped`, and `rate_limited` stay at `INFO`. A pass that finds a stop already recorded writes no summary line, unless a retest leads the backend to remove a version stop in that pass; the backend writes the retest's own lines.
- A status poll is written at `WARNING` when it ended `error`, or `cooling_down` after a `Retry-After` on a decisions read; `done` and `rate_limited` stay at `INFO`. A poll that meets a configuration error, or a `Retry-After` on the status read, writes no summary line.

Failures have their own lines: `Sending manifest <id> of volume <id> to Fisqua failed (attempt <n>): <error>`, `Fisqua refused manifest <id> of volume <id>`, `Fisqua manifest <id> for volume <id> is not exportable: <rules>`, `Asking Fisqua for the status of <n> volume(s) failed: <error>`, `Reading Fisqua's decisions for volume <id> failed: <error>`.

### 9.7 When nothing arrives in Fisqua {#when-nothing-arrives-in-fisqua}

1. `GET /system/catalogue-backup` (6.3): `fisqua.configured` must be `true`, and `fisqua.mode_allows` as well (6.2a). If `token_invalid` is `true`, the token is not 64 lowercase hexadecimal characters. If `configured` is `false` and `token_invalid` is `false`, check that `offsite.env` holds `CAPTUA_FISQUA_TOKEN` (the command in 4.3 shows it as `(not shown)`), and check `CAPTUA_FISQUA_ENV` and `CAPTUA_OFFSITE_TENANT` there. During an update, set any change before step 6, and the restart in 6.1 applies it; outside an update, restart captua with `sudo systemctl restart captua`. If `config_error` is set, see the configuration stops in 9.4. For reason `version`, the backend retests every six hours with nothing done on the unit, provided some volume is handed over and received offsite and none of its records is captured; otherwise the stop holds until such a volume exists, or until an update or a configuration change removes it, and the backend retests nothing while the hold exists. `config_error.at` is the time the backend last recorded the stop, which a retest refused for version renews, and `config_error.retest_at` is the time of the last retest whose send failed (`null` otherwise). Both are UTC, written without an offset. The next retest is due six hours after the later of the two. If `held` is `true` and step 5 is complete, remove the hold (6.2); during an update, leave it.
2. The volume's line in 9.4. `Waiting for the complete offsite copy…` (the start of the text) means the upload has not verified every object: read the volume's offsite line and the `Image upload run` lines.
3. The journal: `journalctl -u captua --since "1 hour ago" | grep -E "Fisqua|Image upload run"`.
4. The backend asks again every ten minutes about a delivered volume that Fisqua reports as `Fisqua does not know this volume yet`, and resends nothing on its own. To send it again, take the volume back from review and send it for review again: the backend queues a new manifest under a new id and sends it once the volume is received. The backend queues a new manifest only while some of the volume's records are in review; taking the volume back returns only those records to captured, and the backend queues nothing for a handover with no captured record.

## 10. Checks after an update {#checks-after-an-update}

Run these on a test unit after every update, and on a unit in service after its update:

```bash
curl -s http://localhost:8000/health
sudo cat /var/lib/captua/backups/last-deployed-SHA
git -C /home/pi/captua rev-parse HEAD
cat /home/pi/captua/VERSION
sudo ls /var/lib/captua/backups/unresolved-deployment /etc/captua/unresolved-deployment
systemctl cat captua | grep ConditionPathExists
sudo /home/pi/captua/scripts/check-stack-health.sh
journalctl -u captua --since "15 min ago" | grep -E "Volume layout:|Cannot start|Traceback|offsite uploads are on hold|Fisqua"
hostname
getent hosts "$(hostname).local"
```

- `/health` answers `{"status":"ok"}`.
- `VERSION` names the release installed. `last-deployed-SHA` and `HEAD` name the same commit.
- Neither unresolved file exists (`ls` reports both missing).
- The drop-in's `ConditionPathExists=!/etc/captua/unresolved-deployment` is listed.
- `check-stack-health.sh` reports the database healthy and port 5432 listening on the host, on any address, the frontend running, and nginx running.
- The journal has no `Cannot start` and no `Traceback`; any `Volume layout:` lines are read as in 3.4. `offsite uploads are on hold` appears at each run while the hold exists.
- `GET /system/catalogue-backup` (6.3) reports `held` as expected for the point of the procedure, and, on a unit with the link, `fisqua.configured` `true` with no `config_error`. In the modes "Offsite copy only" and "Fisqua", `mode_allows` and `images.mode_allows` are `true`, and in "Fisqua" so is `fisqua.mode_allows`. In "Scanner only", all three are `false` (6.2a).
- The journal, on a unit with the link, has no `Fisqua answered HTTP` line since the restart. The `Fisqua accepted manifest` line (9.6) appears only after a handed-over volume is received offsite; a `Fisqua outbox pass` line can also report a volume refused as not exportable. Neither appears while the hold exists.
- On a volume handed over since the update, the Fisqua line under the offsite copy line reads `Sent to Fisqua; waiting for its status` or a status from Fisqua (9.4).
- `getent` prints an address for the unit's name. From another machine on the same network, `http://<name>.local` and the unit's IP address each open Captua. On a unit this update renamed from `digitool` (2.5), `http://digitool.local` opens it too.

---

## A new unit {#a-new-unit}

1. Provision the card with `sudo ./scripts/setup.sh`, which names it `captua` (`sudo CAPTUA_HOSTNAME=captua-2 ./scripts/setup.sh` for a second unit at a site), then `sudo ./scripts/install-service.sh`, which also installs the unresolved-update drop-in (see [SD Card Distribution](/docs/deployment/sd-card-distribution/)).
2. Write the key file and run `provision-rclone.sh` with `--tenant` and `--dump-recipient`, as in step 4. For a unit with the link to Fisqua, add `--fisqua-env` and a `FISQUA_TOKEN` line in the key file (9.2). A unit without the link to Fisqua can be given its offsite settings in **Settings › Offsite copy** instead (4.6).
3. Start or restart `captua` and check as in 6.3. Set the unit's mode first (6.2a) if the unit was started before step 2.

A new volume must be given its stem when it is created, so step 3 does not apply, and with nothing in the bucket before the unit, step 5 does not apply either.
