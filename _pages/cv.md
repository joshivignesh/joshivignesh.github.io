---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 5
description: Engineering capabilities and links to the code behind them.
---

This page lists the work I do and points to code you can read. I do not publish a résumé here.

**Based in the Netherlands. Open to senior .NET and AI engineering roles with IND-recognised sponsors. Change of employer, not a new sponsorship.**

### Capabilities and evidence

| Area | What it looks like in code | Evidence |
| --- | --- | --- |
| API and domain design | CQRS handlers, domain entities, a repository boundary, and tests over handler behavior | [handler tests](https://github.com/joshivignesh/dotnet-project-vault/blob/main/01-aspnetcore10-clean-architecture/tests/CleanArchitecture.UnitTests/Products/ProductHandlerTests.cs) · [repository interface](https://github.com/joshivignesh/dotnet-project-vault/blob/main/01-aspnetcore10-clean-architecture/src/CleanArchitecture.Domain/Interfaces/IProductRepository.cs) |
| Document processing | Classification, field extraction, confidence scores, validation, and a review queue | [review service](https://github.com/joshivignesh/document-intelligence-automation/blob/main/src/DocumentIntelligence.Application/Review.cs) · [review tests](https://github.com/joshivignesh/document-intelligence-automation/blob/main/tests/DocumentIntelligence.Application.Tests/ReviewServiceTests.cs) |
| Retrieval | Vector storage, cosine ranking, and an embedding boundary that can be swapped | [embedding service](https://github.com/joshivignesh/dotnet-project-vault/blob/main/03-ef-core10-vector-search/src/EfCoreVectorSearch.Domain/EmbeddingService.cs) · [ranking tests](https://github.com/joshivignesh/dotnet-project-vault/blob/main/03-ef-core10-vector-search/tests/EfCoreVectorSearch.Tests/EmbeddingServiceTests.cs) |
| Cloud workers | KEDA scale-to-zero on queue depth, cooldown, and a retry path | [ScaledObject](https://github.com/joshivignesh/dotnet-project-vault/blob/main/05-keda-worker-net10/k8s/scaledobject.yaml) · [worker](https://github.com/joshivignesh/dotnet-project-vault/blob/main/05-keda-worker-net10/src/KedaWorker.Worker/Worker.cs) |
| Search and ranking | Multi-source fan-out, URL dedupe, reciprocal-rank fusion, and per-user domain rules | [Ranker.cs](https://github.com/joshivignesh/meta-search-spike/blob/main/Ranker.cs) · [PreferencesStore.cs](https://github.com/joshivignesh/meta-search-spike/blob/main/PreferencesStore.cs) |
| Delivery | CI checks, dependency hygiene, and small verifiable changes | [CI workflow](https://github.com/joshivignesh/dotnet-project-vault/tree/main/08-sonarqube-github-actions) |

### How I work

- Provider-specific code sits behind interfaces so a system runs locally without cloud credentials.
- Tests sit at the boundary that matters: handlers, ranking, queue behavior, review decisions.
- Trade-offs are written down next to the work: [engineering decisions](/decisions/).
- Changes ship in small increments that can be checked with tests and API smoke runs.
