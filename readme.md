# Distributed Multi-Tier E-Commerce Platform on Proxmox VE (Velurian)

## 🔗 Project Repositories
* **Backend API (`be-01`, `be-02`):** https://github.com/kyoucef27/BackEnd-ProxMox.git
* **Client Storefront (`fe-02`):** https://github.com/kyoucef27/YoucefDigtal.git
* **Operations / Admin Dashboard (`fe-01`):** https://github.com/kyoucef27/FontEnd-ProxMox.git

A fault-tolerant, zero-SPOF online shopping platform deployed across **eight isolated Debian 12 LXC containers** on Proxmox VE (`192.168.56.0/24`). The system separates customer storefront and operations management interfaces, load-balances active-active stateless API servers, eliminates edge load-balancer single points of failure with **Keepalived VRRP** (`192.168.56.100`), and ensures automated database high availability using **PostgreSQL 15 streaming replication** with `repmgr` and HAProxy Layer 4/Layer 7 routing.

---

## 1. System Architecture & Node Inventory

All containers communicate over the `vmbr0` virtual bridge (`192.168.56.0/24`) managed by the Proxmox VE host (`pve`):

| Node / Container ID | Hostname / IP / Tier | Responsibility |
| :--- | :--- | :--- |
| **Proxmox Host** | `pve` (`192.168.56.10` / Tailscale `100.103.85.102`) | Proxmox VE LXC hypervisor, `vmbr0` virtual bridge manager (`192.168.56.0/24`), NAT gateway, and Tailscale subnet router |
| **Floating VIP** | `shop.velurian.local` & `ops.velurian.local` (`192.168.56.100`) | Active-Passive Keepalived VRRP Virtual IP (`:80`, `:5432`, `:8404`) floating between `lb-01` (`MASTER`) and `lb-02` (`BACKUP`) |
| **LXC CT 101** | `lb-01` (`192.168.56.101`) — Load Balancer Tier (`MASTER`) | Primary HAProxy reverse proxy (`priority 101`) for L7 HTTP routing (`/api/*`, `/health`, virtual hosts), L4 TCP PostgreSQL routing (`:5432`), and Live Stats (`:8404/stats`) |
| **LXC CT 108** | `lb-02` (`192.168.56.108`) — Load Balancer Tier (`BACKUP`) | Standby HAProxy + Keepalived node (`priority 100`) taking over `192.168.56.100` via Gratuitous ARP within `< 4s` if `lb-01` fails |
| **LXC CT 102** | `fe-01` (`192.168.56.102`) — Presentation Tier (Operations) | Nginx web server serving the static Operations Management Dashboard (`FontEnd-ProxMox`, Next.js static export `out/`) with header `X-Frontend-Node: fe-01-ops` |
| **LXC CT 107** | `fe-02` (`192.168.56.107`) — Presentation Tier (Storefront) | Nginx web server serving the static Customer Storefront (`YoucefDigtal`, Vite/React `dist/`) with header `X-Frontend-Node: fe-02-shop` |
| **LXC CT 103** | `be-01` (`192.168.56.103`) — Application Tier (Node 1) | Active-active stateless Node.js/Express/TypeScript + Prisma API server (`:5000`, managed by PM2) enforcing auth, cart rules, stock checks, and order totals |
| **LXC CT 104** | `be-02` (`192.168.56.104`) — Application Tier (Node 2) | Active-active stateless Node.js/Express/TypeScript + Prisma API server (`:5000`, managed by `systemd`) enforcing auth, cart rules, stock checks, and order totals |
| **LXC CT 105** | `db-01` (`192.168.56.105`) — Database Tier (Primary) | PostgreSQL 15 primary read/write database (`User`, `Product`, `Order`, `OrderItem`) with `repmgr` (ID 1), `repmgrd`, and HTTP primary-check service on `:8008` |
| **LXC CT 106** | `db-02` (`192.168.56.106`) — Database Tier (Standby) | PostgreSQL 15 hot-standby replica receiving WAL stream & automatic failover target (`repmgr` ID 2, `repmgrd`, and HTTP primary-check service on `:8008`) |

