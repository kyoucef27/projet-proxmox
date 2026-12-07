# Distributed Multi-Tier E-Commerce Platform on Proxmox VE

> **🔗 Project Repositories**
> * **Backend API (`be-01`, `be-02`):** [**https://github.com/kyoucef27/BackEnd-ProxMox.git**](https://github.com/kyoucef27/BackEnd-ProxMox.git)
> * **Client Storefront (`fe-02`):** [**https://github.com/kyoucef27/YoucefDigtal.git**](https://github.com/kyoucef27/YoucefDigtal.git)
> * **Operations / Admin Dashboard (`fe-01`):** [**https://github.com/kyoucef27/FontEnd-ProxMox.git**](https://github.com/kyoucef27/FontEnd-ProxMox.git)

A fault-tolerant, high-availability online shopping platform deployed across seven isolated Debian 12 LXC containers on Proxmox VE (`192.168.56.0/24`). The system separates customer storefront and operations management interfaces, load-balances active-active stateless API servers, and ensures automated database high availability using PostgreSQL 15 streaming replication with `repmgr` and HAProxy Layer 4/Layer 7 routing.

## 1. System Architecture & Node Inventory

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

## 2. Complete Step-by-Step Deployment Guide

All commands below are executed from the Proxmox VE host (`root@pve:~#`) unless explicitly noted.

### Phase 1: Host Storage Expansion, NAT Routing & Container Provisioning (`pve`)

1. **Extend the Proxmox LVM Thin Pool (after expanding the VirtualBox VDI):**
   ```bash
   growpart /dev/sda 3
   pvresize /dev/sda3
   lvextend -l +100%FREE /dev/pve/data
   ```

2. **Enable Persistent IPv4 Forwarding & NAT Masquerading on `vmbr0` (`192.168.56.0/24`):**
   ```bash
   echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
   sysctl -p
   iptables -t nat -A POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE
   ```

3. **Create the 7 Debian 12 LXC Containers (`CT 101` – `CT 107`):**
   ```bash
   TEMPLATE="local:vztmpl/debian-12-standard_12.7-1_amd64.tar.zst"

   pct create 101 $TEMPLATE --hostname lb-01 --cores 1 --memory 512  --swap 512  --storage local-lvm --rootfs local-lvm:8  --net0 name=eth0,bridge=vmbr0,ip=192.168.56.101/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --start 1
   pct create 102 $TEMPLATE --hostname fe-01 --cores 2 --memory 2048 --swap 512  --storage local-lvm --rootfs local-lvm:12 --net0 name=eth0,bridge=vmbr0,ip=192.168.56.102/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --start 1
   pct create 103 $TEMPLATE --hostname be-01 --cores 2 --memory 2048 --swap 512  --storage local-lvm --rootfs local-lvm:12 --net0 name=eth0,bridge=vmbr0,ip=192.168.56.103/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --start 1
   pct create 104 $TEMPLATE --hostname be-02 --cores 2 --memory 2048 --swap 512  --storage local-lvm --rootfs local-lvm:12 --net0 name=eth0,bridge=vmbr0,ip=192.168.56.104/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --start 1
   pct create 105 $TEMPLATE --hostname db-01 --cores 2 --memory 2048 --swap 1024 --storage local-lvm --rootfs local-lvm:15 --net0 name=eth0,bridge=vmbr0,ip=192.168.56.105/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --start 1
   pct create 106 $TEMPLATE --hostname db-02 --cores 2 --memory 2048 --swap 1024 --storage local-lvm --rootfs local-lvm:15 --net0 name=eth0,bridge=vmbr0,ip=192.168.56.106/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --start 1
   pct create 107 $TEMPLATE --hostname fe-02 --cores 2 --memory 2048 --swap 512  --storage local-lvm --rootfs local-lvm:12 --net0 name=eth0,bridge=vmbr0,ip=192.168.56.107/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --start 1
   ```

### Phase 2: Database Tier — PostgreSQL 15 & `repmgr` High Availability (`db-01` & `db-02`)

1. **Install PostgreSQL 15, `repmgr`, and Python 3 on `db-01` (`CT 105`) and `db-02` (`CT 106`):**
   ```bash
   for ctid in 105 106; do
     pct exec $ctid -- bash -c "echo 'nameserver 1.1.1.1' > /etc/resolv.conf"
     pct exec $ctid -- bash -c "DEBIAN_FRONTEND=noninteractive APT_LISTCHANGES_FRONTEND=none apt update && apt install -y postgresql postgresql-15-repmgr python3 curl"
   done
   ```

2. **Configure `db-01` (`192.168.56.105`) as Primary Database & Create Roles/Databases:**
   ```bash
   pct exec 105 -- su - postgres -c "psql -c \"CREATE USER repmgr WITH SUPERUSER REPLICATION ENCRYPTED PASSWORD 'RepmgrPass123';\""
   pct exec 105 -- su - postgres -c "psql -c \"CREATE DATABASE repmgr OWNER repmgr;\""
   pct exec 105 -- su - postgres -c "psql -c \"CREATE USER shopuser WITH ENCRYPTED PASSWORD 'ShopPass123';\""
   pct exec 105 -- su - postgres -c "psql -c \"CREATE DATABASE shopdb OWNER shopuser;\""
   pct exec 105 -- su - postgres -c "psql -c \"GRANT ALL PRIVILEGES ON DATABASE shopdb TO shopuser;\""
   ```

3. **Configure PostgreSQL Replication Parameters & `pg_hba.conf` on `db-01` (`CT 105`) and `db-02` (`CT 106`):**
   ```bash
   for ctid in 105 106; do
     pct exec $ctid -- bash -c 'cat << "EOF" >> /etc/postgresql/15/main/postgresql.conf
   listen_addresses = '\''*'\''
   wal_level = replica
   max_wal_senders = 10
   max_replication_slots = 10
   hot_standby = on
   shared_preload_libraries = '\''repmgr'\''
   EOF'

     pct exec $ctid -- bash -c 'cat << "EOF" >> /etc/postgresql/15/main/pg_hba.conf
   host    replication     repmgr          192.168.56.0/24         md5
   host    repmgr          repmgr          192.168.56.0/24         md5
   host    shopdb          shopuser        192.168.56.0/24         md5
   EOF'
   done

   pct exec 105 -- systemctl restart postgresql
   ```

4. **Configure `repmgr.conf` on `db-01` (Node ID 1) and Register Primary:**
   ```bash
   pct exec 105 -- bash -c 'cat << "EOF" > /etc/repmgr.conf
   node_id=1
   node_name='\''db-01'\''
   conninfo='\''host=192.168.56.105 user=repmgr dbname=repmgr password=RepmgrPass123 connect_timeout=2'\''
   data_directory='\''/var/lib/postgresql/15/main'\''
   use_replication_slots=yes
   failover=automatic
   promote_command='\''/usr/bin/repmgr standby promote -f /etc/repmgr.conf --log-to-file'\''
   follow_command='\''/usr/bin/repmgr standby follow -f /etc/repmgr.conf --log-to-file --upstream-node-id=%n'\''
   EOF'

   pct exec 105 -- su - postgres -c "repmgr -f /etc/repmgr.conf primary register"
   ```

5. **Configure `repmgr.conf` on `db-02` (Node ID 2), Clone Standby via `repmgr standby clone`, and Start `repmgrd`:**
   ```bash
   pct exec 106 -- bash -c 'cat << "EOF" > /etc/repmgr.conf
   node_id=2
   node_name='\''db-02'\''
   conninfo='\''host=192.168.56.106 user=repmgr dbname=repmgr password=RepmgrPass123 connect_timeout=2'\''
   data_directory='\''/var/lib/postgresql/15/main'\''
   use_replication_slots=yes
   failover=automatic
   promote_command='\''/usr/bin/repmgr standby promote -f /etc/repmgr.conf --log-to-file'\''
   follow_command='\''/usr/bin/repmgr standby follow -f /etc/repmgr.conf --log-to-file --upstream-node-id=%n'\''
   EOF'

   pct exec 106 -- systemctl stop postgresql
   pct exec 106 -- bash -c "rm -rf /var/lib/postgresql/15/main/*"
   pct exec 106 -- su - postgres -c "PGPASSWORD=RepmgrPass123 repmgr -h 192.168.56.105 -U repmgr -d repmgr -f /etc/repmgr.conf standby clone"
   pct exec 106 -- systemctl start postgresql
   pct exec 106 -- su - postgres -c "repmgr -f /etc/repmgr.conf standby register"

   # Enable repmgrd automatic failover daemon on both database nodes
   for ctid in 105 106; do
     pct exec $ctid -- bash -c 'echo "REPMGRD_ENABLED=yes" > /etc/default/repmgrd && echo "REPMGRD_CONF=\"/etc/repmgr.conf\"" >> /etc/default/repmgrd'
     pct exec $ctid -- systemctl enable --now repmgrd
   done
   ```

6. **Deploy HTTP Primary-Check Health Service (`:8008`) on `db-01` (`CT 105`) and `db-02` (`CT 106`) for HAProxy Layer 4 Routing:**
   ```bash
   for ctid in 105 106; do
     pct exec $ctid -- bash -c 'cat << "EOF" > /usr/local/bin/pg_primary_check.py
   from http.server import BaseHTTPRequestHandler, HTTPServer
   import subprocess

   class HealthHandler(BaseHTTPRequestHandler):
       def do_GET(self):
           res = subprocess.run(
               ["su", "-", "postgres", "-c", "psql -tAc \"SELECT pg_is_in_recovery();\""],
               capture_output=True, text=True
           )
           if res.stdout.strip() == "f":
               self.send_response(200)
               self.end_headers()
               self.wfile.write(b"PRIMARY\n")
           else:
               self.send_response(503)
               self.end_headers()
               self.wfile.write(b"STANDBY\n")

   HTTPServer(("0.0.0.0", 8008), HealthHandler).serve_forever()
   EOF'

     pct exec $ctid -- bash -c 'cat << "EOF" > /etc/systemd/system/pg-healthcheck.service
   [Unit]
   Description=PostgreSQL Primary HTTP Health Check on Port 8008
   After=postgresql.service

   [Service]
   ExecStart=/usr/bin/python3 /usr/local/bin/pg_primary_check.py
   Restart=always
   RestartSec=2

   [Install]
   WantedBy=multi-user.target
   EOF'
     pct exec $ctid -- systemctl daemon-reload
     pct exec $ctid -- systemctl enable --now pg-healthcheck
   done
   ```

### Phase 3: Application Tier — Active-Active Node.js + Prisma API (`be-01` & `be-02`)

1. **Install Node.js 20, `git`, and PM2 on `be-01` (`CT 103`) and `be-02` (`CT 104`):**
   ```bash
   for ctid in 103 104; do
     pct exec $ctid -- bash -c "DEBIAN_FRONTEND=noninteractive APT_LISTCHANGES_FRONTEND=none apt update && apt install -y curl git ca-certificates"
     pct exec $ctid -- bash -c "curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && DEBIAN_FRONTEND=noninteractive apt install -y nodejs"
     pct exec $ctid -- npm install -g pm2
   done
   ```

2. **Clone `BackEnd-ProxMox`, Configure `.env` (pointing to HAProxy VIP `192.168.56.101:5432`), Build TypeScript, and Start via PM2:**
   ```bash
   for ctid in 103 104; do
     pct exec $ctid -- bash -c "rm -rf /opt/backend && git clone https://github.com/kyoucef27/BackEnd-ProxMox.git /opt/backend"
     pct exec $ctid -- bash -c 'cat << "EOF" > /opt/backend/.env
   PORT=5000
   DATABASE_URL="postgresql://shopuser:ShopPass123@192.168.56.101:5432/shopdb?schema=public"
   JWT_SECRET="supersecret_jwt_key_velurian_2026"
   API_KEY="proxmox_internal_api_key_2026"
   EOF'
     pct exec $ctid -- bash -c "cd /opt/backend && npm install && npx prisma generate && npm run build"
   done

   # Push relational schema and seed initial data from be-01 (CT 103)
   pct exec 103 -- bash -c "cd /opt/backend && npx prisma db push && npx prisma db seed"

   # Start stateless API servers under PM2 on port 5000 on both nodes
   for ctid in 103 104; do
     pct exec $ctid -- bash -c "cd /opt/backend && pm2 start dist/server.js --name velurian-api && pm2 save && pm2 startup systemd"
   done
   ```

### Phase 4: Presentation Tier — Static Frontends on Nginx (`fe-01` & `fe-02`)

1. **Install Node.js 20, `git`, and Nginx on `fe-01` (`CT 102`) and `fe-02` (`CT 107`):**
   ```bash
   for ctid in 102 107; do
     pct exec $ctid -- bash -c "DEBIAN_FRONTEND=noninteractive APT_LISTCHANGES_FRONTEND=none apt update && apt install -y curl git ca-certificates nginx"
     pct exec $ctid -- bash -c "curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && DEBIAN_FRONTEND=noninteractive apt install -y nodejs"
   done
   ```

2. **Build & Serve Operations Management Dashboard (`FontEnd-ProxMox` on `fe-01` / `CT 102`):**
   ```bash
   pct exec 102 -- bash -c "rm -rf /opt/ops && git clone https://github.com/kyoucef27/FontEnd-ProxMox.git /opt/ops"

   pct exec 102 -- bash -c 'cat << "EOF" > /opt/ops/next.config.ts
   import type { NextConfig } from "next";

   const nextConfig: NextConfig = {
     output: "export",
     images: { unoptimized: true },
   };

   export default nextConfig;
   EOF'

   pct exec 102 -- bash -c 'cat << "EOF" > /opt/ops/.env.local
   NEXT_PUBLIC_API_URL=http://ops.velurian.local/api
   NEXT_PUBLIC_API_KEY=proxmox_internal_api_key_2026
   EOF'

   pct exec 102 -- bash -c "cd /opt/ops && npm install && npm run build"
   pct exec 102 -- bash -c "rm -rf /var/www/ops && mkdir -p /var/www/ops && cp -r /opt/ops/out/* /var/www/ops/ && chmod -R 755 /var/www/ops"

   pct exec 102 -- bash -c 'cat << "EOF" > /etc/nginx/sites-enabled/default
   server {
       listen 80 default_server;
       server_name _;
       root /var/www/ops;
       index index.html;

       add_header X-Frontend-Node "fe-01-ops" always;

       location / {
           try_files $uri $uri.html $uri/ /index.html;
       }
   }
   EOF'
   pct exec 102 -- systemctl enable --now nginx
   pct exec 102 -- systemctl restart nginx
   ```

3. **Build & Serve Customer Storefront (`YoucefDigtal` on `fe-02` / `CT 107`):**
   ```bash
   pct exec 107 -- bash -c "rm -rf /opt/shop && git clone https://github.com/kyoucef27/YoucefDigtal.git /opt/shop"

   pct exec 107 -- bash -c 'cat << "EOF" > /opt/shop/.env
   VITE_API_URL=http://shop.velurian.local/api
   VITE_API_BASE_URL=http://shop.velurian.local
   EOF'

   pct exec 107 -- bash -c "cd /opt/shop && npm install && npm run build"
   pct exec 107 -- bash -c "rm -rf /var/www/shop && mkdir -p /var/www/shop && cp -r /opt/shop/dist/* /var/www/shop/ && chmod -R 755 /var/www/shop"

   pct exec 107 -- bash -c 'cat << "EOF" > /etc/nginx/sites-enabled/default
   server {
       listen 80 default_server;
       server_name _;
       root /var/www/shop;
       index index.html;

       add_header X-Frontend-Node "fe-02-shop" always;

       location / {
           try_files $uri $uri/ /index.html;
       }
   }
   EOF'
   pct exec 107 -- systemctl enable --now nginx
   pct exec 107 -- systemctl restart nginx
   ```

### Phase 5: Load Balancer Tier — HAProxy Layer 7 & Layer 4 Routing (`lb-01` / `CT 101`)

1. **Install and Configure HAProxy on `lb-01` (`192.168.56.101`):**
   ```bash
   pct exec 101 -- bash -c "DEBIAN_FRONTEND=noninteractive APT_LISTCHANGES_FRONTEND=none apt update && apt install -y haproxy"

   pct exec 101 -- bash -c 'cat << "EOF" > /etc/haproxy/haproxy.cfg
   global
       log /dev/log local0
       maxconn 4096
       daemon

   defaults
       log     global
       mode    http
       option  httplog
       option  dontlognull
       timeout connect 5s
       timeout client  30s
       timeout server  30s

   # ==========================================
   # LAYER 7: HTTP Reverse Proxy & Load Balancer
   # ==========================================
   frontend http_front
       bind *:80

       # Local HAProxy Health Endpoint (/health)
       acl is_lb_health path -i /health
       http-request return status 200 content-type text/plain string "OK" if is_lb_health

       # Shared Backend API & Uploaded Assets (/api/*, /uploads/*)
       acl is_api path_beg /api /uploads
       use_backend backend_api if is_api

       # Operations Dashboard Hostname (ops.velurian.local) -> fe-01
       acl is_ops hdr(host) -i ops.velurian.local
       use_backend ops_frontend if is_ops

       # Customer Storefront Hostname (shop.velurian.local) -> fe-02
       acl is_shop hdr(host) -i shop.velurian.local
       use_backend shop_frontend if is_shop

       default_backend shop_frontend

   backend backend_api
       balance roundrobin
       option httpchk GET /api/products
       http-check expect status 200
       server be-01 192.168.56.103:5000 check inter 3s fall 2 rise 2
       server be-02 192.168.56.104:5000 check inter 3s fall 2 rise 2

   backend ops_frontend
       server fe-01 192.168.56.102:80 check

   backend shop_frontend
       server fe-02 192.168.56.107:80 check

   # ==========================================
   # LAYER 4: PostgreSQL Active Primary Routing (:5432)
   # ==========================================
   listen postgres_primary
       bind *:5432
       mode tcp
       option tcpka
       option httpchk GET /
       http-check expect status 200
       server db-01 192.168.56.105:5432 check port 8008 inter 2s fall 2 rise 2
       server db-02 192.168.56.106:5432 check port 8008 inter 2s fall 2 rise 2
   EOF'

   pct exec 101 -- haproxy -c -f /etc/haproxy/haproxy.cfg
   pct exec 101 -- systemctl enable --now haproxy
   pct exec 101 -- systemctl restart haproxy
   ```

### Phase 6: Verification & Live Failover Testing

1. **Configure Hostname Resolution on Client Machine (`/etc/hosts` or `C:\Windows\System32\drivers\etc\hosts`):**
   ```text
   192.168.56.101  shop.velurian.local
   192.168.56.101  ops.velurian.local
   ```

2. **Verify All Layer 7 & Layer 4 Endpoints via `lb-01` (`192.168.56.101`):**
   ```bash
   curl -I http://192.168.56.101/health
   curl -I -H "Host: shop.velurian.local" http://192.168.56.101/
   curl -I -H "Host: ops.velurian.local"  http://192.168.56.101/
   curl -s -H "Host: shop.velurian.local" http://192.168.56.101/api/products | head -c 250; echo ""

   # Verify repmgr cluster status
   pct exec 105 -- su - postgres -c "repmgr -f /etc/repmgr.conf cluster show"
   ```

3. **Live Failover Demonstrations:**
   ```bash
   # Test 1: Backend Node Failure (be-01 stops -> HAProxy routes 100% of API traffic to be-02)
   pct stop 103
   curl -I -H "Host: shop.velurian.local" http://192.168.56.101/api/products
   pct start 103

   # Test 2: Primary Database Failure (db-01 stops -> repmgrd promotes db-02 -> HAProxy :5432 switches to db-02)
   pct stop 105
   sleep 5
   pct exec 106 -- su - postgres -c "repmgr -f /etc/repmgr.conf cluster show"
   curl -I -H "Host: shop.velurian.local" http://192.168.56.101/api/products
   ```

## 3. Troubleshooting & Recovery Commands (Fixes Applied During Deployment)

Below are the exact remediation commands used to resolve every infrastructure, networking, storage, database, and proxy failure encountered during deployment.

### 3.1 Fix Container Internet & DNS Resolution Drops (`Temporary failure resolving`)

When containers on `192.168.56.0/24` lost external internet or DNS access after host restarts or network resets, IPv4 forwarding, NAT masquerading on `vmbr0`, default routes (`192.168.56.10`), and `/etc/resolv.conf` were restored across all containers:

```bash
# 1. Re-enable IPv4 forwarding and NAT MASQUERADE on Proxmox host (pve)
sysctl -w net.ipv4.ip_forward=1
iptables -t nat -C POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE 2>/dev/null || \
iptables -t nat -A POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE

# 2. Restore DNS nameserver and default gateway across CT 101 - CT 107
for ctid in 101 102 103 104 105 106 107; do
  pct exec $ctid -- bash -c "echo 'nameserver 1.1.1.1' > /etc/resolv.conf && ip route replace default via 192.168.56.10"
done

# 3. Verify external DNS and HTTPS connectivity inside containers
for ctid in 101 102 103 104 105 106 107; do
  echo -n "CT $ctid: "
  pct exec $ctid -- bash -c "getent hosts deb.debian.org >/dev/null && echo 'DNS OK' || echo 'DNS FAILED'"
done
```

### 3.2 Fix Host Thin-Pool Exhaustion, Container Disk Full & Read-Only (`emergency_ro`) Filesystem Locks

When Node.js and build dependencies filled the 20 GB VirtualBox disk and container root filesystems—triggering `EXT4-fs error` and locking containers in read-only mode—the disk, LVM thin pool, and container journals were repaired as follows:

```bash
# 1. Expand host LVM physical volume and thin pool on pve (after resizing VirtualBox VDI)
growpart /dev/sda 3
pvresize /dev/sda3
lvextend -l +100%FREE /dev/pve/data

# 2. Stop locked containers, expand root disks, run offline ext4 fsck, and restart
for ctid in 102 103 104 107; do
  pct stop $ctid
  pct resize $ctid rootfs +6G
  pct fsck $ctid
  pct start $ctid
done
```

### 3.3 Fix Corrupted `apt`/`dpkg` State Files & Non-Interactive Terminal Stalls

When sudden out-of-space errors truncated `/var/lib/apt/extended_states` and left broken lockfiles—or when `apt-listchanges` hung remote `pct exec` commands waiting for input—the package manager was repaired using:

```bash
# 1. Clear corrupted extended_states, dpkg locks, and reconfigure interrupted packages
for ctid in 101 102 103 104 105 106 107; do
  pct exec $ctid -- bash -c "rm -f /var/lib/apt/extended_states /var/lib/dpkg/lock* /var/cache/apt/archives/lock"
  pct exec $ctid -- bash -c "DEBIAN_FRONTEND=noninteractive dpkg --configure -a"
done

# 2. Run apt updates/installs completely non-interactively
pct exec 104 -- bash -c "DEBIAN_FRONTEND=noninteractive APT_LISTCHANGES_FRONTEND=none apt update && apt install -f -y && apt install -y curl git ca-certificates"
```

### 3.4 Fix PostgreSQL Streaming Replication Drops After Host Reboot

When rebooting `pve` interrupted the active WAL replication stream between `db-01` (`192.168.56.105`) and `db-02` (`192.168.56.106`), standby replication was re-initialized cleanly:

```bash
# Re-clone db-01 onto db-02 using repmgr standby clone and restart repmgrd
pct exec 106 -- systemctl stop repmgrd postgresql
pct exec 106 -- bash -c "rm -rf /var/lib/postgresql/15/main/*"
pct exec 106 -- su - postgres -c "PGPASSWORD=RepmgrPass123 repmgr -h 192.168.56.105 -U repmgr -d repmgr -f /etc/repmgr.conf standby clone --force"
pct exec 106 -- systemctl start postgresql
pct exec 106 -- su - postgres -c "repmgr -f /etc/repmgr.conf standby register --force"
pct exec 106 -- systemctl start repmgrd

# Verify streaming state on primary db-01
pct exec 105 -- su - postgres -c "psql -c 'SELECT client_addr, state, sync_state FROM pg_stat_replication;'"
```

### 3.5 Fix Frontend `403 Forbidden` & `404 Not Found` Reverse-Proxy Errors

When `fe-02` (`CT 107`) served `403 Forbidden` (missing static files in web root after an earlier network stall) and `fe-01` (`CT 102`) served `404 Not Found` (unaligned Next.js static export / Nginx rules), both web roots and permissions were rebuilt and reloaded:

```bash
# Rebuild and fix permissions on Operations Frontend (fe-01 / CT 102)
pct exec 102 -- bash -c "cd /opt/ops && npm run build && rm -rf /var/www/ops/* && cp -r /opt/ops/out/* /var/www/ops/ && chmod -R 755 /var/www/ops"
pct exec 102 -- systemctl restart nginx

# Rebuild and fix permissions on Storefront Frontend (fe-02 / CT 107)
pct exec 107 -- bash -c "cd /opt/shop && npm run build && rm -rf /var/www/shop/* && cp -r /opt/shop/dist/* /var/www/shop/ && chmod -R 755 /var/www/shop"
pct exec 107 -- systemctl restart nginx
```

### 3.6 Fix External Windows Browser Connectivity to the Isolated `192.168.56.0/24` Subnet

When the Windows host browser could not reach `192.168.56.101` directly because the containers sat behind `vmbr0` (or when connecting remotely over Tailscale), routing was enabled via either Tailscale subnet advertisement or a Windows static route:

```bash
# Option A: Advertise 192.168.56.0/24 over Tailscale from Proxmox host (pve)
tailscale up --advertise-routes=192.168.56.0/24 --accept-dns=false
```

```cmd
:: Option B: Add static route on Windows (Administrator CMD) via Proxmox host IP (192.168.56.10)
route add 192.168.56.0 mask 255.255.255.0 192.168.56.10
```

## 4. Architecture & Migration Summary

* **Backend Migration (MongoDB to PostgreSQL 15):** Replaced the original document-based MongoDB persistence layer with PostgreSQL 15 managed via Prisma ORM (`BackEnd-ProxMox`), enforcing relational foreign keys, ACID transactions, and atomic stock updates across active-active stateless API nodes (`be-01` and `be-02` on port `:5000`).
* **Automated Database Failover (`repmgr` + HAProxy Layer 4):** Paired `repmgrd` automatic standby promotion (`db-01` $\rightarrow$ `db-02`) with a lightweight Python HTTP primary-check daemon on port `8008` so HAProxy (`lb-01:5432`) automatically routes all backend database connections to whichever node is currently the active primary.
* **Decoupled Presentation & Reverse Proxy (`lb-01`, `fe-01`, `fe-02`):** Separated customer shopping traffic (`shop.velurian.local` $\rightarrow$ `fe-02`) from administrative operations (`ops.velurian.local` $\rightarrow$ `fe-01`) behind HAProxy Layer 7 routing with custom node identification headers (`X-Frontend-Node`).
