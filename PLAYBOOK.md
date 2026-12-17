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
                                               openbao (key store, no port outside Docker; Part H)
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
| Version running | `v0.2.1` (17 Dec 2026: licenses list only ADPI's four systems, PLM, ERP, SCM, PIM; v0.2.0 on 16 Dec added RBAC and OpenBao) | latest release |
| OpenBao unseal | 1 share, threshold 1 | 3 shares, threshold 2 (named holders) |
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
- Part H moves both into OpenBao (CMS ADR-008).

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

## Part H. Keys into OpenBao (Part 6.2, CMS ADR-008)

Moves the license signing key and the feed root key out of `keys/` into OpenBao, a key store on this server. After
this, the keys never leave OpenBao: the API only asks it to sign, wrap or unwrap. Same steps as `CMS-be/docs/OPENBAO.md`
(try them on the laptop first), with 3 shares and any 2 unseal (threat model T-54).

Run one command at a time from `/opt/vnx-cms`. Nothing here is ever pasted into chat, tickets or email.

**Dev server: done on 16 Dec 2026** (CMS v0.2.0, fresh database, 1 unseal share). It took the fresh-server path below.

**Fresh server (no customers or licenses yet): shorter path**

| Step | Change from the steps below |
|---|---|
| H2 | Write the whole compose file with `openbao`, `KEY_BACKEND: openbao` fixed, and no `LICENSE_SIGNING_KEY_FILE` or `FEED_ROOT_KEY_FILE` lines |
| H6 | Also create the signing key inside OpenBao: `bao write -f transit/keys/license-signing type=ed25519`. It is born non-exportable and never touches the disk |
| H8 | Skip: nothing to import or re-wrap |
| H11 | Delete the key files at once. Nothing depends on them |
| After | The fingerprint is new. Put the new public key into the ADPI build (`ADPI-be/app/modules/license/vividnexus_public_key.pem`) |

Lessons from the dev run:
- `operator init` and `bao login` print secrets. Never copy that output anywhere.
- Never `cat .env`. If a secret is shown, make a new one before the database starts (`sed` with `openssl rand`).
- The server's ECR login lasts 12 hours. A `403 Forbidden` on `docker compose up` means: run the Part E login again.
- Run `bao auth enable approle` before writing `auth/approle/role/cms-api`, or the write fails with 404.

**Before you start**

| Check | Why |
|---|---|
| The running `CMS_VERSION` includes OpenBao support (CMS-be with `app/tools/move_keys_to_openbao.py`); if not, Part C and Update first | Older images cannot talk to OpenBao |
| The 3 share holders are named and online, each with a password manager | `operator init` shows the shares once only |
| A database backup exists (Not done yet, below) | Step H8 rewrites every customer's feed key |

**H1. OpenBao files.** Same as `CMS-be/docker/openbao/`.

```bash
sudo mkdir -p /opt/vnx-cms/openbao
sudo tee /opt/vnx-cms/openbao/config.hcl >/dev/null <<'EOF'
ui            = false
disable_mlock = true
api_addr      = "http://openbao:8200"
cluster_addr  = "http://openbao:8201"

storage "raft" {
  path    = "/openbao/file"
  node_id = "vnx-cms-openbao-1"
}

audit "file" "file" {
  options {
    file_path = "/openbao/logs/audit.log"
  }
}

listener "tcp" {
  address     = "0.0.0.0:8200"
  tls_disable = true
}
EOF
sudo tee /opt/vnx-cms/openbao/cms-api-policy.hcl >/dev/null <<'EOF'
path "transit/sign/license-signing" { capabilities = ["update"] }
path "transit/keys/license-signing" { capabilities = ["read"] }
path "transit/encrypt/feed-root"    { capabilities = ["update"] }
path "transit/decrypt/feed-root"    { capabilities = ["update"] }
EOF
```

Why plain HTTP: OpenBao has no published port, so only containers on this server's Docker network reach it.

**H2. Add OpenBao to `docker-compose.yml`.** Open it with `sudo nano /opt/vnx-cms/docker-compose.yml`.

Add this service above `volumes:`:

```yaml
  openbao:
    image: openbao/openbao:2.7.2
    container_name: vnx-cms-openbao
    command: ["server"]
    environment:
      BAO_ADDR: http://127.0.0.1:8200
    volumes:
      - ./openbao/config.hcl:/openbao/config/config.hcl:ro
      - ./openbao/cms-api-policy.hcl:/openbao/policies/cms-api.hcl:ro
      - openbao-data:/openbao/file
      - openbao-logs:/openbao/logs
    restart: unless-stopped
```

Add these lines under `api:` > `environment:`. They stay unused until H10, because `CMS_KEY_BACKEND` defaults to `file`:

```yaml
      KEY_BACKEND: ${CMS_KEY_BACKEND:-file}
      OPENBAO_ADDR: http://openbao:8200
      OPENBAO_ROLE_ID: ${CMS_OPENBAO_ROLE_ID:-}
      OPENBAO_SECRET_ID_FILE: /run/keys/openbao_secret_id
```

Add these two lines under the last `volumes:`, next to `cms-pgdata:`:

```yaml
  openbao-data:
  openbao-logs:
```

Then check the file:

```bash
sudo docker compose config --quiet && echo "compose OK"
```

**H3. Start OpenBao**

```bash
sudo docker compose up -d openbao
sudo docker exec vnx-cms-openbao bao status       # Initialized false, Sealed true (exit code 2 = sealed)
```

**H4. Initialise: 3 shares, any 2 unseal (once)**

```bash
sudo docker exec vnx-cms-openbao bao operator init -key-shares=3 -key-threshold=2
```

It prints `Unseal Key 1` to `3` and the `Initial Root Token` once and never again.
- Each holder saves their own key in their password manager. Never save the keys on the server or in the repo.
- The root token is used in H6 to H9, then revoked.

**H5. Unseal.** Two holders run this, one after the other, each pasting their own key. The key is not shown.

```bash
sudo docker exec -it vnx-cms-openbao bao operator unseal
```

After the second key: `Sealed false`.

**H6. Configure (once).** Sign in with the root token, pasted when asked:

```bash
sudo docker exec -it vnx-cms-openbao bao login
```

Then run these one at a time:

```bash
sudo docker exec vnx-cms-openbao bao audit list                     # file/ : every request is logged
sudo docker exec vnx-cms-openbao bao secrets enable transit
sudo docker exec vnx-cms-openbao bao write -f transit/keys/feed-root type=aes256-gcm96 derived=true
sudo docker exec vnx-cms-openbao bao policy write cms-api /openbao/policies/cms-api.hcl
sudo docker exec vnx-cms-openbao bao auth enable approle
sudo docker exec vnx-cms-openbao bao write auth/approle/role/cms-api token_policies=cms-api token_ttl=1h token_max_ttl=4h secret_id_ttl=0
```

**H7. The API's credentials, written straight to their places (never shown)**

The `role_id` goes into `.env`:

```bash
echo "CMS_OPENBAO_ROLE_ID=$(sudo docker exec vnx-cms-openbao bao read -field=role_id auth/approle/role/cms-api/role-id)" | sudo tee -a /opt/vnx-cms/.env >/dev/null
```

The `secret_id` goes into `keys/`, readable by the API (uid 10001) only:

```bash
sudo docker exec vnx-cms-openbao bao write -f -field=secret_id auth/approle/role/cms-api/secret-id | sudo tee /opt/vnx-cms/keys/openbao_secret_id >/dev/null
sudo chown 10001:10001 /opt/vnx-cms/keys/openbao_secret_id && sudo chmod 400 /opt/vnx-cms/keys/openbao_secret_id
sudo docker compose up -d api                      # picks up the new .env value; still KEY_BACKEND=file
```

**H8. Move the keys in.** The import asks for the root token:

```bash
sudo docker compose run --rm api python -m app.tools.move_keys_to_openbao import-signing-key --key-file /run/keys/license_signing_key.pem
```

The fingerprint it prints must equal the one on the CMS Licenses page.

Re-wrap the feed keys, first as a dry run (nothing changes):

```bash
sudo docker compose run --rm api python -m app.tools.move_keys_to_openbao rewrap --root-key-file /run/keys/feed_root_key
```

Then for real:

```bash
sudo docker compose run --rm api python -m app.tools.move_keys_to_openbao rewrap --root-key-file /run/keys/feed_root_key --apply
```

It is all or nothing: on any error no row changes. A second run reports `moved 0`.

**H9. Revoke the root token**

```bash
sudo docker exec vnx-cms-openbao bao token revoke -self
```

If a root token is ever needed again, `bao operator generate-root` makes one with 2 shares.

**H10. Switch the API to OpenBao**

```bash
echo "CMS_KEY_BACKEND=openbao" | sudo tee -a /opt/vnx-cms/.env >/dev/null
sudo docker compose up -d api
sudo docker compose logs api --tail 15             # "Application startup complete", no error
```

Check in the CMS:
- the Licenses page shows the same fingerprint
- a test license issues
- a stored feed opens with a reason

**H11. Remove the key files.** Only after a backup of the `openbao-data` volume exists and both checks in H10 passed.
Until then, keep the files: setting `CMS_KEY_BACKEND=file` brings the API back to them.

```bash
sudo rm /opt/vnx-cms/keys/license_signing_key.pem /opt/vnx-cms/keys/feed_root_key
```

**After every server or Docker restart** OpenBao is sealed. Two holders run H5. Until then, issuing licenses, check-ins
and opening feeds answer 503; sign-in and the rest of the CMS work.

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
| OpenBao state | `sudo docker exec vnx-cms-openbao bao status` (`Sealed true` after every restart: Part H5) |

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
| Rotate the dev unseal key (`bao operator rotate-keys`): it was shown during setup | A shown secret counts as leaked |
| Back up the `openbao-data` volume with the database backup | Losing it and the shares loses both keys |

## Client production: what changes

- t3.medium or larger; a separate encrypted EBS volume for the database.
- The client's domain (DNS A record to the Elastic IP) and their email for Certbot.
- Point-in-time recovery (pgBackRest or WAL-G) and a second-region backup copy.
- Custom VPC with private subnets only if the client's compliance asks for it.

## Teardown

Disable termination protection, terminate the server, release the Elastic IP (billed while unattached), empty and
delete the bucket, delete the ECR repositories, the role, the policy, the security group and the budget.
