# Enriched NPS API Design

## Design Philosophy

The API is organized around **how visitors think about planning trips**, not how databases are structured:

1. **Where should I go?** → Regions
2. **What can I do there?** → Activities (hiking, camping, etc.)
3. **What features are there?** → Waterfalls, viewpoints, etc.
4. **What's open right now?** → Conditions

This mirrors the NPS website structure under "Plan Your Visit".

---

## API Endpoints

### Parks Overview

```
GET /api/v2/parks/{parkCode}

Response:
{
  "parkCode": "yose",
  "name": "Yosemite National Park",
  "description": "...",
  "summary": {
    "regions": 7,
    "trails": 45,
    "campgrounds": 15,
    "waterfalls": 10,
    "visitorCenters": 4
  },
  "currentConditions": {
    "openRoads": 4,
    "closedRoads": 2,
    "activeAlerts": 1
  }
}
```

---

### Regions (Geographic Areas)

Based on NPS "Places to Go" organization.

```
GET /api/v2/parks/{parkCode}/regions

Response:
[
  {
    "id": "valley",
    "name": "Yosemite Valley",
    "description": "World famous for its impressive waterfalls, meadows, cliffs...",
    "elevation_ft": 4000,
    "highlights": ["Half Dome", "Yosemite Falls", "El Capitan"],
    "counts": {
      "trails": 10,
      "campgrounds": 4,
      "waterfalls": 6,
      "viewpoints": 5
    }
  },
  {
    "id": "tuolumne",
    "name": "Tuolumne Meadows",
    "description": "Large, open sub-alpine meadow surrounded by peaks...",
    "elevation_ft": 8600,
    "seasonalAccess": {
      "road": "Tioga Road",
      "typicalOpening": "late May",
      "typicalClosing": "November"
    }
  }
]
```

```
GET /api/v2/parks/{parkCode}/regions/{regionId}

Response:
{
  "id": "valley",
  "name": "Yosemite Valley",
  "description": "...",
  "trails": [
    {"id": "mist-trail", "name": "Mist Trail", "difficulty": "strenuous"},
    {"id": "mirror-lake", "name": "Mirror Lake Loop", "difficulty": "easy"}
  ],
  "campgrounds": [
    {"id": "upper-pines", "name": "Upper Pines", "status": "open"}
  ],
  "waterfalls": [
    {"id": "yosemite-falls", "name": "Yosemite Falls", "height_ft": 2425}
  ],
  "services": [
    {"type": "store", "name": "Village Store"},
    {"type": "gas", "name": "Yosemite Village Gas"}
  ]
}
```

---

### Trails (Hiking)

Enriched from NPS website trail pages with full statistics.

```
GET /api/v2/parks/{parkCode}/trails
    ?region=valley           # Filter by region
    ?difficulty=easy         # easy | moderate | strenuous
    ?maxMiles=5             # Maximum distance
    ?maxElevation=1000      # Maximum elevation gain
    ?hasWaterfall=true      # Passes a waterfall
    ?permitRequired=false   # Permit requirements

Response:
[
  {
    "id": "bridalveil-fall-trail",
    "name": "Bridalveil Fall Trail",
    "region": "valley",
    "difficulty": "easy",
    "distance": {
      "miles": 0.5,
      "km": 0.8,
      "type": "round-trip"
    },
    "elevation": {
      "gain_ft": 80,
      "gain_m": 24
    },
    "estimatedTime": "30 minutes",
    "trailType": "out-and-back",
    "highlights": ["waterfall", "accessible"],
    "waterfall": {
      "id": "bridalveil-fall",
      "name": "Bridalveil Fall"
    },
    "permitRequired": false,
    "dogsAllowed": false,
    "wheelchairAccessible": true,
    "bestSeason": ["spring", "early-summer"],
    "trailhead": {
      "latitude": 37.716797,
      "longitude": -119.651055,
      "parking": "Bridalveil Fall parking lot"
    }
  }
]
```

