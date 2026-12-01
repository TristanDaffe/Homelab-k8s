# Homelab-k8S

Last reviewed: 2026-12-01. The cluster itself (VMs, k3s, Argo CD bootstrap, bootstrap secrets) is in the sibling repo `Homelab-infra`; its `AGENTS.md` describes the hosts.

## Purpose

GitOps repository for the homelab k3s cluster: Argo CD deploys everything in it. The cluster replaced the Docker hosts Tools and Master (both retired) and most of Media; it runs Pocket ID, TinyAuth, Homepage, IT-Tools, Seerr, Speedtest Tracker, the media-management stack (Sonarr, Radarr, Prowlarr, Bazarr, qBittorrent, FlareSolverr, Shelfmark ×2), the Beeper Instagram bridge, Mealie, Actual Budget, Paperless (+ Redis, Gotenberg, Tika), Grafana and the monitoring stack; they hold real data (migrated 2026-11-17 to 2026-11-20).

## Requirements that shape the design

- Apps must survive the loss of one k3s node (3 servers, embedded etcd; 2 of them on pve-dev-2).
- Single-replica apps are acceptable; after a node failure they come back in ~1 minute (30 s pod eviction, set in the k3s role).
- Internet is ~30 Mbit/s: a rebuilt cluster takes ~40 minutes to pull every image.

## Architecture

- `root` Application (created by Ansible) → `bootstrap/`: one Argo CD Application per add-on + the `apps` ApplicationSet.
- Every `apps/<name>/` folder becomes an Application `<name>` in namespace `<name>`, rendered with the bjw-s `app-template` chart from `apps/<name>/values.yaml`.
- Ingress: k3s-bundled Traefik (2 replicas, PDB; dashboard at `traefik.autostack.ovh/dashboard/` behind TinyAuth, set in the HelmChartConfig), Service on floating IP **192.168.129.139** held by kube-vip (ARP). OVH DNS `*.autostack.ovh` → CNAME `kube.autostack.ovh` → .139 (since 2026-11-20; hosts outside k3s have their own records, see Homelab-infra).
- TLS: one Let's Encrypt certificate `wildcard-autostack-ovh` (`*.autostack.ovh`, `*.tools.autostack.ovh`, `*.kube.autostack.ovh`; cert-manager, OVH DNS-01) in `kube-system`, served as Traefik's default certificate. Apps need no TLS section (Pocket ID has its own certificate). The old `*.kube`-only certificate was removed 2026-11-21.
- Secrets: External Secrets Operator, ClusterSecretStore `infisical` → Infisical on DevTools (`https://pass.autostack.ovh`, project `homelab-k8s`, env `prod`, one folder per consumer).
- Storage: Longhorn on each node's 60 GB data disk; NAS over SMB through csi-driver-smb.
- Login: Pocket ID runs in `apps/pocket-id` (`pocket-id.autostack.ovh`, SQLite on Longhorn, migrated from Master 2026-11-20 with its issuer and signing key); TinyAuth `media` runs in `apps/tinyauth-media` (`auth-media.autostack.ovh`) (sessions in memory, a pod restart means logging in again); protect an app with `tinyauth-media-forwardauth@kubernetescrd`. Browsers are redirected to the login page; other clients get 401.
- Databases: PostgreSQL HA outside the cluster, floating IP `192.168.129.140:5432`.
- Monitoring (namespace `monitoring`): kube-prometheus-stack (Prometheus 15 d / 10 Gi, node-exporter on the k3s nodes, kube-state-metrics; its Grafana and Alertmanager off), Loki single binary (14 d / 10 Gi), Alloy DaemonSet for pod logs. In-cluster clients use the Services (`kube-prometheus-stack-prometheus.monitoring:9090`, `loki.monitoring:3100`). Hosts outside k3s: Prometheus scrapes their node_exporter by LAN address (`additionalScrapeConfigs`), their Alloy pushes to `loki.autostack.ovh` (push path only, IP allowlist). Prometheus UI: `prometheus.autostack.ovh` behind TinyAuth. Scraped outside k3s: Media, DevTools and the Postgres HA members (`node_exporter` job), plus Patroni's `/metrics` (`patroni` job, port 8008). Log labels: hosts `{host, job=journal|varlogs}`, Docker containers on hosts `{host, container}` (host label since 2026-11-19), pods `{namespace, pod, container, node}`. The k3s nodes' own journal (k3s service, kernel) is not collected: the in-cluster Alloy reads pod logs through the API only.

