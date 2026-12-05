# Kakebook

Personal expense tracker (`api/` Spring Boot + PostgreSQL, `web/` React SPA, `docs/` planning & specs).

## Architecture

```mermaid
flowchart LR
  web["React Web"] <-->|"REST / JSON"| api["Spring Boot API"]
  api <-->|"JDBC / SQL"| db[("PostgreSQL Database")]
```

## Local Development

### 1. Database & API (`api/`)

```powershell
cd api
Copy-Item docker-compose.example.yaml docker-compose.yaml   # first time only; set POSTGRES_PASSWORD
Copy-Item src\main\resources\application-dev.example.properties src\main\resources\application-dev.properties   # first time only
docker compose up -d                                        # PostgreSQL 18 on localhost:2345
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev" # or ./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

### 2. Web SPA (`web/`)

```powershell
cd web
pnpm install
pnpm dev
```

## Structure

```text
kakebook/
├── .agent/                        # Workspace governance rules & AI role skills
├── api/                           # Spring Boot + PostgreSQL backend (hand-crafted)
├── web/                           # React + Vite SPA frontend
└── docs/                          # Project-level specs, decisions, API contract & tracker
    ├── checklists/                # Engineering review checklists (API & Web)
    └── phases/                    # Per-phase functional specs & sprint roadmaps
        └── <phase>/
            └── sprints/           # Per-sprint Kanban progress, reviews & retros
```

## Workflow

```text
Phase Loop:
  Step a [Chat]     User <-> po-yozakura (+ ai-kai JP coach) -> docs/milestone-tracker.md
     │
     ▼
  Step b [/swarm]   User + ba-tam, tl-tien, tl-hau -> "chốt" -> ai-kai writes sprint-plan.md
     │              (Sprint 1 of a phase may combine Step b + Step 1 in one /swarm)
     ▼
Sprint Loop (10.5h/week: 4.5h Web + 6h API):
  Step 1 [/swarm]   ba-tam, tl-tien, tl-hau -> spec.md, api-contract.md, progress.md
     │
     ├──► Step 2 [Chat]       User hand-crafts api/ <-> tl-hau review -> sync api-contract.md if changed
     │
     └──► Step 3 [Subagents]  sr-my codes web/ <-> tl-tien review (pause for User) -> progress.md
     │
     ▼
  Step 4 [Chat]     Local web <-> api smoke check + UAT -> ai-kai writes review.md
     │
     ▼
  Step 5 [Parallel] 4 mems write retros/<role>.md (5-8 lines) -> ai-kai writes retros/ai-kai.md
     │
     ▼
  Step 6 [Chat]     User -> po-yozakura -> update milestone-tracker.md + ai-kai JP coach
```
