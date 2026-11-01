# Architecture Diagram

This document describes the overall architecture of CODE PINGA as a containerized Angular and NestJS application backed by PostgreSQL, with REST and WebSocket communication paths.

## Application Architecture

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart TD
    subgraph ClientLayer["Client Layer"]
        User["Browser User"]
        Angular["Angular 20 Frontend"]
        SSR["Angular SSR"]
        Nginx["Nginx Static Server"]
    end

    subgraph AppLayer["Application Layer - NestJS"]
        API["REST API - /api"]
        AuthLayer["Authentication and JWT"]
        RoomLayer["Room and Game Services"]
        SocketLayer["Socket.IO Gateway"]
    end

    subgraph DataLayer["Data Access Layer"]
        Prisma["Prisma ORM"]
        PG[("PostgreSQL 15")]
    end

    subgraph DeployLayer["Docker Deployment"]
        Compose["Docker Compose"]
        FrontVolume[("Frontend Container")]
        BackVolume[("Backend Container")]
        DBVolume[("Postgres Volume")]
    end

    User -->|"opens application"| Nginx
    Nginx -->|"serves SPA assets"| Angular
    SSR -.->|"server rendering"| Angular
    Angular -->|"HTTP JSON"| API
    Angular -->|"real-time events"| SocketLayer
    API --> AuthLayer
    API --> RoomLayer
    AuthLayer --> Prisma
    RoomLayer --> Prisma
    SocketLayer --> RoomLayer
    Prisma -->|"SQL queries"| PG
    Compose --> FrontVolume
    Compose --> BackVolume
    Compose --> DBVolume
    FrontVolume --> Nginx
    BackVolume --> API
    BackVolume --> SocketLayer
    DBVolume --> PG
```

### Technology Stack Summary

| Layer | Technology | Version | Purpose |
|---|---|---:|---|
| Client | Angular, Angular SSR | 20 | Browser pages, routing, forms, hydration, and server rendering |
| Presentation server | Nginx | Container image | Serves the built Angular application on port 80 |
| API | NestJS, Express | 11 | REST API under the global /api prefix |
| Real-time | Socket.IO | 11 and client 4 | Multiplayer room and game events |
| Authentication | Passport JWT, bcrypt | Current package versions | JWT cookie authentication and password hashing |
| Data access | Prisma ORM, pg adapter | 7.2 and 8.16 | PostgreSQL models, queries, and migrations |
| Database | PostgreSQL | 15 Alpine | Persistent users, rooms, loadouts, sessions, and match history |
| Deployment | Docker Compose | Project configuration | Runs frontend, backend, database, networking, and persistent storage |

### Data Storage & External Services

PostgreSQL is the primary persistent data store. It holds users, loadouts, rooms, game sessions, and match history through Prisma migrations. A Docker named volume preserves database data across container restarts. The frontend uses cookies for authenticated REST calls and Socket.IO for real-time game communication. No external cache, message broker, or third-party API is currently configured.

### Key Architectural Decisions

- Angular SPA and SSR are separated from the NestJS API and use HTTP plus Socket.IO for communication.
- NestJS feature modules isolate authentication, profile data, rooms, games, and Prisma persistence, with JWT protection applied to secured controllers.
- Docker Compose provides local service orchestration, container-to-container PostgreSQL connectivity, and persistent database storage.

## Component Relationships

<!-- mermaid-checked: no \n, no em-dash/en-dash, no {} in labels, subgraphs are id["label"], arrows are -->|"label"|, all subgraphs closed by end, ids unique -->
```mermaid
flowchart LR
    subgraph cPresentation["Frontend Presentation"]
        cApp["App Shell and Router"]
        cPages["Feature Pages"]
        cHttpServices["Auth and Profile Services"]
        cRoomService["Room Service"]
        cSocketService["Socket Service"]
        cInterceptor["Auth HTTP Interceptor"]
    end

    subgraph cApi["Backend Presentation"]
        cAuthController["AuthController"]
        cProfileController["ProfileController"]
        cRoomsController["RoomsController"]
        cJwtGuard["JwtAuthGuard"]
        cJwtStrategy["JwtStrategy"]
        cRoomGateway["RoomsGateway"]
    end

    subgraph cBusiness["Backend Business Logic"]
        cAuthService["AuthService"]
        cProfileService["ProfileService"]
        cRoomsService["RoomsService"]
        cGameService["GameService"]
    end

    subgraph cData["Data Access and Persistence"]
        cPrismaService["PrismaService"]
        cPrismaSchema["Prisma Models"]
        cDatabase[("PostgreSQL Database")]
    end

    cApp --> cPages
    cPages --> cHttpServices
    cPages --> cRoomService
    cPages --> cSocketService
    cHttpServices --> cInterceptor
    cHttpServices -->|"REST calls"| cAuthController
    cRoomService -->|"REST calls"| cRoomsController
    cSocketService -->|"Socket.IO events"| cRoomGateway

    cAuthController --> cAuthService
    cProfileController --> cJwtGuard
    cRoomsController --> cJwtGuard
    cJwtGuard --> cJwtStrategy
    cProfileController --> cProfileService
    cRoomsController --> cRoomsService
    cRoomGateway --> cRoomsService
    cRoomGateway --> cGameService

    cAuthService --> cPrismaService
    cProfileService --> cPrismaService
    cRoomsService --> cPrismaService
    cGameService --> cPrismaService
    cPrismaService --> cPrismaSchema
    cPrismaSchema -->|"queries"| cDatabase
```

### Component Inventory

| Component | Layer | Type | Responsibility |
|---|---|---|---|
| App Shell and Router | Frontend presentation | Angular root and router | Defines application routes and controls global navigation and authentication state |
| Feature Pages | Frontend presentation | Angular components | Implements login, home, room, board, history, profile, friends, and about screens |
| Auth and Profile Services | Frontend presentation | Angular HTTP services | Calls authentication and profile APIs and maintains the current user state |
| Room Service | Frontend presentation | Angular HTTP service | Creates and verifies rooms through REST endpoints |
| Socket Service | Frontend presentation | Angular Socket.IO client | Connects players to rooms and exposes multiplayer game events |
| Auth HTTP Interceptor | Frontend infrastructure | Angular interceptor | Attaches frontend HTTP authentication behavior to API requests |
| AuthController | Backend presentation | NestJS controller | Handles registration, login, logout, email checks, and current-user requests |
| ProfileController | Backend presentation | NestJS controller | Provides loadouts, match history, and match replay data |
| RoomsController | Backend presentation | NestJS controller | Creates and retrieves protected room resources |
| JwtAuthGuard | Backend infrastructure | NestJS guard | Protects HTTP routes using Passport JWT authentication |
| JwtStrategy | Backend infrastructure | Passport strategy | Validates JWT cookies and supplies the authenticated player identity |
| RoomsGateway | Backend presentation | Socket.IO gateway | Coordinates room joins, readiness, game start, turns, loadouts, wins, and room cleanup |
| AuthService | Backend business logic | NestJS service | Registers users, validates credentials, hashes passwords, and signs JWT tokens |
| ProfileService | Backend business logic | NestJS service | Loads player loadouts and match history |
| RoomsService | Backend business logic | NestJS service | Creates rooms and performs room persistence operations |
| GameService | Backend business logic | NestJS service | Coordinates game-session state and match persistence |
| PrismaService | Backend data access | NestJS service | Creates the shared Prisma database client and executes data operations |
| Prisma Models | Backend data access | Prisma schema | Defines User, Loadout, Room, GameSession, MatchHistory, and RoomStatus |
| PostgreSQL Database | Persistence | Relational database | Stores all durable application entities and relationships |
