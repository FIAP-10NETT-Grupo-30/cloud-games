# Tech Challenge - FIAP Cloud Games - 10NETT - Group 8


![Build & Tests](https://github.com/FIAP-10NET-Grupo-8/cloud-games/actions/workflows/build-and-test.yml/badge.svg)
[![Version](https://img.shields.io/github/v/tag/FIAP-10NET-Grupo-8/cloud-games?label=version&sort=semver)](https://github.com/FIAP-10NET-Grupo-8/cloud-games/tags)

## Table of Contents 📝

- Documents
    - [Phase 1 TC Instructions](./docs/TC-NETT-FASE-1.md)
    - [Collaboration Process](./PROCESSO-COLABORACAO.md)
    - [Flows](./FLUXOS.md)
    - [Solution Journeys](./docs/JORNADAS.md)
    - [Endpoints](./docs/ENDPOINTS.md)
- [How to run the project locally](#como-rodar-o-projeto-localmente)
	- [Prerequisites](#pre-requisitos)
	- [Running the application](#executando-a-aplicacao)
- [Project folder structure](#estrutura-de-pastas-do-projeto)
- [Project Architecture](#arquitetura-do-projeto)
	- [Main projects](#principais-projetos)
	- [Technologies and choices](#tecnologias-e-escolhas)
    - [Main libraries used](#bibliotecas-principais-utilizadas)
	- [Layer dependency diagram](#diagrama-de-dependencias-entre-camadas)
    - [Event Storm (Miro)](#event-storm-miro)
- [How to Add migrations and update the database](#como-adicionar-migracoes-e-atualizar-banco-de-dados)

---

<a id="como-rodar-o-projeto-localmente"></a>
## How to run the project locally ▶️

<a id="pre-requisitos"></a>
### Prerequisites ⚙️
- Visual Studio 2022 or Visual Studio Code. [Download Visual Studio](https://visualstudio.microsoft.com/downloads/) | [Download VS Code](https://code.visualstudio.com/download)
- Latest .NET 8 SDK installed. [Download .NET8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
- DBeaver or another SQLite-compatible database client. [Download DBeaver](https://dbeaver.io/download/)
- Git installed to clone the repository. [Download Git](https://git-scm.com/downloads)
- (Optional) Postman or another tool for testing REST APIs. [Download Postman](https://www.postman.com/downloads/)

<a id="executando-a-aplicacao"></a>
### Running the application ▶️
Clone the repository:
```bash
git clone https://github.com/FIAP-10NET-Grupo-8/cloud-games.git
```

Navigate to the repository directory:
```bash
cd cloud-games
```

Restore project dependencies:
```bash
dotnet restore src/Fiap.CloudGames.Api/Fiap.CloudGames.Api.csproj
```

Build the project:
```bash
dotnet build src/Fiap.CloudGames.Api/Fiap.CloudGames.Api.csproj
```

Apply migrations and create the database (SQLite):
```bash
dotnet ef database update --project src/Fiap.CloudGames.Infrastructure/Fiap.CloudGames.Infrastructure.csproj --startup-project src/Fiap.CloudGames.Api/Fiap.CloudGames.Api.csproj --context AppDbContext
```

Run the application:
```bash
dotnet run --project src/Fiap.CloudGames.Api/Fiap.CloudGames.Api.csproj
```

Access the API through a browser:
```
https://localhost:7185/swagger/index.html
```

> Note: if you prefer, use Postman with the <a href="./docs/Fiap.CloudGames.API.postman_collection.json" target="_blank">.json collection available in the `docs` folder</a>

Sample login (DEV seed):

```
Email: admin@dev.local
Password: Change_me_!234
```

---

<a id="estrutura-de-pastas-do-projeto"></a>
## Project folder structure 📁
```
├── src/
│ ├── Fiap.CloudGames.Api/                      # API layer (Controllers, Middlewares, Settings)
│ ├── Fiap.CloudGames.Application/              # Application services and use cases
│ ├── Fiap.CloudGames.Domain/                   # Entities, Value Objects, Enums, and Interfaces
│ └── Fiap.CloudGames.Infrastructure/           # Persistence implementations and external integrations
├── tests/
│ └── Fiap.CloudGames.Tests/                    # Unit tests
├── spikes-e-pocs/                              # Proofs of concept and experiments
└── docs/                                       # Documents
```

---

<a id="arquitetura-do-projeto"></a>
## Project Architecture 🏛️

This repository follows a layered architecture, inspired by patterns such as Clean Architecture / Onion, organized to separate responsibilities, simplify testing, and allow layers to evolve independently.

<a id="principais-projetos"></a>
### Main projects 📦
- `src/Fiap.CloudGames.Api` — API layer: controllers, middleware, HTTP pipeline configuration, and authentication (Swagger, JWT).
- `src/Fiap.CloudGames.Application` — Application layer: services, use cases, and business rule orchestration.
- `src/Fiap.CloudGames.Domain` — Domain layer: entities, value objects, enums, and interfaces (repository and domain service contracts).
- `src/Fiap.CloudGames.Infrastructure` — Infrastructure layer: concrete implementations (EF Core persistence, seeders, external integrations, `AppDbContext` configuration).
- `tests/Fiap.CloudGames.Tests` — Unit tests for services and business rules.

<a id="tecnologias-e-escolhas"></a>
### Technologies and choices ⚖️
- Target framework: `.NET8`
- Persistence: `Entity Framework Core` with the `SQLite` provider (local file for DEV). Migrations centralized in `src/Fiap.CloudGames.Infrastructure/Persistence/Migrations`.
- Password hashing: `BCrypt` (secure storage of salted user passwords).
- Authentication: JWT (configured through `appsettings.json`, `dotnet user-secrets`, or environment variables; see `src/Fiap.CloudGames.Infrastructure/Auth/JwtOptions.cs`).
- Logging: `Serilog` (configured at API startup for structured logs).
- API documentation: `Swagger` (accessible at `/swagger` when running locally).
- Seeders: seed classes (e.g., `UserSeeder`) for populating initial data.

<a id="bibliotecas-principais-utilizadas"></a>
### Main libraries used 🧰
- `Microsoft.EntityFrameworkCore` and `Microsoft.EntityFrameworkCore.Sqlite`: ORM and SQLite provider.
- `Microsoft.AspNetCore.Authentication.JwtBearer`: JWT authentication support.
- `Swashbuckle.AspNetCore`: Automatic Swagger documentation generation for APIs.
- `Serilog.AspNetCore`: Structured logging with Serilog.
- `BCrypt.Net-Next`: Secure salted password hashing.
- `FluentValidation`: Fluent validation of objects and models.
- `xUnit`: Unit testing framework.

<a id="diagrama-de-dependencias-entre-camadas"></a>
### Layer dependency diagram 🧩
```mermaid
graph TD
    A["Fiap.CloudGames.API - Controllers / Middlewares"] --> B["Fiap.CloudGames.Application - Services / Use Cases"]
    A --> D["Fiap.CloudGames.Infrastructure - Repositories / EF Core / Seeders"]
    
    B --> C["Fiap.CloudGames.Domain - Entities / Interfaces"]
    
    D --> C
    D --> E["Database - SQLite"]
```

<a id="event-storm-miro"></a>
## Event Storm (Miro) 🧠

> Overview of the system’s domains and events.

<p align="center">
  <a href="https://miro.com/app/board/uXjVJHt40qc=/" target="_blank" title="Open board in Miro">
    <img src="https://github.com/user-attachments/assets/21780ae9-4d58-4d1b-8dec-c3ac4afcf938" alt="Event Storm – overview" width="900">
  </a>
</p>

> Click the image to open the board in Miro (view only).

---

<a id="como-adicionar-migracoes-e-atualizar-banco-de-dados"></a>
## How to Add migrations and update the database 🛠️
Open the Package Manager Console with the Fiap.CloudGames.Infrastructure project selected as the startup project and run the command:
```bash
Add-Migration <MigrationName> -Context AppDbContext -StartupProject Fiap.CloudGames.Api
```

When finished, update the database with the command:
```bash
Update-Database -Context AppDbContext -StartupProject Fiap.CloudGames.Api
```

> Note: If you prefer to use the .NET CLI, you will need to use the tools (and their versions) listed in the manifest, so run the commands below:
> ```bash
> dotnet tool restore # restores tools listed in the manifest
> dotnet tool run dotnet-ef -- migrations add <MigrationName> --project src/Fiap.CloudGames.Infrastructure --startup-project src/Fiap.CloudGames.Api --context AppDbContext --output-dir "Migrations"
> dotnet tool run dotnet-ef -- database update --project src/Fiap.CloudGames.Infrastructure --startup-project src/Fiap.CloudGames.Api --context AppDbContext
> ```