```
GET /api/v2/parks/{parkCode}/trails/{trailId}

Response:
{
  "id": "mist-trail",
  "name": "Mist Trail to Vernal Fall",
  "region": "valley",
  "difficulty": "strenuous",
  "distance": {
    "miles": 5.4,
    "km": 8.7,
    "type": "round-trip"
  },
  "elevation": {
    "gain_ft": 1000,
    "gain_m": 305,
    "profile": "steep granite stairs"
  },
  "estimatedTime": "4-6 hours",
  "description": "One of the most popular hikes in Yosemite...",
  "highlights": ["Vernal Fall", "granite stairs", "mist", "rainbow"],
  "waterfalls": [
    {"id": "vernal-fall", "name": "Vernal Fall", "height_ft": 317}
  ],
  "hazards": ["slippery when wet", "steep drop-offs", "crowded"],
  "bestSeason": ["spring", "early-summer"],
  "waterSources": ["Merced River at mile 0.8"],
  "permitRequired": false,
  "nearbyCampgrounds": [
    {"id": "upper-pines", "name": "Upper Pines", "distance_miles": 1.5},
    {"id": "lower-pines", "name": "Lower Pines", "distance_miles": 1.8}
  ],
  "relatedTrails": [
    {"id": "nevada-fall-trail", "name": "Continue to Nevada Fall", "adds_miles": 2.8}
  ]
}
```

---

### Waterfalls

Enriched with heights, flow seasons, and viewing information.

```
GET /api/v2/parks/{parkCode}/waterfalls
    ?region=valley
    ?minHeight=500
    ?flowingSeason=may

Response:
[
  {
    "id": "yosemite-falls",
    "name": "Yosemite Falls",
    "region": "valley",
    "height": {
      "total_ft": 2425,
      "total_m": 740,
      "sections": [
        {"name": "Upper Yosemite Fall", "height_ft": 1430},
        {"name": "Middle Cascades", "height_ft": 675},
        {"name": "Lower Yosemite Fall", "height_ft": 320}
      ]
    },
    "flowSeason": {
      "start": "November",
      "end": "July",
      "peak": "May"
    },
    "viewingTrails": [
      {"id": "lower-yosemite-fall-trail", "type": "base view", "accessible": true},
      {"id": "yosemite-falls-trail", "type": "top view", "difficulty": "strenuous"}
    ],
    "viewingPoints": [
      {"name": "Sentinel Bridge", "type": "roadside"},
      {"name": "Cook's Meadow", "type": "meadow"}
    ],
    "accessibleViewing": true
  }
]
```

---

### Campgrounds

Enriched with booking information and nearby attractions.

```
GET /api/v2/parks/{parkCode}/campgrounds
    ?region=valley
    ?open=true              # Currently open
    ?rv=true               # RV compatible
    ?reservable=true

Response:
[
  {
    "id": "upper-pines",
    "name": "Upper Pines Campground",
    "region": "valley",
    "status": "open",
    "reservation": {
      "type": "5-month-advance",
      "releaseDay": "15th of each month",
      "releaseTime": "7:00 AM Pacific",
      "url": "https://www.recreation.gov/camping/campgrounds/232447",
      "tips": "Sells out within minutes of release"
    },
    "sites": {
      "total": 235,
      "reservable": 235,
      "firstComeFirstServe": 0
    },
    "fees": {
      "perNight": 36,
      "currency": "USD"
    },
    "amenities": {
      "flushToilets": true,
      "potableWater": true,
      "showers": false,
      "dumpStation": true,
      "bearLockers": true,
      "firePits": true,
      "cellService": "limited"
    },
    "vehicleLimits": {
      "rvMaxLength_ft": 35,
      "trailerMaxLength_ft": 35
    },
    "nearbyTrails": [
      {"id": "mist-trail", "name": "Mist Trail", "distance_miles": 1.5},
      {"id": "mirror-lake", "name": "Mirror Lake", "distance_miles": 0.8}
    ],
    "nearbyServices": [
      {"type": "store", "name": "Curry Village Store", "distance_miles": 0.5},
      {"type": "showers", "name": "Curry Village", "distance_miles": 0.5}
    ]
  }
]
```

