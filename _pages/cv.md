---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 5
description: Roles, education, and links to the code behind the work.
---

**Based in the Netherlands. Open to senior .NET and AI engineering roles with IND-recognised sponsors. Change of employer, not a new sponsorship.**

### Experience

**Current — Arcadis, Amsterdam (Netherlands)** — .NET and React implementation work.

- Implementing application code across .NET services and React interfaces.
- Building a document uploader that uses the Microsoft Graph / SharePoint API to place documents in SharePoint.
- Building React views for upload status and retry, so failed or incomplete uploads are visible to the user.
- Implementing .NET endpoints that coordinate uploads and return structured status to the client.
- Using Microsoft Graph upload sessions for larger documents so uploads can resume instead of restarting.
- Keeping SharePoint-specific calls behind an interface so the upload flow can be exercised locally without tenant access.

**09/2025 – 02/2026 — Senior Full Stack Engineer, BNYN Softech India (Nevada, USA · hybrid)**

- Full-stack delivery with .NET Core, React, TypeScript, Node.js and SQL Server on enterprise workloads.
- REST APIs and microservices following Clean Architecture; Azure App Services, Functions, Key Vault and Monitor.
- CI/CD with Azure DevOps and YAML; containerised services with Docker and Kubernetes deployments.

**07/2024 – 08/2025 — Lead Full Stack / Backend Engineer, Everi Holdings (Las Vegas, USA · hybrid)**

- Cloud-native payment microservices on .NET 8 with Azure Service Bus and AKS, plus an Angular frontend.
- API security with OAuth2/JWT, rate limiting and service-to-service auth for PCI-governed fintech operations.
- GitOps delivery with Helm, ArgoCD and GitHub Actions; serverless workflows; observability with Prometheus, Grafana and OpenTelemetry.

**10/2022 – 05/2024 — Lead Full Stack Developer, PwC (London, UK · remote)**

- Enterprise platform modernisation with .NET 6+, React and Node.js; performance work and technical-debt reduction.
- Azure Functions, Docker and Azure DevOps pipelines; test coverage with xUnit and Cypress.

**Earlier roles**

- 12/2020 – 10/2022 — Lead .NET Developer, Dell EMC (Bangalore, India): cloud-native .NET on AWS, diagnostics APIs, deployment automation and test frameworks.
- 11/2019 – 05/2020 — Project Lead, UST Global (Chennai, India): .NET Web API modernisation and Angular frontends.
- 09/2016 – 02/2019 — Technical Architect, Hexaware Technologies (India): React, Node.js and Oracle platform architecture, BDD automation and mentoring.
- 07/2013 – 04/2016 — Programmer, Pramerica Systems (PGIM, Ireland): .NET MVC financial systems and test automation.
- 2006 – 2016 — Software Engineer to Team Lead across Covansys, Cognizant Technology Solutions and Keane (India).

### Education

Bachelor of Engineering (B.E.), Electronics — SCSVMV, Kancheepuram, India (1999–2003).

### Certifications

Certified Scrum Master (CSM) · SAFe Agilist · Cloud & Microservices Architect (Azure / AWS / Kubernetes) · Enterprise .NET Full Stack Specialist · AI-Enabled Systems & Automation Practitioner.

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
