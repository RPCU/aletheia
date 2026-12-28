# Paperless-ngx

[Paperless-ngx](https://docs.paperless-ngx.com/) keeps scanned papers: it reads the text in them (French, English and Japanese), so you can search and sort them. RPCU runs **one server per person**:

- each server lives at `https://<name>.paperless.production.rpcu.lan`;
- it is only reachable over the [NetBird VPN](/infrastructure-notes/netbird-vpn);
- sign-in goes through RPCU's Zitadel, and **only the server's owner can sign in**.

The portal at [paperless.production.rpcu.lan](https://paperless.production.rpcu.lan) lists the servers.

::: warning Who can read your papers
Other users can't. The people who run RPCU's servers technically could: Paperless has to read your papers to make them searchable, so they are not encrypted per person. Lock the sensitive ones first (see below).
:::

## Get a server

Add a file named after you in `clusters/production/paperless-servers/` of the [Atlas](https://github.com/RPCU/atlas) repository, for example `alice.yaml`:

```yaml
apiVersion: rpcu.io/v1alpha1
kind: PaperlessServer
metadata:
  name: alice # https://alice.paperless.production.rpcu.lan
spec:
  owner: Alice # your Zitadel login name
  storage: 10Gi
  minute: 15 # 0 to 29, not one another server uses
```

Then list the file in `kustomization.yaml` next to it and open a pull request, or ask an RPCU admin to do it. The server is up a few minutes after the merge.

| Field           | Default | Description                                                                                                    |
| --------------- | ------- | -------------------------------------------------------------------------------------------------------------- |
| `metadata.name` | —       | Server name and first part of its address. Lowercase letters, digits and dashes, 30 characters at most.        |
| `spec.owner`    | —       | The only person who can sign in: Zitadel login name, or Zitadel user id if the login name is an email address. |
| `spec.storage`  | `10Gi`  | Size of the server's volume. It can grow later, never shrink. Count about twice the size of your papers.       |
| `spec.minute`   | `3`     | Minute of the export, every 6 hours. The backup follows 30 minutes later.                                      |

## Add papers

Drop a PDF or a photo on the page. From a phone, scan with any scanner app, then upload the PDF, or use a Paperless app with a token from your Paperless profile (NetBird must be on).

## Lock a PDF first

Open `https://<name>.paperless.production.rpcu.lan/lock/`, pick the PDF and a password. Your browser locks it on your device (AES-256) and sends only the locked file. Nobody can open it without the password, not even RPCU's admins.

- **A lost password can't be recovered.** Save it in [Vaultwarden](https://vaultwarden.rpcu.io) first.
- Paperless can't read a locked file: no search in its text, no preview. Its title and tags stay readable by the admins, so keep secrets out of them.

To send a locked paper to someone, open the **Unlock** tab: pick it from your Paperless or your device, type its password, and download an open copy. This also happens on your device only, and the one in Paperless stays locked. Delete the open copy once it is sent.

## Backups

Every 6 hours the server writes an export of everything, and its volume is copied to RPCU's off-site storage 30 minutes later: 8 six-hourly, 14 daily, 8 weekly and 12 monthly copies. Keep the original of an important paper for a day. To restore, ask an RPCU admin.

## Delete a server

Run `kubectl delete paperlessserver <name>`, then remove the file. This deletes the papers on it. The off-site backup stays.
