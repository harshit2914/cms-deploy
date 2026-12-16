# Playbook: VividNexus Cloud CMS on AWS (manual)

How the CMS was put on AWS by hand, step by step, so the same can be done on the MoonDive or client account. Every
command was run as written here on the dev server. Replace the values in angle brackets.

## What runs where

```
Browser (VividNexus staff)        ADPI (customer's office)
        │  HTTPS 443                     │  check-in, feeds (HTTPS, outbound from the customer)
        └──────────────┬─────────────────┘
                       ▼
            EC2 server (Ubuntu)
            Nginx on the host + Certbot (HTTPS)
               ├─ /api/  → 127.0.0.1:8100  → cms-api  (container)
               └─ other  → 127.0.0.1:3100  → cms-web  (container)
                                               cms-db (Postgres container, no port outside Docker)
            /opt/vnx-cms: .env, keys/, postgres-init/, docker-compose.yml
        Images from ECR · backups to S3 · login by SSM (no SSH)
```

Follows ADR-001: AWS for plain compute and storage only, PostgreSQL self-hosted, no RDS, no load balancer. Same
layout as the team's other servers: Nginx on the host, containers bound to 127.0.0.1.

## Values

| Name | Dev (done) | Client production |
|---|---|---|
| Region | ap-south-1 (Mumbai) | client's choice |
| Server | `vnx-cms-dev`, t3.small | `vnx-cms-prod`, t3.medium or larger |
| Security group | `vnx-cms-sg` | same |
| IAM role | `vnx-cms-ec2-role` | same |
| S3 bucket | `vnx-cms-dev-backups` | `vnx-cms-prod-backups-<suffix>` |
| ECR | `vnx-cms/cms-api`, `vnx-cms/cms-web` | same |
| Address `<host>` | `cms-<ip-with-dashes>.sslip.io` | `cms.<client domain>` |
| `<account-id>` | the AWS account number | the client's |

## Part A. AWS console

| # | Step | Settings | Why |
|---|---|---|---|
| A1 | Region | top right | Everything in one region |
| A2 | Budget | Billing > Budgets > Monthly cost budget, email; verify the email | Catch a cost mistake early |
| A3 | Default VPC | VPC > Your VPCs shows "Default VPC: Yes" | One public server needs no custom network |
| A4 | S3 bucket | Block all public access ON, versioning ON, SSE-S3 | Backups off the server, private, recoverable |
| A5 | Lifecycle rule | prefix `backups/`: expire current 30 days, delete noncurrent 7, incomplete uploads 7 | Old backups go on their own |
| A6 | IAM policy `vnx-cms-s3-access` | JSON below | Server can list, read, write this bucket; never delete |
| A7 | IAM role `vnx-cms-ec2-role` | trusted entity EC2; `vnx-cms-s3-access`, `AmazonSSMManagedInstanceCore`, `AmazonEC2ContainerRegistryReadOnly` | Server permissions without any stored password |
| A8 | Security group `vnx-cms-sg` | inbound HTTP 80 and HTTPS 443 from 0.0.0.0/0 only; no 22 | Only the website is reachable; login is by SSM |
| A9 | EC2 | Ubuntu 26.04 LTS x86, t3.small/medium, no key pair, `vnx-cms-sg`, public IP on, 30 GB gp3 encrypted (aws/ebs), role `vnx-cms-ec2-role`, termination protection on, credit Standard, metadata V2 only | The server |
| A10 | Elastic IP | allocate, associate with the server | Fixed address for DNS and ADPI |
| A11 | ECR | private repos `vnx-cms/cms-api`, `vnx-cms/cms-web`; tag immutable; AES-256; basic scan on push; lifecycle: keep 10 | Private home for our two images |
| A12 | Login check | EC2 > server > Connect > Session Manager | Proves the role works |

A6 policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:ListBucket"], "Resource": "arn:aws:s3:::<bucket>" },
    { "Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject"], "Resource": "arn:aws:s3:::<bucket>/*" }
  ]
}
```

## Part B. Server setup (Session Manager terminal)

```bash
# B1 Security updates
sudo apt-get update && sudo apt-get -y upgrade

# B2 Swap 2 GB: a memory spike slows the server instead of killing the database
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile \
  && echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# B3 Docker and Compose, started at boot
sudo apt-get install -y docker.io docker-compose-v2 && sudo systemctl enable --now docker