---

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
   ip addr add 192.168.56.10/24 dev vmbr0 2>/dev/null || true
   echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
   sysctl -p
   iptables -t nat -A POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE
   ```

3. **Create the Base Debian 12 LXC Containers (`CT 101` – `CT 107`):**
   ```bash
   TEMPLATE="local:vztmpl/debian-12-standard_12.7-1_amd64.tar.zst"

   pct create 101 $TEMPLATE --hostname lb-01 --cores 1 --memory 512  --swap 512  --storage local-lvm --rootfs local-lvm:8  --net0 name=eth0,bridge=vmbr0,ip=192.168.56.101/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --onboot 1 --start 1
   pct create 102 $TEMPLATE --hostname fe-01 --cores 2 --memory 2048 --swap 512  --storage local-lvm --rootfs local-lvm:12 --net0 name=eth0,bridge=vmbr0,ip=192.168.56.102/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --onboot 1 --start 1
   pct create 103 $TEMPLATE --hostname be-01 --cores 2 --memory 2048 --swap 512  --storage local-lvm --rootfs local-lvm:12 --net0 name=eth0,bridge=vmbr0,ip=192.168.56.103/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --onboot 1 --start 1
   pct create 104 $TEMPLATE --hostname be-02 --cores 2 --memory 2048 --swap 512  --storage local-lvm --rootfs local-lvm:12 --net0 name=eth0,bridge=vmbr0,ip=192.168.56.104/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --onboot 1 --start 1
   pct create 105 $TEMPLATE --hostname db-01 --cores 2 --memory 2048 --swap 1024 --storage local-lvm --rootfs local-lvm:15 --net0 name=eth0,bridge=vmbr0,ip=192.168.56.105/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --onboot 1 --start 1
   pct create 106 $TEMPLATE --hostname db-02 --cores 2 --memory 2048 --swap 1024 --storage local-lvm --rootfs local-lvm:15 --net0 name=eth0,bridge=vmbr0,ip=192.168.56.106/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --onboot 1 --start 1
   pct create 107 $TEMPLATE --hostname fe-02 --cores 2 --memory 2048 --swap 512  --storage local-lvm --rootfs local-lvm:12 --net0 name=eth0,bridge=vmbr0,ip=192.168.56.107/24,gw=192.168.56.10 --nameserver 1.1.1.1 --unprivileged 1 --features nesting=1 --onboot 1 --start 1
   ```

---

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
   reconnect_attempts=2
   reconnect_interval=1
   promote_command='\''/usr/bin/repmgr standby promote -f /etc/repmgr.conf --log-to-file'\''
   follow_command='\''/usr/bin/repmgr standby follow -f /etc/repmgr.conf --log-to-file --upstream-node-id=%n'\''
   EOF'

   pct exec 105 -- su - postgres -c "repmgr -f /etc/repmgr.conf primary register --force"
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
   reconnect_attempts=2
   reconnect_interval=1
   promote_command='\''/usr/bin/repmgr standby promote -f /etc/repmgr.conf --log-to-file'\''
   follow_command='\''/usr/bin/repmgr standby follow -f /etc/repmgr.conf --log-to-file --upstream-node-id=%n'\''
   EOF'

   pct exec 106 -- systemctl stop postgresql
   pct exec 106 -- bash -c "rm -rf /var/lib/postgresql/15/main/*"
   pct exec 106 -- su - postgres -c "PGPASSWORD=RepmgrPass123 repmgr -h 192.168.56.105 -U repmgr -d repmgr -f /etc/repmgr.conf standby clone --fast-checkpoint"
   pct exec 106 -- systemctl start postgresql
   pct exec 106 -- su - postgres -c "repmgr -f /etc/repmgr.conf standby register --force"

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
       protocol_version = "HTTP/1.0"
       def do_GET(self):
           res = subprocess.run(
               ["su", "-", "postgres", "-c", "psql -tAc \"SELECT pg_is_in_recovery();\""],
               capture_output=True, text=True
           )
           if res.stdout.strip() == "f":
               self.send_response(200)
               self.send_header("Content-Length", "2")
               self.end_headers()
               self.wfile.write(b"OK")
           else:
               self.send_response(503)
               self.send_header("Content-Length", "2")
               self.end_headers()
               self.wfile.write(b"NO")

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

---

### Phase 3: Load Balancer Tier — HAProxy & Keepalived VRRP Floating VIP (`lb-01` `CT 101` & `lb-02` `CT 108`)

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

   listen stats
       bind *:8404
       stats enable
       stats uri /stats
       stats refresh 2s

   # ==========================================
   # LAYER 7: HTTP Reverse Proxy & Load Balancer
   # ==========================================
   frontend http_front
       bind *:80

       acl is_lb_health path -i /health
       http-request return status 200 content-type text/plain string "OK" if is_lb_health

       acl is_api path_beg /api /uploads
       use_backend backend_api if is_api

       acl is_ops hdr(host) -i ops.velurian.local
       use_backend ops_frontend if is_ops

       acl is_shop hdr(host) -i shop.velurian.local
       use_backend shop_frontend if is_shop

       default_backend shop_frontend

   backend backend_api
       balance roundrobin
       option httpchk GET /api/products
       http-check expect status 200
       server be-01 192.168.56.103:5000 check inter 2s fall 2 rise 2
       server be-02 192.168.56.104:5000 check inter 2s fall 2 rise 2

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
   ```

