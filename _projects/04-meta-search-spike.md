---
layout: page
title: Meta-Search Vertical Slice
description: Multi-source fan-out, rank fusion, and per-user domain rules in .NET 10
importance: 4
category: ai
---

This is a small .NET 10 search layer that fans a query out to several sources, deduplicates URLs, fuses the rankings, and applies per-user domain rules. A provider interface makes Serper, Perplexity, and deterministic demo fixtures interchangeable.

The demo mode is deliberately labelled: a response says whether it came from fixtures or a live provider, and shows per-provider latency, errors, and a per-result score breakdown. Fixtures are never presented as live results.

**If you asked me about this:** why the ranking is explainable. [Ranker.cs](https://github.com/joshivignesh/meta-search-spike/blob/main/Ranker.cs) separates source rank, lexical overlap, recency, and preference into named score components, so a result can be traced back to why it moved. [PreferencesStore.cs](https://github.com/joshivignesh/meta-search-spike/blob/main/PreferencesStore.cs) keeps boost, demote, pin, and block rules in one place, and [Providers.cs](https://github.com/joshivignesh/meta-search-spike/blob/main/Providers.cs) shows where a real search API plugs in.

The spike validated the pipeline end to end in demo mode. Live adapters were implemented but a valid key was not available in that environment, so the README records the 401 it received rather than claiming a successful live run.

[Source repository](https://github.com/joshivignesh/meta-search-spike) · [Vertical slice commit](https://github.com/joshivignesh/meta-search-spike/commit/df27df5)
