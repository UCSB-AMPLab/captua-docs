---
title: "Quick scan for administrators"
url: /docs/administrators/quick-scan/
translationKey: docs-administrators-quick-scan
docs_section: administrators
---

Quick scan lets a person take pictures of a few pages with the unit's cameras and take them away as JPEG files, outside any project or volume. How a person takes and collects the pictures is in [Quick scan](/docs/operators/quick-scan/), in the operators' guides. This page covers what an administrator decides and does: who can use quick scan, the accounts for visitors, the cameras, and the pictures nobody collected.

## Who can use it {#who-can-use-it}

Quick scan has a switch for each operator and each administrator, in the "Quick scan" column of **Users**. The switch is off until you switch it on. Captua applies a change at once. You can switch it on for your own account too.

- **Operators and administrators** use quick scan when their switch is on. Captua then shows **Quick scan** in their sidebar.
- **"Quick scan only" accounts** use quick scan without a switch: the role itself gives it (see the next section).
- **Reviewers** cannot use quick scan, and their rows have no switch. When you make an operator or an administrator a reviewer, Captua switches quick scan off for them.
- **The testing account** cannot use quick scan.

When you switch quick scan off for a person, they can take no more quick scan pictures, and Captua stops holding the cameras for them. If they still have pictures on the unit, Captua keeps **Quick scan** in their sidebar, and they can open the screen to collect or remove those pictures. There Captua shows: "An administrator turned off quick scan for your account: you can collect the pictures you already took, but you cannot take new ones." When they have no pictures left, Captua no longer gives them that screen. You can also open that person's pictures yourself in **Settings › Storage** (see [Other people's pictures](#other-peoples-pictures)).

Each change of the switch is recorded in **System activity**, in **Settings › Diagnostics**: "*administrator* changed *person*'s access to quick scan."

## "Quick scan only" accounts {#quick-scan-only-accounts}

A "Quick scan only" account is an account for quick scan and nothing else, for a person who does not capture volumes. You create it as any other account (see [Adding a user](/docs/administrators/users-and-roles/#adding)): under "Assign role", choose "Quick scan only".

With such an account, a person:

- reaches the quick scan screen, where Captua takes them when they sign in, and the sign-in pages. Captua sends them back to the quick scan screen from any other page;
- chooses their language with the buttons "Español" and "English";
- can change their password and log out from the account menu;
- has no Help, and no "Shut down the unit" or "Restart the unit" in the account menu. Captua also refuses any request from this account to shut down or restart the unit;
- does not see projects, volumes, **Overview**, **Settings** or the capture screen, and cannot change the camera set-up.

Captua does not send "Quick scan only" accounts to Fisqua: on a unit in Fisqua mode, they are not in the list of administrators and operators that Captua sends (see [What Captua sends to Fisqua](/docs/administrators/users-and-roles/#fisqua)).

Give each person an account of their own. Captua keeps one quick scan for each account, and everyone who signs in with that account sees, collects and removes the same pictures.

### Changing an operator into a "Quick scan only" account {#changing-an-operator}

In the person's row, click "Edit" and choose "Quick scan only".

- Captua takes the person out of the list it sends to Fisqua. On a unit paired with Fisqua, Captua says so in the dialog before you save: "This person will no longer be an operator in Fisqua."
- The person stays signed in. Captua applies the new role from their next action.
- The person keeps their pictures, and can go on taking and collecting them.

If you later make the person an operator or an administrator again, their quick scan switch is off. Switch it on if they still need quick scan, or if they still have pictures to collect.

## What quick scan does not touch {#what-quick-scan-does-not-touch}

Quick-scan pictures are files on the unit and nothing more:

- Captua creates no volume, record or image for them, and they are in no project.
- Captua does not send them to Fisqua, and nobody reviews them.
- Captua does not copy them to the offsite copy.
- When you free space in **Settings › Storage**, Captua frees the space of volumes only and removes no quick-scan pictures. Captua removes them when the person collects or removes them, when you delete them, or at the end of the time it keeps them (see [Expiry](#expiry)).

Captua keeps the pictures on the drive where it saves captures, so they take space there. When little space is left, Captua refuses quick scan pictures as it refuses captures.

## Sharing the cameras {#sharing-the-cameras}

The unit has one pair of cameras. When a person takes a quick scan picture, Captua holds the cameras for them until they click "Finish", or until 10 minutes have passed since their last picture. Meanwhile Captua refuses everyone else's captures and camera changes, and shows the holder's username in this message: "*username* is using the cameras for a quick scan. You can capture when they finish, or once they have gone ten minutes without taking a picture."

An operator who sees this message can only wait. As an administrator, you can release the cameras:

1. On the capture screen, try the capture or the camera change. Captua shows the message above.
2. Beside the message, click "Release the cameras". Only administrators have this button.

Captua releases the cameras for every person holding them. Captua keeps their pictures on the unit, and holds the cameras again for the next person who takes a quick scan picture. Captua records it in **System activity**: "*administrator* released the cameras *person* was using for a quick scan." If Captua cannot release the cameras, it shows "Captua could not release the cameras. Try again."

Tell the person before you release the cameras, so that they do not take another picture and hold them again.

## Canon DSLR cameras set to RAW {#canon-dslr-cameras-set-to-raw}

Quick scan takes JPEG pictures only. On a scanner with Canon DSLR cameras, a camera can be set to save RAW files. For each quick scan picture with such a camera, Captua:

1. reads the camera's format;
2. if it is not JPEG, sets the camera to JPEG;
3. takes the picture;
4. sets the camera back to the format it had.

If Captua cannot set the camera back, it records in **System activity** "Captua could not set a camera back to its format after a quick scan picture (*camera*)." Captua then sets the camera to its stored format the next time it connects to it.

To set the camera back, Captua needs a capture format stored for that camera. When nothing is stored, Captua stores the camera's current setting if it is one Captua sets itself (JPEG, or RAW). When the camera is not set to JPEG and Captua can store nothing for it, for example because the camera was set to another combination of RAW and JPEG on its own menu, Captua takes no picture and shows: "No capture format has been chosen for this camera yet, so Captua cannot use it for a quick scan. Only an operator or an administrator can choose it, on the capture screen: Camera Controls › Format." To choose it, open the capture screen and, in "Camera Controls", choose the camera's format under "Format".

If Captua cannot read the camera's format, or the camera does not accept JPEG, Captua takes no picture and shows: "Captua could not set a camera to JPEG, so it took no picture. Check the cameras, then try again."

## Other people's pictures {#other-peoples-pictures}

In **Settings › Storage**, under "Quick scans on this unit", Captua lists every quick scan on the unit whose pictures nobody has collected: whose they are, how many pictures and how much space, and until when Captua keeps them. A quick scan that has been downloaded but not confirmed is marked "Downloaded, not confirmed". Only administrators see this list.

- **To see the pictures,** click "Open". Captua shows them small; click one to open it full size in a new tab.
- **To download them,** click "Open", then "Download (ZIP)". This is a copy for you: Captua does not count it as the person's download and removes nothing.
- **To delete them,** click "Delete" in the quick scan's row, then "Delete" in the dialog. This cannot be undone. Captua refuses while a picture is being taken, with "Captua is still taking a picture. Wait for it, then try again."

Captua records in **System activity** each time you open, download or delete another person's pictures:

- "*administrator* opened the quick-scan pictures of *person*."
- "*administrator* opened a quick-scan picture of *person*.", for each picture you open full size.
- "*administrator* downloaded the quick-scan pictures of *person*."
- "*administrator* deleted the quick-scan pictures of *person*."

If Captua cannot record the opening, it shows nothing and says: "Captua could not record in System activity that you asked to open these pictures, so it did not show them. Try again." Opening your own pictures here is not recorded.

### When you need this list {#when-you-need-this-list}

A person cannot reach their own pictures in these cases. Captua keeps the pictures until you delete them here, or until the end of the time it keeps them (see [Expiry](#expiry)). You can open and download them here meanwhile.

- **A deactivated account.** The person cannot sign in.
- **A person made a reviewer.** A reviewer has no quick scan.
- **A deleted account.** Captua lists the pictures under the old username, with "(account deleted)". A new account with the same username does not get them. When you delete an account that has pictures on the unit, Captua says in the "Delete user?" dialog how many there are, and that it does not remove them.
- **An operator or administrator whose switch you turned off** (see [Who can use it](#who-can-use-it)).

## Expiry {#expiry}

Captua removes the pictures nobody collects:

- 7 days after the person's last picture;
- 24 hours after a download that the person did not confirm, in place of the 7 days. Deleting a picture after a download never makes Captua remove the pictures sooner.

Captua counts only the time it is running. Time with the unit off does not count, nor time when Captua cannot reach the drive that holds the pictures, such as an external drive that is not mounted. The date Captua shows is the earliest date of removal. Captua checks once an hour.

Captua records in **System activity**:

- each removal: "Captua removed the quick-scan pictures of *person*: nobody collected them in time."
- pictures due for removal on a drive Captua cannot reach now: "Captua did not remove the quick-scan pictures of *person* on the planned date: they are on a drive other than the one Captua now uses for captures." Captua removes them once it can reach that drive again.
- pictures whose folder is not where Captua expects it: "Captua did not remove *person*'s quick scan pictures: the folder where they should be is not the one Captua expects to find."
- a removal that failed: "Captua could not remove the quick-scan pictures nobody collected in time." Captua tries again at the next check.

## After a rollback or a restored database {#after-a-rollback}

A rollback, or a database restored from a copy, can bring back a database older than some quick-scan pictures. The pictures are still on the drive, but the restored database has no entry for them.

- **Pictures taken after the copy, in a quick scan that is still in the database.** Captua does not show them, does not put them in the ZIP or the USB copy, and does not count them in **Settings › Storage**. When Captua removes the quick scan, because the person collected or removed it, because you deleted it, or at expiry, Captua removes these pictures with it.
- **A whole quick scan started after the copy.** Captua does not list it anywhere. The first time its hourly check finds the quick scan's folder, Captua starts counting. After 7 days of running time, Captua removes the pictures in the folder and records in **System activity**: "Captua removed some old quick-scan pictures kept in a folder that belongs to no quick scan on the unit."

Until then, the files are in the folder `.captua-quick-scan`, inside the folder where Captua keeps the projects, each quick scan in a folder of its own named with 32 letters and digits.
