# Troubleshooting

Problems we have already met.

## A new `production.rpcu.lan` address resets the connection {#a-new-rpcu-lan-address-resets-the-connection}

**Symptom:** a freshly added `*.production.rpcu.lan` address gives "The connection was reset", while others work.

**Cause:** unknown names under `production.rpcu.lan` resolve to the public gateway (`172.16.255.10`), which doesn't serve them. If you opened the address before its record existed, that answer is remembered for up to 50 minutes.

**Fix:** on your machine, then restart the browser:

```bash
resolvectl flush-caches
getent hosts <name>.production.rpcu.lan   # must not be 172.16.255.10
```

If the wrong address stays, run `netbird down && netbird up`, or wait for it to expire.

## A pod stays in `ContainerCreating`

Look at its events:

```bash
kubectl describe pod <pod>
```

- **`failed to be attached within the allotted time`**: the worker has probably run out of [disk slots](./storage.md#disk-slots-per-worker).
- **A missing secret**: check `kubectl get externalsecret -A`. The path may not exist in [Vault](./secrets.md) yet.

## A change was merged but nothing happens

```bash
flux get kustomizations -A
```

- **`dependency … is not ready`** often clears by itself within minutes. If not, fix the dependency first.
- **An older revision**: run `flux reconcile source git <name> -n flux-system`.
- **`Applied`, but no visible change**: on NixOS machines, look at `journalctl -u ginx -n 50`.

## Several control planes restart together

Tenant API servers restarting at the same time usually means **slow storage**, not broken clusters: their etcd waits too long for Ceph. Open the pod I/O dashboard and find what is writing. Past causes were an unlimited qBittorrent and Mimir's compactor.

## The servers are always busy

Virtual machines account for most of the load on the bare-metal servers. To find out what is behind it:

1. Compare VMs and pods on the node dashboards.
2. On the busiest cluster, look for a controller that never settles: a steadily growing `generation` or `resourceVersion` on an object nobody is editing.

Past example: a memory size written as `6144Mi` in one place and returned as `6Gi` in another. Two controllers kept "correcting" each other, thousands of times. **Write quantities in their canonical form** (`6Gi`).

## A bare-metal server disappears from the network

`lucy` has lost its network card this way: the machine runs, but the card hangs. Reset the server from the hosting provider's console. Afterwards, check that:

- the [virtual IPs](../infrastructure-notes/vip-failover.md) are where they belong
- the `mgmt` cluster is healthy, since part of it runs there
- logging in with Zitadel to OpenStack works

## Changing Nova or OVN settings

::: danger
In Argus, changing `novaComputeConfig`, `compute.resources` or `setup.ovn.controller` makes the operator want to replace a whole compute node, **moving every VM off it**. Read "Nova / compute" and "In-place per-node refresh" in [Argus' AGENTS.md](https://github.com/RPCU/argus/blob/main/AGENTS.md) first.
:::
