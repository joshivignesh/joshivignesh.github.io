---
layout: page
title: Document Intelligence Automation
description: .NET 10 document processing with classification, field extraction, and validation
importance: 5
category: ai
---

This service processes business documents and routes uncertain results to human review. It is built as a .NET 10 solution with separate Domain, Application, API, and test projects.

Classification, text extraction, and field extraction sit behind interfaces. Rule-based implementations run locally. An Azure text-extraction adapter implements the same contract behind an `IAzureDocumentIntelligenceClient` seam; the API currently registers the local implementations, so the service works without cloud credentials.

Invoice extraction returns four required fields with per-field confidence. Validation reports missing fields and low-confidence values, and the API exposes the result through a dedicated endpoint.

**If you asked me about this:** the interesting part is what happens to an uncertain result. It goes to a review queue where a human can approve, reject with a note, or edit a field; each decision writes an append-only audit event with the actor and the old and new values. The [review service](https://github.com/joshivignesh/document-intelligence-automation/blob/main/src/DocumentIntelligence.Application/Review.cs) and [its tests](https://github.com/joshivignesh/document-intelligence-automation/blob/main/tests/DocumentIntelligence.Application.Tests/ReviewServiceTests.cs) are the shortest path into that decision.

The repository has twenty-eight passing unit tests and documented API smoke checks. The [model-service client](https://github.com/joshivignesh/document-intelligence-automation/blob/main/src/DocumentIntelligence.Application/ModelService.cs) adds a bounded-timeout HTTP contract with retries for transient failures and a deterministic local fallback, so the service runs without a Python model or credentials.

[Source repository](https://github.com/joshivignesh/document-intelligence-automation) · [Review workflow commit](https://github.com/joshivignesh/document-intelligence-automation/commit/e2c0fcb)
