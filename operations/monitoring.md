# Monitoring and Alerts

## How metrics travel

```
Prometheus in each cluster ──► Mimir (mgmt) ──► Grafana (mgmt) ──► Discord
      keeps 6 hours              keeps 72 hours
```

Each cluster keeps very little and forwards everything to [Mimir](https://grafana.com/oss/mimir/), which labels it with a `cluster` name. A workload cluster joins by enabling the `monitoring` [add-on](../workload-clusters/addons.md).

[Grafana](https://grafana.mgmt.rpcu.lan) has dashboards for clusters, volumes, disk and pod I/O, Ceph, OpenStack, certificates, Flux and Sveltos.

## Alerts

Grafana evaluates every rule itself; there is no Alertmanager. Messages go to Discord, repeated every 4 hours, or every hour when critical. The rules live in Argus, in `infrastructure/grafana/alerting/`.

| Alert                                                           | Severity           | First thing to check                                   |
| --------------------------------------------------------------- | ------------------ | ------------------------------------------------------ |
| `NodeNotReady`                                                  | Critical           | Is the machine, or its hypervisor, up?                 |
| `NodeCPUHigh`                                                   | –                  | Shown in Grafana only, never sent                      |
| `NodeMemoryHigh`, `NodeDiskSpaceLow`                            | Warning            | What grew, on the node dashboard                       |
| `PersistentVolumeSpaceLow`                                      | Warning            | Clean up or enlarge the volume                         |
| `DiskHighUtilization`, `CephOSDSlowCommit`                      | Warning            | What is writing so much, on the pod I/O dashboard      |
| `PodCrashLoopBackOff`, `PodRestartingFrequently`                | Critical / Warning | `kubectl logs --previous`                              |
| `PodOOMKilled`                                                  | Warning            | Raise the memory limit, or find the leak               |
| `PodContainerNotReady`                                          | Warning            | `kubectl describe pod`                                 |
| `FluxResourceNotReady`, `FluxReconciliationErrors`              | Critical           | `flux get all -A --status-selector ready=false`        |
| `FluxControllerHighErrorRate`                                   | Critical           | Logs of that controller in `flux-system`               |
| `FluxResourceStale`, `FluxReconciliationTimeouts`               | Warning            | Usually a dependency that isn't ready                  |
| `CertManagerExpiringCritical`                                   | Critical           | `kubectl describe certificate`                         |
| `CertManagerRenewalOverdue`, `CertManagerCertificateNotReady`   | Warning            | Is Vault, or Cloudflare for `rpcu.io`, reachable?      |
| `CAPIClusterFailed`, `CAPIClusterNotReady`, `CAPIMachineFailed` | Critical           | `clusterctl describe cluster <name> -n mgmt`           |
| `SveltosClusterDisconnected`, `SveltosAddonConsecutiveFailures` | Critical           | `kubectl get clustersummary -A` on `mgmt`              |
| `SveltosConnectionFailures`, `SveltosConfigurationDrift`        | Warning            | The same                                               |
| `NovaVMInError`, `NovaComputeAgentDown`, `OpenStackServiceDown` | Critical           | Pods in the `yaook` namespace of `openstack`           |
| `Backup…`                                                       | Warning            | See [Backups](../backups/#knowing-when-a-backup-fails) |

## Adding an alert

Copy a rule in one of the `rules-*.yaml` files. Two traps:

- **Never use `$cluster` in an alert.** It only exists in dashboards. In an alert it matches nothing, and the alert silently never fires.
- **Run the query against real data first.** No data counts as healthy, so a typo looks exactly like good news.

## Scraping an application

Add a `ServiceMonitor` or `PodMonitor` with the label `release: kube-prometheus-stack`. Without that label, Prometheus ignores it.
