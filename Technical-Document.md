# PetLoop · Technical Document

| | |
|---|---|
| **Document** | Architecture, code organisation, backend, access control, build, release and testing |
| **Source state** | `main` at commit `161c8d6`, 17 October 2026 (the October 2026 improvement round, phases 0, 1, 3, 4 and 5); 36 SQL migrations up to 0038 (0032 and 0037 reserved, not written), all applied on the live project; 5 Edge Functions. First written against `a3cb239`, 7 October 2026 |
| **Companion pages** | [[Design-Document]] · [[Feature-Breakdown]] · [[Legal-Document]] |
| **In-repo references** | `AGENTS.md` (team contract), `docs/modular_architecture.md`, `docs/feature_access_operations.md`, `docs/find_a_vet.md`, `docs/IOS.md`, `docs/code_review_2026-10-05.md`, `docs/implementation_validation_2026-10-05.md`, `lib/l10n/GLOSSARY.md`; for the October round `docs/improvement_plan.md`, `docs/design_rules.md`, `docs/gamification.md`, `docs/household.md`, `docs/usage_counts.md`, `docs/yearly_plan.md`, `docs/insights.md`, `docs/health_issues.md`, `docs/safety.md`, `docs/lost_mode.md`, `docs/hazards.md`, `docs/meetups.md`, `docs/community.md` |

---

## 1. Stack

| Layer | Choice | Version |
|---|---|---|
| Client | Flutter, Dart SDK ^3.9.2 | Flutter 3.35.7 in CI |
| State | Riverpod 3 (`Notifier` / `AsyncNotifier`, no codegen) | flutter_riverpod 3.3.2 |
| Navigation | go_router with a `StatefulShellRoute.indexedStack` | 17.2.3 |
| Backend | Supabase (Auth, Postgres with row-level security, Storage, Realtime, Edge Functions, pg_cron, pg_net, Vault), free plan | supabase_flutter 2.17.2 |
| Edge Functions | Deno 2.9+, TypeScript, no npm/jsr/URL imports | |
| Notifications | flutter_local_notifications + timezone | 20.1.0 / 0.10.1 |
| Media | image_picker, crop_your_image, image, file_picker, cached_network_image, flutter_svg | |
| Documents | pdf, share_plus | 3.12.0 / 12.0.2 |
| Location | geolocator | 14.0.2 |
| Local settings | shared_preferences | 2.5.5 |
| Fonts | Nunito and Fredoka bundled (SIL OFL); no runtime font download | |
| Platforms | Android (`com.limi.pet_companion`, min SDK 24, target 36), iOS (`com.limi.petCompanion`, iOS 13+), web for previews only | |

No third-party analytics, crash-reporting or advertising SDK is present. Crash reports (migration 0024) and usage counts (0031) are written to the project's own Supabase database and read only by permission administrators.

---

## 2. Repository layout

```
lib/
  main.dart, app.dart          bootstrap, MaterialApp.router, host widgets, DEMO banner
  config/app_config.dart       dart-define configuration and the demo rule
  auth/                        AppUser, AuthRepository (Supabase + fake), AuthController, validators
  access/                      access snapshot, FeatureGate, admin screen, audit view
  composition/                 modules.g.dart (generated) and the default module list
  platform/                    FeatureModule contract, feature_ui (openFeature, featureSlot,
                               Add sheet entries), session tickets, storage cleanup, contact
                               launcher, link opener, crash reporting, usage.dart (usage
                               counter) and usage_summary.dart, session navigation host
  navigation/app_router.dart   routes, redirects, shell scaffold
  state/                       PetsStore, selected pet, OrderedWrites
  models/pet.dart
  services/<area>/             canonical repositories, models and state for pets, care,
                               pet_records (Health; plans/ = the yearly plan), community, store,
                               budget, firstdays, findvet, outdoors (parks, hazards), meetups,
                               household, today (the Today list), safety (lists, lost alerts),
                               insights (insight rules, weekly summary)
  presentation/                shared widgets that must survive module removal
  features/<area>/             the UI of each product section + module.dart registration
                               (today, household, safety, health/issues, health/plans,
                               health/insights, outdoors/hazards, ...); data/state folders
                               there are 2-line compatibility re-exports
  widgets/                     CoralHeader, CoralSegmentedControl, PetSelector, PetSwitcher,
                               EmptyState, PrimaryButton, AddSheet + AddFab (add_sheet.dart),
                               AreaDisc, AppTag, bottom nav, brand glyphs
  theme/                       AppColors, AppText, AppSpacing, AppTheme, AppFonts,
                               AppArea (app_area.dart: the colour of each area)
  l10n/                        app strings, bidi helpers, formats, language, week settings,
                               features/<area>/ ARB + generated classes, GLOSSARY.md
  notifications/               sink, platform, planner, scheduler, settings, host, push,
                               notification_done(_recorder) (the Done button),
                               weekly_summary_planner
packages/petloop_access/       pure Dart capability catalogue and policy evaluator
supabase/
  migrations/0001..0038        additive, idempotent SQL (0032 and 0037 reserved)
  functions/                   find-vet, vet-directory-weekly, storage-cleanup, community-push,
                               parks-import, _shared, _tests
  scheduling/                  pg_cron jobs: vet_directory_weekly, community_push, parks_import,
                               rewards_rollup, usage_housekeeping, hazards_housekeeping
  seed/, tests/                bootstrap seeds, SQL test harness
tool/                          gen_l10n.dart, configure_features.py, check_feature_boundaries.py,
                               test_database.ps1, service_extraction.json
test/                          150 widget/unit test files mirroring lib/
.github/workflows/             quality.yml, ios.yml
docs/                          design notes, operations, review and validation reports
Design Assets/                 brand pack and banner sources (untracked)
```