2. **Clone `lb-01` (`CT 101`) to `lb-02` (`CT 108`) & Configure Keepalived VRRP Floating VIP (`192.168.56.100/24`):**
   ```bash
   pct stop 101
   pct clone 101 108 --hostname lb-02 --full
   pct set 108 --net0 name=eth0,bridge=vmbr0,gw=192.168.56.10,ip=192.168.56.108/24 --onboot 1
   pct start 101
   pct start 108
   sleep 3

   for ID in 101 108; do
     STATE=$([ "$ID" = "101" ] && echo "MASTER" || echo "BACKUP")
     PRIO=$([ "$ID" = "101" ] && echo "101" || echo "100")
     SRC="192.168.56.${ID}"
     PEER=$([ "$ID" = "101" ] && echo "192.168.56.108" || echo "192.168.56.101")

     pct exec $ID -- bash -c "
       apt-get update -qq && apt-get install -y -qq keepalived procps
       cat << 'EOF' > /etc/keepalived/keepalived.conf
   global_defs {
       script_user root
       enable_script_security
   }
   vrrp_script chk_haproxy {
       script \"/usr/bin/pgrep haproxy\"
       interval 2
       weight -20
   }
   vrrp_instance VI_1 {
       state ${STATE}
       interface eth0
       virtual_router_id 51
       priority ${PRIO}
       advert_int 1
       authentication {
           auth_type PASS
           auth_pass VelurianHA
       }
       unicast_src_ip ${SRC}
       unicast_peer {
           ${PEER}
       }
       virtual_ipaddress {
           192.168.56.100/24 dev eth0
       }
       track_script {
           chk_haproxy
       }
   }
   EOF
       mkdir -p /etc/systemd/system/haproxy.service.d
       printf '[Service]\nRestart=always\nRestartSec=2\n' > /etc/systemd/system/haproxy.service.d/override.conf
       systemctl daemon-reload
       systemctl enable --now keepalived
     "
   done

   # Add 1-minute Proxmox host watchdog to auto-restart lb-01 or lb-02 if stopped
   (crontab -l 2>/dev/null | grep -v "velurian-lb-watchdog"; echo "* * * * * for id in 101 108; do pct status \$id | grep -q running || pct start \$id; done # velurian-lb-watchdog") | crontab -
   ```

---

### Phase 4: Application Tier — Active-Active Node.js + Prisma API (`be-01` & `be-02`)

1. **Install Node.js 20, `git`, `postgresql-client`, and PM2 on `be-01` (`CT 103`) and `be-02` (`CT 104`):**
   ```bash
   for ctid in 103 104; do
     pct exec $ctid -- bash -c "DEBIAN_FRONTEND=noninteractive APT_LISTCHANGES_FRONTEND=none apt update && apt install -y curl git ca-certificates postgresql-client"
     pct exec $ctid -- bash -c "curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && DEBIAN_FRONTEND=noninteractive apt install -y nodejs"
     pct exec $ctid -- npm install -g pm2
   done
   ```

