---
title: "Setting Up CHDK Cameras"
url: /docs/cameras/chdk/
translationKey: docs-cameras-chdk
docs_section: cameras
source: docs/users/setting-up-chdk-cams.qmd
---

## What CHDK is {#what-chdk-is}

[CHDK](https://chdk.fandom.com/wiki/CHDK) is firmware that lets a Canon compact camera be controlled over USB. On this appliance, a pair of Canon A2500 cameras running CHDK are what the appliance's CHDK backend talks to over PTP/USB, through the `pychdk` library.

CHDK is not installed onto the camera's own firmware. It boots from a specially prepared SD card: the card carries CHDK's own boot files, and the card's boot sector is patched so the camera recognizes it as bootable. Put an ordinary, unprepared card in one of these cameras and CHDK does not run — the camera simply boots its own, ordinary firmware instead.

## What you need {#what-you-need}

- **Two Canon A2500 cameras.** Captua has been run with A2500 cameras on firmware 1.00A under CHDK 1.5.1. The card-preparation tool (`tools/flash_chdk.py`) installs a later version, CHDK 1.6.1-6315, which has not yet been tested with Captua. Since December 2026 that file is no longer available for download, so the tool can prepare a card only on a Mac that already has a copy of it. The tool is only for the A2500 running firmware 1.00A; it is not a general CHDK installer for other Canon models.
- **Two SD cards**, one per camera, each prepared as described below.
- **A Mac**, with its own clone of the `pychdk` repository (`https://github.com/UCSB-AMPLab/pychdk`, at tag `v0.1.4` — the version this appliance's backend is pinned to, in `backend/requirements.txt` and `backend/pixi.toml`) to prepare the cards from. `pychdk` is not part of the Captua checkout, and installing it as a Python package — which is all the backend itself does — does not bring the card-preparation tool along either: it lives only under `tools/` in the repository, which packaging leaves out. `tools/flash_chdk.py` only runs on macOS — it drives the Mac's own `diskutil` to format and write the card.
- **A USB cable** per camera, to connect it to the appliance.

## Telling Captua which cameras the unit has {#selecting-the-chdk-backend}

This page applies from Captua 0.1.0-beta onward; an appliance still on an earlier release has neither the CHDK backend code nor its `pychdk` dependency.

From Captua 0.3.0, you don't set the kind of camera in a file. Each time Captua starts, it decides which kind of camera to use, in this order:

1. the kind an administrator chose in **Settings › Cameras**;
2. the value of `CAMERA_BACKEND` in the `.env` file at the project root, if the file sets it to a kind Captua recognizes;
3. the kind of the cameras connected at that moment, if they are all of one kind;
4. the kind Captua used the last time it started.

To use CHDK cameras, connect them and sign in as an administrator. Open **Settings › Cameras** and, under "Kind of camera", choose "Canon A2500 cameras (CHDK)". You can also choose "By the cameras that are connected": at each start, Captua then uses the kind of the cameras connected at that moment. If Captua asks "Restart Captua?", click "Restart Captua"; no one can capture for about a minute.

If `.env` still has a `CAMERA_BACKEND` line for another kind of camera and nobody has chosen a kind in Settings, Captua uses the file's value. Choose the kind in Settings, or remove the line.

From Captua 0.4.0, if `CAMERA_BACKEND` names a kind of camera Captua does not recognize, Captua ignores the value and decides as if the line were not there (steps 3 and 4). It records the value in its log and shows a notice on the capture screen, in **Settings › Cameras**, in **Settings › Diagnostics** and in **Overview**: "The unit's installation settings name a kind of camera Captua does not recognize ("<value>"). Captua did not use that value and chose the kind of camera the same way as when none is set." An administrator sees the link "Choose the kind of camera in Settings"; everyone else sees "Tell the administrator." Correct or remove the line in `.env`. Before 0.4.0, such a value stopped Captua from starting.

On a unit that runs 0.1.0-beta or 0.2.0, make sure the `.env` file has `CAMERA_BACKEND=chdk` and restart the service with `sudo systemctl restart dtk`.

## Preparing an SD card {#preparing-an-sd-card}

Cards are prepared with `tools/flash_chdk.py`, on a Mac, from a clone of the `pychdk` repository itself — not from anything in the Captua checkout, and not from wherever the backend's own Python dependency installed it:

```bash
git clone https://github.com/UCSB-AMPLab/pychdk.git
cd pychdk
git checkout v0.1.4
python3 tools/flash_chdk.py
```

{{< callout type="warning" appearance="simple" >}}
Preparing a card **erases it**. Before it erases anything, the tool asks for confirmation and names the disk it is about to erase: "This will ERASE /dev/diskN (name, sizeGB) and everything on it. Continue? [y/N]". Check that name before you answer `y`. The tool lists every physical removable disk, not only SD cards, so an external USB drive can appear in the list. Disconnecting other removable storage first leaves the card as the only choice.
{{< /callout >}}

The tool downloads (and caches) the CHDK build, formats the card, extracts CHDK's boot files onto it, and patches the card's boot sector so it is bootable. It then asks which pages this camera will shoot — odd, even, or skip — and records that choice on the card. When it finishes, **lock the card** with the write-protect switch on its edge before inserting it into the camera.

If you are re-preparing a card that was already assigned to a camera, the tool keeps whatever page-parity and identity were already on it, even if you skip the prompt — see below for why that matters.

## Page parity, not a side of the table {#page-parity-not-a-side-of-the-table}

{{< callout type="important" appearance="simple" >}}
The card records which **pages** that camera photographs — ODD or EVEN — not which side of the table the camera sits on. Those are different questions on purpose: ordinarily EVEN maps to camera index 0 and ODD to camera index 1, and which of the two the operator sees on their left is decided by the kiosk's own swap toggle, not by the card. A book read right-to-left uses the same two cards; only the operator's swap setting changes.
{{< /callout >}}

So a card belongs to "the camera that shoots even pages" or "the camera that shoots odd pages" — not to "the left camera" or "the right camera."

A camera with a parity on its card keeps that parity's index, provided no other connected camera claims the same parity — if one does, only the first of the two on the bus keeps that index, and neither may capture until you have fixed it. A camera that has not been given one yet holds no index of its own — it takes the lowest index no parity has claimed, so it can be pushed along to another index when a further camera appears, even though nothing is wrong with it. That is one more reason to assign both parities before you start rather than after. What a shared parity does move is the cameras sharing it: both are refused, the first of them on the bus keeps that parity's index, and the other is parked on the lowest index no parity is using — which can be an index that does not match its own card. It cannot capture from there, so nothing is filed under it; it is placed only so that you can still address it to repair it, as described further down. (A shared identity with no shared parity moves nothing at all — it only blocks capture.) Read a camera's actual parity and identity from the device list rather than assuming either from its index.

## The camera's identity {#the-cameras-identity}

Some of these cameras do not report a USB serial number, so the appliance cannot always tell two connected bodies apart from the USB connection alone. To cover that, the same file on the card that records the page parity can also carry a short identifier — a 12-character hexadecimal string — minted the first time a parity is assigned to that camera, whether at the workbench (by `tools/flash_chdk.py`) or from the appliance (see below). This identity is how the appliance tells one body from the other across replugging, and how it remembers each body's settings.

Re-preparing a card keeps this identity rather than replacing it, so a camera's recorded settings are not lost by re-flashing its card.

## Connecting the cameras {#connecting-the-cameras}

Connect both cameras to the appliance over USB and switch them on.

{{< callout type="warning" appearance="simple" >}}
If Captua cannot capture with a connected camera (for example, two cameras with the same parity), Overview marks it "Cannot capture" and asks you to press "Check cameras" to see why.
{{< /callout >}}

An administrator can also read the authenticated device list — `GET /cameras/devices`, the same call documented under "Assigning a camera's parity" below. There, each connected body should appear with its model, its page parity (odd or even), and no error. A body that has neither a USB serial nor an identity of its own yet — which happens with these compacts before a parity has ever been assigned to them — shows an error there saying it needs a parity assigned before it can capture; assigning one, as described below, is also what gives it that identity.

If you have just re-flashed a card, or changed a parity by hand, ask the appliance to rescan (`POST /cameras/rescan`) rather than trusting what an earlier check found — a rescan re-reads every connected camera's card. A rescan needs an administrator or operator login; reading the device list needs any login.

## What Captua sets on each camera {#what-captua-sets-on-each-camera}

Each time Captua opens a camera, it puts the camera in ALT mode and in shooting mode. Then it:

1. releases any focus lock the camera kept;
2. moves the zoom to the step stored for that camera, if one is stored;
3. restores the focus stored for that camera, if it was stored at that zoom step. With no focus stored, the camera focuses before every picture;
4. sets the camera's clock to the unit's time, when the two differ by more than 5 seconds;
5. sets the shooting mode to P, the ND filter out, the flash off, the JPEG quality to the highest and the picture size to the largest, 4608 × 3456 pixels;
6. sets the white balance and the ISO that an administrator chose under "Exposure" in **Settings › Cameras**, if one chose them.

Captua reads back each setting of steps 5 and 6. When the camera refuses a setting, or reads it back with another value, Captua writes the setting in the backend's log and goes on capturing with the camera's own setting. The device list (`GET /cameras/devices`) names such a setting of step 5 in `settings_unconfirmed`.

### Exposure {#exposure}

For these cameras, Captua offers two lists in the "Exposure" card of **Settings › Cameras**: "White balance" and "ISO". Captua shows the card only to an administrator.

- **"White balance"**: "Auto", "Daylight", "Cloudy", "Tungsten", "Fluorescent" and "Fluorescent H".
- **"ISO"**: "Auto", "100", "200", "400", "800" and "1600".

Each list also has "Left to the camera": Captua then does not change that value. Captua fills the lists only once it has opened the cameras; until then it shows "Captua has not read the cameras' choices yet. Open the capture screen, then come back here."

When you click "Save", Captua sets the values on every open camera at once, reads them back, and shows "Exposure saved. Captua has set these values on the cameras that are open." Captua sets the values on a camera that is not open when it opens the camera. Under the lists, Captua shows each open camera with the values it read back, and names the values it could not set: "Captua could not set these values: …".

## Assigning a camera's parity {#assigning-a-cameras-parity}

### From the capture screen {#assigning-from-the-capture-screen}

From Captua 0.4.0, an administrator can give a camera its identity from the capture screen. When a camera has no identity, or shares one with another connected camera and has no USB serial, Captua shows "Captua cannot identify one of the cameras" and lets no one capture.

Signed in as an administrator, you see "Assign an ID to the camera". Click it. Captua writes a page parity and an identity onto that camera's card, reads the cameras again, and then asks which page each camera photographs. Captua chooses the parity: the one already on the card if no other connected camera holds it, otherwise even, otherwise odd. Anyone who is not an administrator sees "Tell the administrator: this camera has to be set up so that Captua can identify it. Until then, no one can capture on this unit."

- If Captua finds no camera it can give an identity to, it shows "Captua cannot assign an ID to the camera from this screen." with the possible reasons. Check that only the unit's two cameras are connected, then click "Reconnect cameras".
- If another connected camera already has that identity or that page, Captua shows "Captua could not write the ID because another camera already has that ID or is already assigned to the same page. Press "Reconnect cameras" and try again."
- If the write fails for any other reason, Captua shows "Captua could not write the ID on the camera's card. Check that the camera is on and connected, then try again."

### From the API {#assigning-from-the-api}

To choose a parity yourself, for example to swap two cameras' parities or to repair a cloned card (see Troubleshooting), use the appliance's API. This is an administrator action.

{{< callout type="warning" appearance="simple" >}}
Logging into the appliance's ordinary web interface does not authorise this. In a browser signed in to the web interface at the same address — the appliance's own browser, which opens `http://localhost`, for instance — the appliance accepts the read-only calls of the API's interactive explorer on that session, but refuses every change it sends, the parity assignment included, with 403 and `"Missing X-Requested-With header"`, until you log in inside the explorer as below. The explorer cannot be used from a laptop on the venue network: port 8000 is open only from the appliance itself and over Tailscale, never from the venue LAN. The API itself is still reachable from the venue LAN through the interface's `/api/` path, and the parity route there, as everywhere, accepts a request only from an administrator.
{{< /callout >}}

1. **Open the API explorer** — a different address from the one the ordinary interface runs on:
   - On the appliance itself: `http://localhost:8000/docs`.
   - From elsewhere over Tailscale: the appliance's own Tailscale address (not `localhost`, which on a remote machine means that machine, not the appliance), port 8000, `/docs` — e.g. `http://<the appliance's Tailscale hostname or IP>:8000/docs`.
2. **Log in as an administrator, inside that explorer.** This is several steps. If you skip any of them, the appliance refuses the assignment in step 4: with 401 and `"Not authenticated"` when the browser holds no session, or with 403 and `"Missing X-Requested-With header"` when it holds one, from the web interface or from the login in this step. Logging in here also replaces the web interface's session in this browser, so the web interface is then signed in as the administrator; sign out with **Log out** when you have finished.
   - Expand `POST /auth/login`, click **Try it out**, fill in the administrator's credentials, and click **Execute**.
   - Copy the `access_token` value out of the response body.
   - Click the green **Authorize** button near the top of the page — this opens a dialog.
   - Paste the token into that dialog's field, then click the **Authorize** button *inside the dialog* to submit it (pasting the token alone does nothing; that second click is what actually applies it). Close the dialog once it confirms.
3. **Read the current device list** (`GET /cameras/devices`) and find the camera you mean to change by its `index`, `hardware_id`, and `location` (which carries the USB port, for example `USB usb:001,004`).
4. **Send the assignment**: `POST /cameras/side/<camera index>`, with a JSON body of `{"side": "odd"}` or `{"side": "even"}`.
5. **Re-read the response**, which is a freshly rescanned device list rather than a single updated row. The camera you just changed usually moves to the other index. Identify every camera again from this refreshed list before sending another assignment — do not assume a camera kept the index it had a moment ago.

This rewrites the parity — and the camera's existing identity, or a freshly minted one if it had none, or if it has no USB serial and its card identity is shared with another connected camera — onto the camera's own card.

The appliance will not give a camera a parity that another **currently connected** camera already holds. That means two connected cameras cannot trade parities with each other directly: whichever parity you try to assign to either one, the other camera is already holding it, so the request is refused either way — there is no order of requests that works. Swapping two cameras' parities takes the documented sequence instead:

1. Disconnect one of the two cameras.
2. Rescan, so the appliance stops counting the disconnected one.
3. Assign the new parity to the camera that is still connected.
4. Reconnect the other camera, rescan again, and assign it the parity it should have.

Both cards end up rewritten, and the pair comes back with one shooting odd pages and the other even.

## Troubleshooting {#troubleshooting}

{{< callout type="note" appearance="simple" >}}
Work through these in order — later causes look identical to earlier ones from the camera list alone, and chasing the wrong one first costs time.

- **No cameras appear at all, on either camera:** confirm the backend is actually set to CHDK (see above) and that the backend service was restarted after the change. A picamera2-configured appliance can never show a camera connected this way at all — picamera2 only looks for the Pi's own ribbon-cable sensor, not a USB device. A gPhoto2-configured appliance is a softer case: it speaks a general-purpose USB photography protocol, so it is not safe to assume that *nothing* appearing, or *something* appearing, tells you which backend is actually running — check which kind of camera Captua uses: "Canon A2500 cameras (CHDK)" should be the kind chosen under **Settings › Cameras**, or, if no kind is chosen there, check that the `.env` file does not name another kind: without that line, Captua uses the kind of the cameras that are connected.
- **One particular camera does not appear, and you are sure its card was prepared correctly:** confirm CHDK actually booted on it. An unprepared or badly prepared card still shows up over USB (see further down) — the camera just answers as an ordinary Canon compact, not as a CHDK body — so the appliance will not recognize it either way. Re-check the card.
- **Still missing, and you cannot otherwise account for it:** check the backend's own log at `/var/log/captua/capture_service.log`. A camera that the appliance could not use is silently left out of the device list; the log is the only place that says why. The backend logs every failure to open a camera through one and the same message, whatever actually went wrong — read its exact wording rather than assuming which of these it is:
  - **It could not be opened, and the message names a permissions problem** (access denied, or similar wording) — this is the udev rule; see below.
  - **It could not be opened, and the message says the device is busy or already claimed** — something else on the appliance already has that camera open; see below.
  - **It could not be opened, and the message says something else** — a timeout is common here. The log only shows that opening failed, not why; nothing confirms this is a camera still finishing its boot, so treat that as a guess, not a diagnosis. It's still worth giving the camera a moment and rescanning — a fresh timeout can clear on its own — but do not force the message into "permissions" or "busy" if it does not actually say either, and if it keeps failing after a retry, do not keep assuming it will resolve itself: record the exact message and treat it as undiagnosed rather than as an explained, expected delay.
  - **It opened fine, but a later step failed** (reading the card, most often) — this points at the card or the connection itself, not at permissions: reseat the card, check it is genuinely locked and not corrupted, or try a different card or cable.
- **The log names a permissions problem opening the camera, and the card and the backend selection both check out:** this is the udev rule. Confirm with `lsusb` — you should see one "Canon, Inc." line per camera, the same as for the gPhoto2 cameras; if `lsusb` sees it, the camera is physically fine and this is a permissions problem. Do not re-run the full setup script for this — on an appliance with no usable network it tears the running stack down and then does network-dependent pulls and builds, over a fault that only stops the cameras working. Instead, from the checkout root (`/home/pi/captua`), run `sudo ./scripts/provision-chdk-usb.sh`. It installs libusb (already present on a provisioned appliance), the udev rule and the group membership, and nothing else, and it is safe to run again. Then restart the backend service (`sudo systemctl restart captua`) — the service picks up the appliance user's updated group membership on restart, without needing a reboot.
- **The log says the camera is busy or already claimed:** restarting the backend service only helps if the stale claim is the *backend's own*, left over from a previous run of it that did not release the camera cleanly — restarting `captua` then releases it. It does nothing for a claim held by anything else running on the appliance, and that claim survives the restart and can simply grab the camera again the next time it is plugged in. Find whatever process actually holds it (for example, check what else is running on the appliance, or which process has the device node open) and stop that process specifically.
- **A camera does not appear at all, and `lsusb` does not see it either:** this is the USB cable, not the software — check the connection and the camera's power.
- **Two cameras refuse to capture, one or both reporting a conflict:** read both the parity and the identity of each camera from the device list yourself — do not assume the error text names the only thing wrong. The device list reports an identity clash first whenever one is present, even on a camera that also shares its parity with the other; but the parity is what an assignment request itself checks first, and it will refuse for a shared parity before it ever gets to identity, regardless of which one the list's error text was talking about. So resolve a shared parity first, whether or not the error mentions it:
  - **A shared parity, with no shared identity:** assign one of the two cameras the parity the other one does not hold.
  - **A shared parity together with a shared identity** — the common case when a card is cloned wholesale, since the clone carries the same parity and the same id: reassigning either camera the parity it already holds is refused for the parity clash, before the appliance ever gets to the identity. Assign the one free, opposite parity to either camera instead — that resolves the parity clash, and, when neither camera reports a USB serial, mints that camera a fresh identity in the same call, clearing both at once.
  - **A shared identity alone, with no shared parity** (the two parities differ, or neither camera has one set yet): the fix depends on where the identity comes from:
    - Neither camera has a USB serial: reassigning that camera a parity is enough on its own to mint it a fresh identity. If it already has a parity, reassign that same one; changing which pages it shoots is not required. If it has none yet — a card cloned before any parity was ever set on it comes back this way, with neither camera holding a parity at all — assign it whichever of odd/even you actually want it to shoot; with neither camera holding a parity yet, either request succeeds.
    - One camera has a USB serial and the other's card happens to carry the same value as that serial: only the card-identified camera can be repaired this way; assigning it a parity (its existing one, or a free one if it has none) mints it a fresh id. The camera identified by its own USB serial cannot be fixed by reassignment, because a card write cannot change what a camera reports as its serial.
    - Both cameras report the same USB serial: reassignment cannot fix this at all — no card write changes a USB serial. One of the two cameras has to come off the rig.

  The error shown for each camera names which specific one(s) the repair applies to; follow that rather than guessing, but check the other field yourself too, since the error you see may not be the only thing wrong.
{{< /callout >}}
