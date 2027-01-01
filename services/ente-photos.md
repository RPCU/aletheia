# Ente Photos

[Ente Photos](https://ente.com/) keeps your photos and videos, like Google Photos, but **end-to-end encrypted**: they are encrypted on your phone or computer with your **master password** before they are uploaded. RPCU runs its own Ente server:

- web app: [photos.rpcu.io](https://photos.rpcu.io)
- server address for the apps: `https://photos-api.rpcu.io`
- **200 GB** per person

::: warning Your master password cannot be reset
Nobody, not even RPCU's admins, can read your photos or reset your master password. When you create your account, Ente shows a **recovery key**: keep it somewhere safe (a password manager like [Vaultwarden](https://vaultwarden.rpcu.io)). Without your master password and your recovery key, your photos are lost.
:::

## First visit (web)

1. Open [photos.rpcu.io](https://photos.rpcu.io). It sends you through the RPCU login (GitHub) and comes back with the email of your RPCU account, grayed: it can't be changed there.
2. On **Set your master password**, choose your master password. It is separate from your RPCU (GitHub) login and never leaves your device.
3. The confirmation code is fetched from your RPCU account and filled in for you.
4. Save the recovery key Ente shows.

Later visits: the RPCU login again, then your master password. To use another RPCU account, choose **Use another RPCU account** under the email.

## Phone and desktop apps

The apps talk to Ente's own servers until you point them at RPCU's. The setting is **hidden** on purpose: you open it by tapping the first screen 7 times.

### 1. Install the app

| Where   | App                                                                                                                                                              |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android | **Ente Photos** on [Google Play](https://play.google.com/store/apps/details?id=io.ente.photos) or [F-Droid](https://f-droid.org/packages/io.ente.photos.fdroid/) |
| iPhone  | **Ente Photos** on the [App Store](https://apps.apple.com/app/id1542026904)                                                                                      |
| Desktop | **Ente** for Windows, macOS or Linux from [ente.com/download](https://ente.com/download)                                                                         |

### 2. Point it at RPCU's server (once per device)

1. Open the app. **Don't sign in or sign up yet.**
2. On the first screen (the welcome screen with the pictures), **tap anywhere on the screen 7 times** in a row.
3. **Developer settings** opens. In **Server endpoint**, enter exactly:

   ```
   https://photos-api.rpcu.io
   ```

4. Save. The app checks the address. Below the buttons of the welcome screen it now shows `photos-api.rpcu.io`: that's how you know it worked.

::: tip Nothing happens?
Tap on the welcome screen itself, not on a button, and quickly. If you already signed in to Ente's own servers, log out first: the setting is only on the welcome screen.
:::

### 3. Log in

**Easiest: create your account on [photos.rpcu.io](https://photos.rpcu.io) first** (see [First visit](#first-visit-web)). Then, in the app, choose **Log in**, enter the email of your RPCU account and your master password. That's all.

To create the account from the app instead: choose **Sign up**, enter the email of your RPCU account and choose a master password. The app asks for a code: open [photos-code.rpcu.io](https://photos-code.rpcu.io), sign in with RPCU, and copy the code. It only shows codes for **the email of your RPCU account**. Codes expire after a few minutes; ask the app for a new one if needed.

If you turn on **email verification** as a second factor in Ente's settings, its codes come from the same page.

## Apps

| Where               | How                                                                                                           |
| ------------------- | ------------------------------------------------------------------------------------------------------------- |
| Android, iPhone     | The Ente Photos app, server set as above                                                                      |
| Windows, macOS      | The Ente desktop app, server set as above                                                                     |
| Browser             | [photos.rpcu.io](https://photos.rpcu.io)                                                                      |
| Share an album      | Public links open on `photos-albums.rpcu.io`, no account needed                                               |
| RPCU Photos account | [photos-code.rpcu.io](https://photos-code.rpcu.io): sign-in codes for the apps, and your photos in other apps |

## Your photos in other apps (Dawarich, TREK…)

Apps that work with Immich can use your Ente photos through RPCU's bridge: Dawarich shows them on your map, TREK in your trips. In Ente, it's in **Settings → RPCU Photos account → Your photos in other apps**.

1. Open [photos-code.rpcu.io/apps](https://photos-code.rpcu.io/apps), sign in with RPCU, enter your **master password** and click **Connect**. Choose what the key may do (see below): **See only** is the default.
2. Copy the **API key** it shows (it is shown only once) and the address:
   - **Dawarich**: Settings → Integrations → Immich, URL `http://ente-immich.ente.svc:8081`.
   - **TREK** and other apps outside RPCU: their Immich settings, URL `https://photos-api.rpcu.io/immich`.
3. Paste the key in the app's Immich settings.

Good to know:

- **You choose what each key may do**:

  | Permission    | Lets the app                                                               | Needed by                                                                      |
  | ------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
  | See (always)  | show your photos, albums and places                                        | every app                                                                      |
  | Upload        | add new photos                                                             | TREK's photo upload                                                            |
  | Change        | favourite, archive, make and edit albums, fix a date, place or description | Dawarich's _Enrich photos_ (adds places to photos without one), apps that edit |
  | Move to trash | delete photos, always into Ente's trash (restorable for 30 days)           | apps that delete                                                               |

  **Nothing can delete for good**, whatever the permissions. You can **remove** a permission at any time on the same page; **adding** one needs a new key (with your master password). Faces (People) are not available.

- **Give your key only to apps you trust**: it is what lets an app into your photos. **Disconnect** on the same page removes everything at once.
- **Last used**: the page shows when your key was last used, by which app, from inside RPCU or from the internet, and how many photos it read, uploaded, changed or moved to the trash. Check it now and then.
- **Unused keys switch off** after 90 days without use. Connect again to get a new one.

### What connecting means for your privacy

Ente encrypts your photos on your devices: without connecting, **nobody at RPCU can ever see them**, not even an administrator. Apps like Dawarich and TREK don't speak Ente's encryption, so the bridge decrypts for them. Connecting gives up part of that guarantee, for your account only:

- **Your keys are locked with your API key.** RPCU stores them encrypted with your API key, which it never keeps. At rest, nobody can unlock them, not even an administrator or someone who stole the database. This is also why **New key** asks for your master password again.
- **They are unlocked only while an app uses them**: when an app calls with your key, the bridge unlocks your keys in memory, and forgets them after an hour without requests. Someone who took over the bridge server during that time could read your photos: that's the price of letting other apps see them, like any self-hosted Immich.
- **Someone with your API key** can see and change your photos until you press **New key** or **Disconnect**, but can never delete anything for good: deletes only move photos to Ente's trash (30 days).
- **Your master password is never stored**: it's used once to connect.
- **Connecting again (or New key) always gives a new key**, to paste into each app: the old key is what locked your keys, so it can't be kept.
- **Disconnect** erases everything on RPCU's side. If no app used your key in the last hour, RPCU can't sign its Ente session out for you (your keys are locked by then): the page tells you to end it in Ente under **Settings → Active sessions**. Until then it's harmless: nothing can use it.
- **People who don't connect keep Ente's full protection**, and you can go back to it at any time with **Disconnect**.

## Good to know

- The phone apps can back up your camera roll automatically.
- Shared albums work between RPCU accounts, by email address.
- **Photos are not backed up by RPCU for now**, and are stored in a single copy: keep your originals (on your phone or another disk) until a backup is in place. Accounts and their keys are backed up every night.