Ownership rules from `AGENTS.md`: the lead owns `main`, `auth`, `config`, `models`, `state`, `navigation`, `theme`, `widgets`, `services`, `presentation`, `platform` and composition; a feature contributor edits only `features/<area>`, `test/<area>` and one migration file; dependency additions must be reported; migrations are additive and never applied by contributors; no paid services.

---

## 3. Application architecture

### 3.1 Bootstrap

`main.dart` runs in this order: validate configuration → initialise Supabase if configured → load `SharedPreferences` settings → resolve the locale (needed for the iOS snooze label) → start the notification platform → build the `ProviderScope` with overrides for modules, the auth repository, the settings store and the notification sink and scheduler.

`app.dart` nests three hosts around the router: `StorageMaintenanceHost` (drains the file clean-up queue on sign-in and resume), `SessionNavigationHost` (pops every imperative route when the user id changes) and `NotificationsHost` (permission sheet, tap routing, access refresh on resume). In demo mode a red `Banner("DEMO")` wraps the content.

### 3.2 Configuration and demo rule

```
SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY   --dart-define or --dart-define-from-file=env.json
PETLOOP_DEMO=true                        explicit demo
PETLOOP_MODULES=a,b,c                    restrict the installed module set at build time
hasSupabase = both values present
isDemo      = !hasSupabase && (debug build || PETLOOP_DEMO)
```

`AppConfig.validate()` throws on a release build with neither Supabase settings nor an explicit demo flag, and when only one of the two Supabase values is present. The publishable key is designed to ship in the client; row-level security protects the data. `defaultCurrency = 'ILS'`.

### 3.3 Feature modules and composition

Every product section registers a `FeatureModule` in `features/<area>/module.dart`:

```dart
FeatureModule(
  id, home: [FeatureContribution...], menu: [...],
  actions: {name: FeatureAction(capability, open)},
  slots:   {name: FeatureSlot(capability, build)},
  routes:  [RouteBase...], tab: FeatureTab(capability, glyph, label, routes))
```

* `tool/configure_features.py [--modules a,b]` generates `lib/composition/modules.g.dart` with the chosen modules (`access` is always included). Default order (October 2026): pets, care, health, community, outdoors, meetups, store, budget, basket, firstdays, findvet, household, today, safety.
* **Add sheets** (phase 0): a module contributes rows to a tab's "+" through `add: {AddTab.health: [AddEntry(id, capability, area, icon, label, subtitle, order, open)]}`; `AddSheet` / `AddFab` in `lib/widgets/add_sheet.dart` render them, hide rows the account lacks the capability for, and hide the "+" when no row is left. A `FeatureTab` carries its `AppArea` for the bottom bar's colours.
* **Today** (`todayModule`, Home order −10) has no capability of its own: it shows for `care.view|health.schedule.view|basket.view|firstdays.view|pets.view`, and its rows open their sources through module actions (`log-meal`, `walk-sheet`, `record-dose`, `first-days`, `pet-checklist`).
* **Safety** (`safetyModule`) answers `safety-urgent`, `safety-food`, `lost-mode` and `lost-alert`; the Emergency sheet shows a row only when an installed module answers its action for the account, so a build without the module keeps a sheet with the contacts, the lost-pet card, the Emergency card and Find a clinic.
* `tool/check_feature_boundaries.py` fails the build if any core folder (`services`, `presentation`, `platform`, `state`, `widgets`, `access`) imports from `features/`, or if an omitted module is reachable from `main.dart`.
* Hosts consume contributions generically: Home renders `home` cards sorted by order; the side menu renders `menu`; `openFeature(name, petId, values)` runs the first permitted action and does nothing if none is permitted; `featureSlot(name, petId)` renders the first permitted slot or nothing.
* Action names in use: `add-pet`, `my-pets`, `pet-profile`, `feeding`, `activity`, `food-settings`, `routine`, `health-schedule`, `vet-picker`, `emergency`, `health-profile`, `health-critical`, `vet-form`, `record-form`, `guide`, `guides`, `store-category`, `budget`, `basket`, `find-vet`, `directory-review`; added since: `log-meal`, `walk-sheet`, `record-dose`, `first-days`, `pet-checklist` (Today), `household`, `join-household`, `safety-urgent`, `safety-food`, `lost-mode`, `lost-alert`, `lost-card`, `hazards`, and the Outside ones (`park`, `pick-park`, `suggest-park`, `parks-review`, `meetup`, `new-meetup`). Slots: `pet-attention`, `pet-reminder`, `emergency-button`, `vet-tile`, `health-basics`, `arrival-question`, `firstdays-profile`, `basket-view`.
* Canonical repositories and state live in `lib/services/<area>`; the old `features/<area>/data|state` paths are two-line re-exports kept for compatibility (`tool/service_extraction.json` maps them). Edit the canonical file, not the shim.

The longer-term target, a local-package split (`petloop_core`, `petloop_design`, `feature_*`), is described in `docs/modular_architecture.md` and has not been started; today the boundary is enforced by the import checker.

### 3.4 Routing

| Path | Screen | Notes |
|---|---|---|
| `/` | Splash | while session, access or pets load |
| `/login`, `/signup` | auth | the only public routes |
| `/reset-password` | new password | only during a recovery session |
| `/access-unavailable` | retry / sign out | when the access snapshot failed |
| `/home` | shell branch 0 | |
| `/health`, `/community[/post/:id, /chat/:id, /guide/:id]`, `/store[/saved, /deal/:id]` | shell branches from module tabs | |
| `/welcome`, `/pets`, `/pets/new`, `/pets/:petId`, `/settings`, module routes | full-screen, beside the shell | |
| `/household`, `/join`, `/join/:code` | Household page and joining (0030) | the code route is ready for invitation links; links do not open the app yet |

