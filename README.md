# Yasin Sarıçam

**Backend Software Engineer (.NET / C#)** focused on Modular Monolith architectures, Domain-Driven Design (DDD), CQRS, event-driven integration, and PostgreSQL.

[![Email](https://img.shields.io/badge/Email-yasin.srcmm%40gmail.com-222222?style=flat-square&logo=gmail&logoColor=white)](mailto:yasin.srcmm@gmail.com)

---

## About

I design and build production-ready backend systems with **.NET** and **PostgreSQL**, emphasizing clear bounded contexts, transactional & ledger integrity, automated architecture/integration testing, and containerized VPS deployments with Docker Compose and Caddy.

- **Architecture:** Modular Monolith, Domain-Driven Design (DDD), Clean Architecture, CQRS, Transactional Outbox
- **Data & Reliability:** PostgreSQL, Entity Framework Core, Dapper, DbUp SQL migrations, immutable ledgers, automated backup/restore invariants
- **Quality & Ops:** xUnit, NUnit, Testcontainers, NetArchTest, Docker Compose, Caddy (Auto-HTTPS), GitHub Actions

---

## Featured Projects

### [Duorbit (ECHO)](https://github.com/ysaricam/Duorbit) & [Duorbit-Backend](https://github.com/ysaricam/Duorbit-Backend)
**.NET 10 Modular Monolith Backend + Cross-Platform Flutter Puzzle Game**

A full-stack mobile puzzle game featuring a deterministic 1,000-level campaign, reactive mascot (`PIKO`), multi-language localization, and a production **.NET 10 / PostgreSQL** backend.
- **Backend ([`Duorbit-Backend`](https://github.com/ysaricam/Duorbit-Backend)):** Modular monolith with `Identity` (Apple/Google OIDC JWKS verification, RSA-signed sessions), `Wallet` (immutable hint ledger with atomic grant/spend guarantees), server-verified rewarded ads (Google SSV), Razor admin panel, disaster-recovery backup/restore test suite, and Docker Compose + Caddy deployment.
- **Mobile Client ([`Duorbit`](https://github.com/ysaricam/Duorbit)):** Cross-platform Flutter app (iOS & Android) with offline-first deterministic puzzle engine, optional native authentication, secure credential storage, and automated level verification tooling.

### [LexiLink](https://github.com/ysaricam/LexiLink)
**.NET 10 Modular Monolith + DDD + Cross-Platform Flutter Word-Graph Game**

A word-graph puzzle game backed by a 5-module .NET 10 Modular Monolith (`Games`, `Players`, `Stats`, `Energy`, `Quests`) and a Flutter mobile/admin client.
- Enforces strict module boundaries with synchronous cross-module gateways (`IEnergyGuard`), asynchronous integration events (`PlayerRegisteredIntegrationEvent`, `QuestClaimedIntegrationEvent`), and `NetArchTest` architecture rules.
- Combines **EF Core 10** and **Dapper** over **PostgreSQL 17** with **DbUp** SQL migrations, **MediatR**, **Autofac**, **FluentValidation**, **Quartz.NET**, **Serilog**, **Scalar OpenAPI**, and Docker Compose + Caddy deployment.

### [TrafficFineManagement](https://github.com/ysaricam/TrafficFineManagement)
**.NET 10 Modular Monolith for Fleet & Multi-Stage Fine Approval Workflows** — **[Live Demo](https://traffic.wordlope.com/login)**

A fleet, driver assignment, and traffic fine approval platform split into `Users`, `Vehicles`, and `TrafficFine` modules.
- Enforces domain invariants (one active vehicle per driver at a time, historical vehicle resolution by fine date) and a multi-stage approval/rejection workflow (`Driver → Manager → Finance → FineOfficer`).
- Uses **Transactional Outbox** with **Quartz.NET** for cross-module synchronization, cookie-based RBAC authentication, **EF Core + Dapper** on PostgreSQL, and **xUnit + Testcontainers** integration tests.

---

## Tech Stack

| Category | Technologies |
| --- | --- |
| **Languages** | C#, SQL, Dart |
| **Backend & Frameworks** | .NET 10 / 9 / 8, ASP.NET Core (Minimal APIs, Web API, MVC, Razor), MediatR, Autofac, FluentValidation, Quartz.NET, Serilog, Scalar / OpenAPI |
| **Data & Persistence** | PostgreSQL, Entity Framework Core, Dapper, DbUp |
| **Testing & Architecture** | xUnit, NUnit, Testcontainers, FluentAssertions, NSubstitute, NetArchTest |
| **Infrastructure & Client** | Docker, Docker Compose, Caddy, GitHub Actions, Flutter (BLoC, GoRouter) |

---

## Contact

- **Email:** [yasin.srcmm@gmail.com](mailto:yasin.srcmm@gmail.com)
