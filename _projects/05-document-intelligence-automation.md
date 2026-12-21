---
layout: page
title: Document Intelligence Automation
description: .NET 10 document processing with classification, field extraction, and validation
importance: 5
category: ai
---

This service processes business documents and routes uncertain results to human review. It is built as a .NET 10 solution with separate Domain, Application, API, and test projects.

Classification, text extraction, and field extraction sit behind interfaces. A rule-based implementation runs locally, and an Azure Document Intelligence adapter maps provider output to the same contract, so the service works without cloud credentials.

Invoice extraction returns four required fields with per-field confidence. A validation model reports missing fields and low-confidence values, and the API exposes the result through a dedicated endpoint.

The repository has fifteen passing unit tests and documented API smoke checks.

[Source repository](https://github.com/joshivignesh/document-intelligence-automation)
