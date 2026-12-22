# Quorum — Distributed Systems Chaos Lab

Quorum is an interactive implementation of the **Raft consensus algorithm**: a
five-node cluster elects a leader by majority vote, replicates a key-value log,
and commits entries only after a majority of nodes hold them. Fault-injection
controls let you terminate any node (including the leader), partition the
network 2|3, submit a write through a chosen node, and heal the partition —
while elections, log replication, commit advancement, and follower catch-up are
visualised in real time, with a descriptive event log explaining each step. A
built-in guided demo walks through the full failure-and-recovery sequence
against the live backend.

Raft is the consensus protocol underlying systems such as etcd, Consul,
CockroachDB, and TiKV. Quorum implements its core safety rules from scratch in
Java — no consensus library is used.

## Live deployment

| Component | URL |
|---|---|
| Frontend | https://quorum-frontend-sand.vercel.app |
| Backend API | https://quorum-backend-bxzd.onrender.com (`GET /api/health`) |
| Frontend repository | `TheKanishkDev/quorum-frontend` |
| Backend repository | `TheKanishkDev/quorum-backend` |

The backend runs on a free-tier instance that sleeps when idle, so the first
request after a period of inactivity may take roughly 30–60 seconds while the
instance wakes. The frontend shows a reconnecting state during this period.

## Architecture

Quorum is built as two independently deployable units. The frontend contains no
backend code, and the backend serves no frontend files; they communicate only
over HTTP.

```
quorum/
├── frontend/            Standalone static application (deployed on Vercel)
│   ├── index.html
│   ├── src/             app.js · styles.css · config.js (API base URL)
│   ├── scripts/         build.mjs (injects VITE_API_URL) · serve.mjs (local server)
│   ├── package.json     npm run dev | build | preview
│   ├── vercel.json
│   └── Dockerfile
├── backend/             Standalone Spring Boot service (deployed on Render)
│   ├── pom.xml          Java 17, Spring Boot 3.3.5
│   ├── Dockerfile
│   └── src/main/java/com/quorum/
│       ├── QuorumApplication.java   Spring Boot entry point, data-directory wiring
│       ├── QuorumController.java    REST + Server-Sent Events API, validation, CORS
│       └── raft/
│           ├── RaftCluster.java     Elections, replication, fault-injection controls
│           ├── RaftNode.java        Per-node state: role, term, votedFor, log, commit index, key-value store
│           ├── NodeStore.java       Per-node disk persistence with atomic writes
│           └── LogEntry.java        One replicated log entry (term, key, value)
├── scripts/
│   └── verify_api.py    End-to-end API checks against a running backend
├── docker-compose.yml   Both units together for local runs, with a data volume
└── README.md
```

- **Backend:** Java 17 + Spring Boot. The Raft core (`raft/` package) is
  framework-free; Spring Boot only hosts it and exposes the HTTP API.
- **Frontend:** dependency-free vanilla JavaScript. It issues commands over
  REST and receives live cluster state over **Server-Sent Events**
  (`GET /api/events/stream`), with automatic polling fallback if the stream
  drops.
- **Configuration boundary:** the frontend locates the backend through a single
  value, `VITE_API_URL`, injected at build time (`src/config.js` for local
  development). The same frontend and backend artifacts run locally and in
  production; there is no separate production port of the logic.

### Configuration (environment variables)

| Variable | Component | Default | Purpose |
|---|---|---|---|
| `PORT` | Backend | `8080` | HTTP port (set automatically by Render) |
| `QUORUM_DATA_DIR` | Backend | `./data` | Directory holding per-node Raft state files |
| `CORS_ORIGINS` | Backend | `*` | Allowed frontend origins, comma-separated |
| `VITE_API_URL` | Frontend build | `http://localhost:8080` | Backend base URL baked into `dist/` |
| `PORT` | Frontend server | `5173` | Local static-server port |

## Raft implementation

