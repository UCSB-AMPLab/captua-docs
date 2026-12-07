---
title: "Users and roles"
url: /docs/administrators/users-and-roles/
translationKey: docs-administrators-users-and-roles
docs_section: administrators
---

Only an administrator can open **Users**. There you add the people who use the unit, give each one a role, set a new password for someone who forgot theirs, and deactivate or delete accounts.

## The roles {#roles}

| Role | What the person does |
|---|---|
| Administrator | Everything an operator and a reviewer do, and also manages users, projects, **Settings** and the unit. |
| Operator | Creates volumes and captures, sets up the cameras, and sends finished volumes for review. |
| Reviewer | Reviews the images, approves or rejects records, and marks queue items as finished. A reviewer doesn't capture. |
| Quick scan only | Takes quick-scan pictures and collects them, and reaches no other screen. See [Quick scan for administrators](/docs/administrators/quick-scan/). |

Another role, Testing, belongs to the single account of the testing space. You manage that account in **Settings › Testing**, not in **Users** (see [The testing space](/docs/administrators/the-testing-space/)).

On a unit in Fisqua mode, operators don't create volumes or import lists.

## Adding a user {#adding}

1. In **Users**, click "New User".
2. Enter a username and a password of at least 8 characters. The email is optional.
3. Under "Assign role", choose the role. Captua proposes Reviewer.
4. Click "Create user".

Give the person their username and password yourself. Captua sends no email. The username and the email cannot be changed afterwards.

The first time the person signs in, Captua asks for their language. The first time they sign in on each browser, Captua opens the guided tour.

## Changing a role, deactivating an account {#editing}

In the person's row, open the actions menu and click "Edit".

- **Role:** the new role applies at once. The person stays signed in.
- **Account status:** when you set it to "Inactive", Captua signs the person out on every screen, and they can no longer sign in. Set it back to "Active" to let them sign in again.

A deactivated person who tries to sign in sees this message: "This account is deactivated. An administrator can reactivate it."

## Quick scan {#quick-scan}

Quick scan lets a person take pictures of a few pages as JPEG files, outside any volume. In **Users**, each operator's and administrator's row, your own included, has a switch in the "Quick scan" column. The switch is off until you switch it on. Reviewers have no switch and cannot use quick scan. A "Quick scan only" account needs no switch. See [Quick scan for administrators](/docs/administrators/quick-scan/).

## Setting a new password for someone {#password}

In the person's row, click "Set password". When you save, Captua signs that person out on every screen. Give them the new password yourself.

Nobody can recover a password from the sign-in page. A person who remembers their password can change it from the account menu: they click "Change password".

## Deleting a user {#deleting}

In the person's row, click "Delete" and confirm with "Yes, delete". The deletion cannot be undone. To stop someone from signing in without deleting the account, deactivate it.

## Your own account {#own-account}

In **Users** you cannot change your own role, deactivate or delete your own account, or set your own password. Your own row has no "Delete" and no "Set password". Its "Edit" dialog shows your role and status disabled, with this note: "This is your account. Another administrator can change its role and status." Another administrator can do each of these for you. Because of this, a unit always has at least one active administrator.

## Signing in: sessions and lockout {#sessions}

- Captua keeps a person signed in for eight hours after their last key press, click or touch.
- When a person clicks "Log out", Captua signs them out on every screen where they are signed in.
- When a person reloads the page, Captua keeps them signed in, also in a private window or in a browser that keeps no site data. After "Log out", Captua opens no session in that browser until someone signs in again.
- Captua counts failed sign-ins for each username and for each device. After 5 failed attempts for one username in 15 minutes, Captua refuses that username for five minutes, on every device. After 20 failed attempts from one device in 15 minutes, Captua refuses every sign-in from that device for five minutes, whatever the username. A wrong current password in "Change password" counts as a failed attempt. Each lockout ends on its own.
- The message says which lock applies and how long to wait. For the username: "Too many failed attempts for this account. Wait 5 minutes before trying again." For the device: "Too many failed attempts from this device. Wait 5 minutes before trying again. Until then, no one can sign in here."
- A successful sign-in, or a successful password change, clears the count of that username only. The device's count is not cleared: failed attempts drop out of it 15 minutes after they were made.
- The count follows the username exactly as typed, with its capitals and spaces.

## What Captua sends to Fisqua {#fisqua}

On a unit in Fisqua mode, Captua sends Fisqua the list of administrators and operators: username, role, and whether the account is active. It sends the list after each change in **Users** and at least once a day. Reviewers, "Quick scan only" accounts and the testing account are not in the list. Captua never sends passwords. Accounts cannot be created from Fisqua.