# B4 Docker log limit: 3 x 10 MB per container, so logs never fill the disk
echo '{"log-driver":"json-file","log-opts":{"max-size":"10m","max-file":"3"}}' | sudo tee /etc/docker/daemon.json \
  && sudo systemctl restart docker

# B5 AWS CLI (signed in by the server's role, no keys)
sudo snap install aws-cli --classic
aws sts get-caller-identity --query Arn --output text     # must show vnx-cms-ec2-role

# B6 Nginx and Certbot (Certbot's timer renews certificates on its own)
sudo apt-get install -y nginx certbot python3-certbot-nginx
```

## Part C. Images (laptop, Docker Desktop on)

```bash
aws sts get-caller-identity                                  # signed in to the right account
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <account-id>.dkr.ecr.<region>.amazonaws.com

# Backend (multi-stage Dockerfile in CMS-be)
docker build --platform linux/amd64 -t <account-id>.dkr.ecr.<region>.amazonaws.com/vnx-cms/cms-api:<version> CMS-be

# Frontend: the address is built in, so build per address
docker build --platform linux/amd64 -t <account-id>.dkr.ecr.<region>.amazonaws.com/vnx-cms/cms-web:<version> \
  --build-arg NEXT_PUBLIC_API_BASE_URL=/api/v1 --build-arg NEXT_PUBLIC_SITE_URL=https://<host> CMS-fe

docker push <account-id>.dkr.ecr.<region>.amazonaws.com/vnx-cms/cms-api:<version>
docker push <account-id>.dkr.ecr.<region>.amazonaws.com/vnx-cms/cms-web:<version>
```

Tags are immutable: every release takes a new version (v0.1.0, v0.1.1, ...). `.env` and dev keys never enter an image
(`.dockerignore`).

## Part D. CMS files on the server (`/opt/vnx-cms`)

`/opt` is the standard place for added applications.

**D1. Folder**

```bash
sudo mkdir -p /opt/vnx-cms && cd /opt/vnx-cms
```

**D2. `.env`: settings and secrets, made on the server, readable by root only**

```bash
sudo bash -c 'umask 077; cat > /opt/vnx-cms/.env' <<EOF
CMS_HOST=<host>
ECR_REGISTRY=<account-id>.dkr.ecr.<region>.amazonaws.com
CMS_VERSION=<version>
BACKUP_BUCKET=<bucket>
CMS_ADMIN_EMAIL=<first super admin email>
CMS_ADMIN_PASSWORD=$(openssl rand -hex 12)
CMS_OWNER_PASSWORD=$(openssl rand -hex 24)
CMS_APP_PASSWORD=$(openssl rand -hex 24)
CMS_JWT_SECRET=$(openssl rand -hex 48)
CMS_TOTP_ENCRYPTION_KEY=$(openssl rand -base64 32 | tr '+/' '-_')
EOF
sudo cut -d= -f1 /opt/vnx-cms/.env      # check names only
```

| Value | Purpose |
|---|---|
| `CMS_ADMIN_PASSWORD` | First Super Admin sign-in; changed at first sign-in |
| `CMS_OWNER_PASSWORD` | Database owner (`cms_owner`): migrations and admin work |
| `CMS_APP_PASSWORD` | Backend's database user (`cms_app`): data only, row-level security applies |
| `CMS_JWT_SECRET` | Signs sign-in tokens |
| `CMS_TOTP_ENCRYPTION_KEY` | Encrypts staff authenticator secrets |

**D3. Keys: license signing key and feed root key, readable only by the backend (uid 10001)**

```bash
sudo mkdir -p /opt/vnx-cms/keys && cd /opt/vnx-cms/keys
sudo openssl genpkey -algorithm ed25519 -out license_signing_key.pem
openssl rand -base64 32 | sudo tee feed_root_key >/dev/null
sudo chown -R 10001:10001 /opt/vnx-cms/keys && sudo chmod 700 /opt/vnx-cms/keys
sudo sh -c 'chmod 400 /opt/vnx-cms/keys/*' && sudo ls -ln /opt/vnx-cms/keys
```

- `license_signing_key.pem` signs every license; ADPI holds only its public half (shown on the CMS Licenses page).
  A new key needs a new public key in ADPI.
- `feed_root_key` wraps every customer's feed key; losing it makes stored feeds unreadable.
- Part 6.2 moves both into OpenBao (ADR-004, ADR-005).

**D4. Database users (`postgres-init/01-roles.sh`, same as `CMS-be/docker/postgres/init/01-roles.sh`)**

Postgres creates only the owner (`cms_owner`). This file, run once at the database's first start, creates `cms_app`,
the backend's user: data read and write only, no DDL, no RLS bypass. Needed because the CMS holds every customer in
one database and row-level security does not apply to the owner (CMS ADR-001, ADR-002).

```bash
sudo mkdir -p /opt/vnx-cms/postgres-init && sudo tee /opt/vnx-cms/postgres-init/01-roles.sh >/dev/null <<'EOF'
#!/bin/sh
set -eu
psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" \
  -v app_password="$CMS_APP_PASSWORD" -v owner="$POSTGRES_USER" <<'SQL'
