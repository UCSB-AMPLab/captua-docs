---
title: "Capturing"
url: /docs/operators/capturing/
translationKey: docs-operators-capturing
docs_section: operators
---

On the capture screen you see what each camera sees. You turn the page, press the capture key, and Captua saves one image from each camera.

## Before the first capture of a volume {#before-the-first-capture-of-a-volume}

Captua may ask you for up to three things when you open the capture screen. You can't capture until you have answered each one: Captua refuses the capture (see [When Captua does not capture](#when-captua-does-not-capture)).

- **Which camera photographs which page.** If Captua doesn't know, it shows both images and asks "Which image is the odd/recto page?". Choose it and click "Confirm".
- **The focus check**, on a scanner with Canon DSLR cameras. See [Starting the day](/docs/operators/starting-the-day/).
- **The color card shots.** If they are required on the unit, Captua shows "Take the color card shots". Place the card under each camera, under the same light as the pages, and click "Take shot" for each one. Click "Take again" if a shot isn't good, then "Continue". Captua asks again if someone changes the camera settings after the last shots.

If you have no color card, click "Skip" and then "Skip the shots". Captua marks the volume as having no color card shots.

## One camera or two {#one-camera-or-two}

In the "Camera Controls" panel, choose "Double Camera" for a bound volume photographed as page pairs, or "Single Camera" to photograph one image at a time. Captua opens a volume in the mode of its last capture, and a new volume with two cameras.

With two cameras, Captua labels each image: "Right camera · even/verso" and "Left camera · odd/recto".

## Taking a capture {#taking-a-capture}

1. Turn the page and set it in place for the capture.
2. Press the capture key: the foot pedal, if the scanner has one, or the space bar. You can also click the round "Capture" button on the screen.
3. Wait for Captua to finish the capture before you turn the page.

Holding the key or the pedal down doesn't take a second capture, and Captua ignores the key while a capture is running, while a dialog is open or while you are typing in a text box.

Captua takes a capture with the space bar or the letter b. A foot pedal is a keyboard with one key, and Captua accepts it when it sends one of those two. If the pedal sends another key, an administrator or an operator assigns it once in **Settings › Capture key**: click "Press the key or pedal to assign" and press the pedal. From then on Captua takes a capture only with that key. Click "Use the default" to go back to the space bar and b.

## When Captua does not capture {#when-captua-does-not-capture}

Before each capture, Captua checks that the unit is ready. If it is not, Captua captures nothing and says why. This applies to the capture key, the "Capture" button, retakes and "Capture another here".

- **"Captua needs this answer before you can capture."** Captua does not know which camera photographs which page. Captua asks "Which image is the odd/recto page?" again. Answer it, then capture again.
- **"Take or skip the color card shots before capturing."** The volume's color card shots are due. Captua shows the color card step again. Take or skip the shots, then capture again. Captua does not ask for the shots before a retake.
- **"Captua could not read the list of cameras, so it captured nothing."** Check that the cameras are on and that their cables are connected. Then capture again.
- **"A lens is on AF"** or **"Both lenses are on AF"**. See [Check the focus, in Starting the day](/docs/operators/starting-the-day/#check-the-focus-canon-dslr-cameras).

## Retaking the last capture {#retaking-the-last-capture}

If the capture you just took is wrong (a hand in the frame, a page not flat), click "Retake the last opening", or "Retake the last image" with one camera, and confirm. Captua keeps the earlier images as earlier versions.

Captua doesn't answer the capture key for this button: click it on the screen. Captua shows the button only for the capture you took last on this screen. To retake an earlier one, see [Retakes and pages never captured](/docs/operators/retakes/).
