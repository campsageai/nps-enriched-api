# Enrichment Strategy

## Overview

The enrichment process transforms flat NPS API data into structured, classified, and linked entities using:

1. **NPS API** (BigQuery) - Raw data with IDs, basic descriptions, coordinates
2. **Vertex AI Search Datastore** - Full HTML content from NPS website pages
3. **LLM** - Classification, extraction, and relationship identification

---

## The RAG Advantage

### Why RAG Matters

The NPS API descriptions are often **truncated**. The full website pages contain much more detail.

**API Entry (truncated):**
```json
{
  "title": "Cathedral Lakes Trailhead",
  "listingDescription": "The shimmering waters of Cathedral Lakes rest below
    Cathedral Peak... 0.5 mile to lake..."
}
```

**Website Page (full detail):**
```
Cathedral Lakes Trail
- Distance: 7.6 miles round-trip
- Elevation Gain: 1,000 ft
- Difficulty: Strenuous
- Time: 6-7 hours
- Permit: Not required for day hikes
- Best Season: Late June through October
- Dogs: Not permitted
- Highlights: Alpine lakes, Cathedral Peak views, wildflowers
```

### Datastore Contents

We have **457 Yosemite pages** indexed in Vertex AI Search:

```
gs://campsage-bedrock-pipelines/nps-vertex-ai/yose/metadata.jsonl
```

Each entry includes:
- `url` - The NPS website URL
- `title` - Page title
- Full HTML content stored for retrieval

**Sample URLs indexed:**
- `https://www.nps.gov/places/000/bridalveil-fall-trailhead.htm`
- `https://www.nps.gov/places/000/cathedral-lakes-trailhead.htm`
- `https://www.nps.gov/yose/planyourvisit/valleyhikes.htm`
- `https://www.nps.gov/yose/planyourvisit/waterfalls.htm`

See `samples/yosemite/datastore_urls.json` for the complete list.

---

## Enrichment Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│  Step 1: Load Raw Data from BigQuery                        │
│                                                             │
│  - parks, campgrounds, places, thingstodo, alerts           │
│  - This gives us IDs, coordinates, basic descriptions       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 2: For Each Entity, Query RAG for Full Content        │
│                                                             │
│  RAG Query: "Full trail information for {title}:            │
│    distance, elevation, difficulty, permits, hazards"       │
│                                                             │
│  → Returns full HTML content from indexed pages             │
│  → May return multiple related pages                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 3: LLM Classification                                 │
│                                                             │
│  Input: API entry + RAG content                             │
│  Output: Entity type (TRAIL, WATERFALL, SERVICE, etc.)      │
│                                                             │
│  Also determines:                                           │
│  - Region assignment (valley, tuolumne, etc.)               │
│  - Whether it's a primary entity or a tour stop             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 4: LLM Extraction                                     │
│                                                             │
│  Based on classification, extract structured fields:        │
│                                                             │
│  TRAIL → distance, elevation, difficulty, time, permits     │
│  WATERFALL → height, flow_season, viewing_points            │
│  CAMPGROUND → booking_window, amenities, vehicle_limits     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 5: Relationship Identification                        │
│                                                             │
│  LLM identifies connections:                                │
│  - "This trail passes Vernal Fall" → link trail to waterfall│
│  - "Near Upper Pines Campground" → link trail to campground │
│  - Compute distances using coordinates                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 6: Write to Firestore                                 │
│                                                             │
│  /parks/yose/trails/{trailId}                               │
│  /parks/yose/waterfalls/{id}                                │
│  /parks/yose/campgrounds/{id}                               │
└─────────────────────────────────────────────────────────────┘
```

---

## LLM Prompts

### Classification Prompt

```
You are classifying NPS park entities. Given the title and description,
determine the entity type.

ENTITY TYPES:
- TRAIL: A hiking trail with distance/elevation (not just a trailhead location)
- TRAILHEAD: Starting point for a trail
- WATERFALL: A waterfall feature
- VIEWPOINT: A scenic overlook or viewing area
- CAMPGROUND: A designated camping area
- VISITOR_CENTER: Visitor services building
- SERVICE: Store, gas station, restroom, etc.
- TOUR_STOP: A stop on a self-guided tour (e.g., "Cook's Meadow Tour - Stop 3")
- HISTORIC_SITE: Historic building or location
- MEADOW: A meadow area (not a tour stop about meadows)
- LANDMARK: Major geologic feature (Half Dome, El Capitan)
- ENTRANCE: Park entrance station
- SHUTTLE_STOP: Shuttle bus stop
- OTHER: Doesn't fit other categories

Also determine the REGION:
- valley: Yosemite Valley area
- tuolumne: Tuolumne Meadows and Tioga Road
- glacier-point: Glacier Point area
- wawona: Wawona and Mariposa Grove
- hetch-hetchy: Hetch Hetchy area
- crane-flat: Crane Flat area

INPUT:
Title: {title}
Description: {description}
URL: {url}
Coordinates: {lat}, {lng}

OUTPUT (JSON):
{
  "classification": "TRAIL",
  "region": "valley",
  "confidence": 0.95,
  "reasoning": "Contains distance and elevation data, is a hiking destination"
}
```

### Trail Extraction Prompt

```
Extract structured trail data from the API description and full HTML content.

