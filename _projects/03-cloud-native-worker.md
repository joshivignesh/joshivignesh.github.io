---
layout: page
title: Cloud-Native .NET Worker with KEDA
description: Worker processing, Kubernetes manifests, autoscaling, and failure handling
importance: 3
category: dotnet
---

This worker processes events in the background and runs on Kubernetes. KEDA provides the scaling trigger, while the worker handles the processing and retry path.

The repository includes the worker code, Kubernetes manifests, and tests for the processing behavior.

[Source repository](https://github.com/joshivignesh/dotnet-project-vault/tree/main/05-keda-worker-net10)
