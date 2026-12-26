# Storage

All cluster storage comes from one [Ceph](https://ceph.io/) cluster, run by [Rook](https://rook.io/) on the `openstack` cluster. Each bare-metal server contributes one NVMe disk.

```
Ceph ─┬─ block (RBD) ──► OpenStack Cinder ──► volumes for VMs and pods
      ├─ files (CephFS) ─► NFS ─────────────► volumes shared by several pods
      └─ objects (S3) ───► Mimir, container registry, s3.rpcu.io
```

[Backups](../backups/) are the exception: they go to a separate machine.

## Which volume type

| Storage class                    | Access               | Use for                                         |
| -------------------------------- | -------------------- | ----------------------------------------------- |
| `csi-cinder-sc-delete` (default) | One node at a time   | Nearly everything                               |
| `csi-cinder-sc-retain`           | One node at a time   | Data that must outlive its claim                |
| `ceph-cephfs`                    | Several pods at once | The media library. Really NFS, despite its name |

A volume can grow but never shrink, and its storage class can't be changed afterwards.

## When Ceph fills up

Ceph judges each disk on its own, not the average:

| Fullest disk | Effect                                |
| ------------ | ------------------------------------- |
| 85%          | Warning                               |
| 90%          | Data can no longer be moved onto it   |
| **95%**      | **All writes stop, in every cluster** |

```bash
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph osd df
```

Most data is kept twice, so freeing 100 GB of films gives back 200 GB of raw space. The media library is by far the largest user: [Jellysweep](https://jellysweep.rpcu.io) lists what nobody watches.

## Don't put chatty workloads on it

Every write crosses the network to a second server and waits for its disk. Databases such as etcd write constantly and suffer most. When something only needs scratch space, use an `emptyDir` on the node's own disk.

Mimir's compactor shows why: its scratch volume was on Ceph and too small, so its work failed and restarted forever, writing about 450 GB a day. On local disk, the same job finished in under a minute.

## Disk slots per worker

A worker VM takes up to **60 volumes**. Kubernetes knows this limit and doesn't send more to a full worker: the pod stays `Pending` with `exceed max volume count`.

This needs a worker image with `hw_disk_bus=scsi` and `hw_scsi_model=virtio-scsi`. VMs from older images are full at about 24, with `No more available PCI slots` in Nova's logs and pods waiting in `ContainerCreating`.

To count the volumes on each worker:

```bash
kubectl get volumeattachment --no-headers | awk '{print $4}' | sort | uniq -c
```

::: warning
If a worker is lost, the others have enough disk slots for its volumes, but may not have enough memory for all its applications. Some can stay down until it is back.
:::

## Replacing a disk

Ceph copies the data again by itself, but with only two copies of most data, do **one server at a time** and wait for `HEALTH_OK` in between. Check first that the remaining disks have room.
