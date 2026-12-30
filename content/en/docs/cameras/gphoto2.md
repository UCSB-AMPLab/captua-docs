---
title: "Setting Up gPhoto2-Compatible Cameras"
url: /docs/cameras/gphoto2/
translationKey: docs-cameras-gphoto2
docs_section: cameras
source: docs/users/setting-up-gphoto2-cams.qmd
---

{{< callout type="note" title="List of gPhoto2 compatible cameras" appearance="simple" collapse="true" >}}

For a comprehensive list of gPhoto2-supported cameras, visit the [official support page](http://gphoto.org/proj/libgphoto2/support.php).

To be fully compatible with Captua, cameras should support all of the following capabilities: Image Capture, Trigger Capture, Live View, and Configuration.
{{< /callout >}}

## Connect the cameras to the Raspberry Pi {#connect-the-cameras-to-the-raspberry-pi}

- **Requirements**:
    - 2 x USB 2.0 Type-A to Mini-B (5-pin) **data** cables

{{< callout type="warning" appearance="simple" >}}
Many mini-B cables sold today are **charge-only** and carry no data lines. A charge-only cable produces no symptom on the camera and nothing on the Pi — the camera simply never appears. Two brand-new cables failed exactly this way during hardware validation (one intermittent `error -71` in `dmesg`, then electrical silence). Use cables known to carry data, seat both ends firmly, and verify with `lsusb` (below) before suspecting anything else.
{{< /callout >}}

- **Connections**:
    - Camera side: Plug into the middle port (marked with the USB trident icon).
    - Raspberry Pi side: Plug into any USB-A port (preferably a blue USB 3.0 port).

{{< media id="cannon-eos-rebelt7-usb4cam" >}}

{{< media id="cannon-eos-rebelt7-usb2rpi" >}}

## Verify the connection {#verify-the-connection}

With both cameras connected and **switched on**, run on the Pi:

```bash
lsusb                  # expect one "Canon, Inc." line per camera body
gphoto2 --auto-detect  # expect both cameras listed
```

If a camera is missing: reseat both cable ends, power-cycle the camera body, and check `dmesg | tail` — repeated `error -71` messages point to a bad cable or a poorly seated plug; total silence with a powered-on camera points to a charge-only cable.

## Telling Captua which cameras the unit has {#select-the-gphoto2-backend}

From version 0.3.0, Captua decides which kind of camera to use each time it starts: the kind an administrator chose in **Settings › Cameras**; if nobody chose one, the value of `CAMERA_BACKEND` in `.env`, when it names a kind Captua recognizes; if that is not set, the kind of the cameras connected at that moment; and otherwise the kind it used the last time it started.

To use Canon DSLR cameras, connect them and sign in as an administrator. Open **Settings › Cameras** and, under "Kind of camera", choose "Canon DSLR cameras", or "By the cameras that are connected". If Captua asks "Restart Captua?", click "Restart Captua".

If you don't see the cameras in Captua although `gphoto2 --auto-detect` lists both, check that the `.env` file has no `CAMERA_BACKEND` line for another kind of camera, and that the kind chosen in **Settings › Cameras** is the one connected.

On a unit that runs a release before 0.3.0, make sure the `.env` file has `CAMERA_BACKEND=gphoto2` and restart the service with `sudo systemctl restart dtk`.

From Captua 0.4.0, Captua ignores a `CAMERA_BACKEND` value that names no kind of camera it recognizes, and chooses the kind as if the line were not there. It records the value in its log and shows a notice with it on the capture screen, in **Settings › Cameras**, in **Settings › Diagnostics** and in **Overview**: "The unit's installation settings name a kind of camera Captua does not recognize ("<value>"). Captua did not use that value and chose the kind of camera the same way as when none is set." Correct or remove the line in `.env`. Before 0.4.0, such a value stopped Captua from starting.

## Telling the two cameras apart {#telling-the-two-cameras-apart}

Captua identifies each Canon DSLR by its serial number. If it cannot read one camera's serial, Captua shows "Captua cannot identify one of the cameras" on the capture screen, and no one can capture: "Captua identifies these cameras by their serial number and could not read one camera's serial. Turn that camera off and on again, check that its USB cable is connected, then press "Reconnect cameras". Until then, no one can capture on this unit."

## Canon EOS Rebel T7 {#canon-eos-rebel-t7}

- Set the focus mode to "Manual Focus": On the lens switch, set the focus mode to MF (Manual Focus). From Captua 0.4.0, Captua reads each camera's focus mode before every capture and refuses to capture while a lens is on AF, unless the person at the unit clicks "Capture anyway" (see [Starting the day](/docs/operators/starting-the-day/#check-the-focus-canon-dslr-cameras)).

{{< media id="cannon-eos-rebelt7-lensmf" >}}

- Set the mode to Manual: rotate the mode dial to M (Manual).

{{< media id="cannon-eos-rebelt7-mode" >}}

- Retract the built-in flash: If the flash pops up after turning on the camera, push the flash head down into the closed position.

{{< media id="cannon-eos-rebelt7-flash" >}}

- Set Auto power off: From the camera menu, find the Auto power off setting and set it to 15 minutes.

{{< media id="cannon-eos-rebelt7-config-menu" >}}

{{< callout type="caution" appearance="simple" >}}
When the software opens a session on a body, which happens on the first preview, capture, or settings read after the body is switched on, it attempts to switch the body's Auto power off setting off so the camera cannot sleep mid-session; it never powers the camera off itself. Until a session has been opened, the body's own setting applies, so a body that sat idle before the first preview of the day may already have left the USB bus. The software does not restore Auto power off when it closes a session, so after any shutdown of the service or the Raspberry Pi, not only a crash, the camera can stay on until you switch it off by hand. If the camera menu then shows Auto power off as disabled, set it back to 15 minutes.
{{< /callout >}}

{{< callout type="important" appearance="simple" >}}
When Auto power off fires, the camera does not just sleep — it **drops off the USB bus entirely** (`lsusb` no longer lists it), and the software cannot wake it: a slept body looks exactly like a disconnected one, and the interface will show the camera as not connected. To bring it back, **half-press the shutter button** on the camera, wait a few seconds for it to re-enumerate, then press **Reconnect cameras** in the interface (on the camera panel of **Overview** or in the live preview controls). The same action recovers a body whose USB cable was reseated. Keep this in mind before unplugging anything or restarting services.
{{< /callout >}}

## Exposure and white balance {#exposure-and-white-balance}

An administrator chooses one exposure for both cameras in **Settings › Cameras**, under "Exposure". Captua shows the card only to an administrator. In it, Captua offers four lists: "White balance", "ISO", "Shutter speed" and "Aperture". Each list holds "Left to the camera", followed by the values that every open camera offers, as the cameras name them. If the cameras no longer offer the value that is stored, Captua keeps it in the list but refuses to save it again: choose another. If you choose "Left to the camera", Captua does not change that value. Captua fills the lists only once it has opened the cameras; until then it shows "Captua has not read the cameras' choices yet. Open the capture screen, then come back here."

What a camera offers depends on its mode dial. With the dial on M, the camera offers its full lists of shutter speeds and apertures; on P, it offers one shutter speed and one aperture. Set both dials to M before you choose. Each time Captua shows the card, it reads the lists again from each open camera that is not in use.

When you click "Save", Captua sets the values on the cameras that are open, reads them back, and shows "Exposure saved. Captua has set these values on the cameras that are open." Captua sets the values on a camera that is not open when it opens the camera. Under the lists, Captua shows each open camera with the values it read from it, the settings on which the camera differs from the unit's choice ("Not the unit's choice: …"), and the values Captua could not set ("Captua could not set these values: …").

When at least one value is chosen, Captua reads the camera's exposure once more before each capture. If someone changed a value you chose on the camera's dial or menu, Captua sets it back before the shutter, and records "Captua set … back to the unit's exposure: it had been changed on the camera." in **Settings › Diagnostics**, under "System activity". If the camera refuses the value, Captua takes the picture with the camera's own value, and records "Captua could not set … back to the unit's exposure after it was changed on the camera."

## Capture format {#capture-format}

Each camera has a capture format, "JPEG" or "RAW+JPEG", which you choose under "Format" in the "Basic" section of the "Camera Controls" panel on the capture screen. With "RAW+JPEG", "The camera saves a RAW file (CR2). The JPEG is inside it, and Captua copies it out for viewing." Captua stores the format for each camera by its serial number, and sets it on the camera when it opens the camera. When no format is stored for a camera, and the camera's own menu is set to large JPEG (L) or to RAW when Captua opens it, Captua stores that format for it.

Before a page, a retake or a color card shot, Captua sets the camera to the format stored for it. If the camera refuses the format, Captua captures nothing (see [When Captua does not capture](/docs/operators/capturing/#when-captua-does-not-capture)). Always change the format in Captua. If you change it in the camera's own menu while Captua has the camera open, the next picture can be in that other format. Captua then keeps the picture, records the difference in **Settings › Diagnostics**, under "System activity", and sets the stored format again before the following picture.

## Camera log files for failed captures {#camera-log-files-for-failed-captures}

From Captua 0.4.0, Captua keeps the last 2000 lines that libgphoto2 logs for each camera position, each cut to 256 characters. When a capture fails or times out, Captua writes that position's lines to a file in `camera-logs/` under the capture log folder, `/var/log/captua/camera-logs/` by default (`CAPTUA_LOG_DIR`). Each failure has its own file, named `capture-failure-…`, readable by the owner and the group (mode 0640). Captua keeps at most 20 such files and 16 MiB in all, and deletes the oldest first.

This is on by default. To turn it off, set `CAPTUA_CAMERA_LOG_LINES=false` in `.env` and restart Captua. Captua then keeps and writes nothing.