Redirect order: session restoring → `/`; signed out → `/login`; recovery active → `/reset-password`; access loading → `/`, access error → `/access-unavailable`; route capability check (health, community, store paths) → `/home`; pets gate (`loading` → `/`, `failed` → `/welcome`, `empty` → only `/welcome` and `/pets/new`, `ready` → `/home`). A `_RouterRefresh` listener re-runs the redirect when auth, recovery, access, installed modules or the pets gate change.

Back from a non-Home tab root goes to Home; Home exits. Android 14 predictive back is handled through `NavigationNotification`. Tapping the active tab resets it. Many secondary pages are pushed on the root navigator with `MaterialPageRoute`; `SessionNavigationHost` pops them on user change.

### 3.5 State and session safety

* Riverpod 3 `Notifier` / `AsyncNotifier` only; providers are built with inference, no codegen.
* **Session tickets** (`platform/session.dart`): `sessionEpochProvider` increments on every user change; a `SessionTicket` captured at the start of an operation throws `StaleSessionException` if the user or epoch changed or the owner unmounted. `SessionSafeAsyncNotifier` checks the ticket on every state read and write. This closes the race found in the 5 October review where a slow save could land in another account's state.
* **OrderedWrites** (`state/ordered_writes.dart`): serialises writes per key (pet id, post id, deal id) so an older write never lands after a newer one; different keys run in parallel.
* **Optimistic updates** with rollback for likes, saved deals, kit ticks, first-days ticks and pet edits (rollback only if nothing newer replaced the value).
* **PetsStore** reloads on owner change, `pets.view` change or repository change; a load counter discards stale fetches; `putAndSave` updates the screen first and saves in the background.

### 3.6 Repository pattern

Every data area follows `lib/auth/` exactly:

1. an abstract `XRepository` with the operations the UI needs;
2. a `FakeXRepository`: in memory, seeded with believable sample data, with a `latency` parameter (default about 300 ms; tests pass zero);
3. a `SupabaseXRepository` using `Supabase.instance.client`;
4. a provider that picks one on `AppConfig.hasSupabase`.

Screens depend only on the interface. Health is split into four contracts (medical records, emergency, schedule, observations). Error mapping is uniform: Postgres `42501` → not allowed, `23514` → invalid, `23503` → gone, `22P02` → pet not stored on this account (a sample pet id on a real account), `42P01`/`PGRST205`/`PGRST204` → backend not set up or migration missing, storage 413 → file too large.

### 3.7 Access control in the client

`packages/petloop_access` holds the 30-capability catalogue, the view prerequisites and `AccessPolicy.evaluate`, a pure function that returns allowed/denied with a reason: unknown capability → feature disabled → view required → anonymous (public only) → individual override → group deny → group allow → no grant.

`AccessController` fetches `get_my_access()` (allowed set, enabled features, reasons, revision), refreshes every 60 s and on resume, and goes into an **error state instead of keeping a stale grant** when a refresh fails for a reason about the account. Since fix/access-load-timeout (merge `f9f1b48`) a load may take at most 15 s (`accessLoadTimeoutProvider`): at startup a timeout routes to `/access-unavailable` (*Could not load account permissions*, *Retry*); a background refresh treats it, like being offline, as transient and keeps the last confirmed permissions for the 10-minute grace period (`accessOfflineGraceProvider`). The database enforces revocation on every request regardless.

The catalogue holds 46 capabilities in October 2026. Added in the round: `household.view/manage` (0030, Standard owners), `health.plans.view` and `health.insights.view` (0038, Beta testers only), `safety.view/lists/lost` (0034, Beta testers only), `community.hazards.view/post` (0035, Standard owners). The server has 7 more that the app does not know yet (0029: `rewards.view`, `rewards.mark_helped`, `rewards.claim_coupons`, `rewards.report_purchase` for Standard owners; `community.chat.rooms_create`, `community.parks.suggest_direct`, `store.deals.share_extra` for the standing groups), so the permissions screen does not list them and the app treats them as off. The **Beta testers** group (0029) holds every capability except the roles, including any added later; every account joins it while `rewards_private.settings.beta_auto_join` is true (true on the live project in October 2026, so the beta-only features currently reach every account). `canUse('a|b')` requires the module to be installed, the snapshot to be loaded without error, and the snapshot's user id to equal the current user.

Enforcement points: router redirects; hidden tabs, cards, menu entries and actions; `FeatureGate` (lazy builder, so denied features never fetch); `requireCapability` in controllers; notification taps for denied targets fall back to Home. The admin screen and audit viewer call the `access_admin_*` RPCs.

### 3.8 Localisation pipeline

* One ARB pair per module (app, pets, care, health, community, store, budget, firstdays, findvet, notifications, and since: access, outdoors, meetups, household, and in the October round **today**, **healthplan** (the yearly plan, insights and the weekly summary) and **safety**), every key translated to Hebrew. Plan and safety content (items, signs, foods, sources) is Dart data in `lib/services/pet_records/plans/plan_templates.dart` and `lib/services/safety/data/`, with both languages side by side, not ARB strings.
* `dart run tool/gen_l10n.dart [module]` runs `flutter gen-l10n` per module with `--no-nullable-getter`, writes `<folder>/gen`, rewrites invisible bidi marks as `\uXXXX` escapes, and reports untranslated keys (`--strict` fails on any). **There must be no root `l10n.yaml`.**
* Access in widgets: `context.l10n`, `context.healthL10n`, …; outside widgets: `ref.watch(healthL10nProvider)`.
* `AppFormat.of(context)` for dates (`dd.MM.yy`), times (`HH:mm`), money (`simpleCurrency`, isolated), numbers; `ltr()` / `isolate()` / `directionOfText()` from `l10n/bidi.dart`.
* `WeekSettings`: Israeli week by default (Sunday first, Sun–Thu weekdays), stored as ISO first day and a CSV of weekdays.
* A test asserts every Hebrew placeholder is wrapped in U+2068/U+2069.