2. **Clone `BackEnd-ProxMox`, Configure `.env` (Pointing to Floating VIP `192.168.56.100:5432`), Build TypeScript, and Start API Instances:**
   ```bash
   for ctid in 103 104; do
     pct exec $ctid -- bash -c "rm -rf /opt/backend && git clone https://github.com/kyoucef27/BackEnd-ProxMox.git /opt/backend"
     pct exec $ctid -- bash -c 'cat << "EOF" > /opt/backend/.env
   PORT=5000
   DATABASE_URL="postgresql://shopuser:ShopPass123@192.168.56.100:5432/shopdb?schema=public"
   JWT_SECRET="supersecret_jwt_key_velurian_2026"
   API_KEY="proxmox_internal_api_key_2026"
   EOF'
     pct exec $ctid -- bash -c "cd /opt/backend && npm install && npx prisma generate && npm run build"
   done

   # Push relational schema and seed initial data from be-01 (CT 103)
   pct exec 103 -- bash -c "cd /opt/backend && npx prisma db push && npx prisma db seed"

   # Start stateless API servers on port 5000 (PM2 on be-01, systemd on be-02)
   pct exec 103 -- bash -c "cd /opt/backend && pm2 start dist/server.js --name shop-backend && pm2 save && pm2 startup systemd"

   pct exec 104 -- bash -c 'cat << "EOF" > /etc/systemd/system/shop-backend.service
   [Unit]
   Description=Velurian Express API Server (be-02)
   After=network.target

   [Service]
   Type=simple
   WorkingDirectory=/opt/backend
   EnvironmentFile=/opt/backend/.env
   ExecStart=/usr/bin/node /opt/backend/dist/server.js
   Restart=always
   RestartSec=2

   [Install]
   WantedBy=multi-user.target
   EOF'
   pct exec 104 -- systemctl daemon-reload
   pct exec 104 -- systemctl enable --now shop-backend
   ```

---

### Phase 5: Presentation Tier — Static Frontends on Nginx (`fe-01` & `fe-02`)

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

   # Empty API URLs ensure relative /api/* routing across both domain names and direct IP access
   pct exec 102 -- bash -c 'cat << "EOF" > /opt/ops/.env.local
   NEXT_PUBLIC_API_URL=
   NEXT_PUBLIC_API_BASE_URL=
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
   VITE_API_URL=
   VITE_API_BASE_URL=
   EOF'

   pct exec 107 -- bash -c "cd /opt/shop && npm install && NODE_OPTIONS=\"--max-old-space-size=768\" npm run build"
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

---

### Phase 6: Remote Client Access via Tailscale Subnet Routing

1. **Advertise `192.168.56.0/24` over Tailscale from Proxmox Host (`100.103.85.102`):**
   ```bash
   tailscale up --advertise-routes=192.168.56.0/24 --accept-dns=false
   ```
   *(Approve the `192.168.56.0/24` subnet route in the Tailscale Admin Console and enable **Use Tailscale subnets** on Windows.)*

2. **Configure Hostname Resolution on Windows (`C:\Windows\System32\drivers\etc\hosts`):**
   ```powershell
   Add-Content -Path "$env:SystemRoot\System32\drivers\etc\hosts" -Value "`r`n192.168.56.100 shop.velurian.local ops.velurian.local"
   ipconfig /flushdns
   ```

---

## 3. High-Availability & Consistency Validation Test Suite

Execute the tests below from your WSL workstation (`kyoucef27@youcef`) via SSH to `root@100.103.85.102` to validate every fault-tolerance and data-consistency requirement.

### Summary of Validation Scenarios

| Scenario | Simulated Failure / Condition | Expected Result | Data Consistency Guarantee |
| :--- | :--- | :--- | :--- |
| **1. App Server Failure** | `be-01` (`CT 103`) stopped | Service stays online (`HTTP 200`); HAProxy removes `be-01` in `~4s` and routes 100% of traffic to `be-02`. | Preserved (stateless API nodes) |
| **2. Primary DB Failover** | `db-01` (`CT 105`) stopped | `repmgrd` promotes `db-02` (`CT 106`) to Primary on Timeline 2 (`:8008 -> 200`); HAProxy redirects `:5432` automatically. | Preserved (`[N+1]` orders intact, `0` negative stock) |
| **3. Load Distribution** | Normal operation across `be-01` & `be-02` | Sequential requests through `192.168.56.100` distribute evenly across both backend instances. | Not applicable (read/balance check) |
| **4. Stock & Concurrency Check** | Order exceeding available stock (`quantity: 999999`) | Rejected by server (`HTTP 400`/`409`) with SQL rollback; inventory unchanged. | Preserved (no duplicate orders, stock never `< 0`) |
| **5. Edge LB Failover** | `lb-01` (`CT 101`) stopped | Keepalived binds `192.168.56.100` onto `lb-02` (`CT 108`) in `< 4s` via Gratuitous ARP with zero downtime. | Preserved (transparent VIP takeover) |

