---
layout: page
title: Cloud-Native .NET Worker with KEDA
description: Worker processing, Kubernetes manifests, autoscaling, and failure handling
importance: 3
category: dotnet
---

This worker processes events in the background and runs on Kubernetes. KEDA provides the scaling trigger, while the worker handles the processing and retry path.

**If you asked me about this:** why scale-to-zero is safe here. The [ScaledObject](https://github.com/joshivignesh/dotnet-project-vault/blob/main/05-keda-worker-net10/k8s/scaledobject.yaml) triggers on queue depth with a 60-second cooldown and a cap of ten pods, while the [worker](https://github.com/joshivignesh/dotnet-project-vault/blob/main/05-keda-worker-net10/src/KedaWorker.Worker/Worker.cs) owns per-message retries. [Queue tests](https://github.com/joshivignesh/dotnet-project-vault/blob/main/05-keda-worker-net10/tests/KedaWorker.Tests/InMemoryQueueTests.cs) exercise the processing path locally.

[Source repository](https://github.com/joshivignesh/dotnet-project-vault/tree/main/05-keda-worker-net10)
