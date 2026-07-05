# wlmaker-cli Integration Guide

## Overview
- **Path:** `/Users/zunigamatias/development/Personal/wlmaker-cli`
- **Package:** npm `wlmaker` v1.7.0
- **Entry:** `src/cli.ts` (Commander.js + @clack/prompts)
- **Purpose:** Scaffold code following WL monorepo conventions

## Commands

| Command | What it generates |
|---|---|
| `wlmaker app` | Complete Flutter app with all directories, DI, routing, Firebase |
| `wlmaker package` | New feature package under packages/ |
| `wlmaker bloc <name>` | Freezed BLoC (event + state + bloc in one file) |
| `wlmaker page <name>` | GoRoute page + view + barrel updates |
| `wlmaker endpoint` | Clean Architecture BFF endpoint (entity, model, datasource, repo, usecase, DI) |
| `wlmaker widget <name> -t <tier>` | Design system widget (atom/molecule/organism/template) |
| `wlmaker usecase <name> -t <tier>` | Widgetbook use-case |
| `wlmaker collaborative feature` | Collaborative feature with full Clean Architecture |
| `wlmaker env-var` | Environment variable across all layers |

## Expected Workspace Structure

wlmaker-cli detects the monorepo root by finding `melos.yaml`:

```javascript
// project.ts - findUp('melos.yaml')
const rootDir = await findUp('melos.yaml', { cwd: process.cwd() });
```

### Reference Packages (for dependency version resolution)
- `packages/core/pubspec.yaml`
- `packages/app_base/pubspec.yaml`
- `packages/design_system/pubspec.yaml`

### Required Directories
- `packages/design_system/lib/wl_design_system/` with `atoms/`, `molecules/`, `organisms/`, `templates/`
- `packages/localization/lib/enum/app_type.dart`
- `packages/localization/lib/i18n/`
- `apps/widgetbook/` package

### Optional (but expected)
- `.code-workspace` — VS Code config (updated with folder entries)
- `.helix/languages.toml` — Helix editor config (updated with package paths)

## App Generation (`wlmaker app`)

Creates the complete directory structure under `apps/<cc_brand>/`:
- `lib/main.dart` — `void main() => bootstrap();`
- `lib/bootstrap.dart` — Firebase init, DI setup, runApp
- `lib/<app>.dart` — Barrel
- `lib/dependencies/` — Full DI modules
- `lib/screen_names/` — Analytics screen labels
- `lib/assets/` — AppAssets implementation
- `lib/analytics/` — Feature flags stub
- `env/` — JSON env files
- `assets/` — App icons, animations, analytics
- `scripts/` — Version, icon fix
- `flavorizr.yaml` — Flavor definitions
- Also creates theme JSON in `design_system/assets/json/<brand>/`
- Registers theme in widgetbook
- Updates `.code-workspace`

## Package Generation (`wlmaker package`)

Creates under `packages/<name>/`:
- `pubspec.yaml` — Pre-configured with core, design_system, flutter_bloc, go_router
- `lib/<name>.dart` — Barrel
- `lib/bloc/bloc.dart` — Empty barrel
- `lib/pages/pages.dart` — Empty barrel
- `test/main_tester.dart` — Auto-discovers *_test.dart files
- Runs `flutter create -t package`
- Updates `.code-workspace`, `.helix/languages.toml`
- Creates `.github/workflows/<name>.yaml`

## Collaborative Feature (`wlmaker collaborative feature`)

Creates under `packages/collaborative/<name>/`:
- Full Clean Architecture: data/ + domain/ + presentation/ + di/
- All barrel files pre-created
- DI modules: blocs_module, datasources_module, repositories_module, usecases_module
- Sub-commands: `collaborative page`, `collaborative bloc`, `collaborative endpoint`

## Widget Tiers

| Tier | Directory | Subdirectory patterns |
|---|---|---|
| `atom` | `atoms/` | `single-public`, `single-factory` |
| `molecule` | `molecules/` | `single`, `subdirectory-parts`, `subdirectory-widgets` |
| `organism` | `organisms/` | `subdirectory-show`, `single` |
| `template` | `templates/` | `simple` |

Widgets use `wl_` prefix: `wl_toggle.dart`, `wl_card.dart`, `wl_header.dart`