CREATE ROLE cms_app LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOBYPASSRLS PASSWORD :'app_password';
REVOKE ALL ON SCHEMA public FROM PUBLIC;
GRANT USAGE ON SCHEMA public TO cms_app;
ALTER DEFAULT PRIVILEGES FOR ROLE :"owner" IN SCHEMA public GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO cms_app;
ALTER DEFAULT PRIVILEGES FOR ROLE :"owner" IN SCHEMA public GRANT USAGE, SELECT ON SEQUENCES TO cms_app;
SQL
EOF
```

**D5. `docker-compose.yml`**

```bash
sudo tee /opt/vnx-cms/docker-compose.yml >/dev/null <<'EOF'
name: vnx-cms

services:
  db:
    image: postgres:17-alpine
    container_name: vnx-cms-db
    environment:
      POSTGRES_USER: cms_owner
      POSTGRES_PASSWORD: ${CMS_OWNER_PASSWORD}
      POSTGRES_DB: cms
      CMS_APP_PASSWORD: ${CMS_APP_PASSWORD}
    volumes:
      - cms-pgdata:/var/lib/postgresql/data
      - ./postgres-init:/docker-entrypoint-initdb.d:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U cms_owner -d cms"]
      interval: 5s
      timeout: 5s
      retries: 10
    restart: unless-stopped

  migrate:
    image: ${ECR_REGISTRY}/vnx-cms/cms-api:${CMS_VERSION}
    container_name: vnx-cms-migrate
    command: ["alembic", "upgrade", "head"]
    environment:
      MIGRATION_DATABASE_URL: postgresql+psycopg://cms_owner:${CMS_OWNER_PASSWORD}@db:5432/cms
    depends_on:
      db:
        condition: service_healthy

  api:
    image: ${ECR_REGISTRY}/vnx-cms/cms-api:${CMS_VERSION}
    container_name: vnx-cms-api
    command: ["uvicorn", "app.main:create_app", "--factory", "--host", "0.0.0.0", "--port", "8100", "--proxy-headers", "--forwarded-allow-ips", "*"]
    environment:
      DATABASE_URL: postgresql+psycopg://cms_app:${CMS_APP_PASSWORD}@db:5432/cms
      JWT_SECRET: ${CMS_JWT_SECRET}
      TOTP_ENCRYPTION_KEY: ${CMS_TOTP_ENCRYPTION_KEY}
      CORS_ORIGINS: https://${CMS_HOST}
      ADMIN_EMAIL: ${CMS_ADMIN_EMAIL}
      ADMIN_PASSWORD: ${CMS_ADMIN_PASSWORD}
      ADMIN_NAME: Super Admin
      LICENSE_SIGNING_KEY_FILE: /run/keys/license_signing_key.pem
      FEED_ROOT_KEY_FILE: /run/keys/feed_root_key
      AUTH_COOKIE_SECURE: "true"
      API_DOCS_ENABLED: "false"
    ports:
      - "127.0.0.1:8100:8100"
    volumes:
      - ./keys:/run/keys:ro
    depends_on:
      migrate:
        condition: service_completed_successfully
    restart: unless-stopped

  web:
    image: ${ECR_REGISTRY}/vnx-cms/cms-web:${CMS_VERSION}
    container_name: vnx-cms-web
    ports:
      - "127.0.0.1:3100:3100"
    depends_on:
      - api
    restart: unless-stopped

volumes:
  cms-pgdata:
