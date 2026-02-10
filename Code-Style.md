# Code Style

## IDE formatting

Import `AndroidStyle.xml` (in the repository root) into Android Studio via **Settings > Editor > Code Style > Import Scheme**. Key settings:

- 4-space indentation, 8-space continuation indent
- 100-character line length
- Explicit imports (no wildcard/star imports)

## Kotlin conventions

- Follow standard [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html)
- Package structure mirrors the directory layout under `com.thebluealliance.android`
- Data classes for all models (DTOs, entities, domain models)
- Extension functions for mapping and computed properties
- `suspend` functions for one-shot async operations, `Flow` for observable streams

## Compose patterns

- **State hoisting:** Composable screens receive state and event callbacks as parameters. ViewModels own the state; screens are stateless renderers.
- **Material 3:** Use `MaterialTheme` tokens for colors, typography, and shapes. Avoid hardcoded values.
- **`collectAsStateWithLifecycle()`:** Always collect `StateFlow` in composables with this lifecycle-aware extension.
- **`hiltViewModel()`:** Obtain ViewModels in screen-level composables via Hilt.
- **`PullToRefreshBox`:** Wrap scrollable content for pull-to-refresh behavior.
- **`LaunchedEffect`:** Use for side effects that depend on specific keys (e.g., scroll-to-top triggers, year changes).

## Text capitalization

Use **sentence case** for all UI-visible strings: capitalize only the first word and proper nouns.

This applies to:
- Headers and titles
- Button labels
- Dialog titles and actions
- Menu items
- Tab labels
- Notification type names
- Score breakdown labels

This does **not** apply to:
- Proper nouns and acronyms (e.g., "FIRST", "TBA")
- Data from the server (event names, team names)

See `STYLE_GUIDE.md` in the repository root for the full reference.

## Brand colors

| Name | Hex | Usage |
|------|-----|-------|
| TBA Blue | `#3F51B5` | Primary brand color |
| TBA Blue Light | `#757DE8` | Light variant |
| TBA Blue Dark | `#002984` | Dark variant |

The app uses Material 3 dynamic color (Material You) on Android 12+ and falls back to these brand colors on older devices. Theme definitions are in `ui/theme/Theme.kt`.