### 3.9 Notifications

`ReminderPlanner` turns care plan items, medicines, logs, records and basket items into `ReminderSpec`s; `NotificationReminderScheduler` keeps two half-plans per pet (items vs records) so a partial update never cancels the other half, and replans on language change. `LocalNotificationSink` groups by `health:<petId>` / `basket:<petId>`, applies the settings (per-kind switches, quiet hours), drops anything less than 10 s away, caps 48 per group and 250 total (60 on iOS), and reconciles against the pending list so only differences are scheduled or cancelled. IDs are a 31-bit FNV-1a hash of group and key. Android uses exact alarms only when permitted and falls back to inexact; channels are `petloop_<kind>` with a small icon `ic_stat_petloop`. The *In 15 min* action works from a background isolate.

**The Done flow** (phase 1b, merge `cc66bb6`). A meal, walk or medicine reminder carries a `CareDone` payload (pet, item, kind, the occurrence's day and minute) and a *Done* action (`doneActionId = 'done'`; on iOS the category `petloop_care`, registered in `FlutterNotificationPlatform.start`, with `AppDelegate.swift` giving the background isolate its plugins). The button runs in a background isolate with no backend, so the press becomes a `DoneAction` (the payload plus the moment of the press) written to `DoneQueue` in SharedPreferences, one key per occurrence (`notifications.done.queue.<occurrence>`) so the isolate and the app never overwrite each other. `NotificationDoneRecorder.flush` records what waits once the account and pets are loaded: at start-up before the `ReminderCoordinator` re-plans (it waits for the flush), on resume, and at once for a press while the app runs (port `petloop.notifications.done`). It logs through the same paths as the Today tick (the planned meal with the usual portion, the planned walk at 30 minutes, a dose given at the press time, a routine done) and then cancels the reminder and its *In 15 min* copy. Outcomes: recorded, already answered (nothing logged twice), gone, expired (older than 48 hours), failed (kept for the next flush); recorded occurrences are remembered for 72 hours.

**The weekly summary** (phase 3c): `NotificationKind.weekly`, one local notification per pet in sync group `week:<petId>`, no Done button, planned by the `ReminderCoordinator` with each pet's reminders; the body is composed on the phone (`lib/services/insights/weekly_summary.dart`, `lib/notifications/weekly_summary_planner.dart`). Day and time come from Settings › Notifications.

**Server pushes** (`push_outbox` kinds on the live project): `comment`, `like`, `reply`, `message`, `invite`, `meetup`, `meetup_renew` and, since 0034, `lost_nearby` ("A pet is missing near you", with the pet and the place; opens the post). Going out now (0035) reuses `meetup`: the claim carries `leaves_at` and `community-push` words it "Dana is going to Yarkon park in 25 min" (rounded to 5 minutes; "now" once left). Both need the redeployed `community-push`.

### 3.10 Theme

`AppTheme.light()` builds a Material 3 `ColorScheme` from the brand tokens (primary `coralDark`, surface `cream`, on-surface `ink`), with component themes for buttons (stadium), inputs (white, coral focus ring), cards (white, radius 24), chips, snackbars, sheets (cream, radius 28), dialogs and progress indicators. `AppFonts` sets Nunito with Fredoka as the fallback family for Hebrew. Light only.

---

## 4. Backend

### 4.1 Migrations

Applied in order through the Supabase SQL editor by the owner (contributors never touch the live project). All tables have row-level security; the client only ever holds the publishable key.

| # | File | Adds |
|---|---|---|
| 0001 | profiles_and_pets | `profiles` (trigger copies `display_name` from auth metadata), `pets`, `health_events`, bucket `pet-photos` |
| 0002 | health | `health_events` extensions, `vets`, `health_profiles`, `medications`, `care_plan_items`, `care_logs` (unique per item and day), `health_observations`, `health_documents`, bucket `pet-documents`, helpers `health_owns_pet`/`health_owns_vet`, a restrictive owner-of-pet policy |
| 0003 | community | `community_posts`, `_post_likes`, `_comments`, `_reports`, `chat_channels` (5 rooms), `chat_messages` (realtime), view `community_feed`, bucket `community-photos`; profiles readable by members |
| 0004 | store | `store_deals` (+ stamping trigger), `store_favourites`, `store_reports`, 6 seed deals |
| 0005 | pets | sex, neutered, approx birth date, `icon_key`, `archived_at`, `reminder_snoozed_until`, photo-path owner check |
| 0006 | health_phase1 | record cost, more routine kinds, `emergency_kit_items`, `lost_pet_cards` |
| 0007 | community_phase1 | `chat_channels.audience`, 4 cat rooms |
| 0008 | store_phase1 | package amount/unit, delivery cost, `price_checked_at` (+ trigger), species array, litter category, 5 cat deals |
| 0009 | daily_care | `care_logs` kind/grams/calories/minutes, `pet_care_settings` |
| 0010 | budget_basket | `basket_items`, `expenses` |
| 0011 | first_days | `pet_first_days` |
| 0012 | vet_directory | the `vet_*` tables, views `vet_directory_public` and `vet_intake_current`, admin/reporter/service RPCs, quota table |
| 0013 | vet_directory_hardening | moves owner-rights views and RPCs into schema `vet_private` behind `security_invoker` wrappers; deny-all policies on service-only tables |
| 0014 | feature_access | schema `access_private`, `feature_catalog`, `access_capabilities`, `access_groups`, `access_group_members`, `group_capability_rules`, `user_capability_rules`, `access_admins`, `access_revision`, `access_audit`; evaluator and wrappers `can_use`, `get_my_access`, `access_admin_state/preview/change`; *Standard owners* seed and backfill; new-user trigger; `access_domain` on schedule tables with a guard trigger; **restrictive** capability policies on 24 tables and on storage; vet views filtered by `can_use` |
| 0015 | reliable_operations | `record_basket_purchase` (idempotent, transactional), `set_first_days_task` (atomic array patch), `storage_cleanup_jobs` + `queue_storage_cleanup` + `cleanup_file_is_orphan` + delete/update triggers on documents, posts and pets |
| 0016 | permission_endpoint_guards | `can_use` checks inside the intake RPCs; `get_my_pet_context()` returns minimal identity without `pets.view` |
| 0017 | administration_history | actor email snapshot, directory actions mirrored into `access_audit`, append-only triggers, `access_admin_history` cursor API |
| 0018 | account_deletion_cleanup | clean-up jobs outlive the deleted account |
| 0019 | findvet_service_reads | the service role reads the vet views unfiltered so "public search off" no longer empties signed-in searches |
| 0020 | permission_checks_once | every `can_use(...)` in a policy or vet view wrapped in a scalar sub-select, so it runs once per statement (an InitPlan) instead of once per row |
| 0021 | community_chat_safety | schema `community_private`; capability `community.moderate`; `chat_messages.reply_to/photo_path/hidden_at/moderated_at` (a message may be a photo alone); `chat_message_reactions` (realtime, room filled by trigger), `chat_reads` + `mark_chat_read()`, view `chat_room_summaries`; `user_blocks`, `community_comment_reports`, `chat_message_reports`; restrictive `community_safety_read` policies on posts, comments and messages (blocked members, own reports, hidden content); hide-after-3-reports triggers; rate-limit triggers; `community_moderation_queue()` / `community_moderate()` with a moderation log; chat photos in `community-photos` (storage policies, orphan check and delete trigger extended) |
| 0023 | community_push | `push_devices` (FCM token per account, platform, language; `register_push_device()` moves a token to the signed-in account, `unregister_push_device()`), `push_preferences` (replies and comments on, likes off), `push_outbox` (service role only) filled by `push_on_insert` triggers on comments, likes and chat answers through `community_private.enqueue_push` (own doings, blocks, preferences, access, phones, one like per post an hour), `poke_push()` (pg_net call to the function when Vault holds `push_project_url` and `push_job_secret`; never fails the write), `push_claim()` / `push_finish()` for the function (service role only) |
| 0022 | community_feed_profiles | `community_posts.kind` (moment, question, tip, recommendation, lost_found), `.audience`, `.edited_at`, `.helpful_comment_id` with a guard trigger (only text, kind, animal and helpful answer may change; a changed text is stamped; the helpful answer must be a comment under that question); `community_feed` view extended; `profiles.bio` (≤ 160) and `.city` (≤ 40); views `community_members` (public profile with post count) and `community_activity` (comments, likes and chat answers addressed to the caller) |
| 0024 | crash_reports | `crash_reports`: one row per unhandled app error (app version, system, what the app was doing), written as the account or as nobody, read only by permission administrators; 60 rows an hour per account, 300 an hour signed out |
| 0025 | delete_my_account | `delete_my_account()`: the signed-in account deletes its own `auth.users` row; the cascades and the clean-up queue do the rest |
| 0026 | private_chats | private chats (`chat_channels.kind = 'private'`, direct chats of two, `chat_channel_members` with invitations, admins and muting, up to 30 people), capability `community.chat.private` |
| 0027 | dog_parks | `dog_parks` (monthly OpenStreetMap import by `parks-import`), `dog_park_suggestions` (reviewed before publishing), `dog_park_favorites`; capabilities `community.parks.view/suggest/review` |
| 0028 | meetups | `community_meetups` (walk and play partner ads at a park or a city; 3 new a day, 5 open), answers, reports, the `meetup` / `meetup_renew` pushes; capabilities `community.meetups.view/post` |
| 0029 | rewards_foundation | community hardening (server-set `created_at` / `posted_at`, `care_logs.server_logged_at`, statement-level rate limits, 500 care logs an hour, reports count toward auto-hide only from accounts at least 3 days old); rewards tables (milestones, care rhythm, helped marks, member standing, partners, coupons, purchase events, shopper standing) with a resumable rollup; groups *Beta testers* (every capability except the roles; auto-join while `beta_auto_join`) and *Standing: Regular / Helper / Guide*; feature `rewards` |
| 0030 | household | `households`, `household_members` (owner / carer), `household_invites` (8-character code, one person, 7 days); every account owns one household; `pets.household_id`; `health_owns_pet` redefined as "a member of the pet's household" and used in place of `owner_id = auth.uid()`; owner-id trigger and `logged_by` on care logs and observations; feature `household` |
| 0031 | usage_counts | `usage_counts(user_id, day, kind, count)` with no API access, `usage_add()` (once a day, known kinds, capped at 500, 30 calls a day), `usage_summary()` for permission administrators, `usage_private.housekeeping()` (400 days) |
| 0032 | (reserved) | household events, for phase 2; not written |
| 0033 | health_issues | `health_issues` (20 new a pet a day), `health_observations.issue_id`, `health_documents.observation_id` (entry photos, at most 4, in `pet-documents`; `record_id` nullable) |
| 0034 | lost_alerts | feature `safety` (`safety.view/lists/lost`, Beta testers only), `lost_alerts`, `lost_start` / `lost_found` / `lost_cancel` / `lost_alerts_mine` / `lost_alerts_near`, the `lost_nearby` push kind (appended to `push_outbox_kind_check`), `push_preferences.lost_nearby` |
| 0035 | neighbourhood | going out now (meetup kinds `walk_now` / `play_now`, three a day, `leaves_at` in the push claim; replaces `meetup_save` and patches `push_claim`), `hazard_reports`, `hazard_votes`, view `hazard_board`, `hazard_report` / `hazard_vote` / `hazard_delete`, `community_private.hazards_housekeeping()`; capabilities `community.hazards.view/post` (Standard owners) |
| 0036 | posts_locality | `community_posts.locality_code` and `.place_name` (recommendations only, ≤ 80), appended to `community_feed` |
| 0037 | (reserved) | basket seller link, for phase 6 (buy again); not written |
| 0038 | health_plans | `health_events.plan_item` (`dog.rabies`, `dog.combined#2`, `dog.flea@3m`); capabilities `health.plans.view` and `health.insights.view`, Beta testers only |

Order rules written in the files: 0030 and 0035 patch functions of 0015 and 0028, so if either of those is run again, run 0030 and 0035 again after it; a later file that rewrites `push_outbox_kind_check` must keep `lost_nearby`.

### 4.2 Authorisation model on the server

Allowed access is **ownership AND capability**, never either:

* Ownership: permissive policies `owner_id = auth.uid()` plus `health_owns_pet(pet_id)` where a row belongs to a pet. Since 0030, `health_owns_pet` means "the caller is a member of the pet's household" and replaces the owner checks on pet rows, so every member reads and writes a shared pet's rows; only the pet's owner archives or deletes it.
* Capability: **restrictive** policies `feature_read/insert/update/delete` calling `can_use(<capability>)`. Restrictive policies AND with the permissive ones, so adding a feature policy can never broaden access.
* `access_private.evaluate(user, cap)` applies: feature disabled → deny; `access.admin` needs a row in `access_admins`; anonymous → only `findvet.search` while `public_enabled`; `findvet.admin` also needs `vet_directory_admins`; view prerequisite; individual rule; any group deny; any group allow; deny.
* Permission tables are readable only by administrators and writable by no client; changes go through `access_admin_change`, which refuses to disable `access` or grant `access.admin`, and are audited by trigger in the same transaction.
* Views are `security_invoker`; owner-rights internals live in `vet_private` and `access_private` behind narrow wrappers with fixed `search_path`.
* Edge Functions run with the service role and therefore verify the caller themselves (`can_use('findvet.search')` with the caller's JWT, or a job secret).

### 4.3 Storage

| Bucket | Limits | Read | Write |
|---|---|---|---|
| `pet-photos` | private, 5 MB, JPEG/PNG/WebP | owner folder | owner folder + `pets.edit` |
| `pet-documents` | private, 5 MB, + PDF | owner folder + `health.records.view`; household members through a row they can see (0030) | owner folder + `health.records.edit`; also the photos of Quick log entries in a followed problem (0033, `<user>/<pet>/<entry>/<file>`) |
| `community-photos` | private, 5 MB | any member + `community.feed.view` or `community.chat.view` | owner folder + `community.feed.post` or `community.chat.send` (post and chat photos); delete needs `community.feed.edit` |

Signed-URL lifetimes: pet photos 24 h, community photos 6 h, documents 10 minutes. Paths always start with the owner's user id, which the policies check.

**Clean-up queue.** Before an upload the client `reserve()`s a job with a one-hour delay; `attached()` deletes it once the row references the file. Deleting a row (document, post, pet photo path) fires a trigger that queues the file. `cleanup_file_is_orphan` confirms no row still references the path. The client drains its own jobs on sign-in and resume; the `storage-cleanup` Edge Function (bearer secret, 100 jobs per call) handles the rest, including files of deleted accounts.

### 4.4 Edge Functions (`supabase/functions`)

| Function | Trigger | Secrets | Purpose |
|---|---|---|---|
| `find-vet` | app POST, `verify_jwt=false`, CORS `*` | `GOOGLE_PLACES_API_KEY` (optional), `VET_DAILY_PROVIDER_CAP` (30), `VET_DAILY_GEOCODE_CAP` (300), `VET_QUOTA_SALT` | search / geocode / regions; caller authorisation; per-client rate limit 30 per 10 min (SHA-256 of day, salt and IP; IP never stored); curated directory + Google Places Nearby Search (`veterinary_care`, ≤ 20, by distance, ≤ 50 km) + Geocoding (`country:IL`); ranking tiers; heuristic matching; notices; `Cache-Control: no-store`; no logging of coordinates, queries or IPs |
| `vet-directory-weekly` | pg_cron `0 0 * * 1` via pg_net, header `x-job-secret` from Vault | `VET_JOB_SECRET` | re-checks each facility's own website (robots.txt, same host, 10 s, 2 MB), re-stamps or downgrades claims, opens review items, one run per ISO week |
| `storage-cleanup` | server-owned scheduler POST, `Authorization: Bearer` | `PETLOOP_CLEANUP_SECRET` | deletes orphaned files from the queue |
| `community-push` | trigger poke via pg_net and pg_cron `*/5 * * * *`, header `x-job-secret` (constant-time) | `PUSH_JOB_SECRET`, `FCM_SERVICE_ACCOUNT` | claims queued rows, signs an RS256 service-account JWT for `firebase.messaging`, sends FCM HTTP v1 messages (channel `community`, tag = target, data `target`/`kind`) in each phone's language, closes the rows and forgets tokens FCM reports unregistered; failed rows reopen after two minutes, five attempts; logs no tokens, names or texts. Words every kind in the queue, including `lost_nearby` (0034) and the going-now wording of `meetup` (0035): **must be redeployed** after those migrations |
| `parks-import` | pg_cron `0 1 3 * *` (01:00 UTC on the 3rd), header `x-job-secret` | `PARKS_JOB_SECRET` | one Overpass query a month for the dog parks of Israel (and around the Israeli localities of Judea and Samaria) and nearby street names, merged by `dog_parks_import()`; refuses a suspiciously small download |

Shared code lives in `_shared/` (regions, ranking, matching, evidence, quota, validation, http, store, providers/google, providers/none). Regions are modules (`regions/il.ts`: bounds, ladders, phone rules, evidence and closure words, time zone); the app has a matching `VetRegion` with 61 bundled localities. `deno task check | test | lint | fmt` cover the functions; the tests also run under `node --test`.

### 4.5 Realtime

`chat_messages` and `chat_message_reactions` are in the `supabase_realtime` publication. A room streams its newest 200 messages and its reactions (filtered by `channel_id`) and combines them; older messages are fetched in pages of 50. Realtime applies the select policies, so blocked members' and hidden messages never arrive.

### 4.6 Seeds and scheduled jobs

* `seed/access_admin_bootstrap.sql`: provisions one administrator by email and aborts if the account does not exist (a real address is hard-coded in the repo; see the [[Legal-Document]]).
* `seed/vet_directory_seed.sql`: two pending Israeli facilities with sourced claims.
* `scheduling/vet_directory_weekly.sql`: pg_cron job with URL and secret in Vault.
* `scheduling/community_push.sql` (every 5 minutes), `scheduling/parks_import.sql` (monthly), `scheduling/rewards_rollup.sql` (every 10 minutes, no secret).
* `scheduling/usage_housekeeping.sql` (0031): `usage_private.housekeeping()` daily at 02:17 UTC, deleting usage rows older than 400 days and the rate-limit counters after a week. No Edge Function, no secret.
* `scheduling/hazards_housekeeping.sql` (0035): `community_private.hazards_housekeeping()` nightly at 02:29 UTC, deleting hazard reports 30 days after they expired (the same clean-up also runs on every new report).
* On the live project (read-only check, 18 October 2026) `cron.job` lists `vet-directory-weekly`, `parks-import`, `usage-housekeeping` and `hazards-housekeeping`; `community-push` and `rewards-rollup` are not scheduled there.
* No scheduler for `storage-cleanup` exists in the repo yet; the operations doc asks for a server-owned one.

---

## 5. Build, configuration and release

### 5.1 Local commands

```bash
flutter pub get
flutter run --dart-define-from-file=env.json      # against Supabase
flutter run                                       # debug demo
flutter analyze
flutter test
dart run tool/gen_l10n.dart                       # after editing any ARB
python tool/configure_features.py [--modules pets,care,basket]
python tool/check_feature_boundaries.py
node --test "supabase/functions/_tests/*.test.ts"
deno task check && deno task test
./tool/test_database.ps1                          # Docker postgres:17-alpine harness
```

`env.json` (gitignored) holds `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`; `env.example.json` is the template.

### 5.2 Android

* `applicationId` `com.limi.pet_companion`; Flutter defaults give min SDK 24, target/compile 36; Java 11 with core-library desugaring; AGP 8.9.1, Kotlin 2.1.0.
* Permissions: `INTERNET`, `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`, `SCHEDULE_EXACT_ALARM`, `ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION`. No camera or storage permission (system pickers). `USE_EXACT_ALARM` is deliberately not used.
* Deep link `petloop://auth` for password recovery; notification receivers including boot; a `<queries>` entry for https; `allowBackup` not set (Auto Backup on by default).
* **Release signing** reads `android/key.properties` (upload keystore, gitignored). Without it a release build fails rather than shipping with the debug key, unless `PETLOOP_ALLOW_DEBUG_SIGNED_RELEASE=true` is set for a local never-distributed build.
* Method channel `petloop/system_settings` opens the notification settings.

### 5.3 iOS

* Bundle id `com.limi.petCompanion`, iOS 13+, display name PetLoop, `CFBundleLocalizations` en and he, URL scheme `petloop`.
* Info.plist: photo library, camera, photo library add, location when in use ("uses your location once… not saved"), `ITSAppUsesNonExemptEncryption=false`.
* Permission strings are English only; `he.lproj/InfoPlist.strings` must be added in Xcode on a Mac.
* `AppDelegate.swift` registers the *In 15 min* notification action; at most 60 pending notifications.
* The cloud build is **unsigned** until an Apple Developer licence and signing secrets exist (`docs/IOS.md` has the checklist).

### 5.4 Continuous integration (`.github/workflows`)

* **quality.yml** on pull requests, pushes to `main` and manual dispatch (Ubuntu, Flutter 3.35.7, Node 24): boundary check → `flutter pub get` → `flutter analyze --no-pub` → `flutter test --no-pub` → Node function tests → `pwsh tool/test_database.ps1` (Docker Postgres harness).
* **ios.yml** on pushes to `main` and manual dispatch (macOS): writes `env.json` from the secrets `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` (fails if missing), `flutter build ios --release --no-codesign`, uploads `PetLoop-ios-unsigned` for 14 days.

### 5.5 Release checklist (from the operations docs)

1. Apply migrations through 0038 in order (0032 and 0037 do not exist); take a backup first. All of them are applied on the live project as of 17 October 2026.
2. Run `access_admin_bootstrap.sql` for the administrator account.
3. Redeploy `find-vet`; deploy `storage-cleanup` with a strong `PETLOOP_CLEANUP_SECRET` and schedule it; set the Google key and caps; schedule the weekly directory job. For the October round: redeploy `community-push` (Lost mode and going-now wording), run `usage_housekeeping.sql` and `hazards_housekeeping.sql`, and republish `docs/legal` (Privacy Policy 1.2).
4. Add `petloop://auth/reset-password` to the auth redirect allowlist and test a real recovery email on a device.
5. Turn email confirmation on and add a custom SMTP provider (the free mailer is limited to a few emails per hour).
6. Restore the full composition (`configure_features.py` with no arguments), check boundaries, build with `--dart-define-from-file=env.json`, sign with the upload key.
7. Verify an ordinary account sees no administration entry.

Free-plan notes: projects pause after 7 days without activity (restore from the dashboard); storage counts pet photos against the 1 GB quota.

---

## 6. Testing

| Layer | What | How |
|---|---|---|
| Flutter | 150 test files, 1,898 tests passed at `161c8d6`; the October round added real-font fit tests at 320 px in English and Hebrew (Today, Household, the yearly plan, the safety pages and the Emergency sheet, going out now and hazards, near me, followed problems) | `test/helpers.dart`: `pumpApp` builds the real app in a fresh `ProviderScope` with zero-latency fakes and a fixed clock; `signInAsDemo`; `testWidgetsInBothLanguages` runs each case in English and Hebrew; `GoogleFonts.config.allowRuntimeFetching = false`; no network, no real backend. One test uses an `http` MockClient against a Supabase repository. |
| Edge Functions | 14 files, 152 tests at `161c8d6` (including the `lost_nearby` and going-now push wording) | `node:test` / `deno test` with fakes and a fictional "ZZ" region; no network |
| Database | 24 SQL files, all green at `161c8d6`; the October round added `rewards_foundation_test`, `household_test`, `usage_counts_test`, `health_plans_test`, `lost_alerts_test`, `neighbourhood_test` and `health_issues_test` | `tool/test_database.ps1`: disposable `postgres:17-alpine` container with a fixture faking `auth.users`, `auth.uid()` and the storage schema; applies all migrations; asserts precedence, write-requires-read, Care without Health, domain spoofing blocked, idempotent purchase, atomic tasks, cleanup after revocation, minimal pet context, cross-owner denial, public search toggle (anon, member, service role), signup roles, account deletion, append-only history, history after restart, chat replies/photos/reactions/unread, blocking, reports and hiding by reports, moderation keep/remove, rate limit, post kinds and animals, edits and the helpful answer, member profiles and activity, push queueing (own doings, blocks, preferences, phones, like throttling, token moves, claim/finish) |

Rules that have bitten the team (from `AGENTS.md`): the widget-test font is square and wide, so text must never have a fixed width or height; Riverpod 3 has no `StateProvider` and `Override` is not exported; remote images in tests must be bundled assets or placeholders; dates are formatted with `intl`.

---

## 7. Security posture (summary)

* Only the publishable key ships in the client; all data access is governed by row-level security plus capability policies; owner-rights internals are in private schemas behind checked wrappers.
* Clients cannot write permission tables, cannot grant themselves roles (forged `user_metadata` is ignored by tests and triggers), cannot backdate or impersonate store deals, cannot reclassify protected schedule rows, cannot create curated deals.
* Private buckets with owner-folder paths and short signed URLs; a durable orphan clean-up queue.
* Session-bound writes prevent cross-account state leaks; `OrderedWrites` prevents lost updates; purchases are idempotent by operation id.
* Edge Functions verify callers or secrets with constant-time comparison, rate-limit by hashed client, cap paid provider calls per day, never store provider content beyond place IDs, never log coordinates, queries or IPs.
* A release cannot silently become a demo; the demo is banner-marked.
* Known gaps: `storage-cleanup` not yet scheduled; `community-photos` are readable by any member (by design); Android Auto Backup is not disabled; the sign-up consent links the Terms and Privacy Policy but has no tick; a real administrator email is hard-coded in the bootstrap seed and a test.

---

## 8. Operations and maintenance

* **Adding a string**: edit the module's `*_en.arb` and `*_he.arb`, run `dart run tool/gen_l10n.dart <module>`, follow `lib/l10n/GLOSSARY.md`.
* **Adding a feature**: create `features/<area>/module.dart`, `services/<area>/`, one additive migration, `test/<area>/`; register in `configure_features.py`; add capabilities to `packages/petloop_access` and to `feature_catalog` / `access_capabilities` with restrictive policies.
* **Adding a country to Find a vet**: a server region module in `_shared/regions/`, an app `VetRegion` with localities, and review of phone, evidence and closure rules (`docs/find_a_vet.md`, "Adding a country").
* **Changing access for shipped features** needs no app release: Feature access → Features / Groups / Users.
* **Reviewing community reports**: in the app, Community → shield → *Review reports*, for accounts holding `community.moderate` (grant it per person under Feature access → Users). Decisions are logged in `community_private.moderation_log`. Store "expired" reports: Supabase dashboard, table `store_reports`.
* **Backups**: Supabase dashboard; take one before every migration.

---

## 9. Known technical debt and next steps

1. Deploy and schedule `storage-cleanup`; redeploy `find-vet`; apply 0019 live. Redeploy `community-push` for 0034 and 0035, and schedule it (with `rewards_rollup`), so push and the rewards rollup actually run on the live project.
2. October round, still open: a veterinarian's review of `plan_templates.dart`, `urgent_signs.dart` and `food_safety.dart` before `health.plans.view`, `health.insights.view`, `safety.view` and `safety.lists` go to Standard owners; turn `beta_auto_join` off when the beta ends; phase 2 (household events, pushes, delegation, home chat, sitter card; migration 0032) and phase 6 (buy again, migration 0037; QA); a Settings switch for the `lost_nearby` push; the Health Add sheet has 7 rows for beta testers against the 3-to-6 rule.
3. Done since: in-app account deletion (0025, *Delete account* on the You page), with the clean-up queue already in place.
3. An active consent tick on sign-up (the line now links to the published Terms and Privacy Policy); a license page (`LicenseRegistry`) for the bundled fonts and packages.
4. Localise the iOS permission strings; obtain signing for TestFlight.
5. Move the remaining hard-coded EN/HE strings (reset password, access admin, gate, bought-again retry note) into ARB.
6. Hero pills: use the shared age wording, translate "Mixed", respect gram-weighed species.
7. Community: finish the push setup (Firebase project, secrets, deploy, schedule; `docs/push_notifications.md`) and add iPhone push (APNs key); private messages and local rooms await the owner's decision.
8. Multi-currency handling in Budget (non-ILS entries are currently excluded).
9. Package extraction per `docs/modular_architecture.md` once the module registry has settled.
10. Remove the committed `tool/__pycache__` and the personal email from the bootstrap seed and test fixture.
