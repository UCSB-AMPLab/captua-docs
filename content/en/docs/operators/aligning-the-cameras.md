---
title: "Aligning the cameras with the cards"
url: /docs/operators/aligning-the-cameras/
translationKey: docs-operators-aligning-the-cameras
docs_section: operators
---

Captua can measure how each camera sits over the page it photographs. You lay a printed card on each page and photograph it with that page's camera, and Captua tells you whether the camera needs adjusting and in which direction.

## What you adjust {#what-you-adjust}

Captua judges two things, and you correct both at the screw that holds the camera on its mount:

- **The camera's turn on its screw.** A camera that is turned on its screw points toward the front or the back of the scanner instead of straight at the page.
- **The camera's position along the gutter.** A camera that sits too far toward the front or the back photographs the page off-center.

The front is the end of the glass nearest to you as you operate the scanner.

Captua also reports the picture's rotation, its tilt about the gutter and where the gutter falls in the picture. These depend on the scanner and on the zoom, so Captua shows them as figures and gives no advice about them.

## Print and prepare the cards {#print-and-prepare-the-cards}

There are two cards, one for each camera. They are mirror images of each other and carry different squares, so that Captua can tell them apart.

1. On the capture screen, click "Check cameras", then "Check alignment with the card".
2. Under "Print the card", print the "Card for the left camera" and the "Card for the right camera", each as "Letter" or "A4".
3. Print them at 100% scale, never "fit to page". Check with a ruler that the 200 mm line on each card measures 200 mm.
4. Laminate each card with matte film, so that the lights leave no glare on it.
5. Trim each laminated card on two sides, the gutter side and the front end, along the outer edge of the black line, with a knife and a metal ruler. Keep each cut within 0.5 mm (1/64 in) of the line. These two edges are what you lay against the gutter and against the front end of the glass, and any error in a cut goes into Captua's reading.

## Lay the cards {#lay-the-cards}

Lay each camera's card flat, printed side up, on the page that camera photographs. Each camera looks across the gutter at the page on the other side, so the card for the left camera goes on the page across the gutter from the left camera, and the card for the right camera on the page across from the right camera.

1. Push the card's gutter side against the gutter, where the two pages meet.
2. Slide the card along the gutter until its front end, marked "FRONT END", stops against the front end of the glass.

Leave the card there at every zoom, even when part of it is outside the picture. Captua measures the camera's position from the card's front end, so a card that has moved away from the front end of the glass gives a wrong position.

## Photograph each card {#photograph-each-card}

Click "Photograph the card" for each camera. Captua shows the picture with the card's outline in green, its gutter side in red and its front end in blue. You can't capture while Captua is reading the card.

## Read the result {#read-the-result}

Each camera gets one of three results:

- **"Good"**: leave the camera as it is.
- **"Acceptable"**: you can capture. Captua says which small adjustment would improve the alignment.
- **"Adjust"**: adjust the camera as Captua says, then click "Photograph the card again".

Below the result, Captua says what to do:

- **Turn**: "Turn the camera on its screw so that it points more toward the front", or "more away from the front". Loosen the screw, turn the camera's body, and tighten the screw again.
- **Position**: "Slide the camera 6.0 mm (0.24 in) toward the front", or "away from the front". Loosen the screw, slide the camera along its mount by that distance, and tighten the screw again.
- **Gutter**: how much of the facing page the picture includes, or how much of this page is missing next to the gutter, in millimeters and in inches.

Tightening the screw can move the camera. After you tighten it, photograph the card again and check the result.

Click "Details" for the measurements, the resolution on the card and how many of the card's squares Captua read.

## If Captua does not read the card {#if-captua-does-not-read-the-card}

- **"Captua did not find the card in the picture."** Check that the card is in the picture, in focus and evenly lit, with no glare on it.
- **"This is the card for the other camera. Replace it with this camera's card."** Exchange the two cards.
- **"Captua read only one of the squares on the card, and it needs at least two."** Check the card for glare or shadow.
- **"Some of the squares on the card are in the picture, but Captua could not read them."** Check them for glare, a shadow or something covering them. Whatever holds the glass in place may cover a square near the front end; Captua reads the card from the squares that remain.
- **"Captua could not make sense of the card in the picture."** Check that the card lies flat and that nothing covers its squares, then photograph it again.
- **"The card is too small in the picture for a reliable reading."** Move the camera closer to the page, or zoom in.
- **"Captua does not know which page this camera photographs."** Set the page of each camera, then try again.

When the picture's data does not include the focal length, Captua assumes one and says that its figures may be off by 20% or more.

## Checking and recording {#checking-and-recording}

Any user who can take test captures can check the alignment. Captua does not record the result of a check.

An administrator records the alignment. Captua asks for it in **Overview**, with the notice "Record the cameras' alignment", when it has no record for the cameras or when the cameras were connected as another pair. In that notice, an administrator clicks "Record the alignment", photographs each card with its camera, and clicks "Done". An administrator who is checking the alignment can also click "Record the cameras' alignment" at the top of the dialog.

A record made with an earlier version of the card no longer counts: Captua treats it as it treats a record for another pair of cameras, and asks for the alignment to be recorded again.

## When a camera needs adjusting {#when-a-camera-needs-adjusting}

While a camera's recorded result is "Adjust", Captua refuses captures into a volume and shows "A camera needs adjusting". Test captures are not refused. Adjust the camera, and ask an administrator to photograph the card with it again. An administrator can click "Capture anyway".
