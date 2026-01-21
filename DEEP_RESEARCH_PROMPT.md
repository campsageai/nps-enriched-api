# Deep Research Prompt: NPS Enriched API Architecture

## Context

I'm building an **enriched API layer** on top of the National Park Service (NPS) public API. The goal is to transform flat, generic government data into a structured, visitor-centric API that mirrors how people actually plan park visits. This is for an AI agent that helps users plan national park trips.

## The Problem I'm Solving

The official NPS API has significant limitations:

1. **No Classification**: The `places` endpoint returns 239 entries for Yosemite with no distinction between trails, waterfalls, viewpoints, services, tour stops, etc. They're all just "places."

2. **Truncated Descriptions**: API descriptions are often cut off mid-sentence, missing critical data like trail distance, elevation gain, and difficulty ratings.

3. **Generic Activities**: The `thingstodo` endpoint returns entries like "Hiking in Yosemite" instead of specific trails with statistics. There are only 13 generic activities for all of Yosemite.

4. **No Relationships**: There's no way to query "campgrounds near Mist Trail" or "waterfalls affected by this road closure" - entities exist in isolation.

5. **No Regional Organization**: The NPS website organizes content by region (Yosemite Valley, Tuolumne Meadows, Glacier Point, etc.) but the API doesn't expose this structure.

## My Current Data Assets

### BigQuery Dataset (`campsage-bedrock:nps`)
I have the complete NPS API data loaded into BigQuery with weekly snapshots:
- `parks` - 470+ national parks
- `places` - Points of interest (239 for Yosemite, unclassified)
- `campgrounds` - Camping locations with amenities
- `thingstodo` - Generic activities
- `alerts` - Current closures/warnings
- `articles` - News and educational content
- `multimedia_audio`, `multimedia_videos`, `multimedia_galleries` - Media assets
- `people` - Notable historical figures
- `parkinglots`, `visitorcenters`, `feespasses`, etc.

### Vertex AI Search Datastore
I've crawled and indexed the full HTML content from NPS website pages:
- **457 pages indexed for Yosemite** including detailed trail pages
- Stored at: `gs://campsage-bedrock-pipelines/nps-vertex-ai/{parkCode}/`
- This is critical because the website has data the API doesn't expose

For example, the NPS website page `/yose/planyourvisit/valleyhikes.htm` contains a table with 10 Valley trails including:
- Exact distances (round-trip)
- Elevation gain in feet
- Difficulty ratings (Easy/Moderate/Strenuous)
- Estimated hiking times

This data does NOT exist in the API.

## My Proposed Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Raw NPS API Data (BigQuery)                                │
│  - Flat, unclassified, truncated                            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  LLM Enrichment Agent (One-Time Process)                    │
│                                                             │
│  For each entity:                                           │
│  1. Load from BigQuery                                      │
│  2. Query RAG datastore for full HTML content               │
│  3. LLM classifies entity type (TRAIL, WATERFALL, etc.)     │
│  4. LLM extracts structured fields based on type            │
│  5. LLM identifies relationships to other entities          │
│  6. Compute distances using coordinates                     │
│  7. Write enriched data to Firestore                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Firestore (Enriched API - Serving Layer)                   │
│                                                             │
│  /parks/{parkCode}/                                         │
│    /regions/{regionId}     - Geographic areas               │
│    /trails/{trailId}       - Classified + enriched trails   │
│    /waterfalls/{id}        - Heights, flow seasons          │
│    /campgrounds/{id}       - Booking info, nearby trails    │
│    /viewpoints/{id}                                         │
│    /services/{id}                                           │
│    /conditions             - Real-time status               │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Query Router                                               │
│                                                             │
│  80% Structured queries → Firestore (cheap, fast)           │
│     "Easy hikes under 2 miles"                              │
│     "Campgrounds with showers"                              │
│     "Waterfalls over 500 feet"                              │
│                                                             │
│  20% Semantic queries → RAG fallback (expensive)            │
│     "Best hike for sunset photos"                           │
│     "Family-friendly waterfall experience"                  │
│     "Where did John Muir explore"                           │
└─────────────────────────────────────────────────────────────┘
```

## The Classification Taxonomy

I need to classify the 239 Yosemite "places" into categories:

```
HIKING
├── TRAIL                    # Actual hiking trails with stats
├── TRAILHEAD               # Starting points for trails
└── VIEWPOINT               # Scenic overlooks

WATER_FEATURES
├── WATERFALL
├── LAKE
└── RIVER_ACCESS

CAMPING
├── CAMPGROUND
├── BACKCOUNTRY_SITE
└── GROUP_SITE