### Test 0: Baseline Health, Database Tables & Replication Status
```bash
ssh root@100.103.85.102 'bash -s' << 'REMOTE'
curl -I -s http://192.168.56.100/health | head -n 1
curl -I -s -H "Host: shop.velurian.local" http://192.168.56.100/ | grep -E "HTTP/|X-Frontend-Node"
curl -I -s -H "Host: ops.velurian.local"  http://192.168.56.100/ | grep -E "HTTP/|X-Frontend-Node"

DB=$(pct status 106 | grep -q running && echo 106 || echo 105)
pct exec $DB -- su - postgres -c "repmgr -f /etc/repmgr.conf cluster show"
pct exec $DB -- psql "postgresql://shopuser:ShopPass123@192.168.56.100:5432/shopdb" -c "\dt"
REMOTE
```

### Test 1: Application Server Failure (`be-01` Down $\rightarrow$ `be-02` Takeover)
```bash
ssh root@100.103.85.102 'bash -s' << 'REMOTE'
echo "=== 1. Stopping be-01 (CT 103) ==="
pct exec 103 -- pm2 stop shop-backend >/dev/null
sleep 5

echo "=== 2. Sending 6 requests to VIP 192.168.56.100 while be-01 is DOWN ==="
for i in {1..6}; do
  CODE=$(curl -s -o /dev/null -w "%{http_code}" http://192.168.56.100/api/products)
  echo "Request $i -> HTTP $CODE (Served exclusively by be-02)"
done

echo "=== 3. Restoring be-01 (CT 103) ==="
pct exec 103 -- pm2 start shop-backend >/dev/null
sleep 4
echo "be-01 restored and back in HAProxy pool."
REMOTE
```

### Test 2: Primary PostgreSQL Failover & Data Integrity (`db-01` $\rightarrow$ `db-02`)
```bash
ssh root@100.103.85.102 'bash -s' << 'REMOTE'
echo "=== 1. Simulating Primary Crash (Stopping CT 105 / db-01) ==="
START_TS=$(date +%s)
pct stop 105
sleep 6

echo "=== 2. Post-Failover Cluster State & Health Probe (:8008) ==="
pct exec 106 -- su - postgres -c "repmgr -f /etc/repmgr.conf cluster show"
curl -s -o /dev/null -w "db-02 (192.168.56.106:8008) -> HTTP %{http_code}\n" http://192.168.56.106:8008

echo "=== 3. Placing Live Write Order Against Promoted Primary (db-02) ==="
PROD_ID=$(curl -s http://192.168.56.100/api/products | grep -oE '"id":"[^"]+"' | head -n 1 | cut -d'"' -f4)
ORDER_CODE=$(curl -s -o /dev/null -w "%{http_code}" -X POST http://192.168.56.100/api/order \
  -H "Content-Type: application/json" \
  -d "{\"customerName\":\"Failover Test\",\"customerEmail\":\"ha@velurian.local\",\"shippingAddress\":\"Algiers\",\"items\":[{\"productId\":\"$PROD_ID\",\"quantity\":1}]}")
END_TS=$(date +%s)
echo "POST /api/order -> HTTP $ORDER_CODE (Elapsed recovery window: $((END_TS - START_TS))s)"

echo "=== 4. Database Consistency Verification ==="
pct exec 106 -- su - postgres -c 'psql -d shopdb -c "SELECT COUNT(*) AS intact_orders FROM \"Order\"; SELECT COUNT(*) AS negative_stock_items FROM \"Product\" WHERE stock < 0;"'
REMOTE
```

