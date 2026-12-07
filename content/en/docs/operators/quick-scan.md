---
title: "Quick scan"
url: /docs/operators/quick-scan/
translationKey: docs-operators-quick-scan
docs_section: operators
---

With quick scan you take pictures of a few pages with the unit's cameras and take them away as JPEG files. The unit is the scanner: its cameras and the computer that runs Captua. This page is for the person who takes the pictures, with an operator's or an administrator's account, or with a "Quick scan only" account.

## What quick scan is for {#what-quick-scan-is-for}

Quick scan is for loose pictures of a few pages, taken outside any volume.

- Captua saves each picture as a JPEG file.
- The pictures belong to no project and no volume. They are not part of the archive's digitization: Captua does not send them to Fisqua or to the offsite copy, and nobody reviews them.
- Captua keeps the pictures on the unit until you collect them, and then removes them from the unit. If nobody collects them, Captua removes them after a time (see [How long Captua keeps your pictures](#how-long-captua-keeps-your-pictures)).
- The pictures belong to your account. If you sign in with the same account on another device, you see the same pictures. An account has one quick scan at a time.

## Before you start {#before-you-start}

- **Your account must have quick scan.** An administrator switches quick scan on for an operator or an administrator in **Users**, or gives you a "Quick scan only" account. Reviewers cannot use quick scan.
- **The cameras must be set up.** Captua must know which camera photographs which page. Only an operator or an administrator can set up the cameras, on the capture screen (see [Before the first capture of a volume](/docs/operators/capturing/#before-the-first-capture-of-a-volume)). Until then, the quick scan screen shows "The cameras are not set up. Only an operator or an administrator can set them up." and no button to take pictures.

## Taking pictures {#taking-pictures}

### Opening quick scan {#opening-quick-scan}

- **With a "Quick scan only" account,** Captua opens the quick scan screen when you sign in. It is the only screen this account can open. In its header you have the language buttons, "Español" and "English", and your account menu, with "Change password" and "Log out".
- **With an operator's or an administrator's account,** click **Quick scan** in the sidebar. To go back, click "Back to the overview".

In the header of the screen, which has the title "Quick scan", Captua shows how many pictures you have and how much space they take.

### Steps {#steps}

1. Choose "Both cameras", "Left camera" or "Right camera". Captua shows the view of each camera you chose.
2. Set the pages in place.
3. Click "Take picture", or press the capture key, as on the capture screen (see [Taking a capture](/docs/operators/capturing/#taking-a-capture)). While Captua takes the picture, the button reads "Taking the picture…".
4. Captua adds the new picture to your pictures, which it shows in the order you took them.

Captua starts your quick scan when you take your first picture.

With "Both cameras", Captua takes two pictures each time and numbers them in reading order: first the right camera's picture of the even/verso page, then the left camera's picture of the odd/recto page.

### Enlarging and deleting a picture {#enlarging-and-deleting-a-picture}

- **To enlarge a picture,** click it. Captua shows it at full size. Click "Close" to go back.
- **To delete a picture,** click "×" beside it. Captua deletes it at once, without asking, and the picture cannot be recovered.

## The cameras are held for you while you take pictures {#the-cameras-are-held-for-you}

The unit has one pair of cameras. When you take a picture, Captua holds the cameras for you. While it holds them, nobody else can capture into a volume, take quick scan pictures, or change the camera set-up or the camera settings. Other people still see what the cameras see.

Captua does not hold the cameras when you open the quick scan screen, only from your first picture. Captua stops holding the cameras for you:

- when you click "Finish". Captua shows "You finished. Other people can use the cameras now. Captua keeps your pictures on the unit until you collect them." When you take your next picture, Captua holds the cameras for you again.
- 10 minutes after your last picture. Enlarging, deleting or downloading pictures does not count as a picture.
- when your pictures are removed from the unit.
- when an administrator releases the cameras. Captua keeps your pictures on the unit, and holds the cameras for you again when you take your next picture.
- when Captua restarts.

When you have taken the pictures you need, click "Finish", so that other people do not have to wait.

### When someone else is using the cameras {#when-someone-else-is-using-the-cameras}

If another person holds the cameras for a quick scan, Captua takes no picture and shows their username in this message: "*username* is using the cameras for a quick scan. You can capture when they finish, or once they have gone ten minutes without taking a picture."

If another person is using the cameras for a volume, or used them in the last few minutes, Captua takes no picture and shows: "*username* is using the cameras. Try again in a few minutes."

## Collecting your pictures {#collecting-your-pictures}

How you collect the pictures depends on where you are.

- **At the unit's own screen,** Captua offers "Copy to USB drive" and "Collect on another device". It offers no download there, because the file would be saved on the unit itself.
- **On a phone or a computer,** Captua offers "Download (ZIP)".

Either way, Captua puts the pictures in a folder named `quick-scan_` followed by the date and time you started the quick scan on the unit's clock (`YYYYMMDD-HHMMSS`). The pictures in it take the folder's name and a number from `0001`, in the order you took them.

### Copying to a USB drive at the unit {#copying-to-a-usb-drive}

Use a USB drive formatted as FAT32 or exFAT. Captua lists only USB drives in one of those formats, and only when no part of the drive is already open on the unit.

1. Plug the USB drive into the unit.
2. Click "Copy to USB drive". Captua looks for USB drives and lists each one with its name, its size and its format.
3. Choose the drive and click "Copy". If Captua shows "No USB drive found. Plug in a USB drive formatted as FAT32 or exFAT and press Refresh.", check the drive and click "Refresh".
4. Wait. Captua shows how many files it has copied. Closing the window does not stop the copy.

Captua does these steps in this order:

1. It copies the pictures into a new folder on the drive. If the drive already holds a folder of that name from an earlier copy, Captua adds `-2`, `-3` and so on to the name, up to `-20`.
2. It reads each picture back from the drive and checks that it matches the one on the unit.
3. It releases the drive (it unmounts it).
4. Only then does it remove the pictures from the unit.

When Captua has done all four steps, it shows "Captua copied the *n* pictures to the folder *folder* on the USB drive and checked that each one matches the one on the unit.", then "Captua removed them from the unit." and "You can remove the USB drive."

You can take or delete pictures while Captua copies, but then Captua removes nothing from the unit. If Captua copied the pictures but removed nothing from the unit, it says why, under the lines about the copy:

- **"Pictures were taken or deleted during the copy, so Captua removed nothing from the unit. Copy them again to collect them all."** The pictures on the unit are not the ones Captua copied. Copy them again.
- **"These pictures were already removed from the unit."** Someone removed them while Captua copied, for example from another device with your account.
- **"Captua is removing these pictures from the unit."** Someone is removing them at that moment.
- **"Captua could not remove the pictures from the unit, so they are still there. Copy them again, or remove them with 'Remove without collecting'."** Do what the message says.

If Captua cannot finish the copy, it removes nothing from the unit and says why (see [If something goes wrong](#if-something-goes-wrong)).

### Collecting on a phone or a computer {#collecting-on-another-device}

At the unit's own screen, click "Collect on another device". Captua shows these steps and the unit's addresses. Then, on the phone or computer:

1. Connect the phone or computer to the same network as the unit.
2. In its web browser, open one of the addresses Captua showed.
3. Sign in with the account you use on the unit.
4. Open Quick scan and click "Download (ZIP)". The browser saves a ZIP file named like the folder, with `.zip` at the end.
5. Captua records the download once it has sent the whole file. It then asks "Can you open the ZIP file and see all *n* pictures?"
6. Open the ZIP file and check that every picture is there and that you can open it.
7. If they are all there, click "Yes, remove them from the unit". Captua removes them and shows "Captua removed the pictures from the unit."

If you cannot open the file, or a picture is missing, click "Download again" and check again. Captua removes nothing until you click "Yes, remove them from the unit".

If you take or delete a picture after the download, Captua no longer counts that download: download the pictures again.

When you open quick scan on the unit's own screen after a download, Captua asks the same question there, and you can confirm at the unit.

## How long Captua keeps your pictures {#how-long-captua-keeps-your-pictures}

While you have pictures on the unit, Captua shows on the quick scan screen until when it keeps them if you do not collect them: "If you do not collect them, Captua keeps them at least until *date*, then removes them from the unit." The date is on the unit's clock.

- **Before a download,** Captua keeps the pictures for 7 days of the unit being on after your last picture.
- **After a download you have not confirmed,** Captua keeps them for 24 hours of the unit being on after the download, in place of the 7 days, so that you can confirm that you have them. Captua then shows "If you do not confirm that you have them, Captua keeps them at least until *date*, then removes them from the unit." Deleting a picture after a download never makes Captua remove the pictures sooner.
- **Time with the unit off does not count.** If the unit is off for a while, Captua keeps the pictures longer than the date shown.

Captua checks once an hour which pictures to remove, so it removes them at the date shown or later, never earlier.

## Removing pictures you do not want {#removing-pictures-you-do-not-want}

- **One picture:** click "×" beside it.
- **All of them:** click "Remove without collecting". Captua asks "Remove these *n* pictures from the unit without collecting them? This cannot be undone." Click "Remove". Captua shows "Captua removed the pictures from the unit."

## If something goes wrong {#if-something-goes-wrong}

### While you take pictures {#while-you-take-pictures}

- **"The cameras are not set up. Only an operator or an administrator can set them up."** Captua does not know which camera photographs which page. Ask an operator or an administrator to set up the cameras on the capture screen.
- **"Captua cannot find this camera. Check that it is connected and on."** The camera you chose is not connected, or Captua does not know which camera it is. Check that the camera is on and its cable connected, then take the picture again. If Captua shows the message again, ask an operator or an administrator to check the camera set-up.
- **"*username* is using the cameras for a quick scan. You can capture when they finish, or once they have gone ten minutes without taking a picture."** See [When someone else is using the cameras](#when-someone-else-is-using-the-cameras).
- **"*username* is using the cameras. Try again in a few minutes."** Someone is using the cameras for a volume. Wait a few minutes and try again.
- **"No capture format has been chosen for this camera yet, so Captua cannot use it for a quick scan. Only an operator or an administrator can choose it, on the capture screen: Camera Controls › Format."** Captua took no picture. Ask an operator or an administrator to choose the format.
- **"Captua could not set a camera to JPEG, so it took no picture. Check the cameras, then try again."** Check that the cameras are on and connected, then take the picture again.
- **"The picture the camera took is not a JPEG, so Captua removed it. Set the camera to JPEG and take the picture again."** The camera saved the picture in another format. Ask an operator or an administrator to set the camera to JPEG, then take the picture again.
- **"The picture could not be taken. Check the cameras, then try again."** Check that the cameras are on and connected, then take the picture again.
- **"Captua took no picture: the storage is nearly full and Captua needs what is left to keep working. Collect or remove pictures. If that is not enough, an administrator or an operator has to free space."** Collect or remove your pictures. If that is not enough, tell an operator or an administrator.
- **"This quick scan holds 9,999 pictures, the most it can. Collect them, then take more."** Collect or remove the pictures, then take more.
- **"Captua now stores captures on another drive. Collect these pictures, then take new ones."** An administrator changed the drive where Captua saves captures. Collect the pictures you have; your next quick scan uses the new drive.
- **"Captua is still taking a picture. Wait for it, then try again."** You asked Captua to collect or remove the pictures while it was taking one, for example on another device with your account. Wait, then try again.
- **"Something went wrong. Try again."** Try again. If Captua shows the message again, tell an administrator.

### While you copy to a USB drive {#while-you-copy-to-a-usb-drive}

When Captua cannot finish the copy, it removes nothing from the unit.

- **"Captua could not read the USB drives. Press Refresh to try again."** Click "Refresh".
- **"Captua is already copying to a USB drive. Wait for that copy to finish, then try again."** The unit makes one copy to a USB drive at a time, whoever started it. Wait, then try again.
- **"Captua cannot copy to this drive. It has to be a USB drive formatted as FAT32 or exFAT. Press Refresh and choose again."** Use a drive in one of those formats, click "Refresh" and choose it.
- **"On this unit, Captua cannot check a copy on a drive in this format, so it copied nothing. Use a USB drive formatted as FAT32."** Use a drive formatted as FAT32.
- **"Captua could not open the USB drive. Pull it out, plug it in again and press Refresh."** Do what the message says.
- **"The USB drive does not have room for these pictures. Free space on it or use another drive."** Free space on the drive, or use another one.
- **"Captua could not write to the USB drive. Check the drive and try again."** The drive was pulled out, or it is faulty. Check the drive and copy again.
- **"Captua could not read one of the pictures on the unit, so it removed nothing. Try again."** Copy again. If Captua shows the message again, tell an administrator.
- **"One of the pictures copied to the USB drive does not match the one on the unit, so Captua removed nothing. Try again, or use another drive."** Copy again, or use another drive.
- **"Captua copied the pictures but could not unmount the USB drive, so it removed nothing from the unit. Do not pull the drive out until an administrator unmounts it in Settings › Storage."** Leave the drive in the unit and tell an administrator.
- **"This USB drive already holds 20 copies of these pictures, the most it can hold. Use another drive, or remove the older copies from this one."** Do what the message says.
- **"There are no pictures to copy."** Your quick scan holds no pictures.
- **"Captua is restarting. Try again in a minute."** Wait a minute, then copy again.
- **"Captua cannot read the progress of the copy right now. The copy may still be running. Do not pull the drive out."** Leave the drive in the unit and wait.
- **"Captua lost track of this copy. Do not pull the drive out. Tell an administrator, who has to unmount it."** Leave the drive in the unit and tell an administrator.
- **"You can copy pictures to a USB drive only at the unit's own screen, with the drive plugged into the unit."** Copy at the unit's own screen, or download the pictures on your device.

### While you collect on another device {#while-you-collect-on-another-device}

- **"Captua could not find the unit's address. Close this window and press Collect on another device again."** Do what the message says. The steps in the window still apply.
