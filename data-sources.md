# Data Sources

## Overview

The enriched API is built from multiple data sources:

| Source | Type | Content | Update Frequency |
|--------|------|---------|------------------|
| BigQuery `nps.*` | Structured | API data (parks, places, campgrounds) | Weekly snapshots |
| Vertex AI Search | Unstructured | Full HTML from NPS website | Periodic crawl |
| NPS API (live) | Structured | Real-time alerts, events | On-demand |

---

## BigQuery Dataset: `campsage-bedrock:nps`

Contains all NPS API data with dated snapshots and views pointing to latest.

### Tables

| Table | Description | Yosemite Count |
|-------|-------------|----------------|
| `parks` | Basic park information | 1 |
| `campgrounds` | Campground details | 15 |
| `places` | Points of interest | 239 |
| `thingstodo` | Activities (generic) | 13 |
| `alerts` | Current closures/warnings | 1 |
| `visitorcenters` | Visitor center info | 4 |
| `articles` | News and science articles | ~20 |
| `events` | Scheduled events | Variable |

### Schema Highlights

**parks** - Core park data:
```json
{
  "parkCode": "yose",
  "fullName": "Yosemite National Park",
  "description": "...",
  "images": [...],
  "entranceFees": [...],
  "operatingHours": [...],
  "activities": [...],
  "topics": [...]
}
```

**places** - Points of interest (UNCLASSIFIED):
```json
{
  "id": "...",
  "title": "Cathedral Lakes Trailhead",
  "listingDescription": "The shimmering waters...",  // Often truncated
  "latitude": 37.8726,
  "longitude": -119.3747,
  "url": "https://www.nps.gov/places/000/cathedral-lakes-trailhead.htm",
  "relatedParks": [{"parkCode": "yose", ...}],
  "images": [...]
}
```

**campgrounds** - Well-structured camping data:
```json
{
  "id": "...",
  "name": "Upper Pines Campground",
  "parkCode": "yose",
  "numberOfSitesReservable": 235,
  "fees": [...],
  "amenities": {
    "potableWater": "Yes",
    "toilets": ["Flush Toilets"],
    "foodStorageLockers": "Yes"
  },
  "accessibility": {
    "rvAllowed": 1,
    "rvMaxLength": 35
  },
  "reservationUrl": "https://www.recreation.gov/..."
}
```

**thingstodo** - Generic activities (NOT specific trails):
```json
{
  "id": "...",
  "title": "Hiking in Yosemite",  // Generic!
  "shortDescription": "Over 750 miles of trails...",
  "activities": [{"name": "Hiking", "id": "..."}],
  "relatedParks": [...]
}
```

### Snapshot Strategy

BigQuery maintains dated snapshots:
- `parks_20260105` - January 5 snapshot
- `parks_20260111` - January 11 snapshot
- `parks` (view) → Points to latest snapshot

Change tracking views available:
- `events_changes` - Shows INSERT/UPDATE/DELETE between snapshots
- `activities_changes`

---

## Vertex AI Search Datastore

Contains full HTML content from NPS website pages for RAG enrichment.

### Location

```
gs://campsage-bedrock-pipelines/nps-vertex-ai/{parkCode}/metadata.jsonl
```

### Contents

Each line in metadata.jsonl:
```json
{
  "jsonData": "{\"url\":\"https://www.nps.gov/places/000/cathedral-lakes-trailhead.htm\",\"title\":\"Place: Cathedral Lakes Trailhead\"}"
}
```

Full HTML content stored separately and indexed for retrieval.

### Yosemite Coverage

**457 pages indexed** including:

| Page Type | Count | Example |
|-----------|-------|---------|
| Places | ~200 | `/places/000/bridalveil-fall-trailhead.htm` |
| Things To Do | 13 | `/thingstodo/hiking-in-yosemite.htm` |
| Plan Your Visit | ~50 | `/yose/planyourvisit/valleyhikes.htm` |
| Articles | ~100 | `/articles/000/...` |
| Learn/Nature | ~50 | `/yose/learn/nature/...` |

### Key Pages for Enrichment

These pages contain the detailed data missing from the API:

**Trail Statistics:**
- `/yose/planyourvisit/valleyhikes.htm` - 10 Valley trails with full stats
- `/yose/planyourvisit/tmhikes.htm` - 11 Tuolumne trails with full stats
- `/yose/planyourvisit/gphikes.htm` - Glacier Point trails
- `/yose/planyourvisit/wawona-hikes.htm` - Wawona trails

**Waterfall Data:**
- `/yose/planyourvisit/waterfalls.htm` - All waterfalls with heights

**Camping Information:**
- `/yose/planyourvisit/camping.htm` - Booking windows, tips
- `/yose/planyourvisit/campsite-selection.htm` - Site details

**Conditions:**
- `/yose/planyourvisit/conditions.htm` - Current road/trail status

---

## NPS API (Live)

For real-time data that changes frequently.

### Endpoints

| Endpoint | Use Case |
|----------|----------|
| `/alerts` | Current closures, warnings |
| `/events` | Scheduled ranger programs |

### When to Use Live API vs Stored Data

| Data Type | Source | Reason |
|-----------|--------|--------|
| Trail info | BigQuery + RAG | Stable, rarely changes |
| Campground amenities | BigQuery | Stable |
| Current alerts | Live API | Changes frequently |
| Today's events | Live API | Time-sensitive |
| Road conditions | Live API | Changes with weather |

---

## Data Quality Issues

### Places Table Problems

1. **No Classification**
   - All 239 entries are just "places"
   - Mix of trails, viewpoints, services, tour stops
   - Cannot filter by type

2. **Truncated Descriptions**
   - Many descriptions cut off mid-sentence
   - Missing key data (distance, elevation)

3. **Inconsistent Naming**
   - "Cathedral Lakes Trailhead" vs "Cathedral Lakes Trail"
   - "Bridalveil Fall Trailhead" vs "Bridalveil Fall Viewing Area"

### ThingsToDo Table Problems

1. **Too Generic**
   - "Hiking in Yosemite" instead of specific trails
   - "Camping" instead of campground details

2. **Missing Trail Data**
   - No specific trail entries with stats
   - Website has detailed trail pages, API doesn't expose them

### What Enrichment Fixes

| Problem | Solution |
|---------|----------|
| No classification | LLM classifies each entity |
| Truncated descriptions | RAG retrieves full content |
| Missing trail stats | LLM extracts from RAG content |
| No relationships | LLM identifies + compute distances |
| Generic thingstodo | Skip, use places + RAG instead |

---

## Sample Data

See `samples/` directory for real data:

```
samples/
├── yosemite/
│   ├── park.json           # Full park record
│   ├── campgrounds.json    # 5 campground records
│   ├── places.json         # 10 place records (unclassified)
│   ├── thingstodo.json     # All 13 generic activities
│   ├── alerts.json         # Current alerts
│   ├── visitorcenters.json # All 4 visitor centers
│   └── datastore_urls.json # All 457 indexed URLs
│
└── hotsprings/
    ├── park.json           # Different park for comparison
    ├── campgrounds.json    # 1 campground
    ├── places.json         # Different place types
    └── thingstodo.json     # Different activities
```

### Comparing Parks

Hot Springs is a useful comparison because it's:
- Smaller (fewer entities)
- Different type (urban, thermal springs vs wilderness)
- Different activities (bathhouses vs hiking)

This helps ensure the enrichment system works across park types.