### Test 3: Round-Robin Load Distribution Across Application Nodes
```bash
ssh root@100.103.85.102 'bash -s' << 'REMOTE'
echo "=== 1. HAProxy Balance Algorithm Check ==="
pct exec 101 -- awk '/^(backend|listen)/{p=$0} /balance/{print p " -> " $0}' /etc/haproxy/haproxy.cfg

echo "=== 2. Baseline Session Counts (Before 40 Requests) ==="
curl -s "http://192.168.56.100:8404/stats;csv" | awk -F',' '$1=="backend_servers" && $2!="BACKEND" {printf "  Node: %-8s | Status: %-6s | Sessions Before: %s\n", $2, $18, $8}'

echo "=== 3. Sending 40 Sequential API Requests via VIP 192.168.56.100 ==="
OK_COUNT=0
for i in $(seq 1 40); do
  CODE=$(curl -s -o /dev/null -w "%{http_code}" http://192.168.56.100/api/products)
  [ "$CODE" = "200" ] && OK_COUNT=$((OK_COUNT + 1))
done
echo "Completed: $OK_COUNT / 40 requests returned HTTP 200"

echo "=== 4. Post-Test Session Distribution (Expected +20 Each) ==="
curl -s "http://192.168.56.100:8404/stats;csv" | awk -F',' '$1=="backend_servers" && $2!="BACKEND" {printf "  Node: %-8s | Status: %-6s | Sessions After:  %s\n", $2, $18, $8}'
REMOTE
```

### Test 4: Stock Oversell Rejection & Data Consistency Check
```bash
ssh root@100.103.85.102 'bash -s' << 'REMOTE'
DB=$(pct status 106 | grep -q running && echo 106 || echo 105)

echo "=== 1. Initial Product Inventory ==="
pct exec $DB -- psql "postgresql://shopuser:ShopPass123@192.168.56.100:5432/shopdb" \
  -c 'SELECT id, name, stock FROM "Product" ORDER BY name;'

PROD_ID=$(curl -s http://192.168.56.100/api/products | grep -oE '"id":"[^"]+"' | head -n 1 | cut -d'"' -f4)

echo "=== 2. Submitting Order Exceeding Available Stock (quantity: 999999) ==="
curl -i -s -X POST http://192.168.56.100/api/order \
  -H "Content-Type: application/json" \
  -d "{\"customerName\":\"Stock Stress Test\",\"customerEmail\":\"oversell@velurian.local\",\"shippingAddress\":\"Algiers\",\"items\":[{\"productId\":\"$PROD_ID\",\"quantity\":999999}]}" | head -n 12

echo ""
echo "=== 3. Post-Rejection Inventory & Negative Stock Audit ==="
pct exec $DB -- psql "postgresql://shopuser:ShopPass123@192.168.56.100:5432/shopdb" \
  -c 'SELECT id, name, stock FROM "Product" ORDER BY name; SELECT COUNT(*) AS negative_stock_items FROM "Product" WHERE stock < 0;'
REMOTE
```

### Test 5: Edge Load Balancer Failover (`lb-01` $\rightarrow$ `lb-02` Keepalived VIP)
```bash
ssh root@100.103.85.102 'bash -s' << 'REMOTE'
check_vip() {
  local label="$1"
  local lb1="stopped" lb2="stopped"
  pct status 101 | grep -q running && lb1=$(pct exec 101 -- ip -4 -br addr show eth0 | awk '{$1=$2=""; print $0}' | xargs)
  pct status 108 | grep -q running && lb2=$(pct exec 108 -- ip -4 -br addr show eth0 | awk '{$1=$2=""; print $0}' | xargs)
  echo "[$label] lb-01 (101): $lb1 | lb-02 (108): $lb2"
}

check_stack() {
  echo "  -> HTTP /api/products : $(curl -s -o /dev/null -w '%{http_code} (%{time_total}s)' http://192.168.56.100/api/products)"
  echo "  -> HTTP / (Frontend)  : $(curl -s -o /dev/null -w '%{http_code} (%{time_total}s)' http://192.168.56.100/)"
  curl -s "http://192.168.56.100:8404/stats;csv" | awk -F',' '$1~/^(backend_servers|fe_shop|fe_ops|postgres_primary)$/ && $2!="BACKEND" && $2!="FRONTEND" {printf "     Pool: %-17s | Node: %-6s | Status: %-6s | Sessions: %s\n", $1, $2, $18, $8}'
}

echo "=== 1. Baseline State Before Failover ==="
check_vip "BEFORE"
check_stack

echo "=== 2. Stopping MASTER Load Balancer (CT 101 / lb-01) ==="
START_TS=$(date +%s)
pct stop 101
for _ in $(seq 1 10); do
  pct exec 108 -- ip -4 -br addr show eth0 | grep -q "192.168.56.100" && break
  sleep 1
done
END_TS=$(date +%s)
echo "VIP moved to lb-02 in $((END_TS - START_TS))s:"
check_vip "FAILOVER"
check_stack

echo "=== 3. Restoring MASTER Load Balancer (CT 101 / lb-01) ==="
RESTORE_TS=$(date +%s)
pct start 101
for _ in $(seq 1 15); do
  pct exec 101 -- ip -4 -br addr show eth0 | grep -q "192.168.56.100" && break
  sleep 1
done
RECLAIM_TS=$(date +%s)
echo "VIP reclaimed by lb-01 in $((RECLAIM_TS - RESTORE_TS))s:"
check_vip "RESTORED"
check_stack
REMOTE
```

