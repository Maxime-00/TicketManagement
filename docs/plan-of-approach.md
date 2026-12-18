# Plan of Approach — Ticket Management System (Zammad + Authentik)

## 1. Project Goal
Design, deploy, and document a containerized ticketing management system built on **Zammad**, integrated with **Authentik** as a centralized Identity Provider (IdP) for Single Sign-On (SSO) and user/group management.

## 2. Target Architecture
- **Zammad** (`ghcr.io/zammad/zammad`): Ticketing platform split into microservices (`zammad-init`, `zammad-railsserver`, `zammad-scheduler`, `zammad-websocket`, `zammad-nginx`) backed by dedicated **PostgreSQL**, **Redis**, **Memcached**, and **Elasticsearch** containers.
- **Authentik** (`ghcr.io/goauthentik/server`): Self-hosted Identity Provider (`authentik-server` + `authentik-worker`) backed by its own dedicated **PostgreSQL** container.
- **Network Segmentation**:
  - `zammad-internal`: Isolates Zammad's database, cache, and search engine.
  - `authentik-internal`: Isolates Authentik's database and worker.
  - `sso-network`: Shared bridge connecting `zammad-railsserver`, `zammad-nginx`, and `authentik-server` (and a future reverse proxy) for OIDC communication.

---

## 3. Phased Execution Plan

### Phase 1: Environment & Infrastructure Preparation
1. Verify host prerequisites:
   - Docker Engine & Docker Compose v2 installed.
   - Minimum 4–6 GB RAM allocated to Docker (Elasticsearch + Zammad + Authentik).
   - Set `vm.max_map_count=262144` on the Linux/WSL2 host for Elasticsearch.
2. Copy `.env.example` to `.env` and populate strong, randomly generated secrets (`ZAMMAD_PG_PASS`, `AUTHENTIK_PG_PASS`, `AUTHENTIK_SECRET_KEY`).
3. Validate `docker-compose.yml` syntax (`docker compose config`) before pulling or starting containers.

### Phase 2: Base Deployment & Health Verification
1. Start the Authentik stack and complete the initial admin setup at `http://localhost:9000/if/flow/initial-setup/` (`akadmin`).
2. Start the Zammad stack, confirm `zammad-init` completes successfully, and verify Elasticsearch indexing health.
3. Complete Zammad's initial setup wizard at `http://localhost:8080` and create a local break-glass administrator account.

### Phase 3: Authentik SSO Integration (OIDC)
1. **In Authentik**:
   - Create user groups (e.g., `zammad-admins`, `zammad-agents`, `zammad-customers`) and test users.
   - Create an **OAuth2/OpenID Connect Provider** for Zammad (Public client with PKCE, strict redirect URI `http(s)://<zammad-host>/auth/openid_connect/callback`).
   - Create an **Application** (`zammad`) linked to the provider.
2. **In Zammad**:
   - Navigate to **Admin → Security → Third-party Applications → OpenID Connect**.
   - Configure the Client ID and Authentik Issuer URL (`http(s)://<authentik-host>/application/o/zammad/`).
   - Test SSO login in an incognito window while keeping local admin login enabled as fallback.
3. *(Optional)* Export Authentik configuration as Blueprints into `config/authentik/blueprints/` for reproducible deployments.

### Phase 4: Ticketing Configuration & Workflows
1. Configure **Groups/Queues** (e.g., IT Support, Network, Hardware) and **Roles** (Admin, Agent, Customer).
2. Set up **Channels**:
   - Web portal & email integration (SMTP/IMAP or local test mail server such as Mailpit during development).
3. Define **SLAs**, **Triggers**, **Macros**, and **Overviews** for ticket triage and escalation.
4. Configure **Knowledge Base** categories (if in scope).

### Phase 5: Reverse Proxy, TLS & Hardening
1. Add a reverse proxy (Traefik, Nginx, or Caddy) under `config/reverse-proxy/` attached to `sso-network`.
2. Configure HTTPS/TLS certificates (self-signed/internal CA for lab, or Let's Encrypt for production) and update `NGINX_SERVER_NAME`, `NGINX_SERVER_SCHEME`, and OIDC redirect URIs to HTTPS.
3. Remove direct host port exposure on internal services if routed exclusively through the reverse proxy.
4. Enforce MFA/2FA policies in Authentik.

### Phase 6: Backup, Testing & Documentation
1. Create backup and restore scripts in `scripts/` for both PostgreSQL databases and Zammad storage volumes (outputting to `backups/`).
2. Execute end-to-end test scenarios:
   - Customer login via Authentik SSO → ticket creation → agent assignment → reply/resolution → closure.
   - Full-text search verification via Elasticsearch.
   - Container restart & data persistence verification.
3. Finalize documentation (`README.md`, architecture diagram, troubleshooting notes, and handover guide).

---

## 4. Risks & Mitigations
| Risk | Mitigation |
| :--- | :--- |
| Elasticsearch fails to start due to low `vm.max_map_count` or memory | Set `vm.max_map_count=262144` on host and tune `ELASTICSEARCH_JAVA_OPTS` (e.g., `-Xms1g -Xmx1g`). |
| Admin lockout after enabling SSO | Keep local Zammad login enabled until OIDC is fully tested in an incognito session. |
| Secrets accidentally committed to Git | `.env` and `config/authentik/certs/*` are excluded in `.gitignore`; only `.env.example` is tracked. |
| Port conflicts on host (`8080`, `9000`, `9443`) | All published ports are configurable via `.env`. |