- **Leader election.** Each follower runs a randomised election timer
  (1.5–3 s). On timeout, a node becomes a candidate, increments its term, votes
  for itself, and sends `RequestVote` RPCs to its peers. A peer grants its vote
  only if it has not already voted in that term **and** the candidate's log is
  at least as up to date as its own (the log up-to-date check). A candidate
  needs a majority — 3 of 5 votes — to become leader. Randomised timeouts
  resolve split votes without a coordinator: in the next round one candidate
  typically times out first and collects a majority.
- **Heartbeats.** The leader sends `AppendEntries` every 400 ms. Followers
  receiving heartbeats do not start elections, so leader failure is detected
  purely by heartbeat silence, which triggers a new election.
- **Log replication.** A client write is accepted only by the leader, appended
  to the leader's log, and replicated to followers via `AppendEntries`.
  Followers enforce log consistency: conflicting uncommitted entries are
  truncated and replaced with the leader's entries; committed entries are
  never modified.
- **Commit rule.** An entry is committed only once a majority (3/5) of nodes
  hold it. The leader then advances its commit index, applies the entry to the
  key-value store, and propagates the new commit index to followers. Because
  any two majorities overlap, a committed entry is always present on at least
  one voter in any subsequent election, and the log up-to-date rule prevents a
  stale candidate from winning — so committed data cannot be lost.
- **Partition safety.** Under a 2|3 network partition, the minority side
  (2 nodes) can neither elect a leader nor commit a write, because a majority
  is unreachable. The majority side continues to elect leaders and commit.
  Writes submitted to a leader in the minority partition are rejected with an
  explicit reason, e.g. *"Write rejected: leader Node A is in the minority
  partition and cannot reach a majority (reachable: 2/5 nodes; majority: 3)."*
  When the partition heals, follower logs converge to the leader's log.
- **Catch-up.** A restarted node rejoins as a follower. The leader's
  `AppendEntries` stream replicates any entries it missed and advances its
  commit index until it is consistent with the cluster.
- **Persistence.** Each node's durable Raft state — `currentTerm`, `votedFor`,
  the full log, and `commitIndex` — is written to its own file
  (`node-{id}.state` under `QUORUM_DATA_DIR`) using atomic
  write-to-temp-file-then-rename whenever it changes. Persisting `votedFor`
  before replying to `RequestVote` is a safety requirement: a node that forgot
  its vote across a restart could vote twice in one term and allow two
  leaders. On backend restart, every node reloads its state from disk and
  replays committed entries into its key-value store, so committed data,
  terms, and votes survive restarts.

## API reference

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | `{status, service, leaderId, aliveNodes, partitioned, persistent}` |
| GET | `/api/state` | Full cluster snapshot: nodes (role, term, log, commit index, key-value store), event log, recent RPC messages |
| GET | `/api/events/stream` | Server-Sent Events stream; named event `state` carrying the same JSON as `/api/state`, pushed on every change |
| POST | `/api/write` | `{key, value, via?}` — submit a write to the leader, or through a chosen node (`via` 0–4) |
| POST | `/api/nodes/{id}/toggle` | Terminate or restart one node |
| POST | `/api/kill-leader` | Terminate the current leader |
| POST | `/api/partition` | `{enabled}` — create or heal the 2\|3 network partition |
| POST | `/api/reset` | Reset to a fresh cluster, including persisted state |

**Error contract.** Invalid input returns
`400 {ok: false, error: "invalid_request", message}`. A write the cluster
refuses on safety grounds — no leader available, the chosen node is down or is
not the leader, or the leader is in a minority partition — returns
`409 {ok: false, committed: false, error: "write_rejected", message}`, where
`message` states the specific reason. Keys are limited to 64 characters and
values to 256 characters.

## Running locally

Prerequisites: **Java 17+** and **Maven** for the backend, **Node 18+** for the
frontend. The two units run as separate processes, in two terminals, from the
`quorum/` directory:

