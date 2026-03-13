# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Build
```bash
dotnet build CleanArchitecture.sln
dotnet build --configuration Release CleanArchitecture.sln
```

### Run Tests
```bash
# All tests
dotnet test CleanArchitecture.sln

# Single project
dotnet test tests/Domain.UnitTests/Domain.UnitTests.csproj
dotnet test tests/Application.UnitTests/Application.UnitTests.csproj
dotnet test tests/Application.IntegrationTests/Application.IntegrationTests.csproj

# Single test by name
dotnet test CleanArchitecture.sln --filter "Name=ShouldReturnCorrectColourCode"

# Single test class
dotnet test CleanArchitecture.sln --filter "FullyQualifiedName~ColourTests"
```

### Run Application
```bash
# Backend (from repo root or src/WebUI)
cd src/WebUI && dotnet run

# Frontend (Angular SPA)
cd src/WebUI/ClientApp && npm install && npm start
```

## Architecture

This is a **Clean Architecture** reference implementation: an ASP.NET Core 6 Web API with an Angular 12 SPA frontend.

### Layer Dependencies

Dependencies flow inward only:

```
WebUI → Application → Domain
Infrastructure → Application → Domain
```

- **Domain** (`src/Domain/`): Core entities, value objects, domain events, enums. Zero external dependencies.
- **Application** (`src/Application/`): CQRS commands/queries via MediatR, FluentValidation validators, AutoMapper profiles, interfaces. Depends only on Domain.
- **Infrastructure** (`src/Infrastructure/`): EF Core `ApplicationDbContext`, Identity, file services, domain event publishing. Implements Application interfaces.
- **WebUI** (`src/WebUI/`): ASP.NET Core controllers, Angular SPA (`ClientApp/`), NSwag OpenAPI generation, IdentityServer4.

### CQRS Pattern

All business operations are implemented as MediatR commands/queries under `src/Application/{Feature}/`. Each feature folder contains:
- `Commands/` — write operations (e.g., `CreateTodoListCommand`, `CreateTodoListCommandHandler`, `CreateTodoListCommandValidator`)
- `Queries/` — read operations with response DTOs

Controllers in `src/WebUI/Controllers/` call `_mediator.Send()` and nothing else.

### Pipeline Behaviors

Registered in `src/Application/DependencyInjection.cs`, applied in order to every MediatR request:

1. `UnhandledExceptionBehaviour` — logs unhandled exceptions
2. `AuthorizationBehaviour` — checks `[Authorize]` attributes on request classes
3. `ValidationBehaviour` — runs FluentValidation; throws `ValidationException` on failure
4. `PerformanceBehaviour` — logs warnings for requests exceeding 500ms

### Domain Events

Entities implementing `IHasDomainEvent` collect events in a `DomainEvents` list. `ApplicationDbContext.SaveChangesAsync()` publishes them via `IDomainEventService` after the save.

### Testing

- **Unit tests** use NUnit, FluentAssertions, Moq.
- **Integration tests** spin up the full application pipeline using `WebApplicationFactory`. `Testing.cs` is the fixture; `TestBase` is the base class for all integration test classes.
- Integration tests reset database state between runs using **Respawn**.
- Helper methods in `TestBase`: `SendAsync()` (dispatch a MediatR command/query), `RunAsDefaultUserAsync()` / `RunAsAdministratorAsync()` (set current user), `AddAsync()` / `FindAsync()` (direct DB access).

### Database

The app defaults to an **in-memory EF Core database** (`"UseInMemoryDatabase": true` in `appsettings.json`). Set it to `false` and provide a `DefaultConnection` connection string to use SQL Server with migrations.
