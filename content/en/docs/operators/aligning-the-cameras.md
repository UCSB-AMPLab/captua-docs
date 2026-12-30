---
title: "Aligning the cameras with the cards"
url: /docs/operators/aligning-the-cameras/
translationKey: docs-operators-aligning-the-cameras
docs_section: operators
---

Captua can measure where each camera points on the page it photographs. You lay a printed card on each page, and Captua reads the card in the camera's live picture while you adjust the camera. A photograph of the card then confirms the reading.

## What you adjust {#what-you-adjust}

Captua judges where the camera points along the gutter: at the middle of the page, or some millimeters toward the front or toward the back. The front is the side of the scanner nearest to you as you operate it. The middle is a fixed point, 256 mm (10.1 in) from the wall at the front end of the glass. It is not the middle of the book you are photographing.

You correct it at the screw that holds the camera on its mount, in either of two ways:

- **Slide the camera** along its mount, toward the front or toward the back.
- **Turn the camera on its screw**, so that it points more toward the front or more toward the back.

Either one moves the point the camera looks at. A camera that points at the middle of the page can still be turned on its screw, with its place on the mount making up for the turn. Captua checks for that in the photograph.

Captua also reports the picture's rotation, its tilt and where the gutter falls in the picture. These depend on the scanner and on the zoom, so Captua shows them as figures and gives no advice about them.

## Print and prepare the cards {#print-and-prepare-the-cards}

There are two cards, one for each camera. They are mirror images of each other and carry different squares, so that Captua can tell them apart.

1. On the capture screen, click "Check cameras", then "Check alignment with the card".
2. Click "Print the cards". Print the "Card for the left camera" and the "Card for the right camera", each as "Letter" or "A4".
3. Print them at 100% scale, never "fit to page". Check with a ruler that the 200 mm line on each card measures 200 mm.
4. Laminate each card with matte film, so that the lights leave no glare on it.
5. Trim each laminated card on two sides, the gutter side and the front end, along the outer edge of the black line, with a knife and a metal ruler. Keep each cut within 0.5 mm (1/64 in) of the line. These two edges are what you lay against the gutter and against the wall at the front end of the glass, and any error in a cut goes into Captua's reading.

## Lay the cards {#lay-the-cards}

Lay each camera's card flat, printed side up, on the page that camera photographs. Each camera looks across the gutter at the page on the other side, so the card for the left camera goes on the page across the gutter from the left camera, and the card for the right camera on the page across from the right camera.

1. Push the card's gutter side against the gutter, where the two pages meet.
2. Slide the card along the gutter until its front end, marked "FRONT END", stops against the wall at the front end of the glass.

The stop is the wall, not the edge of the glass: the glass can sit a little away from the wall.

Leave the card there at every zoom, even when part of it is outside the picture. Captua measures from the card's front end, so a card that has moved away from the wall gives a wrong reading.

## Adjust each camera on the live reading {#adjust-each-camera}

Captua shows one camera at a time. Choose "Left camera" or "Right camera" at the top of the screen.

The camera's live picture is on the left, with the card's outline drawn over it. Under "Where the camera points", Captua shows:

- the distance from the middle of the page, for example "9 mm farther away from you";
- a drawing of the camera seen from above, with an arrow around the screw that shows which way to turn it;
- a meter that runs from "front" to "back", with a marker for where the camera points now and an arrow that shows which way the marker has to move. The marker is in the green part when the camera points within 5 mm (0.2 in) of the middle, and the arrows disappear;
- what to do, for example "Point the camera 9 mm (0.35 in) toward you: slide it, or turn it on its screw."

Loosen the screw, slide or turn the camera, and watch the marker move. Captua reads the card about twice a second. When the marker is in the green part, Captua shows "Tighten the screw without moving the camera, then photograph the card."

Until a camera has photographed the card once, Captua shows "Photograph the card once. Until then, the live figures are approximate." Photograph the card, click "Back to the live reading" and go on from there. If you change the zoom, photograph the card again before you rely on the live figures. Captua shows the message again only when you change the zoom in Captua, not when you turn the zoom ring on the lens.

You can't capture while the live reading is open. After 10 minutes Captua pauses it; click "Resume" to go on.

## Photograph the card {#photograph-each-card}

Click "Photograph the card". Captua takes one picture at full size, reads the card in it, and shows the picture with the card's outline in green, its gutter side in red and its front end in blue.

Tightening the screw can move the camera, so photograph the card after you tighten it.

## Read the result {#read-the-result}

Each camera gets one of three results:

- **"Good"**: the camera points within 5 mm (0.2 in) of the middle of the page. Leave it as it is.
- **"Acceptable"**: the camera points within 15 mm (0.6 in) of the middle. You can capture. Captua says how far to move the point.
- **"Adjust"**: the camera points more than 15 mm (0.6 in) from the middle, or it is turned on its screw by more than 3°. Click "Back to the live reading", adjust the camera, and photograph the card again.

When the camera is turned by more than 3°, Captua adds "Turn the camera on its screw so that it points more toward you", or "farther away from you". After you turn it, the camera points somewhere else, so slide it until the marker is back in the green part.

Captua also shows, under "Gutter", how much of the facing page is in the picture, or how much of this page is outside the picture next to the gutter.

Click "Details" for the measurements, the resolution on the card and how many of the card's squares Captua read.

Click "Next: the right camera", or "Next: the left camera", to go on to the other camera.

## If Captua does not read the card {#if-captua-does-not-read-the-card}

- **"Captua did not find the card in the picture."** Check that the card is in the picture, in focus and evenly lit, with no glare on it.
- **"This is the card for the other camera. Replace it with this camera's card."** Exchange the two cards.
- **"Captua read only one of the squares on the card, and it needs at least two."** Check the card for glare or shadow.
- **"Some of the squares on the card are in the picture, but Captua could not read them."** Check them for glare, a shadow or something covering them. Whatever holds the glass in place may cover a square near the front end; Captua reads the card from the squares that remain.
- **"Captua could not make sense of the card in the picture."** Check that the card lies flat and that nothing covers its squares, then photograph it again.
- **"The card is too small in the picture for a reliable reading."** Move the camera closer to the page, or zoom in.
- **"Captua does not know which page this camera photographs."** Set the page of each camera, then try again.

When a photograph's data does not include the focal length, Captua assumes one and says that the figures it calculated may be off by 20% or more.

## Checking and recording {#checking-and-recording}

Any user who can take test captures can check the alignment. Captua does not record the result of a check.

An administrator records the alignment. Captua asks for it in **Overview**, with the notice "Record the cameras' alignment", when it has no record for the cameras or when the cameras were connected as another pair. In that notice, an administrator clicks "Record the alignment", photographs each card with its camera, and clicks "Done". An administrator who is checking the alignment can also click "Print the cards" and then "Record the cameras' alignment".

A record made with an earlier version of the card no longer counts. Captua says so in the notice, and asks you to print the current cards and record the alignment again.

## When a camera needs adjusting {#when-a-camera-needs-adjusting}

While a camera's recorded result is "Adjust", Captua refuses captures into a volume and shows "A camera needs adjusting". Test captures are not refused. Adjust the camera, and ask an administrator to photograph the card with it again. An administrator can click "Capture anyway".
