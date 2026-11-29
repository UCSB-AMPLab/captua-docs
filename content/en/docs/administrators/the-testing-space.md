---
title: "The testing space"
url: /docs/administrators/the-testing-space/
translationKey: docs-administrators-the-testing-space
docs_section: administrators
---

The testing space is one shared account for practice and tests. With it, a person can create projects and volumes and capture into them without touching real work. Testing projects and volumes stay on the unit: Captua never sends them to Fisqua and never copies them offsite. Captua removes each testing volume a set number of days after its last capture.

A unit has one testing account, whatever its mode. Several people can use it at the same time.

## Switching it on {#switching-on}

Only an administrator can open **Settings › Testing**.

1. Enter a username and a password for the testing account.
2. In "Days without a new capture before Captua removes a testing volume", enter a whole number from 1 to 365. Captua proposes 30.
3. Click "Switch on".

Give the username and the password to the people who will practice. They sign in with them like any other account, and to leave they click "Log out".

## What a person sees in the testing space {#inside}

- The badge "Testing" beside the account name, and in the top bar of the capture screen.
- In the sidebar, only **Overview**, **Projects** and **Settings**. In **Settings**, only **Network**, **Language** and **Power**.
- In **Overview**, the heading "Testing space" and the button "Go to Projects".
- On each testing volume, the date on which Captua will remove it.

In the testing space a person can:

- create projects, choosing "JPEG only" or "RAW and JPEG";
- create volumes and capture into them;
- download the pictures, or copy a testing volume to a USB drive formatted as FAT32 or exFAT;
- delete the testing volumes and projects.

A person cannot change the camera set-up there, send a volume for review, review, export, or import a list. Nothing moves between the testing space and real work.

## What the others see {#others}

Operators and reviewers never see testing projects or volumes. As an administrator, you see the number of testing projects and volumes in **Settings › Testing**. In **Users**, you see the testing account with the badge "Testing" and without actions.

## Changing the account or the term {#changing}

In **Settings › Testing**:

- To change the number of days, click "Save term". Captua moves the removal date of every existing testing volume by the difference.
- To change the username, click "Rename account".
- To change the password, click "Set new password". Captua signs out everyone who is using the testing account.

The testing account's password is set only here. It cannot be changed from the account menu or from **Users**.

## The space kept for real work {#reserve}

In "Free space kept for real work, in GB", enter a whole number from 1 to 10000 and click "Save reserve". Captua proposes 20. When the unit's free space falls below that figure, Captua refuses captures into testing volumes and refuses new testing volumes. Real work is not affected.

## Removing testing work {#removing}

- **On its own:** once an hour, Captua removes the testing volumes whose date has passed, and the empty testing projects older than the term. Captua goes on doing this even when the testing space is switched off.
- **At once:** click "Clear the testing space" and confirm with "Clear now". Captua removes every testing project and volume, with their pictures. The account and the settings stay. This cannot be undone. If someone is capturing into a volume at that moment, Captua does not remove it.

## Switching it off {#switching-off}

Click "Switch off" and confirm with "Switch off the testing space". Nobody can sign in with the testing account any longer, and Captua ends every session open with it. The testing projects and volumes stay until their removal dates pass. If you click "Switch on", the same account is active again.
