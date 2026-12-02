# Artificial Intelligence Credits & Architecture Attribution

This project was designed and implemented using AI-assisted software engineering.

- **AI Agent Platform:** **Google Antigravity** (Advanced Agentic Coding)
- **Core AI Model:** **Google Gemini 2.5 Pro**
- **Author & System Architect:** **Marco Panista** (`mrpan-group` / `mr-pan73`)

---

## Architectural Breakdown & AI-Developed Components

### 1. Offline Geospatial Indexing (`it.mrpan.terrae.data.GeoCountryIndex`)
- **Data Source:** Natural Earth `countries.geojson` bundled directly in `app/src/main/assets/countries.geojson` for 100% offline reverse geocoding.
- **Algorithms:**
  - **GeoJSON Feature Parsing:** Extracts outer polygon rings (`Polygon` and `MultiPolygon`) and resolves ISO-3166 alpha-2 codes with fallbacks (`ISO_A2_EH`, `ADM0_A3`) when `ISO_A2` is `-99`.
  - **Bounding-Box Prefiltering:** Precomputes axis-aligned `BoundingBox` bounds per country to reject non-matching polygons in O(1) before running geometry checks.
  - **Ray-Casting Point-in-Polygon:** Implements `isPointInRing(lat, lon, ring)` with longitude normalization (`[-180, 180]`) for fast, zero-dependency coordinate-to-country lookup.

### 2. Android 12+ MediaStore & EXIF Location Scanner (`it.mrpan.terrae.data.PhotoExifScanner`)
- **MediaStore Querying:** Scans `MediaStore.Images.Media.EXTERNAL_CONTENT_URI` ordered by `DATE_TAKEN DESC` on `Dispatchers.IO` with coroutine cancellation support and periodic progress callbacks.
- **Unredacted GPS Access (Android 12+ / minSdk 31):** Uses `MediaStore.setRequireOriginal(baseUri)` when `ACCESS_MEDIA_LOCATION` is granted, with graceful `SecurityException` / `UnsupportedOperationException` fallback.
- **EXIF Extraction & Aggregation:** Uses `androidx.exifinterface.media.ExifInterface` to extract WGS84 coordinates and capture timestamps, then aggregates `TravelStats` (country counts, world share percentage, continent counts, `YearSummary` trip estimates, and `QuizQuestion` pools).

### 3. Local Persistence & State Management (`VisitStorage`, `TerraeViewModel`, `TerraeModels`)
- **Domain Models (`TerraeModels.kt`):** Immutable Kotlin data classes (`LatLon`, `BoundingBox`, `CountryPolygon`, `PhotoVisit`, `VisitedCountry`, `YearSummary`, `QuizQuestion`, `TravelStats`).
- **Persistence (`VisitStorage.kt`):** Local storage for manually toggled visited countries and cached scan state.
- **ViewModel (`TerraeViewModel.kt`):** `AndroidViewModel` orchestrating permission-aware photo scanning, manual country toggles, and reactive UI state.

### 4. Jetpack Compose UI & Custom Canvas Projections (`it.mrpan.terrae.ui.*`)
- **Material 3 Theme (`TerraeTheme.kt`):** Custom color palette (`TerraeColors`) and typography tailored for dark/atlas presentation.
- **Interactive World Map (`WorldMapScreen.kt`):** Custom Compose `Canvas` map projections rendering country polygons from `GeoCountryIndex`, highlighting visited vs. unvisited territories with pan/zoom interaction.
- **Passport Screen (`PassportScreen.kt`):** Country passport stamps, world coverage metrics, continent breakdown, and manual country selection.
- **Timeline & Quiz Screens (`YearsAndQuizScreens.kt`):** `YearsScreen` for chronological travel summaries and `WhereWasIScreen` for an interactive photo-location quiz built from the user's geotagged library.

### 5. Automated Verification (`GeoAndStatsTest.kt`)
- JVM unit tests validating `countries.geojson` parsing, point-in-polygon lookups across major cities and international waters, and `PhotoExifScanner.buildTravelStats` aggregation logic.
