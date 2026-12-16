---
layout: page
title: AI Learning-Content Data Platform
description: Extraction, canonical storage, retrieval, and learning-system APIs
importance: 4
category: ai
---

This platform takes learning material through four steps: extraction, normalization, storage, and retrieval. PostgreSQL stores the normalized records, and the API exposes them to the learning application.

The main design question is how to keep source content, normalized records, and retrieved context separate so each part can be changed without rewriting the rest of the system.

[Source repository](https://github.com/joshivignesh/All-Learning-App-Project)
