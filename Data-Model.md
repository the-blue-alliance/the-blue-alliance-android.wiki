# Data Model

The app uses a three-layer data model to separate API contracts, database schema, and UI-facing business logic.

## The three layers

```
DTOs (API)  →  Entities (Room)  →  Domain Models (UI)
```

| Layer | Location | Purpose |
|-------|----------|---------|
| **DTOs** | `data/remote/dto/` | Match the TBA API JSON shape. Deserialized by KotlinX Serialization. |
| **Entities** | `data/local/entity/` | Define the Room database schema. Stored in SQLite. |
| **Domain models** | `domain/model/` | Clean data classes consumed by ViewModels and Compose UI. |

Conversion between layers uses extension functions in `data/mappers/Mappers.kt`.

## DTOs

DTOs use `@Serializable` and `@SerialName` to map the TBA API's snake_case JSON keys to camelCase Kotlin properties. Fields default to `null` for optional API data.

```kotlin
@Serializable
data class EventDto(
    val key: String,
    val name: String,
    @SerialName("event_code") val eventCode: String,
    val year: Int,
    @SerialName("short_name") val shortName: String? = null,
    @SerialName("event_type") val eventType: Int? = null,
    val district: DistrictDto? = null,
    val webcasts: List<WebcastDto>? = null,
    // ...
)
```

**DTOs:** `TeamDto`, `EventDto`, `MatchDto`, `AwardDto`, `RankingDto` (with `RankingItemDto`), `EventAllianceDto`, `DistrictDto`, `DistrictRankingDto`, `MediaDto`, `EventDistrictPointsDto`, `WebcastDto`, `MatchVideoDto`, `ApiStatusDto`

## Entities

Entities use Room's `@Entity` annotation with string primary keys matching TBA key format (e.g., `"2024cmp"`, `"frc254"`). Complex fields like lists and nested objects are stored as JSON strings.

```kotlin
@Entity(tableName = "matches")
data class MatchEntity(
    @PrimaryKey val key: String,
    val eventKey: String,
    val compLevel: String,
    val matchNumber: Int,
    val setNumber: Int,
    val redTeamKeys: String,      // Comma-separated: "frc254,frc1678,frc971"
    val redScore: Int,
    val blueTeamKeys: String,     // Comma-separated
    val blueScore: Int,
    val scoreBreakdown: String?,  // Full JSON object as string
    val videos: String?,          // JSON array as string
)
```

Some entities use composite primary keys for join-like tables:

```kotlin
@Entity(
    tableName = "rankings",
    primaryKeys = ["eventKey", "teamKey"],
)
data class RankingEntity(
    val eventKey: String,
    val teamKey: String,
    val rank: Int,
    // ...
)
```

**Entities (13 total):** `TeamEntity`, `EventEntity`, `MatchEntity`, `AwardEntity`, `RankingEntity`, `AllianceEntity`, `DistrictEntity`, `DistrictRankingEntity`, `MediaEntity`, `EventTeamEntity`, `FavoriteEntity`, `SubscriptionEntity`, `EventDistrictPointsEntity`

## Domain models

Domain models are plain Kotlin data classes with no framework annotations. They use richer types than entities — for example, `List<String>` instead of comma-separated strings, and `List<Webcast>` instead of JSON strings.

```kotlin
data class Match(
    val key: String,
    val eventKey: String,
    val compLevel: String,
    val matchNumber: Int,
    val setNumber: Int,
    val redTeamKeys: List<String>,
    val blueTeamKeys: List<String>,
    val redScore: Int,
    val blueScore: Int,
    val winningAlliance: String?,
    val scoreBreakdown: String? = null,
    val videos: String? = null,
    // ...
)
```

Computed properties are defined as extension functions:

```kotlin
/** Short label for list rows, e.g. "Q1", "SF2-1", "F1-1" */
val Match.shortLabel: String get() = when (compLevel) {
    "qm" -> "Q$matchNumber"
    "sf" -> "SF$setNumber-$matchNumber"
    "f"  -> "F$setNumber-$matchNumber"
    else -> "$compLevel$setNumber-$matchNumber"
}
```

**Domain models:** `Team`, `Event`, `Match`, `Award`, `Alliance`, `Ranking`, `District`, `DistrictRanking`, `Media`, `Favorite`, `Subscription`, `EventDistrictPoints`, `Webcast`

## Mapping pattern

All conversions are extension functions in `data/mappers/Mappers.kt`:

- **`DtoType.toEntity()`** — converts an API response object to a Room entity
- **`EntityType.toDomain()`** — converts a Room entity to a domain model

```kotlin
// DTO → Entity: flatten nested objects, serialize lists to JSON strings
fun EventDto.toEntity() = EventEntity(
    key = key,
    name = name,
    eventCode = eventCode,
    year = year,
    district = district?.key,                            // Extract nested key
    webcasts = webcasts?.let { json.encodeToString(it) }, // Serialize to JSON
    // ...
)

// Entity → Domain: deserialize JSON strings back to typed collections
fun EventEntity.toDomain() = Event(
    key = key,
    name = name,
    eventCode = eventCode,
    year = year,
    district = district,
    webcasts = webcasts?.let { raw ->
        try {
            json.decodeFromString<List<WebcastDto>>(raw).map {
                Webcast(type = it.type, channel = it.channel, file = it.file)
            }
        } catch (_: Exception) { emptyList() }
    } ?: emptyList(),
    // ...
)
```

**Common mapping patterns:**

| Pattern | Example |
|---------|---------|
| Direct field copy | `key = key`, `name = name` |
| Field rename | `teamNumber` (DTO) → `number` (Entity) |
| Nested object → key | `district: DistrictDto` → `district: String` (key only) |
| List → JSON string | `webcasts: List<WebcastDto>` → `webcasts: String` |
| List → comma-separated | `teamKeys: List<String>` → `redTeamKeys: String` |
| One-to-many expansion | `AwardDto.toEntities()` → multiple `AwardEntity` rows (one per recipient) |
| JSON string → typed list | `webcasts: String` → `webcasts: List<Webcast>` |

JSON deserialization in `toDomain()` mappers is wrapped in try-catch, defaulting to empty collections on failure.