## Stack and versions

| Area | Technology | Version | Source of truth |
|---|---|---|---|
| Cluster | k3s (unpinned) + bundled Traefik | v1.37.2 / chart 41.6.x | `Homelab-infra` k3s role, live cluster |
| GitOps | Argo CD chart | 10.18.0 | `bootstrap/argocd.yaml` |
| App chart | bjw-s app-template | 5.3.0 | `bootstrap/apps.yaml` |
| Ingress IP | kube-vip chart | 0.11.2 | `bootstrap/kube-vip.yaml` |
| TLS | cert-manager / OVH webhook | v1.21.3 / 0.9.19 | `bootstrap/cert-manager*.yaml` |
| Secrets | external-secrets | 2.15.0 | `bootstrap/external-secrets.yaml` |
| Storage | Longhorn / csi-driver-smb | 1.13.0 / 1.20.4 | `bootstrap/longhorn.yaml`, `bootstrap/csi-driver-smb.yaml` |
| CI tools | Helm / kubeconform | v4.3.1 / v0.8.0 | `.forgejo/workflows/validate.yaml` |

## Repository layout

- `bootstrap/` — Argo CD Applications (one per add-on) and the `apps` ApplicationSet.
- `infrastructure/<add-on>/` — Helm values or plain manifests for each add-on: `argocd`, `kube-vip`, `traefik` (HelmChartConfig for the k3s Traefik), `cert-manager`, `cert-manager-webhook-ovh` (ClusterIssuers), `certificates` (wildcard + TLSStore), `external-secrets`, `external-secrets-config` (store + add-on ExternalSecrets), `longhorn`, `storage` (StorageClasses), `csi-driver-smb`, `nas` (StorageClass `nas-media`), `kube-prometheus-stack`, `loki`, `alloy` (monitoring).
- `apps/<name>/values.yaml` — one app per folder.
- `scripts/validate.py` — the CI check. `.forgejo/workflows/validate.yaml`, `renovate.json`.

## Commands

| Task | Command |
|---|---|
| Validate (as CI) | `python3 scripts/validate.py` (needs helm, kubeconform, PyYAML) |
| Cluster access | `kubectl` with `~/.kube/config` (context `dev`) |
| App status | `kubectl -n argocd get applications.argoproj.io` |
| Force a refresh | `kubectl -n argocd annotate application <app> argocd.argoproj.io/refresh=normal --overwrite` |
| Argo CD UI | `https://argocd.autostack.ovh` (user `admin`, secret `argocd-initial-admin-secret`) |
| Longhorn UI | `kubectl -n longhorn-system port-forward svc/longhorn-frontend 8081:80` |

## Conventions and decisions

