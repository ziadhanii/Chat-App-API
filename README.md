# Chat-App API

A Clean Architecture REST API for a chat application built with ASP.NET Core (.NET 10), Entity Framework Core, and SQL Server.

## Technologies Used

- **ASP.NET Core (.NET 10.0)** – Web API framework
- **Entity Framework Core & SQL Server** – Data access and persistence
- **ASP.NET Core Identity** – Authentication and user management
- **MediatR** – CQRS and mediator pattern implementation
- **Mapster** – Object-to-object mapping
- **FluentValidation** – Request and model validation
- **Swashbuckle (Swagger / OpenAPI)** – API documentation

## Project Structure

```text
src/
├── API/
│   └── ChatApp.API/              # Controllers, extensions, and application entry point
├── Core/
│   ├── ChatApp.Application/      # CQRS features, interfaces, mapping, and validation
│   └── ChatApp.Domain/           # Domain entities, enums, and common types
└── Infrastructure/
    ├── ChatApp.Infrastructure/   # External infrastructure services
    └── ChatApp.Persistence/      # EF Core DbContext, configurations, migrations, and repositories
```

## Getting Started

1. **Prerequisites:** [.NET 10 SDK](https://dotnet.microsoft.com/download) and SQL Server.
2. **Configure Database:** Update the connection string in `src/API/ChatApp.API/appsettings.json` (or `appsettings.Development.json`).
3. **Run the API:**
   ```bash
   dotnet restore
   dotnet run --project src/API/ChatApp.API
   ```
