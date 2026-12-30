---
title: "Starting the day"
url: /docs/operators/starting-the-day/
translationKey: docs-operators-starting-the-day
docs_section: operators
---

What you do each morning before the first capture: switch the scanner on, sign in, check the cameras, check the light and check the focus.

## Sign in {#sign-in}

1. Switch on the scanner, its lights and its cameras, following the instructions for your scanner, and wait until you see the sign-in screen.
2. Type your username and password and click "Log in".
3. The first time you sign in, Captua asks you to choose your language. It uses that language whenever you sign in, on any device. You can change it in **Settings › Language**.

If you forgot your password, ask the project lead. Captua has no way to reset it from the sign-in screen.

Captua keeps you signed in for eight hours, and renews the session while you use the unit. If nobody presses a key or touches the screen for about eight hours, Captua signs you out.

## Look at Overview {#look-at-overview}

After you sign in, Captua opens **Overview**. Read two parts of it before you capture.

- Under **Needs attention** you see what you have to deal with first: a camera Captua can't detect or can't capture with, storage that is nearly full, page pairs waiting to be retaken, and volumes with records that have not been sent to review.
- Under **Cameras** you see each camera and whether it is connected.

If a camera is not detected, half-press its shutter button to wake it, or unplug its USB cable and plug it in again. Then click "Reconnect cameras". If a camera is connected but Captua can't capture with it, click "Check cameras" to see why.

## Check the light {#check-the-light}

Do this before the first capture of the day, and again whenever someone moves a light or a camera.

1. Switch on the scanner's lights. Switch off any other lamp that reaches the book, and block direct light from windows.
2. Put a book under the cameras and hold the pages in place, as you do to capture. If the scanner has a glass, lower it.
3. With Canon DSLR cameras, use the test captures in step 2 of "Check focus", below: Captua doesn't save them. With other cameras, click "Check cameras" on the capture screen, then "Take test captures". Take test captures and look at the whole of each photo, including the edges and corners. Look for a bright spot or band, which is a lamp reflected in the glass, the page or the surface around it, and for one side of the page that is darker than the other.
4. If you see a reflection, move the lamp farther to the side or change its angle. Don't move the camera: you would have to align it again.
5. Take test captures again, until there is no reflection and the light is even.

## Check the focus (Canon DSLR cameras) {#check-the-focus-canon-dslr-cameras}

The first time you open the capture screen after you sign in, Captua opens "Check focus". It has three steps.

1. **Set the lenses to AF.** Light the book as you do to capture. Open it where both pages have text and put it under the cameras. Don't use a blank page: the cameras need text to focus on. On each lens, slide the AF / MF switch on the side of the barrel to AF. Captua shows a tick for each camera when it reads AF from it.
2. **Test captures.** Hold the pages in place, as you do to capture. Press the capture key or click "Take test captures". Each camera focuses and then captures, which can take up to 20 seconds. Zoom in on both captures: the text must be sharp. If it isn't, click "Take again". Captua doesn't save these captures.
3. **Set the lenses to MF.** Slide both switches to MF without touching the focus ring. Captua shows a tick for each camera when it reads MF. When you see both ticks, click "Continue".

Captua opens the check again when you come back to the capture screen after 15 minutes without a capture. You can also open it yourself with "Refocus".

{{< callout type="warning" appearance="simple" >}}
**Never capture with a lens on AF:** the camera takes about 12 seconds longer over each capture, can stop answering, and can focus on something other than the page.
{{< /callout >}}

Before each capture, Captua reads whether each lens is on AF. If one is, Captua does not capture and asks you what to do. It shows "A lens is on AF", or "Both lenses are on AF", and says which camera reads AF.

- Click "Cancel" to capture nothing. Captua shows "Captua did not capture: the right camera reads AF", or names the camera concerned. Set the lens to MF, or click "Refocus" to set the focus again, and capture again.
- Click "Capture anyway" to take that one capture with the lens on AF. Captua asks again at the next capture.

Captua does not ask during the test captures of "Check focus".

## Calibrate the focus (Pi cameras) {#calibrate-the-focus-pi-cameras}

On a unit with Pi cameras whose lens Captua sets itself, Captua offers "Calibrate focus" in the "Focus" section of the "Camera Controls" panel, on the capture screen. Administrators and operators can use it. Captua stores the position it finds for that camera, and sets the camera's lens to it before every capture. When no position is stored for a camera, Captua takes its pictures at the position its lens holds.

Calibrate each camera before you capture with it for the first time, and again whenever its captures are not sharp.

1. Light the book as you do to capture. Open it where the page has text and put it under the cameras.
2. In the "Camera Controls" panel, choose the camera. With "Double Camera", click the camera's name and choose the camera from the list.
3. Open "Focus" and click "Calibrate focus". While Captua works, it shows "Focusing…" on the button. Captua photographs the middle of the camera's view at a series of lens positions, keeps the sharpest position, and leaves the lens there. Captua holds back any capture with that camera until the calibration has finished.
4. Captua shows "Focus set. Lens position: …", with the position it found.
5. Repeat the steps with the other camera.

Captua shows a tick beside the name of each camera whose focus it has stored.

If the calibration does not succeed, Captua shows one of these messages:

- **"Captua found no lens position that gives a sharper picture. Check that a page is in view and lit, then calibrate the focus again."** Captua puts the lens back where it was. Check the page and the light, and click "Calibrate focus" again.
- **"This camera has no focus that Captua can set."** Tell an administrator.
- **"Captua could not set the focus of the camera. Restart the unit. If that does not help, check the camera's cable."**
- **"Autofocus failed"**: Captua could not calibrate the focus for another reason. Click "Calibrate focus" again. If that does not help, tell an administrator.

If Captua cannot set a camera's lens before a capture, it saves nothing and shows "Captua could not set the focus of the right camera. Restart the unit. If that does not help, check the camera's cable.", naming the camera concerned.