- Hostnames: `<app>.autostack.ovh` (the `.kube` transition names were dropped 2026-11-20). OIDC clients may still list the old `.kube` callback URLs.
- StorageClasses: `longhorn` (default, 2 replicas, best-effort locality, **Retain**), `longhorn-single` (1 replica, Delete; Prometheus/Loki), `local-path` (caches), `nas-media` (NAS `mac-mini` folder, RWX, same folder for every PVC, uid/gid 1000, Retain + `onDelete: retain`; hardlinks work within one mount), mounted with `iocharset=utf8` (needs `nls_utf8` on the nodes, see Known issues).
- SQLite apps keep SQLite on Longhorn; only apps already on PostgreSQL (Mealie, Paperless) move to the Postgres HA cluster. Never put a database on `nas-media`.
- Every secret: a value in Infisical `/<consumer>/KEY` + an `ExternalSecret` with absolute keys. Nothing secret in this repo.
- Cluster add-on Applications that need another add-on's CRDs carry a `retry` policy.
- Traefik settings (redirect HTTP→HTTPS, `allowCrossNamespace`, replicas, floating IP annotation) live in `infrastructure/traefik/helmchartconfig.yaml`; a protected app uses `traefik.ingress.kubernetes.io/router.middlewares: <ns>-<middleware>@kubernetescrd`.
- `apps/media-management` is one app with 6 controllers in one namespace, Services named like the old compose services (`sonarr:8989`, `radarr:7878`, `prowlarr:9696`, `bazarr:6767`, `qbittorrent:8080`, `flaresolverr:8191`), so the connections saved inside the apps work unchanged. Web UIs at `arr.autostack.ovh/<app>` and `qbit.autostack.ovh` behind TinyAuth; the *arr `/api` paths are open (API key required); qBittorrent has no open `/api` (its own login is bypassed for every address, `AuthSubnetWhitelist=0.0.0.0/0`). Other namespaces call them as `<app>.media-management.svc.cluster.local`.
- Traefik's Service uses `externalTrafficPolicy: Local`: kube-vip announces .139 only from a node running Traefik, and apps see real client IPs. A Traefik restart on the node holding .139 moves the IP (~5 s interruption, measured 2026-11-15).

## Infrastructure and environments

- One environment: the test k3s cluster `k8s-1`/`k8s-2` (pve-dev-2) and `k8s-3` (pve-dev). Holds real data since batch 1 (Seerr). Its VMs will be rebuilt or replaced for the final layout; a rebuild = nodesetup → `kubernetes.yaml` → `argocd.yaml`, then Argo CD restores this repo.
- Argo CD reads this repo over SSH with a read-only deploy key `argocd@k3s` (private half in Homelab-infra SOPS).

## Data and backups

- Seerr (requests DB), Speedtest Tracker (results) the media-management configs (Sonarr, Radarr, Prowlarr, Bazarr, qBittorrent), Mealie/Actual/Paperless files (Paperless documents: `paperless-media`) live on Longhorn, and the Mealie and Paperless databases on the Postgres HA cluster (also no backups) with **no backup target**: backups deferred by the user (2026-11-17; tool undecided: Zerobyte or other). Pocket ID, Beeper, Shelfmark ×2 and Grafana are on Longhorn too. Their pre-migration data stays untouched on Tools (stopped 2026-11-21; `/docker/volumes/{seer,sonarr,radarr,prowlarr/data,bazarr,qbittorrent,…}`), Master (shut down 2026-11-27; `/docker/volumes/speedtest-tracker`, full history not migrated, loss accepted) and Media (`/docker/volumes/{mealie,actual-budget,paperless}`, incl. the old Postgres data dirs); UrBackup was removed 2026-11-20, so nothing backs these copies up. NAS data is protected only by the NAS RAID1.
- Volumes use Retain: a removed app leaves a Released PV and a Longhorn volume to delete by hand.

## Do not change

- The `root` Application and the repo/bootstrap Secrets: owned by the Homelab-infra `argocd` role.
- `nas-media` parameters without its `Force=true,Replace=true` sync option (StorageClass parameters are immutable).

## Project-specific rules

- Merging to `main` deploys. Run `python3 scripts/validate.py` before pushing; `main` requires the `validate` check (branch protection to be enabled).
- Change Argo-managed resources only through this repo; manual `kubectl apply/patch` is reverted by self-heal.
- Test certificate changes against `letsencrypt-staging` first.

## Known issues

