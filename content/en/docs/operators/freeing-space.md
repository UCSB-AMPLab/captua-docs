---
title: "Freeing space on the card"
url: /docs/operators/freeing-space/
translationKey: docs-operators-freeing-space
docs_section: operators
---

Captua saves the images on the unit's SD card, and every capture takes up space on it. Once a volume is complete in the offsite copy (the copy kept outside the unit), you can remove that volume's images from the SD card to free space. Operators and administrators can do this.

## What happens when you free space {#what-happens-when-you-free-space}

Captua removes from the SD card the volume's files that are already verified in the offsite copy: the images, and the previews of RAW captures. It removes nothing that is not there.

- The images are still stored in the offsite copy.
- Captua keeps on the unit each image's thumbnail, 600 pixels on its longer side, and a reduced preview, 1,600 pixels on its longer side. You can still browse the volume and check its pages.
- Later, an administrator can restore the images to the SD card. Only an administrator can do this.

## When to do it {#when-to-do-it}

Under "Needs attention", in **Overview**, Captua warns you when little space is left, and tells you how much you can free.

Free space before the SD card is full. Once only the space Captua needs to keep working is left, Captua takes no more captures until you free space.

## Steps {#steps}

1. Open **Settings › Storage**. Under "Volumes with space to free", Captua lists the volumes whose files are all verified in the offsite copy, from the one with the most space to free to the one with the least.
2. Click "Free space" beside the volume. In "Space on the SD card", Captua explains what it is about to do. Then click "Free space on the SD card".
3. Captua checks the volume and, in "Free space on the SD card?", tells you how many files it will remove and how much space they take up. Read the message and click "Free space".
4. Wait. Before it removes each file, Captua compares its checksum with the offsite copy's again. Captua can take several minutes over it. You can close the dialog: Captua goes on working.
5. When it has finished, Captua shows "Captua finished freeing space" and tells you how many files it removed.

If you need more space, repeat the steps with the next volume in the list.

## Which volumes to start with {#which-volumes-to-start-with}

The first volume in the list is the one with the most space to free. Before you free a volume's space, check whether anyone asked you to keep it: if an administrator asked you to leave it on the unit, don't free its space.

Captua does not free the space of a volume that has records that have not been sent to review, so it leaves that volume out of the list. Under the list, Captua tells you how many volumes are left out for that reason, for example: "Captua leaves 1 volume out of the list because it holds records that have not been sent to review. You can free its space after sending them."

If you see that message, send those volumes' new records for review, as described in [Sending a finished volume for review](/docs/operators/card/#sending-a-finished-volume-for-review), on the operator card. After you send them, you can free their space. For this, Captua counts only records that are captured and ready to send, not rejected records that have not been retaken yet.

## From the volume's page {#from-the-volumes-page}

You can also free a volume's space from its page. Beside the offsite copy line there is a three-dot button, "Space on the SD card". Open it and click "Free space on the SD card". The rest of the steps are the same.

If the volume has records that have not been sent to review, Captua does not free its space and shows: "This volume has records that have not been sent to review. Send them to review first, then free space."

Once the space is freed, Captua shows on the offsite copy line how many of the volume's files are no longer on the SD card.

## If the list is empty {#if-the-list-is-empty}

When no volume has all its files verified in the offsite copy, Captua shows "No volume has space to free for now. A volume's space can be freed once every one of its files is verified in the offsite copy."

If Captua tells you under that message that some volumes are not listed, send their records for review first (see [Which volumes to start with](#which-volumes-to-start-with)). Otherwise, tell an administrator.

## If you need to see an image that is no longer on the card {#if-you-need-to-see-an-image-that-is-no-longer-on-the-card}

In a volume whose space you freed, Captua shows each image's reduced preview, labeled "Reduced preview (1,600 px)", instead of the full-size image. Over the image, Captua shows "Image stored offsite".

If you need to see one image at full size, click "Download again at full size". Administrators and operators can do this, on a unit that can read the offsite copy. While Captua downloads the image from the offsite copy, it shows "Downloading at full size…" on the button. Captua then shows the image at full size, labeled "Temporary full size", and keeps it on the unit for 24 hours from the download. After that, Captua removes it and shows the reduced preview again. The volume stays freed.

- If Captua shows "There is not enough free space on the unit to download the image at full size.", free space first.
- If Captua shows "Other images are being downloaded. Try again in a moment.", wait and click the button again.
- If Captua shows "The image could not be downloaded at full size. Try again later.", try again later.

To bring all of a volume's images back to the SD card, ask an administrator to restore the volume.