EOF
cd /opt/vnx-cms && sudo docker compose config --quiet && echo "compose OK"
```

| Service | Role |
|---|---|
| `db` | PostgreSQL; data in the `cms-pgdata` volume; no port outside Docker |
| `migrate` | Creates or updates tables as `cms_owner`, then exits (Exited (0) is correct) |
| `api` | Backend as `cms_app`; keys read-only; 127.0.0.1:8100 |
| `web` | Screens; 127.0.0.1:3100 |

## Part E. Start

```bash
aws ecr get-login-password --region <region> | sudo docker login --username AWS --password-stdin <account-id>.dkr.ecr.<region>.amazonaws.com
cd /opt/vnx-cms && sudo docker compose up -d
sudo docker compose ps -a                        # db healthy, migrate Exited (0), api and web Up
curl -s http://127.0.0.1:8100/health; echo       # {"success":true,...,"status":"ok"}
sudo docker compose logs api --tail 15           # "Super Admin created", "Application startup complete"
```

The ECR login lasts 12 hours and is stored for root only (a credential helper can replace it in production).

## Part F. Nginx and HTTPS

```bash
sudo tee /etc/nginx/sites-available/vnx-cms >/dev/null <<'EOF'
server {
    listen 80;
    server_name <host>;
    server_tokens off;
    client_max_body_size 10m;          # feeds are capped at 8 MB by the API

    location /api/ {
        proxy_pass http://127.0.0.1:8100;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        proxy_pass http://127.0.0.1:3100;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF
sudo ln -sf /etc/nginx/sites-available/vnx-cms /etc/nginx/sites-enabled/vnx-cms && sudo nginx -t && sudo systemctl reload nginx

# Certificate; Certbot adds the 443 block and the HTTP-to-HTTPS redirect itself
sudo certbot --nginx -d <host> --redirect --agree-tos --no-eff-email -m <email for expiry notices>
```

`X-Forwarded-For` is overwritten with the visitor's address, never appended, so sign-in limits count real visitors.

## Part G. First sign-in

```bash
sudo grep CMS_ADMIN_PASSWORD /opt/vnx-cms/.env   # for yourself only; never paste it anywhere
```

Open `https://<host>/login`, sign in as `CMS_ADMIN_EMAIL`, set a new password and the authenticator (2FA). The
Licenses page shows the public key ADPI needs.

## Operations (from `/opt/vnx-cms`)

| Task | Command |
|---|---|
| Status | `sudo docker compose ps -a` |
| Logs | `sudo docker compose logs -f --tail 100 api` (or `web`, `db`) |
| Nginx logs | `sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log` |
| Restart one service | `sudo docker compose restart api` |
| Stop / start all | `sudo docker compose down` / `sudo docker compose up -d` (data stays in the volume) |
| Update | ECR login, set `CMS_VERSION=<new>` in `.env`, `sudo docker compose up -d` (migrate runs first) |
| Rollback | set the previous `CMS_VERSION`, `sudo docker compose up -d` (restore a backup if a migration changed the schema) |
| Database shell | `sudo docker exec -it vnx-cms-db psql -U cms_owner -d cms` |
| Certificate | `sudo certbot certificates` (renews on its own) |
| Disk and memory | `df -h /` and `free -h` |

## Security rules

- Never `cat` `.env` or `keys/`, and never paste their contents into chat, tickets or email. A secret that was shown
  counts as leaked: make a new one (easy before the database starts; after that, ask before rotating).
- Port 22 stays closed; use Session Manager.
- Only Nginx is public; `api` and `web` listen on 127.0.0.1, `db` has no published port.

## Not done yet (next)

| Step | Why |
|---|---|
| Copy `.env` and `keys/` to `s3://<bucket>/secrets/` (encrypted) | Without them a database backup cannot be used |
| Nightly `pg_dump` to `s3://<bucket>/backups/` (cron), alert on failure | Daily copy off the server |
| One restore test | Proves the backup works |
| Daily EBS snapshot (EC2 > Lifecycle Manager) | Whole server back in minutes |
| ADPI test: public key into ADPI, `CMS_URL=https://<host>/api/v1`, license, check-in, suspend | End-to-end over the internet |
| Part 6.2: keys into OpenBao | ADR-004, ADR-005 |

## Client production: what changes

- t3.medium or larger; a separate encrypted EBS volume for the database.
- The client's domain (DNS A record to the Elastic IP) and their email for Certbot.
- Point-in-time recovery (pgBackRest or WAL-G) and a second-region backup copy.
- Custom VPC with private subnets only if the client's compliance asks for it.

## Teardown

Disable termination protection, terminate the server, release the Elastic IP (billed while unattached), empty and
delete the bucket, delete the ECR repositories, the role, the policy, the security group and the budget.
