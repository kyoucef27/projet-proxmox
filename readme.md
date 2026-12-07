# Distributed Multi-Tier E-Commerce Platform on Proxmox VE

A fault-tolerant, high-availability online shopping platform deployed across seven isolated Debian 12 LXC containers on Proxmox VE (`192.168.56.0/24`). The system separates customer storefront and operations management interfaces, load-balances active-active stateless API servers, and ensures automated database high availability using PostgreSQL 15 streaming replication with `repmgr` and HAProxy Layer 4/Layer 7 routing.

## System Architecture & Node Inventory

All containers communicate over the `vmbr0` virtual bridge (`192.168.56.0/24`) managed by the Proxmox VE host (`pve`):

| Node / Container ID | Hostname / IP / Tier | Responsibility |
| :--- | :--- | :--- |
| **Proxmox VM** | `pve` (`192.168.56.10`) — PVE Host | Proxmox VE LXC hypervisor, `vmbr0` virtual bridge manager (`192.168.56.0/24`), and NAT gateway |
| **Physical Router** | Upstream Subnet Gateway | External WAN gateway for Debian package repositories and GitHub access |
| **LXC CT 101** | `lb-01` (`192.168.56.101`) — Load Balancer Tier | HAProxy reverse proxy for Layer 7 HTTP routing (`shop.velurian.local`, `ops.velurian.local`, `/api/*`, `/health`) and Layer 4 TCP routing (`:5432`) to the active Primary DB via port `8008` health checks |
| **LXC CT 102** | `fe-01` (`192.168.56.102`) — Presentation Tier (Operations) | Nginx web server serving the static Operations Management Dashboard (`FontEnd-ProxMox`, Next.js `export out/`) with header `X-Frontend-Node: fe-01-ops` |
| **LXC CT 107** | `fe-02` (`192.168.56.107`) — Presentation Tier (Storefront) | Nginx web server serving the static Customer Storefront (`YoucefDigtal`, Vite/React `dist/`) with header `X-Frontend-Node: fe-02-shop` |
| **LXC CT 103** | `be-01` (`192.168.56.103`) — Application Tier (Node 1) | Active-active stateless Node.js/Express/TypeScript + Prisma API server (`:5000`, managed by PM2) enforcing auth, cart rules, stock checks, and order totals |
| **LXC CT 104** | `be-02` (`192.168.56.104`) — Application Tier (Node 2) | Active-active stateless Node.js/Express/TypeScript + Prisma API server (`:5000`, managed by PM2) enforcing auth, cart rules, stock checks, and order totals |
| **LXC CT 105** | `db-01` (`192.168.56.105`) — Database Tier (Primary) | PostgreSQL 15 primary read/write database (users, stock, orders) with `repmgr` (ID 1), `repmgrd`, and HTTP primary-check service on port `8008` |
| **LXC CT 106** | `db-02` (`192.168.56.106`) — Database Tier (Standby) | PostgreSQL 15 hot-standby replica receiving WAL stream & automatic failover target (`repmgr` ID 2, `repmgrd`, and HTTP primary-check service on port `8008`) |

## Project Repositories

* **Backend (`be-01`, `be-02`):** `https://github.com/kyoucef27/BackEnd-ProxMox.git`
* **Client Storefront (`fe-02`):** `https://github.com/kyoucef27/YoucefDigtal.git`
* **Operations / Admin Dashboard (`fe-01`):** `https://github.com/kyoucef27/FontEnd-ProxMox.git`

## Deployment Problems & Solutions

### 1. Backend & Database Migration (`db-01`, `db-02`, `be-01`, `be-02`)
* **Problem:** The original backend was built for MongoDB, which lacked strict relational ACID guarantees for concurrent inventory updates and did not align with the PostgreSQL 15 streaming replication architecture. Additionally, rebooting the Proxmox host during storage maintenance interrupted the active WAL replication stream.
* **Solution:** Migrated the persistence layer from MongoDB to PostgreSQL 15 using Prisma ORM with normalized tables and atomic transactions, configured `repmgr`/`repmgrd` primary-to-standby WAL streaming with HTTP port `8008` health checks for automatic HAProxy TCP `:5432` failover, and re-synchronized the standby node via `pg_basebackup`.

### 2. Virtualization Storage & Filesystem Recovery (`pve` & LXC Containers)
* **Problem:** The initial 20 GB VirtualBox virtual disk, LVM thin pool, and individual container root disks reached full capacity during dependency installations, triggering EXT4 journal errors, emergency read-only (`ro`) locks, and corrupted `apt`/`dpkg` state files.
* **Solution:** Expanded the VirtualBox VDI, extended the Proxmox LVM thin pool, increased container root disk allocations, executed offline filesystem checks (`fsck`), and purged corrupted package manager state files.

### 3. Networking, Reverse Proxy Routing & External Access (`lb-01`, `fe-01`, `fe-02`)
* **Problem:** Containers experienced intermittent DNS/NAT drops, static frontend assets initially failed to copy during a network stall (`403 Forbidden`), subpath/host routing conflicted with reverse-proxy rules (`404 Not Found`), and external browsers could not reach the isolated `192.168.56.0/24` subnet.
* **Solution:** Enabled persistent IPv4 forwarding and NAT masquerading on `vmbr0`, aligned Nginx static builds (`out/` on `fe-01` and `dist/` on `fe-02`) with HAProxy Layer 7 routing (`shop.velurian.local`, `ops.velurian.local`, `/api/*`), and configured external subnet routing for direct browser access.