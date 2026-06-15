# 🎟️ TicketHive — Event Ticket Booking Platform

A production-grade, cloud-native event ticket booking system built with **Go microservices**, **React**, **RabbitMQ**, and deployed on **AWS EKS** with a full **CI/CD pipeline** (GitHub Actions + Jenkins) and complete **observability stack** (Prometheus, Grafana, Loki).

> **Portfolio project goal:** demonstrate end-to-end DevOps skills — system design, containerization, infrastructure as code, automated pipelines, Kubernetes operations, monitoring, and incident-ready alerting.

---

## 📋 Table of Contents

1. [Architecture Overview](#-architecture-overview)
2. [Tech Stack](#-tech-stack)
3. [Repository Structure](#-repository-structure)
4. [Prerequisites](#-prerequisites)
5. [Phase 1 — Local Development Environment](#phase-1--local-development-environment)
6. [Phase 2 — Building the Microservices](#phase-2--building-the-microservices)
7. [Phase 3 — RabbitMQ Event Topology](#phase-3--rabbitmq-event-topology)
8. [Phase 4 — React Frontend](#phase-4--react-frontend)
9. [Phase 5 — Dockerizing Everything](#phase-5--dockerizing-everything)
10. [Phase 6 — CI with GitHub Actions](#phase-6--ci-with-github-actions)
11. [Phase 7 — AWS Infrastructure with Terraform](#phase-7--aws-infrastructure-with-terraform)
12. [Phase 8 — Kubernetes Deployment with Helm](#phase-8--kubernetes-deployment-with-helm)
13. [Phase 9 — CD with Jenkins](#phase-9--cd-with-jenkins)
14. [Phase 10 — Monitoring & Observability](#phase-10--monitoring--observability)
15. [Phase 11 — Load Testing](#phase-11--load-testing)
16. [Cost Management](#-cost-management)
17. [Demo Walkthrough](#-demo-walkthrough)
18. [Roadmap](#-roadmap)

---

## 🏗 Architecture Overview

```
                         ┌──────────────┐
        Users ──────────▶│  CloudFront  │──────▶ S3 (React static build)
          │              └──────────────┘
          │  /api/*
          ▼
   ┌─────────────┐     ┌────────────────────────────────────────────────┐
   │  Route 53   │     │                Amazon EKS Cluster              │
   │  ALB + ACM  │────▶│  ┌──────────────┐                              │
   └─────────────┘     │  │ NGINX Ingress│                              │
                       │  └──────┬───────┘                              │
                       │         ▼                                      │
                       │  ┌──────────┐ ┌──────────┐ ┌──────────────┐    │
                       │  │   Auth   │ │ Catalog  │ │   Booking    │    │
                       │  └──────────┘ └──────────┘ └──────┬───────┘    │
                       │                                   │ publishes  │
                       │  ┌──────────┐ ┌────────────┐   ┌──▼────────┐   │
                       │  │ Payment  │◀│Notification│◀──│ RabbitMQ  │   │
                       │  └──────────┘ └────────────┘   └───────────┘   │
                       └──────────────────┬─────────────────────────────┘
                                          │
                          ┌───────────────┴───────────────┐
                          ▼                               ▼
                  ┌───────────────┐              ┌─────────────────┐
                  │RDS PostgreSQL │              │ElastiCache Redis│
                  │ (db / service)│              │ (seat locks)    │
                  └───────────────┘              └─────────────────┘
```

### The Booking Saga (choreography pattern)

```
User confirms seats
   │  POST /api/bookings
   ▼
Booking Service ── atomic Redis seat hold (SET NX EX 600) ── status: PENDING
   │  publishes booking.created
   ▼
RabbitMQ (topic exchange: tickethive.events)
   │
   ▼
Payment Service ── mock charge (idempotent by booking_id)
   │  publishes payment.succeeded | payment.failed
   ▼
RabbitMQ
   ├──▶ Booking Service ── CONFIRMED (persist seats) or release Redis hold
   └──▶ Notification Service ── email ticket / failure notice via SES
```

**Why this design wins interviews:**
- **No double booking** — Redis `SET NX` is atomic; two users can never hold the same seat.
- **Self-healing holds** — 10-minute TTL means abandoned carts release automatically.
- **Loose coupling** — Payment never calls Booking directly; services only share events.
- **Idempotent consumers** — RabbitMQ may redeliver; every consumer dedupes by message ID.
- **Dead-letter queue** — poison messages route to a DLQ that triggers a Grafana alert.

---

## 🧰 Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Backend | Go 1.22+ (chi router, pgx, amqp091-go) | 5 microservices |
| Frontend | React 18 + Vite + TailwindCSS | Seat selection UI |
| Database | PostgreSQL 16 (RDS) — one DB per service | Persistence |
| Cache / Locks | Redis 7 (ElastiCache or in-cluster) | Seat holds, caching |
| Message Broker | RabbitMQ 3.13 (topic exchange) | Async events / saga |
| Containers | Docker, multi-stage builds | Packaging |
| Orchestration | Kubernetes (Amazon EKS) + Helm | Deployment |
| CI | GitHub Actions | Lint, test, build, scan, push |
| CD | Jenkins (on EC2 or in-cluster) | Helm deploy, approval gates |
| Registry | Amazon ECR | Docker images |
| IaC | Terraform | VPC, EKS, RDS, ECR, S3, CloudFront |
| Monitoring | Prometheus, Grafana, Alertmanager | Metrics + alerts |
| Logging | Loki + Promtail | Centralized logs |
| Load testing | k6 | Concurrency / HPA demos |
| Security | Trivy (image scan), AWS Secrets Manager | Supply chain + secrets |

---

## 📁 Repository Structure

Monorepo layout (one repo keeps CI path-filtering simple and the portfolio easy to browse):

```
tickethive/
├── services/
│   ├── auth/                  # registration, login, JWT issuing
│   │   ├── cmd/server/main.go
│   │   ├── internal/          # handlers, repo, domain
│   │   ├── migrations/
│   │   ├── Dockerfile
│   │   └── go.mod
│   ├── catalog/               # events, venues, seat maps
│   ├── booking/               # seat holds, saga orchestration
│   ├── payment/               # mock payment provider
│   └── notification/          # email consumer (no HTTP API)
├── pkg/                       # shared Go libraries
│   ├── events/                # event types + RabbitMQ publisher/consumer
│   ├── auth/                  # JWT validation middleware
│   ├── logger/                # structured JSON logging (zerolog)
│   └── metrics/               # Prometheus helpers
├── frontend/                  # React + Vite app
├── deploy/
│   ├── helm/tickethive/       # umbrella Helm chart (one subchart per service)
│   ├── k8s-addons/            # ingress-nginx, kube-prometheus-stack values
│   └── compose/docker-compose.yml
├── infra/                     # Terraform
│   ├── modules/{vpc,eks,rds,ecr,frontend}/
│   ├── envs/{staging,production}/
│   └── backend.tf             # S3 remote state + DynamoDB lock
├── ci/
│   └── Jenkinsfile
├── .github/workflows/         # one CI workflow per service + frontend
├── load-tests/                # k6 scripts
└── docs/                      # architecture diagrams, ADRs
```

---

## ✅ Prerequisites

Install these locally before starting:

| Tool | Version | Install |
|---|---|---|
| Go | 1.22+ | https://go.dev/dl |
| Node.js | 20 LTS | https://nodejs.org |
| Docker + Compose | latest | https://docs.docker.com/get-docker |
| kubectl | 1.29+ | `brew install kubectl` / apt |
| Helm | 3.14+ | `brew install helm` |
| Terraform | 1.7+ | https://developer.hashicorp.com/terraform |
| AWS CLI v2 | latest | `aws configure` with an IAM user (programmatic access) |
| eksctl (optional) | latest | quick cluster experiments |
| k6 | latest | load testing |
| kind or minikube | latest | local Kubernetes before paying for EKS |

**AWS account setup (do once):**
1. Create an AWS account and enable MFA on the root user.
2. Create an IAM user `tickethive-admin` with `AdministratorAccess` (tighten later) and run `aws configure`.
3. Set a **billing alarm** at $20 and $50 — do this before creating any infrastructure.
4. Request SES sandbox access and verify a sender + recipient email for notifications.

---
## Phase 1 — Local Development Environment

> **Goal:** run PostgreSQL, Redis, and RabbitMQ locally so services can be developed without touching AWS.

### 1.1 Create the monorepo

```bash
mkdir tickethive && cd tickethive
git init
mkdir -p services/{auth,catalog,booking,payment,notification} \
         pkg/{events,auth,logger,metrics} \
         frontend deploy/{helm,compose,k8s-addons} \
         infra ci .github/workflows load-tests docs
```

### 1.2 Docker Compose for infrastructure

`deploy/compose/docker-compose.yml`:

```yaml
version: "3.9"
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: tickethive
      POSTGRES_PASSWORD: localdev
    ports: ["5432:5432"]
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init-dbs.sql:/docker-entrypoint-initdb.d/init.sql

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  rabbitmq:
    image: rabbitmq:3.13-management-alpine
    ports: ["5672:5672", "15672:15672"]   # 15672 = management UI
    environment:
      RABBITMQ_DEFAULT_USER: tickethive
      RABBITMQ_DEFAULT_PASS: localdev

volumes:
  pgdata:
```

`deploy/compose/init-dbs.sql` — one database per service (microservice data isolation on a single instance):

```sql
CREATE DATABASE auth_db;
CREATE DATABASE catalog_db;
CREATE DATABASE booking_db;
CREATE DATABASE payment_db;
```

Start it:

```bash
docker compose -f deploy/compose/docker-compose.yml up -d
# RabbitMQ UI: http://localhost:15672  (tickethive / localdev)
```

### 1.3 Go workspace

Use a Go workspace so services share `pkg/` cleanly:

```bash
go work init
cd pkg/events && go mod init github.com/<you>/tickethive/pkg/events && cd ../..
# repeat for pkg/auth, pkg/logger, pkg/metrics and each service, then:
go work use ./pkg/events ./pkg/auth ./pkg/logger ./pkg/metrics \
            ./services/auth ./services/catalog ./services/booking \
            ./services/payment ./services/notification
```

---

## Phase 2 — Building the Microservices

> **Goal:** five Go services, each owning its own database, communicating only via JWT-validated HTTP (sync) and RabbitMQ events (async).

Every service follows the same internal layout (clean-ish architecture, easy to explain):

```
services/<name>/
├── cmd/server/main.go        # wire config, db, rabbit, router; start server
├── internal/
│   ├── config/               # env vars via caarlos0/env
│   ├── handler/              # HTTP handlers (chi)
│   ├── service/              # business logic
│   ├── repository/           # pgx queries
│   └── consumer/             # RabbitMQ consumers (where applicable)
├── migrations/               # golang-migrate SQL files
└── Dockerfile
```

Standard libraries used across services: `go-chi/chi` (router), `jackc/pgx/v5` (Postgres), `redis/go-redis/v9`, `rabbitmq/amqp091-go`, `golang-jwt/jwt/v5`, `rs/zerolog`, `prometheus/client_golang`, `golang-migrate/migrate`.

Every service exposes:
- `GET /healthz` — liveness (always 200 if process is up)
- `GET /readyz`  — readiness (checks DB + RabbitMQ connections)
- `GET /metrics` — Prometheus metrics

### 2.1 Auth Service (port 8081)

| Endpoint | Description |
|---|---|
| `POST /api/auth/register` | Create user (bcrypt password hash) |
| `POST /api/auth/login` | Verify credentials, return access JWT (15 min, RS256) + refresh token |
| `POST /api/auth/refresh` | Rotate refresh token |
| `GET /api/auth/me` | Current user profile |
| `GET /api/auth/.well-known/jwks.json` | Public key set — other services validate JWTs **locally**, no network call |

Schema (`auth_db`):

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  full_name TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);
CREATE TABLE refresh_tokens (
  token_hash TEXT PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  expires_at TIMESTAMPTZ NOT NULL
);
```

**Design note:** RS256 (asymmetric) instead of HS256 means only Auth holds the private key; every other service verifies with the public JWKS. This is the standard zero-trust pattern and a great talking point.

### 2.2 Catalog Service (port 8082)

| Endpoint | Description |
|---|---|
| `GET /api/events` | List events (paginated, filter by date/venue/category) |
| `GET /api/events/{id}` | Event details |
| `GET /api/events/{id}/seats` | Seat map with live availability (merges DB state + Redis holds) |
| `POST /api/events` | Create event (admin role) |

Schema (`catalog_db`):

```sql
CREATE TABLE venues (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL, city TEXT NOT NULL, capacity INT NOT NULL
);
CREATE TABLE events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  venue_id UUID REFERENCES venues(id),
  title TEXT NOT NULL, category TEXT, starts_at TIMESTAMPTZ NOT NULL,
  base_price_cents INT NOT NULL, status TEXT DEFAULT 'on_sale'
);
CREATE TABLE seats (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_id UUID REFERENCES events(id),
  section TEXT, row_label TEXT, seat_number INT,
  price_cents INT NOT NULL,
  status TEXT DEFAULT 'available',          -- available | sold
  UNIQUE (event_id, section, row_label, seat_number)
);
```

Catalog **consumes** `booking.confirmed` to flip seats to `sold` — it never exposes a write API for seat status.

### 2.3 Booking Service (port 8083) — the core

| Endpoint | Description |
|---|---|
| `POST /api/bookings` | Hold seats + create PENDING booking + publish `booking.created` |
| `GET /api/bookings/{id}` | Booking status (frontend polls this during checkout) |
| `GET /api/bookings` | Current user's bookings |
| `DELETE /api/bookings/{id}` | Cancel a pending booking (releases holds) |

Schema (`booking_db`):

```sql
CREATE TABLE bookings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL,
  event_id UUID NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending',   -- pending | confirmed | failed | expired | cancelled
  total_cents INT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);
CREATE TABLE booking_seats (
  booking_id UUID REFERENCES bookings(id),
  seat_id UUID NOT NULL,
  price_cents INT NOT NULL,
  PRIMARY KEY (booking_id, seat_id)
);
CREATE TABLE processed_messages (              -- idempotency ledger
  message_id TEXT PRIMARY KEY,
  processed_at TIMESTAMPTZ DEFAULT now()
);
```

**The seat hold — the most important 15 lines in the project:**

```go
// Hold attempts to atomically reserve every requested seat for 10 minutes.
// If ANY seat is already held, it rolls back the ones it acquired.
func (r *RedisLocker) Hold(ctx context.Context, eventID string, seatIDs []string, bookingID string) error {
    acquired := make([]string, 0, len(seatIDs))
    for _, s := range seatIDs {
        key := fmt.Sprintf("hold:%s:%s", eventID, s)
        ok, err := r.rdb.SetNX(ctx, key, bookingID, 10*time.Minute).Result()
        if err != nil || !ok {
            for _, a := range acquired { // rollback partial holds
                r.rdb.Del(ctx, a)
            }
            return ErrSeatTaken
        }
        acquired = append(acquired, key)
    }
    return nil
}
```

`SETNX` is atomic at the Redis level — two concurrent requests for the same seat can never both succeed. The TTL guarantees abandoned checkouts self-expire with no cleanup jobs.

### 2.4 Payment Service (port 8084)

Pure event-driven worker plus one read endpoint (`GET /api/payments/{bookingID}`).

- Consumes `booking.created`
- **Idempotency check** — skips if `booking_id` already in `payments` table
- Simulates a charge: 1–3 s artificial latency, ~90 % success rate (configurable via `PAYMENT_FAILURE_RATE` — handy for demoing failure paths)
- Publishes `payment.succeeded` or `payment.failed`

Schema (`payment_db`):

```sql
CREATE TABLE payments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id UUID UNIQUE NOT NULL,      -- UNIQUE = idempotency at the DB level
  amount_cents INT NOT NULL,
  status TEXT NOT NULL,                 -- succeeded | failed
  provider_ref TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);
```

### 2.5 Notification Service

No HTTP API (except `/healthz`, `/readyz`, `/metrics`). Consumes `payment.succeeded`, `payment.failed`, `booking.expired` and sends templated emails through **AWS SES** (sandbox is free — verify your own addresses). Locally, log emails to stdout or use [Mailpit](https://github.com/axllent/mailpit) in Docker Compose.

---

## Phase 3 — RabbitMQ Event Topology

One **topic exchange** `tickethive.events`; each consumer gets a durable queue bound by routing-key pattern:

```
Exchange: tickethive.events (topic, durable)

Routing key            Published by   Consumed by (queue)
──────────────────────────────────────────────────────────────────
booking.created        booking        payment   (payment.bookings)
payment.succeeded      payment        booking   (booking.payments)
                                      notification (notif.payments)
payment.failed         payment        booking, notification
booking.confirmed      booking        catalog   (catalog.bookings)
                                      notification
booking.expired        booking        catalog, notification
```

**Event envelope** (shared in `pkg/events`):

```json
{
  "message_id": "9f1c1c6e-…",
  "type": "booking.created",
  "occurred_at": "2026-06-10T12:00:00Z",
  "payload": {
    "booking_id": "…", "user_id": "…", "event_id": "…",
    "seat_ids": ["…"], "total_cents": 12000, "email": "user@example.com"
  }
}
```

**Reliability rules every consumer follows:**
1. Manual `ack` only after successful processing; `nack` with requeue on transient errors.
2. Dedupe on `message_id` (or natural key like `booking_id`) before acting.
3. Each queue declares a **dead-letter exchange** `tickethive.dlx`; after 3 failed deliveries the message lands in `dlq.<queue>` — Prometheus watches DLQ depth and Grafana alerts on `> 0`.
4. Publisher confirms enabled — publish is retried if the broker doesn't confirm.

---

## Phase 4 — React Frontend

```bash
cd frontend
npm create vite@latest . -- --template react-ts
npm i tailwindcss @tanstack/react-query axios react-router-dom zustand
```

Pages:

| Route | Page |
|---|---|
| `/` | Event listing (search, category filter) |
| `/events/:id` | Event details + **interactive seat map** (SVG grid; green = available, amber = held, red = sold) |
| `/checkout/:bookingId` | Hold countdown timer (10:00 → 0:00), mock card form, **polls** `GET /api/bookings/{id}` every 2 s until `confirmed`/`failed` |
| `/my-tickets` | User's bookings with QR code (use `qrcode.react`) |
| `/login`, `/register` | Auth |

Key implementation details worth showcasing:
- Seat map fetches availability and disables held/sold seats; optimistic UI on selection.
- The checkout poller demonstrates **eventual consistency** in the UI — the booking isn't confirmed when the API call returns, it's confirmed when the saga completes.
- Axios interceptor attaches the JWT and transparently refreshes on 401.
- `.env` files: `VITE_API_BASE_URL=http://localhost:8080` locally, the ALB domain in prod.

---

## Phase 5 — Dockerizing Everything

Multi-stage Dockerfile (same for every Go service — ~15 MB final image):

```dockerfile
FROM golang:1.22-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /bin/server ./cmd/server

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /bin/server /server
EXPOSE 8080
USER nonroot
ENTRYPOINT ["/server"]
```

Frontend Dockerfile (only used for local full-stack compose; in AWS the build goes to S3):

```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
```

**Talking points:** distroless base (no shell → tiny attack surface), non-root user, `CGO_ENABLED=0` static binary, layer-cached `go mod download`.

Add a root `Makefile`:

```makefile
up:        ## start local infra
	docker compose -f deploy/compose/docker-compose.yml up -d
run-%:     ## e.g. make run-booking
	cd services/$* && go run ./cmd/server
test:
	go test ./... -race -cover
build-%:
	docker build -t tickethive/$*:dev services/$*
```

---
## Phase 6 — CI with GitHub Actions

> **Goal:** every push runs lint → tests → build → vulnerability scan → push to ECR. Path filters mean only the changed service rebuilds.

One reusable workflow + thin per-service callers. `.github/workflows/service-ci.yml`:

```yaml
name: service-ci
on:
  workflow_call:
    inputs:
      service: { required: true, type: string }

permissions:
  id-token: write     # OIDC → AWS, no long-lived keys
  contents: read

jobs:
  ci:
    runs-on: ubuntu-latest
    defaults: { run: { working-directory: services/${{ inputs.service }} } }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: "1.22", cache-dependency-path: services/${{ inputs.service }}/go.sum }

      - name: Lint
        uses: golangci/golangci-lint-action@v6
        with: { working-directory: services/${{ inputs.service }} }

      - name: Unit tests
        run: go test ./... -race -coverprofile=cover.out

      - name: Configure AWS (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::<ACCOUNT_ID>:role/github-actions-ecr
          aws-region: ap-south-1

      - name: Login to ECR
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build image
        run: |
          IMAGE=<ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/tickethive/${{ inputs.service }}
          docker build -t $IMAGE:${{ github.sha }} -t $IMAGE:latest .

      - name: Trivy scan (fail on HIGH/CRITICAL)
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/tickethive/${{ inputs.service }}:${{ github.sha }}
          severity: HIGH,CRITICAL
          exit-code: "1"

      - name: Push
        if: github.ref == 'refs/heads/main'
        run: docker push --all-tags <ACCOUNT_ID>.dkr.ecr.ap-south-1.amazonaws.com/tickethive/${{ inputs.service }}

      - name: Trigger Jenkins CD
        if: github.ref == 'refs/heads/main'
        run: |
          curl -fsS -X POST "$JENKINS_URL/job/tickethive-deploy/buildWithParameters" \
            --user "$JENKINS_USER:$JENKINS_TOKEN" \
            --data service=${{ inputs.service }} --data tag=${{ github.sha }}
        env:
          JENKINS_URL: ${{ secrets.JENKINS_URL }}
          JENKINS_USER: ${{ secrets.JENKINS_USER }}
          JENKINS_TOKEN: ${{ secrets.JENKINS_TOKEN }}
```

Per-service caller `.github/workflows/booking.yml`:

```yaml
name: booking
on:
  push:
    paths: ["services/booking/**", "pkg/**"]
jobs:
  ci:
    uses: ./.github/workflows/service-ci.yml
    with: { service: booking }
    secrets: inherit
```

**Resume keywords earned here:** reusable workflows, monorepo path filtering, OIDC federation (no static AWS keys in CI), supply-chain scanning, immutable image tags (`git sha`).

---

## Phase 7 — AWS Infrastructure with Terraform

> **Goal:** the entire cloud footprint is reproducible with `terraform apply` and disposable with `terraform destroy`.

### 7.1 Remote state (do first)

```bash
aws s3 mb s3://tickethive-tfstate --region ap-south-1
aws dynamodb create-table --table-name tf-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

`infra/backend.tf`:

```hcl
terraform {
  backend "s3" {
    bucket         = "tickethive-tfstate"
    key            = "staging/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "tf-locks"
    encrypt        = true
  }
}
```

### 7.2 What each module provisions

| Module | Resources | Notes |
|---|---|---|
| `vpc` | VPC 10.0.0.0/16, 2 public + 2 private subnets across 2 AZs, IGW, **single** NAT gateway | One NAT (not per-AZ) saves ~$32/mo |
| `eks` | EKS 1.29, managed node group `t3.medium` ×2 (SPOT), IRSA enabled, addons: vpc-cni, coredns, ebs-csi | Spot nodes cut compute ~70 % |
| `ecr` | 6 repos (`tickethive/{auth,catalog,booking,payment,notification,frontend}`), lifecycle policy: keep last 10 images | |
| `rds` | PostgreSQL 16, `db.t4g.micro`, single-AZ, private subnets, 20 GB gp3 | Multi-AZ is a prod talking point, not worth the cost here |
| `frontend` | S3 bucket (private) + CloudFront with OAC + ACM cert (us-east-1) + Route 53 records | |
| `iam` | OIDC role for GitHub Actions (ECR push only), IRSA roles (SES send for notification, Secrets Manager read) | |

Use the community modules — interviewers expect this, not hand-rolled VPCs:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
  name    = "tickethive-${var.env}"
  cidr    = "10.0.0.0/16"
  azs             = ["ap-south-1a", "ap-south-1b"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]
  enable_nat_gateway = true
  single_nat_gateway = true
}

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"
  cluster_name    = "tickethive-${var.env}"
  cluster_version = "1.29"
  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets
  eks_managed_node_groups = {
    default = {
      instance_types = ["t3.medium"]
      capacity_type  = "SPOT"
      min_size = 2, max_size = 4, desired_size = 2
    }
  }
  enable_irsa = true
}
```

### 7.3 Apply

```bash
cd infra/envs/staging
terraform init && terraform plan -out tf.plan && terraform apply tf.plan
aws eks update-kubeconfig --name tickethive-staging --region ap-south-1
kubectl get nodes   # 2 nodes Ready ✔
```

### 7.4 Cluster add-ons (Helm)

```bash
# Ingress controller → provisions the ALB/NLB
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  -n ingress-nginx --create-namespace \
  -f deploy/k8s-addons/ingress-values.yaml

# AWS Load Balancer Controller (IRSA role from Terraform)
helm upgrade --install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system --set clusterName=tickethive-staging

# RabbitMQ inside the cluster (cheaper than Amazon MQ)
helm upgrade --install rabbitmq bitnami/rabbitmq -n messaging --create-namespace \
  --set auth.username=tickethive --set persistence.size=2Gi

# Redis (skip ElastiCache to save cost; mention the tradeoff in docs/)
helm upgrade --install redis bitnami/redis -n data --create-namespace \
  --set architecture=standalone

# External Secrets Operator → syncs AWS Secrets Manager → K8s Secrets
helm upgrade --install external-secrets external-secrets/external-secrets \
  -n external-secrets --create-namespace
```

---

## Phase 8 — Kubernetes Deployment with Helm

Umbrella chart `deploy/helm/tickethive/` with one subchart per service. Each service template set includes **Deployment, Service, HPA, ServiceMonitor, PodDisruptionBudget**.

Key parts of each Deployment:

```yaml
replicas: 2
strategy: { type: RollingUpdate, rollingUpdate: { maxUnavailable: 0, maxSurge: 1 } }
containers:
  - name: booking
    image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
    ports: [{ containerPort: 8080 }]
    envFrom: [{ secretRef: { name: booking-secrets } }]   # via External Secrets
    resources:
      requests: { cpu: 100m, memory: 128Mi }
      limits:   { cpu: 500m, memory: 256Mi }
    livenessProbe:  { httpGet: { path: /healthz, port: 8080 }, periodSeconds: 10 }
    readinessProbe: { httpGet: { path: /readyz,  port: 8080 }, periodSeconds: 5 }
```

HPA (this is what the k6 demo shows off):

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: booking }
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
```

Ingress routes (single host, path-based):

```yaml
rules:
  - host: api.tickethive.<yourdomain>.com
    http:
      paths:
        - { path: /api/auth,     backend: { service: { name: auth,    port: { number: 80 } } } }
        - { path: /api/events,   backend: { service: { name: catalog, port: { number: 80 } } } }
        - { path: /api/bookings, backend: { service: { name: booking, port: { number: 80 } } } }
        - { path: /api/payments, backend: { service: { name: payment, port: { number: 80 } } } }
```

Deploy manually once to verify, then let Jenkins own it:

```bash
helm upgrade --install tickethive deploy/helm/tickethive \
  -n staging --create-namespace -f deploy/helm/tickethive/values-staging.yaml
kubectl -n staging get pods -w
```

Run DB migrations as a Helm **pre-upgrade hook Job** per service (`golang-migrate` image pointed at the service's migrations dir).

---

## Phase 9 — CD with Jenkins

> **Why Jenkins when GitHub Actions exists?** Deliberate separation: GitHub Actions owns *integration* (test/build/scan), Jenkins owns *delivery* (environment promotion, approval gates, rollbacks). Knowing both is exactly what DevOps job ads ask for.

**Install:** run Jenkins LTS on a `t3.small` EC2 instance (or in-cluster via the Jenkins Helm chart). Install plugins: *Pipeline, Kubernetes CLI, AWS Credentials, Slack/Discord Notifier*. Give the instance an IAM role with EKS describe + ECR pull, and run `aws eks update-kubeconfig` for both clusters/namespaces.

`ci/Jenkinsfile` (parameterized job `tickethive-deploy`, triggered by GitHub Actions):

```groovy
pipeline {
  agent any
  parameters {
    string(name: 'service', description: 'service to deploy')
    string(name: 'tag',     description: 'image tag (git sha)')
  }
  environment { REGION = 'ap-south-1' }
  stages {
    stage('Deploy to staging') {
      steps {
        sh """
          aws eks update-kubeconfig --name tickethive-staging --region $REGION
          helm upgrade --install tickethive deploy/helm/tickethive \
            -n staging -f deploy/helm/tickethive/values-staging.yaml \
            --set ${params.service}.image.tag=${params.tag} \
            --atomic --timeout 5m
        """
      }
    }
    stage('Smoke tests') {
      steps {
        sh "./ci/smoke.sh https://staging-api.tickethive.example.com"
      }
    }
    stage('Approve production') {
      steps {
        timeout(time: 1, unit: 'HOURS') {
          input message: "Promote ${params.service}:${params.tag} to production?"
        }
      }
    }
    stage('Deploy to production') {
      steps {
        sh """
          helm upgrade --install tickethive deploy/helm/tickethive \
            -n production -f deploy/helm/tickethive/values-prod.yaml \
            --set ${params.service}.image.tag=${params.tag} \
            --atomic --timeout 5m
        """
      }
    }
  }
  post {
    failure { sh "helm rollback tickethive -n staging || true" }
    always  { discordSend webhookURL: env.DISCORD_WEBHOOK, description: "Deploy ${params.service}:${params.tag} → ${currentBuild.currentResult}" }
  }
}
```

`--atomic` auto-rolls-back a failed release — mention this when asked "what happens if a deploy breaks?"

`ci/smoke.sh` is 20 lines of curl: register → login → list events → create a booking with the failure rate forced to 0 → poll until confirmed.

---

## Phase 10 — Monitoring & Observability

```bash
helm upgrade --install kps prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace -f deploy/k8s-addons/kps-values.yaml

helm upgrade --install loki grafana/loki-stack -n monitoring \
  --set promtail.enabled=true
```

### Custom metrics every service exports (via `pkg/metrics`)

| Metric | Type | Why it matters |
|---|---|---|
| `http_request_duration_seconds` | histogram | p95/p99 latency per route |
| `bookings_created_total` / `bookings_confirmed_total` / `bookings_failed_total` | counter | business funnel |
| `seat_hold_conflicts_total` | counter | contention under load — the star of the k6 demo |
| `payment_processing_seconds` | histogram | saga latency |
| `rabbitmq_queue_messages{queue=…}` | gauge (from rabbitmq-exporter) | backlog + DLQ depth |

### Grafana dashboards to build (export JSON into `docs/dashboards/`)

1. **Business funnel** — bookings created → confirmed → failed; revenue counter.
2. **Saga health** — end-to-end booking→confirmation latency, queue depth, consumer ack rate.
3. **Cluster** — node CPU/mem, HPA replica counts, pod restarts (free with kube-prometheus-stack).
4. **Logs** — Loki panel filtered by `service` label and `booking_id` (structured JSON logging pays off here: trace one booking across all five services).

### Alerts (Alertmanager → email or Discord webhook)

```yaml
- alert: DeadLetterQueueNotEmpty
  expr: rabbitmq_queue_messages{queue=~"dlq.*"} > 0
  for: 1m
  labels: { severity: critical }
- alert: BookingP99LatencyHigh
  expr: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket{service="booking"}[5m])) > 1
  for: 5m
- alert: PodCrashLooping
  expr: increase(kube_pod_container_status_restarts_total[15m]) > 3
```

**Bonus (strongly recommended):** add OpenTelemetry SDK to each service + Grafana Tempo. A single distributed trace showing one booking hop across booking → RabbitMQ → payment → RabbitMQ → notification is the most impressive screenshot in your portfolio.

---

## Phase 11 — Load Testing

`load-tests/booking-rush.js` — simulate a ticket on-sale rush where everyone wants the same seats:

```javascript
import http from "k6/http";
import { check, sleep } from "k6";

export const options = {
  stages: [
    { duration: "1m", target: 50 },
    { duration: "3m", target: 300 },   // the rush
    { duration: "1m", target: 0 },
  ],
  thresholds: {
    http_req_duration: ["p(95)<800"],
    checks: ["rate>0.95"],
  },
};

export default function () {
  const res = http.post(`${__ENV.API}/api/bookings`, JSON.stringify({
    event_id: __ENV.EVENT_ID,
    seat_ids: pickRandomSeats(),
  }), { headers: { Authorization: `Bearer ${__ENV.TOKEN}`, "Content-Type": "application/json" } });
  check(res, { "no double booking (201 or 409)": (r) => r.status === 201 || r.status === 409 });
  sleep(1);
}
```

What to capture for the README/demo:
- Grafana screenshot of **HPA scaling 2 → 8 booking pods** during the rush.
- `seat_hold_conflicts_total` climbing while **zero** seats are double-sold (verify with a SQL count of `booking_seats` duplicates — it will be 0).
- p95 latency staying under threshold as replicas scale.

---

## 💰 Cost Management

| Item | Monthly (approx) | How to minimize |
|---|---|---|
| EKS control plane | $73 | **Destroy when not demoing** — Terraform makes this a 15-min rebuild |
| 2× t3.medium SPOT | ~$18 | Spot capacity type in node group |
| NAT gateway | ~$33 + data | Single NAT; destroy with the rest |
| RDS db.t4g.micro | ~$12 (free tier eligible) | Single-AZ, 20 GB |
| ALB | ~$17 | Created/destroyed with ingress |
| S3 + CloudFront + Route 53 | ~$1–3 | Negligible |

**Golden workflow:** develop on `kind` + Docker Compose for free → `terraform apply` → demo/record → `terraform destroy` the same day. Total project cost can stay under **$20–40** if the cluster only lives a few days per month. Set the billing alarms from the prerequisites section — non-negotiable.

---

## 🎬 Demo Walkthrough

The 5-minute story to record (Loom/OBS) and link at the top of this README:

1. Push a one-line change to the booking service → GitHub Actions runs (show path filtering: only booking builds) → Trivy passes → image lands in ECR.
2. Jenkins auto-deploys to staging, smoke tests pass → click **Approve** → production rolls out with zero downtime (`kubectl get pods -w`).
3. Book a ticket in the React UI → show the 10-min hold countdown → payment succeeds → email arrives → seat turns red for other users.
4. Set `PAYMENT_FAILURE_RATE=1.0`, book again → watch the saga compensate: seats released, failure email sent, DLQ stays empty.
5. Run the k6 rush → Grafana live: HPA scales out, conflicts counter climbs, **zero double bookings**.
6. Kill a booking pod mid-rush (`kubectl delete pod`) → traffic unaffected, alert fires in Discord.

---

## 🗺 Roadmap

- [ ] Replace Jenkins promotion with **ArgoCD GitOps** (keep Jenkins for the comparison write-up)
- [ ] OpenTelemetry + Tempo distributed tracing
- [ ] Kafka variant of the event bus (document RabbitMQ vs Kafka tradeoffs in an ADR)
- [ ] Seat-map WebSocket updates (live availability without polling)
- [ ] Canary deployments with Flagger
- [ ] Chaos testing with LitmusChaos

---

## 📄 License

MIT — fork freely.

## 🙋 Author

**<Your Name>** — BSc (Hons) Information Technology
[LinkedIn](#) · [Portfolio](#) · Open to DevOps/SRE internship opportunities.
