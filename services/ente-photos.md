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

The apps can't do the RPCU login themselves, so you confirm your email with a code read on [photos-code.rpcu.io](https://photos-code.rpcu.io). It only shows codes for **the email of your RPCU account**: use that same email in the app. You can also create your account on the web first, then just log in on the apps.

1. Point the app at RPCU's server: on the first screen, **tap the screen 7 times**, enter `https://photos-api.rpcu.io` as the server endpoint and save.
2. Enter the email of your RPCU account and your master password (or choose a new one).
3. When the app asks for a code, open [photos-code.rpcu.io](https://photos-code.rpcu.io), sign in, and copy the code. Codes expire after a few minutes; ask the app for a new one if needed.

Logging in on the apps later only needs your email and master password. If you turn on **email verification** as a second factor in Ente's settings, the codes come from the same page.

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
