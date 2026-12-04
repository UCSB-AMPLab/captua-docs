---
title: "Captua — Operator card"
linkTitle: "Operator card"
url: /docs/operators/card/
translationKey: docs-operators-card
docs_section: operators
toc: false
---

A one-page guide for the people who operate the scanner. Print it and keep it next to the scanner.

## Shutting down and restarting the scanner {#shutting-down-and-restarting-the-scanner}

1. If a capture is in progress, wait for Captua to finish it.
2. Open the user menu. On any screen with the sidebar, such as **Overview** or **Projects**, click your user name at the bottom of the sidebar; if the sidebar is collapsed, click the box with the first two letters of your name. On the capture screen and the volume screen, click the circle with those letters at the top right.
3. Click "Shut down the scanner", then "Yes, shut down" to confirm.
4. Captua shows "Shutting down the scanner…". Unplug the power only when the screen is dark.

To restart, click "Restart the scanner" in the same menu, then "Yes, restart". The screen is dark for a moment. Don't unplug the power until you see the application again.

If you are an administrator, you also have "Shut down" and "Restart" buttons in **Settings › Power**.

**If the screen doesn't respond:** press the scanner's power button once. This shuts the scanner down safely. Wait until the screen is dark before you unplug the power.

**If the scanner stays on:** press **Ctrl+Alt+F2**, type `sudo poweroff`, and press Enter. Wait until the screen is dark.

{{< callout type="warning" appearance="simple" >}}
**Never unplug the power while the scanner is on:** you can damage the memory card and lose data.
{{< /callout >}}

## Switching screens {#switching-screens}

- **Ctrl+Alt+F2** → text screen (recovery)
- **Ctrl+Alt+F1** → the application

Use the left Ctrl and Alt keys; the right ones don't work for these shortcuts.

## Canon DSLR cameras: focusing at the start of the day {#canon-dslr-cameras-focusing-at-the-start-of-the-day}

Captua checks the focus with you the first time you open the capture screen after you sign in. Follow the steps in [Check the focus, in Starting the day](/docs/operators/starting-the-day/#check-the-focus-canon-dslr-cameras).

If you leave the switch on AF, the camera takes about 12 seconds longer over each capture and can stop answering. If that happens, Captua may show a warning in the "Camera Controls" panel of the capture screen. Before each capture, Captua reads whether each lens is on AF. If one is, Captua does not capture and shows "A lens is on AF", or "Both lenses are on AF". Click "Cancel", set the switch to **MF**, and capture again. Click "Capture anyway" only to take that one capture with the lens on AF. Before you start digitizing, look at each camera's lens and check that the switch is on **MF**. Captua tries to turn the flash off. Check that the flash is closed before you start.

## Sending a finished volume for review {#sending-a-finished-volume-for-review}

1. Open the volume: **Projects ›** your project **›** the volume. If your unit does not use projects, open **Volumes ›** the volume.
2. Click "Send for review" in the top bar. If you already sent part of the volume, Captua shows on the button how many new records you are about to send (for example, "Send 3 new records"). If Captua shows on the button how many retakes are left (for example, "2 retakes left"), you can't send yet: finish the retakes first, and then you can send the volume.
3. Click "Send" to confirm.

From then on the records are under review and you can't move them to another volume. If you made a mistake, click "Withdraw from review", then "Withdraw" to confirm. Captua withdraws only the records not yet reviewed; approved and rejected records stay as they are.

If a volume you already sent for review has new records to send, for example after retakes, you don't have to open it. In **Overview**, under "Needs attention", Captua shows how many volumes are in that case, for example "2 volumes have records that have not been sent to review", and lists those volumes, each with a "Send" button. Click "Send" beside the volume, then "Send" to confirm. Captua lists there only volumes that were sent for review before; you send a volume captured for the first time from its own page, as above.

Once every record in the volume has been approved, you can export the volume from its page.

## If Captua doesn't show the cameras {#if-the-cameras-dont-appear}

1. If a camera has switched itself off, half-press the shutter button to wake it, or plug its USB cable in again.
2. Click "Reconnect cameras". It's in **Overview**, under "Cameras", and on the capture screen, in the "Camera Controls" panel (open it with the gear icon).
3. If Captua still doesn't show them, click "Log out" in the user menu (see above) and log in again.

## If a camera stops responding {#if-a-camera-stops-responding}

1. On Canon DSLRs, check that the lens switch is on **MF** (see above).
2. Switch that camera off and on again, then click "Reconnect cameras".
3. If nothing changes, restart the scanner from the user menu (see above).

## If the camera takes too long over a capture {#if-a-capture-takes-too-long}

Sometimes a camera takes a long time to answer. Don't press the capture key again and don't turn the page; Captua tells you what is happening.

1. After about 10 seconds, Captua shows "The camera is taking longer than usual. Wait for Captua to finish this capture." Wait.
2. If the camera still doesn't answer, Captua shows "The camera did not answer in time. The capture may have been saved: wait while Captua checks." Captua keeps the controls locked while it checks, which can take several minutes.
3. Captua then shows one of three messages:
   - "The capture was saved." Go on with the next page.
   - "No capture was saved. Check the camera and capture again." Check that the camera is on and connected, then capture the same pages again.
   - "Captua could not find out whether the capture was saved.", followed by what to check in the volume. Check it before you capture again, so you neither skip pages nor capture them twice.

## If Captua says the storage is nearly full {#if-captua-says-the-storage-is-nearly-full}

Captua always keeps some space free so it can keep working. When only that space is left, it refuses to capture: "Captua captured nothing: the storage is nearly full and Captua needs what is left to keep working; free space in Settings › Storage".

1. Open **Settings › Storage**.
2. Under "Volumes with space to free", Captua lists the volumes whose files are all verified in the offsite copy. You can remove them from the SD card without losing them.
3. Click "Free space" beside a volume, starting from the top: Captua lists first the volume with the most space to free.
4. Click "Free space on the SD card", then "Free space" to confirm.

If Captua says under the list that some volumes are not listed, send their records for review first (see above). If the list is empty and Captua shows no such message, tell an administrator before you go on.

In **Overview** Captua warns you earlier, under "Needs attention", when little free space is left, and says how much you can free. For what Captua does when it frees space, and what to do when a volume is not listed, see [Freeing space on the card](/docs/operators/freeing-space/).

## If the application freezes {#if-the-application-freezes}

Press **Ctrl+Alt+F2**, type `sudo systemctl restart captua`, and press Enter. **You see no message while Captua is being restarted; this is normal.** Wait until you see the prompt again, which can take a minute or more, then go back to the application with **Ctrl+Alt+F1**.

If you see a message saying that `captua.service` failed, or if the application still doesn't respond, shut the scanner down with the power button (see above) and switch it on again.
