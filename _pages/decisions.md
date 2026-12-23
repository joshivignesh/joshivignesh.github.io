---
layout: page
title: Engineering decisions
permalink: /decisions/
description: Five design decisions and the trade-offs behind them.
nav: true
nav_order: 4
---

These are decisions I made in public repositories. Each one names the constraint, the choice, what it cost, and where the choice is visible in code.

### Keep document extraction provider-agnostic

**Context.** Business documents arrive in different forms, and the service had to run on a laptop without Azure credentials.
**Decision.** Classification, text extraction, and field extraction sit behind interfaces. Rule-based implementations run locally. An Azure text extractor implements the same contract behind an `IAzureDocumentIntelligenceClient` seam.
**Trade-off.** The local implementations cover fewer document shapes than a cloud service. The gain is an API and review workflow that can be built and tested without a paid account. The API currently registers the local implementations; the Azure adapter is not wired in yet.
**In code.** [classifier interface](https://github.com/joshivignesh/document-intelligence-automation/blob/main/src/DocumentIntelligence.Application/Classification.cs) · [extraction contracts](https://github.com/joshivignesh/document-intelligence-automation/blob/main/src/DocumentIntelligence.Application/Extraction.cs) · [DI wiring](https://github.com/joshivignesh/document-intelligence-automation/blob/main/src/DocumentIntelligence.Api/Program.cs)

### Treat low confidence as a routing problem

**Context.** Invoice fields can be missing or wrong. Silently accepting an uncertain value is worse than pausing the document.
**Decision.** Every extracted field carries confidence. Validation reports missing fields and values below the floor. Uncertain documents enter a review queue where a human can approve, reject with a note, or edit a field. Human edits are recorded at 1.00 confidence, and append-only audit events keep the actor and the old and new values.
**Trade-off.** Nothing becomes final automatically, so throughput depends on review time. The gain is that each automated suggestion has an owner and a history.
**In code.** [review service](https://github.com/joshivignesh/document-intelligence-automation/blob/main/src/DocumentIntelligence.Application/Review.cs) · [review tests](https://github.com/joshivignesh/document-intelligence-automation/blob/main/tests/DocumentIntelligence.Application.Tests/ReviewServiceTests.cs)

### Separate retrieval contracts from embedding providers

**Context.** The vector search project needed to show the retrieval path without paying for embedding calls.
**Decision.** A deterministic pseudo-embedding service lives in the domain layer. EF Core handles storage and cosine ranking. That service is the seam where a real provider can be plugged in later.
**Trade-off.** The vectors are lexical signals, not semantic understanding. Calling this semantic search would overstate it. The useful artifact is the retrieval contract and its tests.
**In code.** [EmbeddingService.cs](https://github.com/joshivignesh/dotnet-project-vault/blob/main/03-ef-core10-vector-search/src/EfCoreVectorSearch.Domain/EmbeddingService.cs) · [ranking tests](https://github.com/joshivignesh/dotnet-project-vault/blob/main/03-ef-core10-vector-search/tests/EfCoreVectorSearch.Tests/EmbeddingServiceTests.cs)

### Let the platform decide worker scale

**Context.** Background work arrives through a queue. Fixed replicas waste capacity when idle and fall behind during bursts.
**Decision.** KEDA scales the worker from zero to ten pods on Service Bus queue depth, at five messages per replica with a 60-second cooldown. The worker keeps its own retry path for individual messages.
**Trade-off.** Scaling depends on KEDA and a secret-backed trigger in the cluster. Local tests use an in-memory queue, so behavior stays testable without a cluster.
**In code.** [ScaledObject](https://github.com/joshivignesh/dotnet-project-vault/blob/main/05-keda-worker-net10/k8s/scaledobject.yaml) · [worker](https://github.com/joshivignesh/dotnet-project-vault/blob/main/05-keda-worker-net10/src/KedaWorker.Worker/Worker.cs) · [queue tests](https://github.com/joshivignesh/dotnet-project-vault/blob/main/05-keda-worker-net10/tests/KedaWorker.Tests/InMemoryQueueTests.cs)

### Keep demo results impossible to mistake for live results

**Context.** A search layer often has no paid API key during development. Fixtures are useful, but showing them as if they came from a provider would misrepresent the work.
**Decision.** Every response carries a `demo` or `live` mode, per-provider hit counts, latency, and error text. Demo providers are deterministic and labelled. Live adapters sit behind `ISearchProvider`, and ranking components are named so a result can be traced to source rank, lexical overlap, recency, or a user rule.
**Trade-off.** The public demo cannot prove a live provider works. In this environment a live call returned `401 Unauthorized`; the README records that instead of claiming success. The validated artifact is the pipeline and its ranking behavior.
**In code.** [providers](https://github.com/joshivignesh/meta-search-spike/blob/main/Providers.cs) · [ranker](https://github.com/joshivignesh/meta-search-spike/blob/main/Ranker.cs) · [README verdict](https://github.com/joshivignesh/meta-search-spike)
