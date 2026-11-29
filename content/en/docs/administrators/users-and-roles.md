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

A fourth role, Testing, belongs to the single account of the testing space. You manage that account in **Settings › Testing**, not in **Users** (see [The testing space](/docs/administrators/the-testing-space/)).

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

A deactivated person who tries to sign in sees no message about their account. They see this one: "Could not reach the server. It may not be ready yet: wait a few seconds and try again."

## Setting a new password for someone {#password}

In the person's row, click "Set password". When you save, Captua signs that person out on every screen. Give them the new password yourself.

Nobody can recover a password from the sign-in page. A person who remembers their password can change it from the account menu: they click "Change password".

## Deleting a user {#deleting}

In the person's row, click "Delete" and confirm with "Yes, delete". The deletion cannot be undone. To stop someone from signing in without deleting the account, deactivate it.

## Your own account {#own-account}

In **Users** you cannot change your own role, deactivate or delete your own account, or set your own password. Another administrator can do each of these for you. Because of this, a unit always has at least one active administrator.

## Signing in: sessions and lockout {#sessions}

- Captua keeps a person signed in for eight hours after their last key press, click or touch.
- When a person clicks "Log out", Captua signs them out on every screen where they are signed in.
- After five failed attempts in 15 minutes, Captua refuses further attempts for that username, and from that device, for five minutes. The lockout ends on its own.

## What Captua sends to Fisqua {#fisqua}

On a unit in Fisqua mode, Captua sends Fisqua the list of administrators and operators: username, role, and whether the account is active. It sends the list after each change in **Users** and at least once a day. Reviewers and the testing account are not in the list. Captua never sends passwords. Accounts cannot be created from Fisqua.
