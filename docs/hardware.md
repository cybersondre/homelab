# Hardware

Tre Lenovo ThinkCentre Tiny (M710q) med Talos v1.14.8.

| Node | IP | MAC | Nettverkskort | Disk |
|------|----|-----|---------------|------|
| node01 | 192.168.10.21 | 6c:4b:90:87:00:e7 | enp0s31f6 | nvme0n1 – Samsung MZVLW256 256 GB (+ sda: ADATA SU750 512 GB SATA) |
| node02 | 192.168.10.22 | 00:23:24:f6:5f:5a | enp0s31f6 | nvme0n1 – Samsung MZVLB256 256 GB |
| node03 | 192.168.10.23 | 00:23:24:d2:b5:de | eno1 | nvme0n1 – Samsung MZVLV256 256 GB |

Kubernetes API (VIP): 192.168.10.20 · LoadBalancer-pool: 192.168.10.30–.49

## Versjoner

| Komponent | Versjon |
|-----------|---------|
| Talos | v1.14.8 |
| Image Factory schematic | |
| Cilium | 1.20.5 |
| ArgoCD | |
