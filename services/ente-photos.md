# Ente Photos

[Ente Photos](https://ente.com/) keeps your photos and videos, like Google Photos, but **end-to-end encrypted**: they are encrypted on your phone or computer with your **master password** before they are uploaded. RPCU runs its own Ente server:

- web app: [photos.rpcu.io](https://photos.rpcu.io)
- server address for the apps: `https://photos-api.rpcu.io`
- **200 GB** per person

::: warning Your master password cannot be reset
Nobody, not even RPCU's admins, can read your photos or reset your master password. When you create your account, Ente shows a **recovery key**: keep it somewhere safe (a password manager like [Vaultwarden](https://vaultwarden.rpcu.io)). Without your master password and your recovery key, your photos are lost.
:::

## Create an account

Ente asks you to confirm your email with a code. RPCU sends no email: you read the code on [photos-code.rpcu.io](https://photos-code.rpcu.io) instead, after signing in with your RPCU (GitHub) account. The page only shows codes for **the email of your RPCU account**, so use that same email in Ente.

1. Point the app at RPCU's server (on the phone and desktop apps; the web app already is):
   - on the first screen, **tap the screen 7 times**;
   - enter `https://photos-api.rpcu.io` as the server endpoint and save.
2. Choose **Sign up**, enter the email of your RPCU account and choose a master password. It is separate from your RPCU (GitHub) login.
3. On **Confirm with RPCU**, click **Sign in with RPCU to get your code** (on the phone apps, open [photos-code.rpcu.io](https://photos-code.rpcu.io)), sign in, and copy the code into Ente. Codes expire after a few minutes; ask the app for a new one if needed.
4. Save the recovery key Ente shows.

Signing in later only needs your email and master password, no code. If you turn on **email verification** as a second factor in Ente's settings, the codes come from the same page.

## Apps

| Where           | How                                                             |
| --------------- | --------------------------------------------------------------- |
| Android, iPhone | The Ente Photos app from the store, server set as above         |
| Windows, macOS  | The Ente desktop app, server set as above                       |
| Browser         | [photos.rpcu.io](https://photos.rpcu.io)                        |
| Share an album  | Public links open on `photos-albums.rpcu.io`, no account needed |

## Good to know

- The phone apps can back up your camera roll automatically.
- Shared albums work between RPCU accounts, by email address.
- Photos are backed up every night, encrypted again, to RPCU's backup server and to an offsite copy.