**Terminal 1 — backend (http://localhost:8080):**

```bash
cd quorum/backend
mvn spring-boot:run
```

**Terminal 2 — frontend (http://localhost:5173):**

```bash
cd quorum/frontend
npm run dev
```

Open http://localhost:5173. The cluster elects a leader on startup; the guided
demo in the UI exercises leader failure, partition, and recovery end to end.

Node state persists in `quorum/backend/data/` by default. For a completely
fresh cluster, either use the reset control in the UI or delete that directory
while the backend is stopped:

```bash
rm -rf quorum/backend/data
```

**Alternatively, run both units with Docker Compose:**

```bash
cd quorum
docker compose up --build
```

This serves the frontend on http://localhost:5173 and the backend on
http://localhost:8080, with node state in the `quorum-data` volume.

## Tests

**Unit and integration tests (12):**

```bash
cd quorum/backend
mvn test
```

Coverage includes: exactly-one-leader election; split-vote resolution across
repeated resets; commit only after majority replication; leader termination,
re-election, and committed-data survival; minority-partition write rejection
while the majority partition continues to commit; log convergence after the
partition heals; write rejection when no majority exists; write-via-follower
rejection with a leader hint; input validation; restarted-node catch-up;
committed data, term, and vote surviving a full cluster restart from disk; and
reset clearing persisted state.

**Live API checks (12)** against a running backend:

```bash
python3 quorum/scripts/verify_api.py http://localhost:8080
```

## Deployment

The frontend and backend deploy independently, from their own repositories:

1. **Backend → Render.** A web service built from the backend repository's
   `Dockerfile`. Render provides `PORT`; the application reads it directly.
   Note that the free tier's filesystem is ephemeral, so persisted node state
   resets on redeploy or instance restart unless a persistent disk is
   attached. For a demonstration cluster this is acceptable, and the reset
   endpoint provides a clean cluster on demand.
2. **Frontend → Vercel.** A static deployment of the frontend repository, with
   build settings in `vercel.json` and one environment variable:
   `VITE_API_URL = https://quorum-backend-bxzd.onrender.com`.
3. The backend's `CORS_ORIGINS` is set to the frontend origin
   (`https://quorum-frontend-sand.vercel.app`).

## Limitations and future work

Stated plainly, as the boundaries of the current implementation:

- **Single-JVM cluster.** The five Raft nodes run as separate state objects
  inside one backend JVM. Node termination and network partition are simulated
  flags, and RPCs are method calls rather than network messages. The consensus
  logic, message flow, safety rules, and per-node disk persistence are real;
  process separation is not. The natural next step is one node per container
  with RPC over HTTP — the framework-free core is structured so that this
  split does not require rewriting the consensus logic.
- **Write pre-check.** Writes verify that the leader can reach a majority
  before appending, so a rejected write never leaves an orphan log entry.
  Production Raft appends first and may leave an uncommitted entry that a
  future leader overwrites. The pre-check keeps the observable behaviour
  cleaner for demonstration, at the cost of differing from the reference
  protocol in this one respect.
- **No log compaction or snapshotting.** The log grows without bound, and a
  far-behind follower catches up by replaying entries rather than receiving a
  snapshot.
- **No membership changes.** The cluster is fixed at five nodes; joint
  consensus for adding or removing nodes is not implemented.
- **No authentication or TLS.** The API is unauthenticated, and transport
  security is left to the hosting platform. CORS defaults to `*` for local
  development and is restricted to the frontend origin in production.
- **Docker Compose** is provided and YAML-validated, but was not exercised end
  to end in the original build environment, which had no container runtime.
  The two units were verified running directly (backend jar plus the frontend
  static server) and are verified in their deployed form.

## Design notes

- **Why randomised election timeouts?** They break split votes without a
  coordinator: after a tied round, one candidate almost always times out first
  and gathers a majority before competing candidates start.
- **Why majority commit?** Any two majorities of a five-node cluster overlap
  in at least one node, so a committed entry is present on at least one voter
  in every future election; combined with the log up-to-date voting rule, this
  guarantees committed entries are never lost.
- **Why persist `votedFor` before replying?** A restarted node that forgot its
  vote could vote twice in the same term, potentially electing two leaders.
  Persistence here is a safety rule, not a durability feature.
- **What would need to change at scale?** The leader is the write bottleneck;
  unbounded log growth requires snapshotting; and the single-JVM simulation
  would move to per-node processes with durable storage per node.