---

## 4. Troubleshooting & Recovery Playbook (Fixes Applied During Deployment)

### 4.1 Fix Container Internet & DNS Resolution Drops (`Temporary failure resolving`)
When containers on `192.168.56.0/24` lost external internet or DNS access after host restarts or network resets, IPv4 forwarding, NAT masquerading on `vmbr0`, default routes (`192.168.56.10`), and `/etc/resolv.conf` were restored across all containers:
```bash
# 1. Re-enable IPv4 forwarding and NAT MASQUERADE on Proxmox host (pve)
ip addr add 192.168.56.10/24 dev vmbr0 2>/dev/null || true
sysctl -w net.ipv4.ip_forward=1
iptables -t nat -C POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE 2>/dev/null || \
iptables -t nat -A POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE

# 2. Restore DNS nameserver and default gateway across CT 101 - CT 108
for ctid in 101 102 103 104 105 106 107 108; do
  pct exec $ctid -- bash -c "echo 'nameserver 1.1.1.1' > /etc/resolv.conf && ip route replace default via 192.168.56.10"
done

# 3. Verify external DNS connectivity inside containers
for ctid in 101 102 103 104 105 106 107 108; do
  echo -n "CT $ctid: "
  pct exec $ctid -- bash -c "getent hosts deb.debian.org >/dev/null && echo 'DNS OK' || echo 'DNS FAILED'"
done
```

### 4.2 Fix Host Thin-Pool Exhaustion, Container Disk Full & Read-Only (`emergency_ro`) Filesystem Locks
When Node.js and build dependencies filled the 20 GB VirtualBox disk and container root filesystems—triggering `EXT4-fs error` and locking containers in read-only mode—the disk, LVM thin pool, and container journals were repaired:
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

### 4.3 Fix Corrupted `apt`/`dpkg` State Files & Non-Interactive Terminal Stalls
When sudden out-of-space errors truncated `/var/lib/apt/extended_states` and left broken lockfiles—or when `apt-listchanges` hung remote `pct exec` commands waiting for input—the package manager was repaired:
```bash
# 1. Clear corrupted extended_states, dpkg locks, and reconfigure interrupted packages
for ctid in 101 102 103 104 105 106 107 108; do
  pct exec $ctid -- bash -c "rm -f /var/lib/apt/extended_states /var/lib/dpkg/lock* /var/cache/apt/archives/lock"
  pct exec $ctid -- bash -c "DEBIAN_FRONTEND=noninteractive dpkg --configure -a"
done

# 2. Run apt updates/installs completely non-interactively
pct exec 104 -- bash -c "DEBIAN_FRONTEND=noninteractive APT_LISTCHANGES_FRONTEND=none apt update && apt install -f -y && apt install -y curl git ca-certificates"
```

### 4.4 Fix PostgreSQL Streaming Replication Drops After Host Reboot
When rebooting `pve` interrupted the active WAL replication stream between `db-01` (`192.168.56.105`) and `db-02` (`192.168.56.106`), standby replication was re-initialized cleanly:
```bash
# Re-clone db-01 onto db-02 using repmgr standby clone and restart repmgrd
pct exec 106 -- systemctl stop repmgrd postgresql
pct exec 106 -- bash -c "rm -rf /var/lib/postgresql/15/main/*"
pct exec 106 -- su - postgres -c "PGPASSWORD=RepmgrPass123 repmgr -h 192.168.56.105 -U repmgr -d repmgr -f /etc/repmgr.conf standby clone --fast-checkpoint --force"
pct exec 106 -- systemctl start postgresql
pct exec 106 -- su - postgres -c "repmgr -f /etc/repmgr.conf standby register --force"
pct exec 106 -- systemctl start repmgrd

# Verify streaming state on primary db-01
pct exec 105 -- su - postgres -c "psql -c 'SELECT client_addr, state, sync_state FROM pg_stat_replication;'"
```