---

### Conditions (Real-Time Status)

```
GET /api/v2/parks/{parkCode}/conditions

Response:
{
  "lastUpdated": "2026-01-21T10:00:00Z",
  "roads": [
    {
      "id": "tioga-road",
      "name": "Tioga Road (Highway 120)",
      "status": "closed",
      "reason": "seasonal snow",
      "typicalOpening": "late May",
      "affectedRegions": ["tuolumne"],
      "affectedCampgrounds": ["tuolumne-meadows", "white-wolf"],
      "affectedTrails": ["cathedral-lakes", "glen-aulin", "lembert-dome"]
    }
  ],
  "trails": [
    {
      "id": "four-mile-trail",
      "name": "Four Mile Trail",
      "status": "closed",
      "reason": "rockfall damage",
      "detour": "Use Glacier Point Road"
    }
  ],
  "campgrounds": [
    {"id": "upper-pines", "status": "open"},
    {"id": "lower-pines", "status": "closed", "reason": "seasonal"}
  ],
  "alerts": [
    {
      "id": "alert-123",
      "category": "closure",
      "title": "Tioga Road Closed",
      "description": "...",
      "affectedAreas": ["tuolumne"]
    }
  ]
}
```

---

### Trip Planning (LLM-Assisted)

```
GET /api/v2/parks/{parkCode}/plan/suggest
    ?days=3
    ?interests=hiking,waterfalls
    ?difficulty=moderate
    ?hasKids=true
    ?startDate=2026-06-15

Response:
{
  "recommendation": {
    "region": "valley",
    "campground": {
      "id": "upper-pines",
      "bookingTip": "Reserve on March 15th at 7am Pacific"
    }
  },
  "itinerary": [
    {
      "day": 1,
      "theme": "Valley Icons",
      "activities": [
        {
          "time": "morning",
          "type": "hike",
          "trail": {"id": "bridalveil-fall-trail", "name": "Bridalveil Fall"},
          "duration": "1 hour"
        },
        {
          "time": "afternoon",
          "type": "hike",
          "trail": {"id": "lower-yosemite-fall", "name": "Lower Yosemite Fall"},
          "duration": "1.5 hours"
        },
        {
          "time": "evening",
          "type": "scenic",
          "location": "Tunnel View for sunset"
        }
      ]
    }
  ],
  "tips": [
    "June waterfalls are at peak flow",
    "Start early to avoid crowds",
    "Bear canisters required in wilderness"
  ]
}
```

---

## Classification Taxonomy

How entities are classified from raw NPS data:

```
HIKING
├── TRAIL                    # Actual hiking trails with distance/elevation
│   ├── day_hike
│   ├── backpacking
│   └── nature_walk
├── TRAILHEAD               # Starting points
└── VIEWPOINT               # Destinations (no significant hiking)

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
├── EV_CHARGING
└── BIKE_RENTAL

TOURS
├── SELF_GUIDED_TOUR        # Tour stops (e.g., Cook's Meadow Tour)
├── RANGER_PROGRAM
└── AUDIO_TOUR

LANDMARKS
├── GEOLOGIC_FEATURE        # Half Dome, El Capitan
├── HISTORIC_SITE
├── MEADOW
└── GROVE

ACCESS_POINTS
├── ENTRANCE
├── SHUTTLE_STOP
└── PARKING
```

---

## Data Model (Firestore)

```
firestore/
├── parks/{parkCode}/
│   ├── info                 # Basic park data
│   ├── regions/{regionId}   # Geographic areas
│   ├── trails/{trailId}     # Enriched trail data
│   ├── waterfalls/{id}      # Enriched waterfall data
│   ├── campgrounds/{id}     # Enriched campground data
│   ├── viewpoints/{id}
│   ├── services/{id}
│   └── conditions           # Real-time status (updated frequently)
│
└── lookup/                  # Cross-reference indexes
    ├── trailsByDifficulty/
    ├── trailsByRegion/
    └── campgroundsByRegion/
```
