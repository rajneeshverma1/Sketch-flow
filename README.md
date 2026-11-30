# 🎨 Sketch Flow — High-Performance Real-Time Collaborative Whiteboard

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Bun Version](https://img.shields.io/badge/Bun-v1.3.5+-ff69b4.svg)](https://bun.sh)
[![Next.js](https://img.shields.io/badge/Next.js-16.1.2-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.3-61dafb.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9.2-blue.svg)](https://www.typescriptlang.org/)
[![Turborepo](https://img.shields.io/badge/Monorepo-Turborepo-ef4444.svg)](https://turbo.build/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791.svg)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Queue-Redis-dc382d.svg)](https://redis.io/)

> **Sketch Flow** is a production-grade, distributed real-time collaborative digital canvas and whiteboard platform. Architected as a Turborepo monorepo powered by the Bun JavaScript runtime, Next.js 16 (Turbopack + React 19), pure HTML5 2D Canvas rendering with custom computational geometry, low-latency stateful WebSockets, an asynchronous Redis FIFO task queue, and PostgreSQL managed via Drizzle ORM.

---

## 📑 Table of Contents

1. [Executive Summary & High-Level Overview](#-executive-summary--high-level-overview)
2. [End-to-End System Architecture](#-end-to-end-system-architecture)
3. [Monorepo Workspace & Package Structure](#-monorepo-workspace--package-structure)
4. [Technology Stack & Architectural Rationale](#-technology-stack--architectural-rationale)
5. [Local Development & Environment Setup](#-local-development--environment-setup)
6. [Available Commands & Scripts](#-available-commands--scripts)
7. [Deployment Architecture](#-deployment-architecture)

---

## 🌟 Executive Summary & High-Level Overview

Sketch Flow is designed to provide seamless real-time diagramming, sketching, and team brainstorming with **sub-10ms peer-to-peer visual synchronization**. Unlike traditional web applications where clients write synchronously to a relational database, Sketch Flow decouples the **real-time peer broadcast path** from the **durable persistence path**:

```
[ User Action ] 
       │
       ▼
 [ HTML5 Canvas ] ──(Optimistic Render)──► Instant Local Feedback (0ms)
       │
       ▼
[ WebSocket Server ] ──(In-Memory Broadcast)──► Peer Canvas Viewports (<10ms)
       │
       ▼ (Async Decoupling)
 [ Redis FIFO Queue ] ──(Job Buffer)
       │
       ▼
 [ Background Worker ] ──(Batch / Sequential Worker)
       │
       ▼
[ PostgreSQL Database ] ──(Durable Storage via Drizzle ORM)
```

### Key Technical Highlights

* **Pure HTML5 Canvas Math Engine:** Implements hardware-accelerated 2D vector geometry directly on an HTML5 `<canvas>` without heavy DOM-based SVG libraries. Includes custom hit-testing algorithms (AABB, Euclidean radius, line segment projection, and arrowhead polar trigonometry).
* **Decoupled Asynchronous Persistence:** WebSocket servers handle zero-blocking peer broadcasting and enqueue draw/move/delete operations into Redis. Dedicated worker processes pull from the queue and persist mutations to PostgreSQL, insulating the real-time layer from database write latency.
* **Stateless HTTP + Stateful WebSocket Dual-Server Model:** Clean separation of concerns between transactional REST operations (auth, room administration, permission grants, state hydration) and high-frequency real-time events.
* **Unified Turborepo Monorepo:** 100% strict TypeScript sharing domain schemas (`@repo/db`), validation logic (`@repo/common`), caching/queues (`@repo/redis`), and UI components (`@repo/ui`).

---

## 🏗️ End-to-End System Architecture

The following diagram illustrates how incoming client traffic is segmented into transactional REST flows, stateful WebSocket real-time rooms, asynchronous persistence pipelines, and caching infrastructure.

```mermaid
flowchart TB
    subgraph Clients["Frontend Clients (Next.js 16 / React 19)"]
        UserA["Client A (Drawer)\nHTML5 Canvas + Zustand"]
        UserB["Client B (Collaborator)\nHTML5 Canvas + Zustand"]
    end

    subgraph Ingress["Traffic Routing & Handshake"]
        REST_GW["HTTP REST API (:3001)\nExpress 5 on Bun"]
        WS_GW["WebSocket Gateway (:8080)\nws on Bun"]
    end

    subgraph AuthLayer["Security & Identity"]
        JWT["JWT Auth Verification\n(Cookie & Handshake Query)"]
    end

    subgraph DataStorage["Persistence & Asynchronous Queue"]
        RedisQueue[("Redis Queue & PubSub (:6379)\n(LPUSH / RPOP Buffer)")]
        Worker["Background Async Worker\n(Batch / Event Consumer)"]
        Postgres[("PostgreSQL Database (:5432)\n(Drizzle ORM Managed)")]
    end

    %% Client Interactions
    UserA -- "1. REST: Auth / Create Room / Fetch History" --> REST_GW
    UserA -- "2. WS: Connect with ?token=JWT" --> WS_GW
    UserB -- "2. WS: Connect with ?token=JWT" --> WS_GW

    REST_GW --> JWT
    WS_GW --> JWT

    %% Real-time Broadcast
    UserA -- "3. Draw Shape / Cursor Event" --> WS_GW
    WS_GW -- "4. Instant In-Memory Room Broadcast" --> UserB

    %% Asynchronous Persistence
    WS_GW -- "5. Push Job (pushMessage)" --> RedisQueue
    RedisQueue -- "6. Pop Message (popMessage)" --> Worker
    Worker -- "7. Durable Mutation (INSERT/UPDATE/DELETE)" --> Postgres

    %% Hydration
    REST_GW -- "Query Canvas State" --> Postgres
```

---

## 📁 Monorepo Workspace & Package Structure

Sketch Flow leverages **Turborepo** and **Bun Workspaces** to guarantee zero-overhead builds, incremental caching, and shared type safety across services:

```
sketch-flow/
├── apps/
│   ├── excalidraw-frontend/     # Next.js 16 app with Turbopack (Port 3000)
│   │   ├── app/                 # Next.js App Router (pages & server components)
│   │   ├── components/          # React canvas overlays, toolbars, modal dialogs
│   │   ├── draw/                # Core HTML5 Canvas rendering & math engine
│   │   ├── hooks/               # useSockets, canvas lifecycle hooks
│   │   └── store/               # Zustand state stores (whiteboard, modal, members)
│   ├── http-backend/            # Express 5 REST API running on Bun (Port 3001)
│   │   ├── middleware/          # JWT auth verification middleware
│   │   └── routes/              # Modular controllers (user, room, canvas, shapes)
│   ├── ws-backend/              # High-throughput WebSocket server (Port 8080)
│   │   └── index.ts             # Connection lifecycle, room multiplexing, Redis enqueue
│   ├── worker/                  # Background task processor (Bun process)
│   │   └── index.ts             # FIFO loop consumer, Drizzle ORM mutations
│   └── web/                     # Secondary landing & room entry portal (Port 3002)
│
├── packages/
│   ├── db/                      # Drizzle ORM schema, migrations, connection pool
│   ├── redis/                   # Redis client setup (ioredis) & FIFO queue primitives
│   ├── common/                  # Shared Zod schemas, validation & TypeScript interfaces
│   ├── backend-common/          # Backend secrets, encryption constants & salts
│   ├── ui/                      # Shared reusable React UI primitives
│   ├── eslint-config/           # Monorepo ESLint configurations
│   └── typescript-config/       # Shared tsconfig bases
│
├── turbo.json                   # Turborepo task pipeline & env pass-through config
├── package.json                 # Monorepo package manager declaration (Bun)
└── .env.example                 # Environment variable templates
```

---

## 🛠️ Technology Stack & Architectural Rationale

| Layer | Technology | Architectural Rationale |
| :--- | :--- | :--- |
| **Runtime** | **Bun (v1.3+)** | Native TypeScript execution without transpile step; up to 4x faster startup and significantly lower memory overhead compared to Node.js. |
| **Frontend Framework** | **Next.js 16 (Turbopack)** | Server Components for instant metadata & initial state extraction; Turbopack for near-instant HMR during complex canvas component development. |
| **UI & Animation** | **React 19 + TailwindCSS v4 + Framer Motion** | High-performance reactive rendering with declarative styling; GPU-accelerated toolbar transitions and modal popups. |
| **Client State** | **Zustand 5** | Lightweight, boilerplate-free state manager avoiding React context re-render cascades during 60 FPS drawing. |
| **Graphics Engine** | **HTML5 2D Canvas API** | Zero-DOM overhead. Renders thousands of shapes at 60 FPS with custom trigonometry and point-to-segment math. |
| **REST Backend** | **Express 5 (on Bun)** | Stable, lightweight HTTP routing with robust middleware ecosystem for standard request-response lifecycles. |
| **Real-Time Layer** | **WebSocket (`ws`)** | Raw TCP full-duplex sockets for minimal frame headers (2–10 bytes), avoiding the CPU/memory footprint of Socket.io abstractions. |
| **Queue / Cache** | **Redis (ioredis)** | High-throughput in-memory queue buffer (`LPUSH`/`RPOP`) that decouples WebSocket broadcasting from SQL disk I/O. |
| **Database & ORM** | **PostgreSQL + Drizzle ORM** | ACID-compliant relational storage with relational JSONB support for dynamic shape attributes; Drizzle provides type-safe zero-overhead queries. |
| **Validation** | **Zod** | Runtime schema validation shared across frontend forms, REST endpoints, and WebSocket message parsers. |

---

## 🚀 Local Development & Environment Setup

### Prerequisites

* **Bun:** `v1.3.5+` installed (`curl -fsSL https://bun.sh/install | bash`)
* **Node.js:** `v18+` (optional if using Bun)
* **PostgreSQL:** Local service on port `5432` or Neon serverless database
* **Redis:** Local server on port `6379` or Upstash cloud instance

### 1. Repository Setup

```bash
git clone https://github.com/rajneeshverma1/Sketch-flow.git
cd Sketch-flow
bun install
```

### 2. Configure Environment Variables

Copy the example environment configuration into the root `.env`:

```bash
cp .env.example .env
```

Configure your secrets:

```env
# Database Configuration
DATABASE_URL=postgresql://apple@localhost:5432/sketchflow

# JWT Authentication Secrets
JWT_SECRET=417e0eadbfbe187db04945fbc48679475e957bad7cf62691b6f9f18beda16a64978f6c75b5a1404f51a60462e65e1e216ad3a5d98f5cacbfc1fba0a879e8560d
PLAIN_TEXT_SECRET=3ab646587ffc0498873785f287071bfc9f184defd0d9a8657571879a13c51b069285bf80a81acbd28dc2c424019aee7d9210dba2bedb21d4e44a94722d742341

# Redis Configuration (Local)
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_USERNAME=default
REDIS_PASSWORD=
REDIS_DB=0
```

### 3. Database Migrations

Apply the Drizzle ORM schema to your PostgreSQL database:

```bash
cd packages/db
bun run push
cd ../..
```

### 4. Running the Development Monorepo

Start all micro-services simultaneously using Turborepo:

```bash
bun run dev
```

All 5 services boot concurrently:
* **Frontend Application:** `http://localhost:3000`
* **HTTP REST API:** `http://localhost:3001`
* **WebSocket Gateway:** `ws://localhost:8080`
* **Background Worker:** Background process
* **Landing Web App:** `http://localhost:3002`

---

## 📦 Available Commands & Scripts

```bash
# Monorepo Scripts
bun run dev          # Start all workspace applications with Turborepo
bun run build        # Build all packages and applications for production
bun run start        # Launch production builds across the monorepo
bun run lint         # Run ESLint validation across all apps and packages
bun run format       # Format codebase using Prettier

# App Specific Targets
bun --filter excalidraw-frontend dev   # Start only the whiteboard frontend
bun --filter http-backend dev          # Start only the REST backend
bun --filter ws-backend dev            # Start only the WebSocket server
bun --filter worker dev                # Start only the background worker

# Database Operations (@repo/db)
cd packages/db
bun run push         # Push schema directly to database
bun run generate     # Generate SQL migration files
bun run studio       # Launch Drizzle Studio GUI on localhost:4983
```

---

## 🌐 Deployment Architecture

| Service | Recommended Host | Deployment Strategy |
| :--- | :--- | :--- |
| **Frontend (`apps/excalidraw-frontend`)** | Vercel / Cloudflare Pages | Automated Git deploys, Edge asset caching |
| **REST Backend (`apps/http-backend`)** | Railway / Render / DigitalOcean | Dockerized container or direct Bun service |
| **WebSocket Backend (`apps/ws-backend`)** | Railway / AWS ECS / Fly.io | Long-lived TCP WebSocket server with sticky sessions |
| **Worker (`apps/worker`)** | Railway Worker / AWS ECS Task | Headless background daemon consuming Redis jobs |
| **PostgreSQL Database** | Neon / Supabase / AWS RDS | Managed PostgreSQL instance with connection pooling |
| **Redis Queue** | Upstash / Redis Cloud | Low-latency in-memory cache and queue |

---

*Continue reading the following sections for in-depth protocol specifications, canvas math, and interview technical notes.*