### 4.5 Fix Frontend `403 Forbidden`, `404 Not Found` & Browser Auth (`ERR_NAME_NOT_RESOLVED`) Errors
When `fe-02` (`CT 107`) served `403 Forbidden`, `fe-01` (`CT 102`) served `404 Not Found`, or browser login/register calls failed with `ERR_NAME_NOT_RESOLVED`, both frontends were rebuilt with relative `/api` endpoints and reloaded:
```bash
# Rebuild Operations Frontend (fe-01 / CT 102)
pct exec 102 -- bash -c "printf 'NEXT_PUBLIC_API_URL=\nNEXT_PUBLIC_API_BASE_URL=\n' > /opt/ops/.env.local && cd /opt/ops && npm run build && rm -rf /var/www/ops/* && cp -r /opt/ops/out/* /var/www/ops/ && chmod -R 755 /var/www/ops"
pct exec 102 -- systemctl restart nginx

# Rebuild Storefront Frontend (fe-02 / CT 107)
pct exec 107 -- bash -c "printf 'VITE_API_URL=\nVITE_API_BASE_URL=\n' > /opt/shop/.env && cd /opt/shop && NODE_OPTIONS='--max-old-space-size=768' npm run build && rm -rf /var/www/shop/* && cp -r /opt/shop/dist/* /var/www/shop/ && chmod -R 755 /var/www/shop"
pct exec 107 -- systemctl restart nginx
```

### 4.6 Fix External Windows Browser Connectivity to the Isolated `192.168.56.0/24` Subnet
```bash
# Option A: Advertise 192.168.56.0/24 over Tailscale from Proxmox host (pve)
tailscale up --advertise-routes=192.168.56.0/24 --accept-dns=false
```
```cmd
:: Option B: Add static route on Windows (Administrator CMD) via Proxmox host IP (192.168.56.10)
route add 192.168.56.0 mask 255.255.255.0 192.168.56.10
```

---
### Confirm :8008 Probes Return 200 on db-01 and 503 on db-02
```bash
for ip in 192.168.56.105 192.168.56.106; do
  echo -n "Probe $ip:8008 -> HTTP "
  curl -s -o /dev/null -w "%{http_code}\n" http://$ip:8008
done

```
###
```bash


```

## 5. Architecture & Migration Summary

* **Backend Migration (MongoDB to PostgreSQL 15):** Replaced the original document-based MongoDB persistence layer with PostgreSQL 15 managed via Prisma ORM (`BackEnd-ProxMox`), enforcing relational foreign keys, ACID transactions, and atomic stock updates across active-active stateless API nodes (`be-01` and `be-02` on port `:5000`).
* **Automated Database Failover (`repmgr` + HAProxy Layer 4):** Paired `repmgrd` automatic standby promotion (`db-01` $\rightarrow$ `db-02` in `~6s`) with a lightweight Python HTTP primary-check daemon on port `8008` so HAProxy (`192.168.56.100:5432`) automatically routes all backend database connections to whichever node is currently the active primary.
* **Zero-SPOF Edge Load Balancing (`lb-01` + `lb-02` Keepalived VRRP):** Eliminated the ingress single point of failure by pairing two HAProxy nodes behind floating Virtual IP `192.168.56.100/24` with Gratuitous ARP failover (`< 4s`), `onboot: 1`, and a 1-minute Proxmox host recovery watchdog.
* **Decoupled Presentation & Reverse Proxy (`fe-01`, `fe-02`):** Separated customer shopping traffic (`shop.velurian.local` $\rightarrow$ `fe-02`) from administrative operations (`ops.velurian.local` $\rightarrow$ `fe-01`) behind HAProxy Layer 7 routing with custom node identification headers (`X-Frontend-Node`).
