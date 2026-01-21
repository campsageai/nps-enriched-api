# Cost Analysis

## The Core Insight

**Pay once for enrichment, serve cheaply forever.**

```
RAG Query:        ~$2.50 / 1,000 queries
Firestore Read:   ~$0.06 / 100,000 reads
                  ────────────────────────
Difference:       ~4,000x cheaper
```

---

## Current State: All RAG

If every user question hits the RAG datastore:

| Daily Queries | Monthly Cost |
|---------------|--------------|
| 1,000 | $75 |
| 10,000 | $750 |
| 100,000 | $7,500 |

---

## With Enriched API: Tiered Approach

### Query Classification

| Query Type | % of Queries | Source | Cost |
|------------|--------------|--------|------|
| Structured (filterable) | 60% | Firestore | ~free |
| Lookup (by ID/name) | 20% | Firestore | ~free |
| Semantic (fuzzy) | 20% | RAG | $2.50/1k |

### Structured Queries (Firestore)

These can be answered by filtering enriched data:

- "Easy hikes under 2 miles"
- "Campgrounds with showers"
- "Waterfalls over 500 feet"
- "Trails in Tuolumne region"
- "What's open right now"

### Lookup Queries (Firestore)

Direct lookups by known entity:

- "Tell me about Mist Trail"
- "Upper Pines Campground details"
- "Yosemite Falls height"

### Semantic Queries (RAG)

Require natural language understanding:

- "Best hike for sunset photos"
- "Where did John Muir explore"
- "Family-friendly waterfall experience"
- "Quiet camping away from crowds"

---

## Cost Comparison

### Scenario: 10,000 queries/day

**All RAG:**
```
10,000 × $0.0025 = $25/day
Monthly: $750
```

**With Enriched API (80/20 split):**
```
Firestore: 8,000 × $0.0000006 = $0.005/day
RAG:       2,000 × $0.0025    = $5.00/day
                                ──────────
Total:                          $5.01/day
Monthly: ~$150
```

**Savings: $600/month (80%)**

---

## Enrichment Cost (One-Time)

### Per Park

| Step | Queries | Cost |
|------|---------|------|
| RAG for trails/waterfalls | ~100 | $0.25 |
| LLM classification | ~270 | $1.50 |
| LLM extraction | ~100 | $1.50 |
| **Total per park** | | **~$3-5** |

### All Parks (~470 NPS units)

```
470 parks × $5 average = $2,350 (one-time)
```

This is less than **4 days** of the current RAG-only approach at 10k queries/day.

---

## Firestore Costs

### Reads

- $0.06 per 100,000 document reads
- At 8,000 reads/day = 240,000/month = $0.14/month

### Storage

- $0.18 per GB/month
- Estimated 50MB per park × 470 parks = 23.5 GB = $4.23/month

### Writes (Enrichment)

- $0.18 per 100,000 writes
- One-time: 470 parks × 300 docs = 141,000 writes = $0.25

### Total Firestore

```
Monthly reads:   $0.14
Monthly storage: $4.23
                 ──────
Total:           ~$5/month
```

---

## Break-Even Analysis

### When does enrichment pay off?

**Investment:**
- Enrichment: ~$2,350 (one-time)
- Firestore: ~$5/month

**Savings:**
- At 10k queries/day: $600/month saved

**Break-even: Less than 1 month**

---

## Scaling Scenarios

| Daily Queries | RAG-Only | Enriched | Savings |
|---------------|----------|----------|---------|
| 1,000 | $75/mo | $20/mo | $55/mo |
| 10,000 | $750/mo | $155/mo | $595/mo |
| 100,000 | $7,500/mo | $1,505/mo | $5,995/mo |

---

## Additional Benefits

Beyond cost savings:

### 1. Latency

| Source | Latency |
|--------|---------|
| RAG | 500-2000ms |
| Firestore | 20-50ms |

**10-40x faster** for structured queries.

### 2. Reliability

- Firestore: 99.999% SLA
- No cold starts
- Predictable performance

### 3. Offline Capability

- Firestore supports offline sync
- Mobile apps can cache enriched data
- Works without internet

### 4. Query Flexibility

With structured data:
- Sort by distance, difficulty, height
- Filter by multiple criteria
- Aggregate (count trails by region)
- Join related entities

RAG can't do these efficiently.

---

## Refresh Strategy

### How often to re-enrich?

| Data Type | Change Frequency | Refresh |
|-----------|------------------|---------|
| Trail stats | Rarely | Monthly |
| Waterfall heights | Never | Never |
| Campground amenities | Occasionally | Monthly |
| Booking windows | Seasonally | Quarterly |
| Alerts/Conditions | Frequently | Real-time (API) |

### Incremental Updates

Use BigQuery change tracking:
```sql
SELECT * FROM nps.places_changes
WHERE change_type IN ('INSERT', 'UPDATE')
```

Only re-enrich changed entities.

**Estimated monthly refresh cost: < $50**

---

## Summary

| Metric | RAG-Only | Enriched API |
|--------|----------|--------------|
| Setup Cost | $0 | ~$2,350 |
| Monthly (10k/day) | $750 | $155 |
| Query Latency | 500-2000ms | 20-50ms |
| Break-even | N/A | < 1 month |
| Year 1 Savings | $0 | ~$7,000 |

**The enriched API pays for itself in less than a month and provides faster, more flexible queries.**
