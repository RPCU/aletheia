# Secrets and Vault

No secret is ever written to Git. They live in [HashiCorp Vault](https://developer.hashicorp.com/vault), which runs on the `mgmt` cluster as three replicas, at [vault.mgmt.rpcu.lan](https://vault.mgmt.rpcu.lan).

## Logging in

Choose **OIDC** on the login page and sign in with Zitadel. This needs the `rpcu-admin` group.

## Layout

Each cluster has its own space, `secrets-<cluster>`, and can only read that one:

```
secrets-mgmt/          management cluster
secrets-production/    production, one folder per application
secrets-platform/      developer platform
```

## How an application gets a secret

```
Vault ──► External Secrets ──► Kubernetes Secret ──► pod
```

An `ExternalSecret` names the path in Vault, and External Secrets keeps the Kubernetes `Secret` in sync:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: my-app
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: my-app
  data:
    - secretKey: api-key
      remoteRef:
        key: secrets-production/my-app/config
        property: apiKey
```

Two kinds of secrets are stored there:

- **Entered by hand**, such as third-party API keys. Create them in Vault **before** merging, or the application won't start.
- **Generated in the cluster**, such as database passwords and Zitadel clients. A `PushSecret` copies them up to Vault, so they aren't lost with the cluster.

A pod usually has to be restarted to see a changed secret.

## Sealing

Vault starts locked ("sealed") after every restart and needs 2 of its 3 unseal keys. `vault-unseal-controller` provides them within seconds, so restarts and upgrades need nobody.

That controller depends on the `mgmt` cluster. **Keep your own copy of the unseal keys elsewhere**: without them, the [Vault backup](../backups/) can't be opened.

## Certificates

Vault is also the internal certificate authority. Each cluster gets certificates for its own `*.<cluster>.rpcu.lan` names and nothing else. Public `*.rpcu.io` names use Let's Encrypt.
