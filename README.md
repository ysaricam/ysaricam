# Yasin Sarıçam

**Backend Software Engineer (.NET / C#)** focused on Modular Monolith architectures, Domain-Driven Design (DDD), CQRS, event-driven integration, and PostgreSQL.

[![Email](https://img.shields.io/badge/Email-yasin.srcmm%40gmail.com-222222?style=flat-square&logo=gmail&logoColor=white)](mailto:yasin.srcmm@gmail.com)

---

## About

I design and build maintainable backend systems with **.NET** and **PostgreSQL**, emphasizing clear bounded contexts, transactional consistency, automated architecture/integration testing, and production-ready Docker deployments.

- **Architecture:** Modular Monolith, Domain-Driven Design (DDD), Clean Architecture, CQRS, Transactional Outbox
- **Data Access:** PostgreSQL, Entity Framework Core (write models), Dapper (read queries), DbUp SQL migrations
- **Quality & Ops:** Unit, Integration & Architecture Testing (xUnit, NUnit, Testcontainers, NetArchTest), Docker Compose, Caddy

---

## Featured Projects

### [LexiLink](https://github.com/ysaricam/LexiLink)
**.NET 10 Modular Monolith + DDD + Cross-Platform Flutter Game**

A word-graph puzzle game backed by a 5-module .NET 10 Modular Monolith (`Games`, `Players`, `Stats`, `Energy`, `Quests`) and a Flutter mobile/admin client.
- Enforces strict module boundaries with synchronous cross-module gateways (`IEnergyGuard`), asynchronous integration events (`PlayerRegisteredIntegrationEvent`, `QuestClaimedIntegrationEvent`), and `NetArchTest` rules.
- Combines **EF Core 10** and **Dapper** over **PostgreSQL 17** with **DbUp** SQL migrations, **MediatR**, **Autofac**, **FluentValidation**, **Quartz.NET**, **Serilog**, and **Scalar OpenAPI**.
- Packaged for single-VPS production deployment using **Docker Compose** (multi-stage .NET 10 image + one-shot DbUp migrator + **Caddy** auto-HTTPS).

### [TrafficFineManagement](https://github.com/ysaricam/TrafficFineManagement)
**.NET 10 Modular Monolith for Fleet & Multi-Stage Fine Approval Workflows** — **[Live Demo](https://traffic.wordlope.com/login)**

A fleet, driver assignment, and traffic fine approval platform split into `Users`, `Vehicles`, and `TrafficFine` modules.
- Enforces domain invariants (one active vehicle per driver at a time, historical vehicle resolution by fine date) and a multi-stage approval/rejection workflow (`Driver → Manager → Finance → FineOfficer`).
- Uses **Transactional Outbox** with **Quartz.NET** for cross-module synchronization, cookie-based RBAC authentication, **EF Core + Dapper** on PostgreSQL, and **xUnit + Testcontainers** integration tests.

---

## Architecture & DDD Explorations

| Repository | Focus | Stack |
| --- | --- | --- |
| [TeacherPanel](https://github.com/ysaricam/TeacherPanel) | Clean Architecture MVC with lightweight SQL data access | .NET 9, ASP.NET Core MVC, Dapper, PostgreSQL (`Npgsql`) |
| [ShopApp_EfCore-Dapper](https://github.com/ysaricam/ShopApp_EfCore-Dapper) | Hybrid EF Core + Dapper domain & layered architecture | .NET 9, DDD (`Entities`, `ValueObjects`, `Events`), PostgreSQL |
| [ECommerce](https://github.com/ysaricam/ECommerce) | E-commerce domain modeling with value objects & invariants | .NET 8, Clean Architecture, EF Core, Swagger / OpenAPI |
| [WareHouse](https://github.com/ysaricam/WareHouse) | Inventory value object modeling (`Money`, `Quantity`, `Sku`, `Address`) | .NET 8, Clean Architecture, ASP.NET Core Web API |
| [C-Model-Property-Patterns](https://github.com/ysaricam/C-Model-Property-Patterns) | C# encapsulation patterns (`BackingField` vs. `Immutable` models) | C#, .NET, Benchmarks & Tests |

---

## Tech Stack

| Category | Technologies |
| --- | --- |
| **Languages** | C#, SQL, Dart |
| **Backend & Frameworks** | .NET 10 / 9 / 8, ASP.NET Core (Minimal APIs, Web API, MVC), MediatR, Autofac, FluentValidation, Quartz.NET, Serilog, Scalar / OpenAPI |
| **Data & Persistence** | PostgreSQL, Entity Framework Core, Dapper, DbUp |
| **Testing & Architecture** | xUnit, NUnit, Testcontainers, FluentAssertions, NSubstitute, NetArchTest |
| **Infrastructure & Client** | Docker, Docker Compose, Caddy, GitHub Actions, Flutter (BLoC, GoRouter) |

---

## Contact

- **Email:** [yasin.srcmm@gmail.com](mailto:yasin.srcmm@gmail.com)
