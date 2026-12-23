---
layout: page
title: .NET Semantic Vector Search
description: EF Core, vector retrieval, and cosine-similarity search contracts
importance: 2
category: ai
---

This project implements vector search in .NET. It stores vector representations, compares them with cosine similarity, and returns the closest matches for a query. The embeddings are deterministic local signals, so the retrieval path can be tested without a model provider.

**If you asked me about this:** where a real embedding provider would go. `EmbeddingService` is deterministic and local, so the [ranking tests](https://github.com/joshivignesh/dotnet-project-vault/blob/main/03-ef-core10-vector-search/tests/EfCoreVectorSearch.Tests/EmbeddingServiceTests.cs) can check similarity without model calls. This is a retrieval contract first, not a claim about semantic understanding.

[Source repository](https://github.com/joshivignesh/dotnet-project-vault/tree/main/03-ef-core10-vector-search)