SERVICES
├── VISITOR_CENTER
├── GAS_STATION
├── STORE
├── RESTROOM
└── SHUTTLE_STOP

TOURS
├── SELF_GUIDED_TOUR        # e.g., "Cook's Meadow Tour - Stop 3"
├── RANGER_PROGRAM
└── AUDIO_TOUR

LANDMARKS
├── GEOLOGIC_FEATURE        # Half Dome, El Capitan
├── HISTORIC_SITE
├── MEADOW
└── GROVE
```

## Cost Economics

This is a key driver for the architecture:

| Approach | Cost per 1,000 queries |
|----------|------------------------|
| RAG (Vertex AI Search) | ~$2.50 |
| Firestore read | ~$0.0006 |

**At 10,000 queries/day:**
- All RAG: $750/month
- 80% Firestore / 20% RAG: $155/month
- **Savings: ~$600/month (80%)**

**One-time enrichment cost:**
- ~$3-5 per park
- ~$2,350 for all 470 NPS units
- **Break-even: Less than 1 month**

## What I Want to Research

### 1. Enrichment Strategy
- What's the optimal LLM prompt structure for entity classification?
- Should I use a two-pass approach (classify first, then extract) or single-pass?
- How do I handle entities that could be multiple types (e.g., a trailhead that's also a viewpoint)?
- What confidence threshold should trigger human review?

### 2. RAG Integration
- When exactly should the enrichment agent query RAG vs. rely on API data alone?
- How do I match API entities to their corresponding website pages when URLs don't align perfectly?
- Should I pre-process the HTML to extract structured data before LLM processing?

### 3. Relationship Modeling
- How should I model many-to-many relationships (trail passes multiple waterfalls)?
- Should relationships be bidirectional in Firestore or computed at query time?
- How do I handle "nearby" relationships - pre-compute at fixed radii or query-time calculation?

### 4. Data Quality & Consistency
- How do I handle conflicting information between API and website?
- What's my strategy for entities that exist on the website but not in the API?
- How do I ensure consistent region assignment when the NPS doesn't use consistent boundaries?

### 5. Scaling Considerations
- Should I enrich all 470 parks upfront or on-demand?
- How do I handle parks with very different characteristics (urban Hot Springs vs wilderness Yosemite)?
- What's the refresh strategy for data that changes (alerts, events, conditions)?

### 6. Query Router Design
- How do I reliably classify incoming queries as structured vs. semantic?
- What happens when a structured query returns no results - auto-fallback to RAG?
- Should the router be rule-based, ML-based, or LLM-based?

### 7. API Design Philosophy
- Should the enriched API exactly mirror NPS website structure or optimize for agent queries?
- How do I handle the trip planning endpoint - full LLM generation or template-based?
- What's the right balance between pre-computed data and query-time enrichment?

## Sample Data Available

I have complete API exports for two contrasting parks:

**Yosemite (complex wilderness park):**
- 239 places, 15 campgrounds, 13 thingstodo
- 201 articles, 163 videos, 50 galleries
- 457 website pages indexed for RAG

**Hot Springs (small urban park):**
- 39 places, 1 campground, 36 thingstodo
- 41 articles, 56 videos, 76 galleries
- Different entity types (bathhouses, thermal features)

## Key Questions for Deep Research

1. **Is the LLM + RAG enrichment approach the right architecture, or is there a better way to solve this problem?**

2. **What are the failure modes I should anticipate?** (classification errors, missing data, stale information, etc.)

3. **How should the enrichment agent handle ambiguity?** For example, "Cathedral Lakes Trailhead" - is this a TRAILHEAD or should it be enriched as a TRAIL with full statistics?

4. **What's the optimal Firestore document structure for the queries I need to support?** Should I denormalize heavily or use subcollections?

5. **How do I validate enrichment quality at scale?** I can't manually review 470 parks × 200+ entities each.

6. **What's the right abstraction for the "conditions" data that changes frequently?** Should this bypass Firestore entirely and hit the live NPS API?

7. **Are there existing solutions or patterns for this type of data enrichment pipeline?** Am I reinventing something that already exists?

8. **What's the best way to handle the 20% of queries that need RAG?** Should the agent try Firestore first and fall back, or should there be upfront query classification?

## Repository

All documentation and sample data: https://github.com/campsageai/nps-enriched-api

## What I Need From This Research

I want to deeply explore:
- Architecture validation or alternatives
- Implementation patterns and best practices
- Potential pitfalls and how to avoid them
- Concrete recommendations for the enrichment pipeline
- Query routing strategies
- Data modeling decisions for Firestore

Please analyze this problem thoroughly and provide detailed, actionable recommendations.
