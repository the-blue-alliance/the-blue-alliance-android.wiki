# Development Setup

## Prerequisites

- **Android Studio** (latest stable)
- **JDK 17+**
- **Docker** and **Docker Compose** (for the local backend)

## Clone the repository

```bash
git clone https://github.com/the-blue-alliance/the-blue-alliance-android.git
cd the-blue-alliance-android
```

## Local backend (recommended)

The easiest way to develop is to run the TBA web server locally with Docker Compose. This gives you a local API server, Datastore emulator, and Firebase Auth emulator — no API keys or Firebase project needed.

### Start the backend

```bash
# In a separate directory
git clone https://github.com/the-blue-alliance/the-blue-alliance.git
cd the-blue-alliance
docker compose up
```

This starts:
| Service | URL |
|---------|-----|
| TBA server | http://localhost:8080 |
| Datastore emulator | http://localhost:8089 |
| Firebase Auth emulator | http://localhost:4000 |

### Bootstrap test data

Visit http://localhost:8080/local/bootstrap in your browser to populate the local Datastore with sample data.

### Android app configuration

No `local.properties` changes are needed. The debug build defaults to `http://10.0.2.2:8080/` (the Android emulator's alias for `localhost`) with the dev API key `tba-dev-key`.

## Alternative: production API

If you don't want to run the local backend, you can point the app at the production TBA API.

1. Get a TBA API key from your [TBA Account page](https://www.thebluealliance.com/account)
2. Add to `local.properties` in the project root:

```properties
tba.url.debug=https://www.thebluealliance.com/
tba.api.key.debug=YOUR_KEY_HERE
```

## Build and run

```bash
./gradlew :app:installDebug
```

The debug build uses application ID `com.thebluealliance.androidclient.development`, so it installs alongside any production version.

## Firebase project (optional)

A Firebase project is only needed for Google Sign-In and push notifications. It is **not** required for basic development.

If you do set one up:

1. Create a Firebase project in the [Firebase Console](https://console.firebase.google.com/)
2. Add an Android app with package name `com.thebluealliance.androidclient.development`
3. Register your debug signing certificate's SHA-1 fingerprint
4. Download `google-services.json` to `app/src/debug/`

When using the local backend, Firebase Auth automatically connects to the emulator at `10.0.2.2:9099`.

## Running tests

```bash
./gradlew :app:testDebugUnitTest
```

Tests use JUnit 5, MockK, Turbine (for Flow testing), and Robolectric.

## Project structure

```
app/src/main/kotlin/com/thebluealliance/android/
├── config/          # API key management, Firebase Remote Config
├── data/
│   ├── local/       # Room database, entities, DAOs
│   ├── mappers/     # DTO ↔ Entity ↔ Domain conversion
│   ├── remote/      # Retrofit API, DTOs, interceptors
│   └── repository/  # Repository pattern bridging API and database
├── di/              # Hilt dependency injection modules
├── domain/model/    # Domain model data classes
├── messaging/       # Firebase Cloud Messaging
├── navigation/      # Compose Navigation (routes and screens)
└── ui/              # Jetpack Compose screens and components
    ├── theme/       # Material 3 theming
    ├── components/  # Reusable composables
    ├── events/      # Event list and detail
    ├── teams/       # Team list and detail
    ├── districts/   # District list and detail
    ├── matches/     # Match detail
    ├── search/      # Search
    ├── mytba/       # Favorites and subscriptions
    ├── settings/    # Settings
    └── more/        # More menu
```

See [[Data Flow]] and [[Data Model]] for architecture details.
