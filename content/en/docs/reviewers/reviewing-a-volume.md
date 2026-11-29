---
title: "Reviewing a volume"
url: /docs/reviewers/reviewing-a-volume/
translationKey: docs-reviewers-reviewing-a-volume
docs_section: reviewers
---

This page applies to a unit where reviewers work on the unit itself. On a unit in Fisqua mode, you review in Fisqua.

## Find the volumes to review {#find-the-volumes-to-review}

You can review the records an operator has sent for review. There are three places to find them.

- **Overview.** Under "Digitizations in progress", choose "Board". Captua puts each volume in a stage: "Capturing", "To recapture", "In review" or "Approved". Under "In review" you see the volumes that have records to review. Click "Review" on a volume to open it.
- **Volumes.** Choose "In review" under "Stage" and click a volume's row. On a unit where the volumes are grouped by project, open **Projects**, then the project, and read each volume's stage there.
- **Queue.** On each queue item you can read its volume's stage.

Captua keeps a volume under "Capturing" until the operator has sent every record for review. You can still open that volume and review the records the operator has sent.

## Look at the records {#look-at-the-records}

On the volume's page you can choose how to see the records: "List view", "Grid view" or "Spread view".

- In "Grid view" you see one card per record with its status. Click "Filters" and choose a status under "Filter by status:" to see only those records, for example "In review".
- Click a row or a card and Captua opens that record in "Spread view", with both pages side by side.

In "Spread view":

- Use the zoom buttons to look closely: "Zoom in", "Zoom out", "Fit to screen" and "Actual size (1:1)". Captua zooms and moves both pages together.
- Click "Previous" or "Next" to go from record to record, or click a thumbnail in the strip below the images.
- Read the caption under each image to know which page it is: "Right camera · even/verso" or "Left camera · odd/recto".

Captua shows you the current images of each record. If an operator retook a record, you see the retake.

## What the marks on a record mean {#what-the-marks-on-a-record-mean}

- **Status:** "Captured" (not yet sent for review), "In review", "Approved" or "Rejected".
- **"Opening not captured" and "Page not captured":** the operator still has to capture a page pair or one page.
- **"Closed":** an operator checked in the volume that there was nothing to capture there. Under the record, Captua shows the reason the operator chose and the note the operator wrote.
- **"Pending recapture":** a reviewer (you or another) rejected the record and the operator has not retaken it yet.

## Export or download the volume {#export-or-download-the-volume}

On the volume's page, click the archive-box icon in the bar on the right. Captua opens "Export or download" and offers what you can get from the volume.

- **"Archive package (BagIt)"** is the final version of the volume: the images, their checksums and a manifest. You can get it only when every record is approved; until then Captua marks it "Requires all approved". If you choose it while some records are not approved, Captua shows "Cannot export yet" and lists those records.
- **"Images (ZIP)"** has only the image files. You can get it at any time.
- **"Capture manifest (Fisqua)"** is a file for Fisqua. An administrator uses it; you don't need it to review.

To export the archive package:

1. Click "Archive package (BagIt)". Captua builds the package and shows its progress.
2. When Captua shows "Export complete", click "Download ZIP". Your browser saves the file on the computer you are using.

If Captua says that some files of the volume are stored offsite and it cannot build the package, tell an administrator, who can bring the files back to the unit.
