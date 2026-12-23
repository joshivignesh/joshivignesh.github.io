---
layout: page
title: .NET 10 Clean Architecture API
description: CQRS, domain modeling, EF Core, and tested ASP.NET Core boundaries
importance: 1
category: dotnet
---

I built this ASP.NET Core API with clean architecture, CQRS, MediatR, and EF Core. The code is split into domain, application, infrastructure, and API layers, with the application layer holding the use cases and the infrastructure layer handling persistence.

**If you asked me about this:** why the application layer owns the use cases and infrastructure owns persistence. `CreateProductCommandHandler` depends on `IProductRepository`, and the [handler tests](https://github.com/joshivignesh/dotnet-project-vault/blob/main/01-aspnetcore10-clean-architecture/tests/CleanArchitecture.UnitTests/Products/ProductHandlerTests.cs) run against an in-memory EF provider, so behavior is checked without a SQL Server instance.

[Source repository](https://github.com/joshivignesh/dotnet-project-vault/tree/main/01-aspnetcore10-clean-architecture)