API DATA:
{api_entry}

FULL HTML CONTENT (from NPS website):
{rag_content}

EXTRACT (JSON):
{
  "name": "string - clean trail name",
  "distance_miles": "number",
  "distance_km": "number",
  "distance_type": "round-trip | one-way | loop",
  "elevation_gain_ft": "number",
  "elevation_gain_m": "number",
  "difficulty": "easy | moderate | strenuous",
  "estimated_time": "string (e.g., '4-6 hours')",
  "trail_type": "out-and-back | loop | point-to-point",
  "highlights": ["array of notable features"],
  "hazards": ["array of warnings"],
  "best_season": ["array of seasons"],
  "permit_required": "boolean",
  "permit_type": "string or null",
  "dogs_allowed": "boolean",
  "wheelchair_accessible": "boolean",
  "water_sources": ["array of water locations"],
  "waterfalls": ["array of waterfall names on trail"],
  "related_trails": ["array of connecting trail names"]
}

If a field cannot be determined from the content, use null.
```

### Waterfall Extraction Prompt

```
Extract structured waterfall data.

API DATA:
{api_entry}

FULL HTML CONTENT:
{rag_content}

EXTRACT (JSON):
{
  "name": "string",
  "height_ft": "number",
  "height_m": "number",
  "sections": [
    {"name": "Upper Falls", "height_ft": 1430}
  ],
  "flow_season": {
    "start_month": "string",
    "end_month": "string",
    "peak_month": "string"
  },
  "viewing_trails": ["array of trail IDs/names for viewing"],
  "viewing_points": ["array of roadside/accessible viewing spots"],
  "accessible_viewing": "boolean",
  "special_events": ["e.g., 'firefall in February'"]
}
```

---

## Agent Implementation

The enrichment agent has access to these tools:

```python
# Tools available to the enrichment agent:

def nps_get_places(park_code: str) -> list:
    """Get all places from BigQuery for a park."""

def nps_get_campgrounds(park_code: str) -> list:
    """Get all campgrounds from BigQuery."""

def nps_get_thingstodo(park_code: str) -> list:
    """Get all thingstodo from BigQuery."""

def vertex_ai_search(query: str, park_code: str) -> str:
    """Query the RAG datastore for full content."""

def firestore_write(collection: str, doc_id: str, data: dict):
    """Write enriched document to Firestore."""
```

### Agent Loop

```python
async def enrich_park(park_code: str):
    """Main enrichment loop for a park."""

    # 1. Load all raw data
    places = nps_get_places(park_code)
    campgrounds = nps_get_campgrounds(park_code)
    thingstodo = nps_get_thingstodo(park_code)

    # 2. Process each entity
    for place in places:
        # Classify
        classification = await classify_entity(place)

        # If it's a trail or waterfall, get more detail via RAG
        if classification in ['TRAIL', 'WATERFALL']:
            rag_content = vertex_ai_search(
                f"Full information for {place['title']}",
                park_code
            )
            enriched = await extract_structured_data(
                place,
                rag_content,
                classification
            )
        else:
            enriched = await extract_structured_data(place, None, classification)

        # Write to appropriate collection
        collection = classification_to_collection(classification)
        firestore_write(
            f"parks/{park_code}/{collection}",
            enriched['id'],
            enriched
        )

    # 3. Compute relationships
    await compute_nearby_relationships(park_code)
```

---

## When to Use RAG

RAG is expensive. Use it selectively:

| Entity Type | Use RAG? | Reason |
|-------------|----------|--------|
| TRAIL | Yes | Need distance, elevation, difficulty |
| WATERFALL | Yes | Need height, flow season |
| CAMPGROUND | Maybe | API usually has good data |
| VIEWPOINT | Maybe | May need viewing details |
| SERVICE | No | Basic info sufficient |
| TOUR_STOP | No | Just classification needed |
| SHUTTLE_STOP | No | Just coordinates needed |

### RAG Query Strategy

```python
def should_use_rag(entity: dict, classification: str) -> bool:
    """Determine if RAG is needed for this entity."""

    # Always use RAG for trails and waterfalls
    if classification in ['TRAIL', 'WATERFALL']:
        return True

    # Use RAG if description seems truncated
    if len(entity.get('listingDescription', '')) < 200:
        return True

    # Use RAG if key fields are missing
    if classification == 'TRAIL':
        desc = entity.get('listingDescription', '').lower()
        has_distance = any(x in desc for x in ['mile', 'km', 'feet'])
        has_difficulty = any(x in desc for x in ['easy', 'moderate', 'strenuous'])
        if not (has_distance and has_difficulty):
            return True

    return False
```

---

## Cost Optimization

### Enrichment Cost (One-Time)

For Yosemite (239 places + 15 campgrounds + 13 thingstodo):

- RAG queries: ~100 (only for trails/waterfalls) × $0.0025 = $0.25
- LLM calls: ~270 classifications + ~100 extractions = ~$2-3
- **Total enrichment cost: ~$3-5 per park**

### Serving Cost (Ongoing)

After enrichment:
- 80% of queries → Firestore: ~free
- 20% of queries → RAG fallback: $0.0025 each

**Monthly savings at 10k queries/day: ~$600**
