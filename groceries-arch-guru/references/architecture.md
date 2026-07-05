# Groceries Architecture — Full Reference

## Source Repository
- **Path:** `/Users/zunigamatias/development/work/dc-wl-groceries-app`
- **Melos workspace name:** `dc_wl_groceries_app`
- **50+ packages**, **8 apps**, **Melos 7.x**

## Workspace Configuration (melos.yaml)

```yaml
name: dc_wl_groceries_app
packages:
  - apps/**
  - packages/**
command:
  bootstrap:
    runPubGetInParallel: true
    runPubGetOffline: false
scripts:
  format: dart format .
  analyze: flutter analyze
  lint: dart fix --apply .
  build_runner: dart run build_runner build --delete-conflicting-outputs
  test: make test
  integration_test: flutter test --coverage integration_test/*_test.dart
```

## Complete Package List (50 packages)

### Foundation / Reusable
- `core` — Shared utilities, routers, analytics, Firebase wrappers, plugins
- `app_base` — Root DI container, GoRouter with StatefulShellRoute, LifeCycle
- `design_system` — Atomic design components, themes, assets per brand
- `localization` — slang-based i18n with per-country translations
- `identity_manager` — Auth abstraction (Amplify/Auth0), session, guest mode
- `observability` — Microsoft Clarity + Coralogix wrapper
- `connectivity` — Network monitoring BLoC + snackbar widget
- `encrypt` — AES, RSA, Fernet, Salsa20 cryptography (PointyCastle)
- `analytics` — (empty stub, not implemented)
- `app_layout` — App shell layout (bottom nav, StatefulShellRoute)

### Business Features
- `home`, `pdp`, `plp`, `cart`, `checkout`, `categories`, `search`
- `account`, `login`, `login_br`, `login_us`, `sign_up`, `sign_up_br`, `recover_password`
- `orders`, `my_lists`, `pending_actions`, `personal_information`
- `offers`, `benefits`, `prime`, `recipes`, `club_hub`
- `cms`, `cms_view`, `cmedia`, `splash`, `legal`, `maintainer`
- `address`, `address_co`, `auth`, `wallet`, `loyalty_points`, `shop_loyalty`
- `collaborative`, `image_background_remover`

### Infrastructure
- `plugins/cx_flutter_plugin` — Coralogix SDK native plugin
- `plugins/wl_constructorio` — Constructor.io search plugin
- `vendor_amplify`, `vendor_auth0` — Auth provider implementations
- `app_base_loyalty` — Loyalty-specific DI module

## App Architecture (co_jumbo as reference)

### app_base Router (`app_base/lib/router/router.dart`)

Centralized GoRouter with:
- `StatefulShellRoute.indexedStack` with 7 branches (Home, CMS, Offers, Categories, Prime, Benefits, Account)
- Multiple `GlobalKey<NavigatorState>` per branch
- Top-level routes: Splash, Login, SignUp, RecoverPassword, Checkout, Address pages, ForceUpdate, NetworkInspector
- `redirect` delegated to `RedirectNotifier`
- Each branch has route observers for analytics

### app_base Dependencies (`app_base/lib/dependencies/dependencies.dart`)

```dart
final GetIt getItBase = GetIt.instance;

@InjectableInit(preferRelativeImports: true)
externalPackageModulesBefore: [
  ExternalModule(WalletBrPackageModule),
  ExternalModule(CardBenefitsPackageModule),
  ExternalModule(MyListsPackageModule),
]
```

### Lifecycle Pattern

Features use `ObservableAppLifeCycle` wrapper:
```dart
ObservableAppLifeCycle(
  child: BlocProvider<MyBloc>.value(
    value: myBlocFactory(),
    child: const MyView(),
  ),
)
```

## Reference Feature: my_lists

### DI Module (`my_lists/lib/di/dependencies.module.dart`)
- Generated `MicroPackageModule` by injectable
- Registers: BffMyListsApi → MyListsRestDataSource → MyListsRepository → use cases → MyListsBloc

### Page (`my_lists/lib/presentation/pages/my_lists_page.dart`)
- Extends `GoRoute`
- Path: `/my-lists`
- Uses `CupertinoPage` transition
- Injects `BlocFactory<MyBloc>`
- Lifecycle: fetches data if `savedLists` is empty or `listsNeedRefresh`
- Static `open()` helper for navigation

## CI/CD

### GitHub Actions (`.github/workflows/test.yaml`)
- `workflow_call` reusable workflow
- Steps: Checkout → Setup Flutter → Melos bootstrap → Firebase Options → Format check → Analyze → Test → Coverage report

### Makefile Targets
- `bootstrap`, `format`, `analyze`, `lint`, `build-runner`
- `test` (with coverage), `integration-test`
- `pr` (format + analyze + test + coverage)
- `fire-stg`, `fire-prod` (FlutterFire configure)
- `ir-tag`, `rc-tag`, `qa-tag` (release tagging)

## Dependencies (Key Versions from groceries)

```yaml
# Core
flutter_bloc: ^9.1.1
go_router: ^16.0.0
get_it: ^8.0.3
injectable: ^2.5.1
dio: ^5.9.0
retrofit: ^4.0.0
freezed_annotation: ^3.1.0
json_annotation: ^4.8.1

# Firebase
firebase_core: ^4.0.0
firebase_crashlytics: ^5.0.0
firebase_analytics: ^11.0.0
firebase_messaging: ^15.0.0
firebase_performance: ^0.10.0
firebase_remote_config: ^5.0.0

# UI
cached_network_image: ^3.4.0
flutter_svg: ^2.0.0
lottie: ^3.0.0
shimmer: ^3.0.0

# Dev
build_runner: ^2.5.4
freezed: ^3.2.0
json_serializable: ^6.8.0
retrofit_generator: ^9.0.0
injectable_generator: ^2.8.1
bloc_test: ^10.0.0
mocktail: ^1.0.4
very_good_analysis: ^9.0.0
```
