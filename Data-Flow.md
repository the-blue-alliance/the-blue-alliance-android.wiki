# Data Flow

## Overview

Data flows through the app in a unidirectional reactive pipeline:

```
TBA API (JSON)
    ↓ Retrofit suspend functions
DTOs (@Serializable)
    ↓ Mapper extension functions
Entities (Room @Entity)
    ↓ DAO insert/replace
Room Database (SQLite)
    ↓ DAO Flow queries
Entities
    ↓ Mapper extension functions
Domain Models (data classes)
    ↓ Repository Flow
ViewModels (combine → StateFlow)
    ↓ collectAsStateWithLifecycle
Compose UI
```

The UI never calls the API directly. All data passes through the Room database, making the database the single source of truth. The UI always shows cached data immediately and updates reactively when fresh data arrives from the network.

## Retrofit API layer

The `TbaApi` interface (`data/remote/TbaApi.kt`) defines all TBA v3 API endpoints as `suspend` functions. Responses are deserialized with KotlinX Serialization (`Json { ignoreUnknownKeys = true }`).

```kotlin
interface TbaApi {
    @GET("api/v3/events/{year}")
    suspend fun getEventsForYear(@Path("year") year: Int): List<EventDto>

    @GET("api/v3/event/{event_key}/matches")
    suspend fun getEventMatches(@Path("event_key") eventKey: String): List<MatchDto>
    // ~25 endpoints total
}
```

**Interceptors:**
- `TbaApiKeyInterceptor` — adds the `X-TBA-Auth-Key` header to every request
- `HttpLoggingInterceptor` — logs request/response info in debug builds

**Base URL:** Configured via `BuildConfig.TBA_BASE_URL`. Defaults to the local dev server (`http://10.0.2.2:8080/`) in debug builds.

## Room database layer

`TBADatabase` (`data/local/TBADatabase.kt`) defines 13 entity tables (version 5, destructive migration).

**DAOs** return `Flow` for all read queries and use `suspend` for writes:

```kotlin
@Dao
interface EventDao {
    @Query("SELECT * FROM events WHERE year = :year ORDER BY startDate ASC")
    fun observeByYear(year: Int): Flow<List<EventEntity>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertAll(events: List<EventEntity>)

    @Query("DELETE FROM events WHERE year = :year")
    suspend fun deleteByYear(year: Int)
}
```

Because DAOs return `Flow`, any insert or delete automatically triggers re-emission to all active observers — the UI updates without any manual notification.

## Repository pattern

Repositories (`data/repository/`) bridge the API and database layers. Each repository exposes two kinds of methods:

1. **`observe*()`** — returns `Flow<DomainModel>` backed by DAO queries, with entity-to-domain mapping
2. **`refresh*()`** — `suspend` function that fetches from the API, maps DTOs to entities, and stores them in Room

```kotlin
@Singleton
class EventRepository @Inject constructor(
    private val api: TbaApi,
    private val db: TBADatabase,
    private val eventDao: EventDao,
) {
    fun observeEventsForYear(year: Int): Flow<List<Event>> =
        eventDao.observeByYear(year).map { list -> list.map { it.toDomain() } }

    suspend fun refreshEventsForYear(year: Int) {
        val dtos = api.getEventsForYear(year)
        db.withTransaction {
            eventDao.deleteByYear(year)
            eventDao.insertAll(dtos.map { it.toEntity() })
        }
    }
}
```

Refresh operations use `db.withTransaction {}` to atomically replace stale data — old rows are deleted and new rows inserted in a single transaction, so observers never see an empty intermediate state.

## ViewModel pattern

ViewModels (`@HiltViewModel`) combine multiple repository Flows into a single `StateFlow<UiState>` using `combine()` and `stateIn()`:

```kotlin
@HiltViewModel
class EventDetailViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    private val eventRepository: EventRepository,
    private val matchRepository: MatchRepository,
) : ViewModel() {

    private val eventKey: String = savedStateHandle.toRoute<Screen.EventDetail>().eventKey

    val uiState: StateFlow<EventDetailUiState> = combine(
        eventRepository.observeEvent(eventKey),
        matchRepository.observeEventMatches(eventKey),
        eventRepository.observeEventRankings(eventKey),
    ) { event, matches, rankings ->
        EventDetailUiState(event = event, matches = matches, rankings = rankings)
    }.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), EventDetailUiState())
}
```

Key patterns:
- **`SavedStateHandle.toRoute<>()`** extracts type-safe navigation arguments
- **`combine()`** merges multiple Flows; any upstream change triggers a new emission
- **`flatMapLatest()`** chains dependent Flows (e.g., team keys → team details)
- **`stateIn(WhileSubscribed(5000))`** converts Flow to StateFlow, keeping the upstream active for 5 seconds after the last subscriber detaches (avoids re-query on config changes)
- **`MutableStateFlow`** for ViewModel-owned mutable state (e.g., `isRefreshing`, `selectedYear`)

## Pull-to-refresh

Screens wrap their content in Material 3 `PullToRefreshBox`:

```kotlin
val isRefreshing by viewModel.isRefreshing.collectAsStateWithLifecycle()

PullToRefreshBox(
    isRefreshing = isRefreshing,
    onRefresh = viewModel::refreshAll,
) {
    LazyColumn { /* content */ }
}
```

The refresh flow:
1. User pulls down → `onRefresh` callback fires
2. ViewModel sets `_isRefreshing.value = true` and launches parallel `refresh*()` calls
3. Repositories fetch from the API and store in Room
4. DAO Flows re-emit updated data → `combine()` produces new `UiState`
5. UI recomposes with fresh data
6. ViewModel sets `_isRefreshing.value = false` → spinner hides

## Dependency injection

Hilt modules in `di/` wire everything together:

| Module | Provides |
|--------|----------|
| `NetworkModule` | `Json`, `OkHttpClient`, `Retrofit`, `TbaApi`, `ClientApi`, `GitHubApi` |
| `DatabaseModule` | `TBADatabase`, all 13 DAOs |
| `AuthModule` | `FirebaseAuth` (with emulator config in debug) |
| `ConfigModule` | `SharedPreferences`, `FirebaseRemoteConfig` |
| `MessagingModule` | `WorkManager` |

Repositories are `@Singleton` classes with `@Inject constructor`, so Hilt provides them automatically without explicit module bindings.
