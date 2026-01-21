# NPS Enriched API - Design Document

## Overview

This document outlines the design for an **enriched National Park Service API** that transforms the flat, generic NPS API data into a structured, visitor-centric API that mirrors how people actually plan park visits.

## The Problem

The current NPS API provides:
- Flat lists of places (239 for Yosemite) with no classification
- Generic "things to do" (e.g., "Hiking in Yosemite") with no specific trail data
- Truncated descriptions missing key data (distance, elevation, difficulty)
- No relationships between entities (trails ↔ campgrounds ↔ waterfalls)

## The Solution

Build an enriched API layer that:
1. **Classifies** all entries (TRAIL, WATERFALL, VIEWPOINT, SERVICE, etc.)
2. **Extracts** structured data from descriptions (distance, elevation, difficulty)
3. **Links** related entities (trails near campgrounds, waterfalls on trails)
4. **Organizes** by region (Valley, Tuolumne, Glacier Point, etc.)
5. **Mirrors** the NPS website structure that visitors actually use

## Key Documents

| Document | Description |
|----------|-------------|
| [API Design](./api-design.md) | New API endpoint structure |
| [Enrichment Strategy](./enrichment-strategy.md) | LLM + RAG enrichment pipeline |
| [Data Sources](./data-sources.md) | Where data comes from |
| [Cost Analysis](./cost-analysis.md) | Why this saves money |

## Sample Data

The `samples/` directory contains real NPS API data from BigQuery:

```
samples/
├── yosemite/           # Large park with complex data
│   ├── park.json       # Basic park info
│   ├── campgrounds.json # 15 campgrounds
│   ├── places.json     # 239 places (unclassified)
│   ├── thingstodo.json # 13 generic activities
│   ├── alerts.json     # Current closures
│   ├── visitorcenters.json
│   └── datastore_urls.json  # 457 URLs indexed for RAG
│
└── hotsprings/         # Smaller park for comparison
    ├── park.json
    ├── campgrounds.json
    ├── places.json
    └── thingstodo.json
```

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Current NPS API (BigQuery)                                 │
│  - Flat, unstructured data                                  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  LLM Enrichment Agent                                       │
│  - Classifies entities                                      │
│  - Extracts structured fields                               │
│  - Uses RAG for additional context                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Firestore (Enriched API)                                   │
│  - /parks/{code}/regions                                    │
│  - /parks/{code}/trails                                     │
│  - /parks/{code}/waterfalls                                 │
│  - /parks/{code}/campgrounds                                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Agent / User Queries                                       │
│  - 80% answered by enriched API (cheap)                     │
│  - 20% fall back to RAG (semantic search)                   │
└─────────────────────────────────────────────────────────────┘
```

## Why This Matters

| Query | Current API | Enriched API |
|-------|-------------|--------------|
| "Easy hikes under 2 miles" | ❌ Cannot answer | ✅ Filter by difficulty + distance |
| "Tallest waterfall" | ❌ No height data | ✅ Structured waterfall data |
| "Campgrounds near Mist Trail" | ❌ No relationships | ✅ Pre-computed proximity |
| "What's affected by road closure" | ❌ Manual lookup | ✅ Linked entities |

## Cost Savings

- **RAG query**: ~$2.50 / 1,000 queries
- **Firestore read**: ~$0.06 / 100,000 reads
- **Savings**: ~80% by answering structured queries from Firestore
