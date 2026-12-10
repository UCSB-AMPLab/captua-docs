---
title: "Aligning the cameras with the card"
url: /docs/operators/aligning-the-cameras/
translationKey: docs-operators-aligning-the-cameras
docs_section: operators
---

Captua can measure how each camera is aligned with the page it photographs. You photograph a printed card with each camera, and Captua tells you whether the camera needs adjusting and in which direction.

## Print the card {#print-the-card}

1. On the capture screen, click "Check cameras", then "Check alignment with the card".
2. Under "Print the card", choose "Letter" or "A4".
3. Print it at 100% scale, never "fit to page". Check with a ruler that the 200 mm (7 7/8 in) line measures 200 mm.
4. Laminate the card with matte film, so that the lights leave no glare on it.
5. Trim the laminated card along the outer edge of the black line on its gutter side, with a knife and a metal ruler. Keep the cut within 0.5 mm (1/64 in) of the line: the cut edge is what you lay against the gutter, and any error in the cut goes into Captua's reading.

## Photograph the card with each camera {#photograph-the-card-with-each-camera}

1. Lay the card flat on one page, with its gutter side against the gutter, where the two pages meet.
2. Click "Photograph the card" for the camera that photographs that page.
3. Move the card to the facing page and photograph it with the other camera.

Captua shows each picture with the card outlined in green and its gutter side in red. You can't capture while Captua is reading the card.

## Read the result {#read-the-result}

Each camera gets one of three results:

- **"Good"**: leave the camera as it is.
- **"Acceptable"**: you can capture. Captua says which small adjustment would improve the alignment.
- **"Adjust"**: adjust the camera as Captua says, then click "Photograph the card again".

Below the result, Captua says what to do:

- **Rotation**: "Turn the camera clockwise" or "counterclockwise", as seen from behind the camera.
- **Tilt**: "Tip the camera so that it points more toward the gutter", toward the outer edge of the page, or toward the end of the card marked A or B.
- **Gutter**: how much of the facing page the picture includes, or how much of this page is missing next to the gutter, in millimeters and in inches. If too much is missing, Captua says "Move the camera toward the gutter."

Click "Details" for the measurements in degrees, the resolution on the card and how many of the card's four squares Captua read.

## If Captua does not read the card {#if-captua-does-not-read-the-card}

- **"Captua did not find the card in the picture."** Check that the whole card is in the picture, in focus and evenly lit, with no glare on it.
- **"Captua read only one of the four squares on the card, and it needs at least two."** Check the card for glare or shadow.
- **"The card is too small in the picture for a reliable reading."** Move the camera closer to the page, or zoom in.
- **"Captua does not know which page this camera photographs."** Set the page of each camera, then try again.

## Checking and recording {#checking-and-recording}

Any user who can take test captures can check the alignment. Captua does not record the result of a check.

An administrator records the alignment. Captua asks for it in **Overview**, with the notice "Record the cameras' alignment", when it has no record for the cameras or when the cameras were connected as another pair. In that notice, an administrator clicks "Record the alignment", photographs the card with each camera, and clicks "Done". An administrator who is checking the alignment can also click "Record the cameras' alignment" at the top of the dialog.

## When a camera needs adjusting {#when-a-camera-needs-adjusting}

While a camera's recorded result is "Adjust", Captua refuses captures into a volume and shows "A camera needs adjusting". Test captures are not refused. Adjust the camera, and ask an administrator to photograph the card with it again. An administrator can click "Capture anyway".