- The k3s version is unpinned; the bundled Traefik chart changes with it (40.x on v1.36, 41.6.x on v1.37).
- Pods created before 2026-11-14 keep the 300 s eviction toleration until recreated.
- `scripts/validate.py` does not check `valuesContent` of the k3s HelmChartConfig.
- pve-dev-2 (k8s-1 + k8s-2) loses its network from time to time while powered on (reboot or replug the cable); it takes 2 of 3 etcd members, so the whole API goes down. After it comes back, Longhorn on the rebooted nodes needs a few minutes (manager restarts, volumes reattach) before pods mount.
- `nas-media` needs `nls_utf8`, which Ubuntu's cloud kernel ships only in `linux-modules-extra-<kernel>` (k3s role, `--tags k3s-nas`). After a kernel upgrade and reboot, rerun that tag or NAS volumes fail to mount (error 79). Without `iocharset=utf8` accented file names come out in Latin-1.
- Sonarr, Radarr and Prowlarr filter on `AllowedHosts` in `config.xml` (400 "Bad Request" from Kestrel otherwise). Current list: `arr.autostack.ovh,<app>,localhost,arr.kube.autostack.ovh,<app>.media-management.svc.cluster.local`. A new hostname needs adding there, then a pod restart.
- Seerr's settings API rejects the read-only `id` field on PUT (`request/body/id is read-only`).
- Values pasted into Infisical can carry a trailing newline (seen on 5 keys, 2026-11-17/18): it breaks passwords, OIDC client IDs and templated JSON. After adding keys, check the synced Secret for surrounding whitespace.
- Paperless (Django) only accepts the `PAPERLESS_ALLOWED_HOSTS` host names (400 `DisallowedHost` otherwise): currently `paper.autostack.ovh` and `paperless.paperless.svc.cluster.local`.
- A host that pushes logs from outside k3s must be in Loki's ingress allowlist (`infrastructure/loki/values.yaml`, Middleware `loki-push-allowlist`) and scraped hosts in Prometheus's `additionalScrapeConfigs`. Loki rejects entries older than 7 days: an Alloy restart on a Docker host logs one-off 400s while it re-reads old container logs.
- Grafana's data sources live in `apps/grafana/values.yaml` (provisioning): keep their UIDs (`cfgafd3vpcpa8c` prometheus, `dfgafeumjj5z4c` loki), the alert rule references the Prometheus one.
- Mealie and Paperless connect to `192.168.129.140` (Postgres HA). Their DB users (`mealie`, `paperless`) and databases are created by the Homelab-infra `postgresql-ha` role; passwords in SOPS `postgresql_ha_app_passwords` and Infisical `/mealie/POSTGRES_PASSWORD`, `/paperless/PAPERLESS_DBPASS`.
- Every ExternalSecret depends on in-cluster DNS resolving `pass.autostack.ovh`. A ~30 min DNS failure on 2026-11-15 made apps show Degraded (existing Secrets are kept).
## Outstanding work

1. Migrate apps in batches: batch 1 done 2026-11-17 (Homepage, Seerr, Speedtest Tracker; Beeper stays on Tools, it needs 100% uptime). Batch 2 done 2026-11-17 (`apps/media-management`; Shelfmark x2 and its FlareSolverr stay on Tools). Batch 3 done 2026-11-18 (`apps/mealie`, `apps/actual-budget`, `apps/paperless`; databases `mealie`/`paperless` on `.140`). Grafana done 2026-11-18 (`apps/grafana`; data sources provisioned from Git with their original UIDs, now using the in-cluster Prometheus/Loki). Monitoring done 2026-11-19 (Master's Prometheus/Loki retired; their data stays in Master's `/docker/volumes/monitoring`). Final batch done 2026-11-20 (Shelfmark ×2 in `apps/media-management`, `apps/beeper`, `apps/pocket-id`; IT-Tools, Stirling, UrBackup and WUD retired on the Docker side), then the switch to final hostnames. Migration complete.
2. Backups — now the main gap (deferred, tool undecided: Zerobyte or other). Option studied 2026-11-17: Longhorn SMB target `cifs://192.168.129.45/Tristan/longhorn-backups?cifsOptions=vers=3.1.1,soft` + ExternalSecret from `/nas` (CIFS_USERNAME/CIFS_PASSWORD) + a daily `RecurringJob` in group `default`.
3. Enable branch protection on `main` requiring `validate`.
