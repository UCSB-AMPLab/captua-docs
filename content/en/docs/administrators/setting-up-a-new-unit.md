---
title: "Setting up a new unit"
url: /docs/administrators/setting-up-a-new-unit/
translationKey: docs-administrators-setting-up-a-new-unit
docs_section: administrators
---

A new unit has no accounts. The first time someone opens Captua on it, Captua shows the first-time set-up, which has three steps: the language, the administrator account, and the network. The hardware and the installation scripts are covered in [Deployment](/docs/deployment/).

## Where to do it {#where}

Do the set-up at the unit's own screen if it has one. There, Captua asks for nothing besides the account.

From another device on the same network, open `http://captua.local`. Captua then also asks for the unit's bootstrap token. Each unit has its own token, which is generated the first time the unit is started and kept in the unit's settings file. Only someone with terminal access to the unit can read that file.

To read the token, connect to the unit over SSH and run:

```bash
grep '^BOOTSTRAP_TOKEN=' /home/pi/captua/.env
```

If the unit has a release of Captua earlier than 0.3.3, the folder is `/home/pi/dtk`. The token is the text after the equals sign.

## Step 1: the language {#language}

Choose "Get started in English" or "Empezar en español". The language you choose becomes:

- the language of the rest of the set-up;
- your account's language;
- the unit's language, which is the language of the sign-in page.

An administrator can change the unit's language later in **Settings › Language**. Every other person chooses their own language the first time they sign in.

## Step 2: the administrator account {#account}

Enter:

- "Username": at least 3 characters.
- "Email": optional.
- "Password" and "Confirm password": at least 8 characters.
- "Bootstrap token": only when you are not at the unit's own screen.

Then click "Create administrator account". Captua creates the account with the administrator role and signs you in.

The username and the email cannot be changed afterwards. You can change the password from the account menu, with "Change password".

If you click "Change the language", you go back to step 1 and lose what you typed.

## Step 3: the network {#network}

Captua shows the same controls as **Settings › Network**. Join a Wi-Fi network here, or click "Set up later". Capturing and reviewing need no internet connection. The external copy and sending to Fisqua do.

When you click "Continue" or "Set up later", Captua takes you to **Overview**. On your first visit, Captua opens the guided tour.

## What the set-up leaves for later {#later}

During the set-up, Captua stores the language and the account and turns on "Ask for color card shots" (an administrator can turn it off in **Settings › Cameras**). Everything else is set in **Settings**:

- **Unit mode**, including the link to Fisqua
- **Storage**
- **Cameras**, including the kind of camera
- the capture key

Add the other people who will use the unit in **Users** (see [Users and roles](/docs/administrators/users-and-roles/)).

## If the set-up is interrupted {#interrupted}

- **Before the account is created:** nothing is saved. Open the unit's address again and start from step 1.
- **After the account is created:** the account is complete. Sign in with it and set up the network in **Settings › Network**.
- **"Captua did not get an answer from the unit, so the account may or may not have been created."** Click "Check whether the account was created". Captua either signs you in or shows the form again.
- **"This unit already has an account, but it is not the one you entered."** Someone else finished the set-up first. Ask that person to add you as a user.

When a unit already has an account and you open the set-up address, Captua takes you to the sign-in page.
