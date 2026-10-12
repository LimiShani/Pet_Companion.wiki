# PetLoop · Feature Breakdown

| | |
|---|---|
| **Document** | Detailed inventory of every feature as it exists today: screens, behaviour, rules, data, tests |
| **Source state** | `main` at commit `a3cb239`, 7 October 2026 |
| **Companion pages** | [[Design-Document]] · [[Technical-Document]] · [[Legal-Document]] |

Status legend: **Live** = implemented, tested and merged to `main`. **Live (backend step pending)** = code merged, but a server-side step (migration, function deployment, scheduler) still has to be run by the owner. **Not built** = mentioned in research or docs only.

## Overview

| # | Feature area | Status | Capabilities | Main tables |
|---|---|---|---|---|
| 1 | Accounts and sign-in | Live | | `profiles`, Supabase Auth |
| 2 | Pets (profiles, photos, essentials) | Live | `pets.view/edit` | `pets`, bucket `pet-photos` |
| 3 | Home dashboard | Live | per card | |
| 4 | Daily care (feeding, activity) | Live | `care.view/edit` | `pet_care_settings`, `care_plan_items`, `care_logs` |
| 5 | Health: records, documents, history | Live | `health.records.view/edit/export` | `health_events`, `health_documents`, bucket `pet-documents` |
| 6 | Health: schedule, medicines, routines | Live | `health.schedule.view/edit` | `medications`, `care_plan_items`, `care_logs` |
| 7 | Health: weight, journal, insights | Live | `health.records.*` | `health_observations` |
| 8 | Emergency: contacts, card, kit, lost-pet card | Live | `health.emergency.view/edit/export` | `vets`, `health_profiles`, `emergency_kit_items`, `lost_pet_cards` |
| 9 | Health report sharing (PDF) | Live | `health.records.export` | |
| 10 | Find a vet | Live (backend step pending) | `findvet.search`, `findvet.admin` | `vet_*` tables, 2 Edge Functions |
| 11 | Community: feed | Live (kinds, edits, helpful answers: migration 0022) | `community.feed.view/post/edit` | `community_posts`, `_likes`, `_comments`, `_reports`, view `community_feed`, bucket `community-photos` |
| 12c | Community push notifications | Built (migration 0023; needs the owner's Firebase setup) | community view capabilities | `push_devices`, `push_preferences`, `push_outbox`, Edge Function `community-push` |
| 12b | Community: members, activity, muting | Live (migration 0022) | community view capabilities | `profiles.bio/city`, views `community_members`, `community_activity`; muting and "seen" on the phone |
| 12 | Community: chat | Live | `community.chat.view/send` | `chat_channels`, `chat_messages`, `chat_message_reactions` (realtime), `chat_reads`, view `chat_room_summaries` |
| 12a | Community: safety and moderation | Live (migration 0021) | `community.moderate` | `user_blocks`, `community_comment_reports`, `chat_message_reports`, `community_private.moderation_log` |
| 13 | Community: guides | Live | `community.guides.view` | bundled in the app |
| 14 | Store: deals | Live | `store.deals.view/share/edit` | `store_deals`, `store_favourites`, `store_reports` |
| 15 | My basket | Live | `basket.view/edit` | `basket_items`, `basket_purchase_operations` |
| 16 | Budget | Live | `budget.view/edit` | `expenses` |
| 17 | The first 30 days | Live | `firstdays.view/edit` | `pet_first_days` |
| 18 | Reminders (phone notifications) | Live | | device only |
| 19 | Settings, language, week | Live | | device only |
| 20 | Feature access administration | Live (backend step pending) | `access.admin` | `feature_catalog`, `access_*`, `access_audit` |
| 21 | Demo mode | Live | | in memory |
| 22 | Account deletion and file clean-up | Live (backend step pending) | | `storage_cleanup_jobs`, Edge Function `storage-cleanup` |

Not built: sitters and boarding search, travel checklists, grief mode, sharing a pet with another account, in-app account deletion, dark theme, payments or subscriptions.

---

## 1. Accounts and sign-in

**Screens:** Splash · Sign in · Create an account · Reset password · Account sheet.

* **Sign in.** Email (must match a simple address pattern) and password (at least 8 characters), validated as the user types. *Forgot password?* sends a reset email if the address is valid and always answers neutrally ("If an account uses {email}, a reset link is on its way."). *Create an account* opens sign-up. A *Pet emergency? Find a vet* link works without an account.
* **Create an account.** Name (at least 2 characters), email, password, repeat password. The display name is stored as user metadata and copied into `profiles` by a database trigger. With email confirmation on, the user sees "Almost there: open the confirmation email we just sent, then sign in." Footer: "By creating an account you agree to the Terms of Use and Privacy Policy" (plain text, no link yet).
* **Reset password.** Reached only through the `petloop://auth/reset-password` deep link while a recovery session is active. New password + confirm, *Save password*, *Cancel* signs out.
* **Account sheet** (avatar in the Home top bar): initial, name, email, *Settings*, *Sign out*.
* **Errors** are mapped to twelve friendly cases (no account, wrong password, email taken, not confirmed, rate limited, weak password, network, …).
* **Session** persists on the device; signing out cancels every scheduled reminder and pops every open sheet.
* **Roles.** Every new account joins the *Standard owners* group automatically. Administrator and vet-reviewer roles can only be granted with privileged SQL.

Tests: `test/auth_test.dart`, `test/access/*`, `supabase/tests/signup_roles_test.sql`.

---

## 2. Pets

**Screens:** Welcome · Add a pet (4 steps + All set) · Pet profile · My pets · Picture sheet · Crop · Icon bank · Checklist sheet · Basics sheet.

### 2.1 Pet record

| Field | Rules |
|---|---|
| Name | required, 1 to 60 characters |
| Kind | Dog, Cat, Bird, Rabbit, Reptile, Other (default Dog) |
| Age | exact birth date (up to 120 years back) **or** "About N years/months" stored as an approximate birth date; shown as weeks under a month, months under two years, then years |
| Weight | > 0, at most 2,000 kg; entered in grams for birds and reptiles, stored in kg to the gram |
| Sex | Male / Female / Not sure |
| Neutered or spayed | Yes / No / Not sure |
| Breed | free text up to 60, or *Mixed or not sure* |
| Picture | photo or drawn icon |
| Archived | archived pets keep all records and can be restored |
| Reminder snooze | 7 days |

The form writes back only the sections the owner touched, so a stale screen never overwrites newer values.

### 2.2 Picture

* **Photo**: camera or gallery → downscaled to 1,600 px → round crop (drag to move, pinch to zoom) → 512×512 JPEG at quality 85 (about 60 KB). Stored privately at `<owner>/<pet>/avatar_<time>.jpg`, served through 24-hour signed links, cached on the phone.
* **Icon bank**: 13 drawn animals (two dogs, two cats, parrot, budgie, two rabbits, turtle, gecko, hamster, fish, paw) on yellow, sage, peach or white; species-appropriate icons are suggested first.
* Replacing a photo uploads the new one, saves the pet, then removes the old file (best effort, with a server clean-up queue as backstop).

### 2.3 Add a pet

Four steps; each step is saved, so *Finish later* keeps progress.

1. Picture, name, kind → the pet is created.
2. Age, weight, sex, neutered, breed + *Just arrived home?* (starts the first 30 days).
3. Regular vet (essential) and emergency vet (optional), through Health's vet tiles.
4. Health basics (allergies, conditions, microchip).
5. *All set*: "{name} is ready", "{n} of 5 essentials filled", *Go to {name}'s dashboard*, *Add another pet*.

### 2.4 Essentials and reminders

Five essentials: vet phone, allergies, conditions, age, weight. "Good to have": photo, breed, sex and neutering, microchip, emergency vet.

* One reminder row on Home ("Finish {name}'s profile", "{n} of 5 essentials still to add", one *Add* pill for the next missing item); tapping the row opens the checklist, whose *Remind me in a week* snoozes for 7 days. Nothing else nags: the profile shows missing values as *Add* in its rows.
* A dot on the pet's pill (Home) and on the pet switcher chip (Health) shows while essentials are missing (ignores snooze).
* The checklist sheet lists everything with *Add* / *Answer* rows; each opens the right form (Health for vet, allergies, conditions, microchip; a one-field sheet for age, weight, breed, sex).
* When the last essential is answered, "{name}'s essentials are complete" is announced once.

### 2.5 Profile, My pets, archive and delete

* **Profile** (an overview, no page-level Save): the 88 px picture as its one button (camera badge), the name and a summary line ("Dog · Mix · female, spayed"); then rows that open their own sheets and save on their own: Basics (*Name and kind*, *Age*, *Weight*, *Breed*, *Sex and neutering*), Vet and health (*Vets*, *Health profile*), More (*Documents*, *The first 30 days*). A missing value reads *Add*. *Archive {name}* and *Delete {name}* are under the header's ⋮. The Name and kind sheet guards unsaved text.
* **My pets** (on the You page): one row per pet, a dashed *Add a pet* row, and an *Archived* section with *Restore*.
* **Remove {name}?** offers *Archive* (suggested; disabled for the last visible pet) and *Delete for good*, which "erases {name}'s profile, picture, health records, reminders and documents". Deletion removes the database row first and files after, and never fails because of a file.
* With no pets the router keeps the user on Welcome / Add a pet; Home hides the hero and all cards.

Tests: `test/pets/*` (7 files: add pet, add pet + health, essentials, profile, data, Hebrew, small screens), `test/integration_pets_test.dart`.

---

## 3. Home dashboard

* **Top bar**: brand (shrinks before the pill does), **Emergency** pill, account avatar (opens the You page). Pinned; gets a shadow once scrolled.
* **Pet row**: pet pills, dashed *+*.
* **Hero**: 150 px photo ring, name, Breed / Age / Weight pills (*Add* when unknown, opening that editor).
* **Cards** (each from a module, each gated, one outlined pill at most): profile reminder row · Feeding (*Fed*, or *Set up*) · Activity (*Walk* / *Play*, or *Set up*) · Health upcoming (2 items, or the vet prompt) · This month's spending · Running low (*Bought again*) · The first 30 days (*Open*). Cards that have nothing to say are hidden (spending, running low, first days) or show an invitation.
* Card loading is a silent blank; a failed card reads "Could not load. Tap to try again."

Tests: `test/home_screen_test.dart`, `test/home/*`.

---

## 4. Daily care

**Screens:** Feeding page · Food and portion · Log a meal sheet · Activity page · Walk sheet · Daily goal sheet · Routine form.

### 4.1 Food and calories

| Setting | Rules |
|---|---|
| Food name | up to 80 characters |
| Calories per 100 g | 1 to 2,000 |
| Grams in a cup | 1 to 2,000, optional; portions then also show as cups |
| Usual portion (g) | 1 to 100,000 |
| Daily goal | *By the estimate* or *My own goal* (1 to 100,000) |

**Estimate** (dogs and cats only, needs a weight): 70 × kg^0.75 × factor, rounded to tens. Factors: puppy under 4 months 3.0, under 1 year 2.0, senior dog 8+ 1.4, adult dog 1.6 neutered / 1.8 intact; kitten 2.5, cat 11+ 1.1, adult cat 1.2 neutered / 1.4 intact. Unknown neutering counts as neutered. The estimate is never stored.

### 4.2 Logging

* **Log a meal**: which planned meal (or *Extra*), *Whole portion* / *Half* / *Did not eat* (planned meals only), grams in steps of 10 between 5 and 5,000, "= {cal} cal · {food}", time, Save. Logging a meal that was already logged replaces it.
* **Feeding page**: today "{eaten} / {goal} cal" with a bar, the meal list with remove, *Snack or extra meal*, this week's bars with the goal and the 6-day average, link to Food and portion, meal times (routines shared with Health).
* **Walk sheet**: which planned walk or *Extra*; *Going out now* starts a running walk that survives closing the app (start time stored on the phone); or a past walk of 15 / 30 / 45 / 60 minutes or *Other* (1 to 1,440); type Walk / Play / Run (dogs) or Play / Run (others).
* **Activity page**: today "{min} / {goal} min", entries with *Start* and remove, weekly bars, daily goal sheet (15 to 120 minutes), walk times (dogs only). Default goal 60 minutes for dogs, 30 for others.
* Meals and walks are rows of Health's care plan and care log; feeding and walk entries use the `care.*` capabilities so Daily care keeps working if Health is disabled.

Tests: `test/care/care_logic_test.dart`, `test/care/care_flow_test.dart`.

---

## 5. Health: records, documents, history

**Screens:** Health tab (Overview · Schedule · Records) · Record form (common fields first, the rest under *More details*) · Record detail · Documents list · Photo viewer.

* **Record kinds**: Vet visit (checkup), Vaccination, Preventive, Procedure, Medicine, Document, Note (other). Vaccination, preventive and medicine carry a product name; vaccination and preventive carry a *next due* date. Kind order depends on the species.
* **Status is set by the date**: a record dated in the future is saved as planned and appears in Schedule; otherwise it is done and appears in History. New record defaults to now; a new appointment to tomorrow 09:00. Range: 30 years back to 10 years ahead.
* **Fields**: title (required, ≤ 120), clinic (≤ 200), product (≤ 200), notes (≤ 4,000), cost (amount in ILS by default; "What you paid. It stays with your records and is left out of anything you share with a vet."), next due (after the record date), vet.
* **Follow-ups**: a done vaccination or preventive record with a next-due date creates or moves one planned follow-up at 09:00 that day; clearing the date deletes it; deleting the record deletes open follow-ups.
* **Attachments**: camera, gallery or PDF; photos downscaled to 2,000 px at quality 85; JPEG, PNG, WebP or PDF up to 5 MB; stored privately at `<user>/<pet>/<record>/<uuid>`; photos open full screen with zoom, PDFs through a 10-minute signed link or the share sheet.
* **Overview**: no overall score; *Coming up* (next reminder, next planned record, "{n} reminders need review"), *Quick log* and *Add record*, the vet card (Call, Message, *Find a vet nearby*), then three rows: *Health profile* (allergies · conditions · chipped), *Weight* (value, change, sparkline; opens Records on Weight), *Records* (counts; opens Records). A *Start with one thing* nudge for a pet with nothing yet.
* **Records** (History and Insights merged): one search field and one chip row: All, the record kinds on file, Documents, **Weight**, **Journal**; the count line carries *Share* and *Add record*; Journal has one *Category* menu chip. All = done records newest first grouped by month; search across title, notes, clinic, product and kind; switching pet resets the kind filter.
* **Record detail**: dates, next due, product, vet, notes, files; Edit behind a pencil; Delete inside Edit, always confirmed; *Share this record* as PDF.

Tests: `test/health/health_tab_test.dart`, `history_test.dart`, `health_data_test.dart`, `health_backend_test.dart`, `supabase_deletes_test.dart`, `costs_test.dart`, `health_layout_test.dart`, Hebrew variants.

---

## 6. Health: schedule, medicines, routines

* **Schedule section**: *Today* (open reminders and today's planned records, by time; routines tick with one tap; medicine rows open *Record dose*; a "Done today · n" fold), *Upcoming*, *Needs review*, then the medicine and routine cards. Empty state offers *Add to the schedule* (appointment or due date, medicine, routine).
* **Needs review**: unanswered **medicine** reminders from the last 7 days and planned records whose day has passed. Routines never need review. "Nothing is counted as missed; a medicine reminder leaves this list after 7 days."
* **Medicine form**: name (required, ≤ 120), strength, dose, route (By mouth, On the skin, In the eye, In the ear, Injection, Other, or typed), how often, start, end (not before start), prescribed by, instructions, reminder times and days (at least one day if there are times). No times means "when needed". Each time becomes one reminder row; edits add, retitle or delete rows; new reminders start counting today. Fine print: "The app stores what you enter. It never suggests a dose."
* **Record dose**: *Given now* · *Given at another time* (future refused) · *Not given* · *Not sure*, optional note; one answer per reminder per day (database unique constraint); records who logged it. The dose log keeps a 45-day window.
* **Routines**: kind by species (dog: feeding, walk, grooming, other; cat adds litter cleaning and litter change; bird, rabbit, other: cage cleaning; reptile: enclosure cleaning), title (≤ 80 in the shared form), time, days (follows the week settings; presets every day / weekdays / weekends), *Show in schedule* on/paused. Defaults: litter cleaning 20:00 daily, litter change 10:00 Saturday, everything else 08:00 daily. Deleting a routine keeps its ticks.
* Everything scheduled is handed to the phone reminder scheduler (section 18).

Tests: `test/health/schedule_test.dart`, `medicine_save_test.dart`, Hebrew schedule test.

---

## 7. Health: weight, journal, insights

* **Quick log** (floating button on Schedule and Records; a button on the Overview): pick a category → a level or a weight → optional note and the time noticed (future clamped to now). *Looks urgent? Contact the vet* opens the emergency sheet.
* **Weight**: > 0 and ≤ 500 kg (grams for birds and reptiles), always stored in kg; saving or deleting a weigh-in updates the pet's weight.
* **Levels**: amount categories Usual / Less than usual / More than usual / Not sure; appearance categories Usual / Different from usual / Not sure.
* **Body categories by species** (e.g. dog: appetite, energy, mobility, digestion, skin and coat, dental; bird: diet, droppings, feathers, activity, environment; reptile: feeding, shedding, temperature, humidity, lighting).
* **Behaviour group**: sleep; barking / meowing / vocalisation; biting (cats: biting or scratching); when left alone (dogs and cats); litter box use (cats); other. No "anxiety" labels, by test.
* **Records › Weight**: the weight card (latest value, number of weigh-ins, hand-drawn trend line with vet-visit diamonds, "{x} down/up since {date}", highest and lowest, *Log weight*). **Records › Journal**: newest first, filtered by one *Category* menu (All / Behaviour / per category); tap to edit or delete. Nothing is scored or interpreted.

Tests: `test/health/insights_test.dart`, `behaviour_test.dart`, Hebrew insights test.

---

## 8. Emergency

**Screens:** Emergency sheet · Emergency card · Health profile form · Vet form, picker and list · Emergency kit · Lost-pet card.

* **Emergency button**: always on Home and in Health; yellow dot while no number is saved; one tap opens the sheet; the one-tap call dials the same contact the sheet leads with (emergency vet → regular vet → contact).
* **Emergency sheet**: ONE primary contact (the 24 h emergency vet, else the regular vet, else the emergency contact) with a big *Call now*, *Message* (SMS, or WhatsApp when flagged) and *Directions*; the other contacts as rows with message and call icons; then three rows: *Find an emergency vet nearby*, *Emergency card and kit* ("kit 3 of 6 ready"), *{name} is lost*; and one line, "You place the call or send the message yourself." If an app cannot be opened, a dialog offers *Copy number* / *Copy address*.
* **Message to the vet**: "Hello, this is {owner}, {pet}'s owner." + the owner's words + removable lines for the pet, allergies, conditions, medicines with instructions, microchip. "Lines with nothing to say are left out; nothing is invented."
* **Health profile**: microchip (≤ 40) or *Not chipped*; allergies and conditions one per line, each with *None known*; emergency contact name and phone (≥ 5 digits); notes (≤ 600). Missing vet phone, allergies or conditions are the "critical items" the Pets feature keeps asking for.
* **Vets** belong to the account and are shared by its pets: name (required, ≤ 120), phone, *This number is on WhatsApp* (requires a leading +), address, opening hours, notes. Each pet has a regular and an emergency vet; the picker offers *Use* on saved vets. Deleting a vet warns it is removed from every pet.
* **Emergency card**: identification, allergies, conditions, active medicines, kit and lost-card rows, *Edit health profile*; Share in the header (the contacts are on the sheet).
* **Emergency kit**: carrier (wording by species), food and water, documents, microchip (shows the number and asks whether the registry phone is current), medicines (only while one is active, lists them), *A plan for the protected room* with an optional 300-character note. Ticks store the date. "Your own list, not official guidance. During an emergency follow the Home Front Command's instructions."
* **Lost-pet card**: photo (profile, card-only, or none), description (≤ 400), area (≤ 120; digits trigger "This looks like an exact address…"), last seen, phone (≤ 40) with a mandatory *Show this phone number on the card* tick that any edit revokes, extra line, card language Hebrew (default) or English independent of the app language. The card shows "Looking for {name}", photo, description, area, when, "Microchipped" (never the number), "Seen {name}? Please call {phone}", "Made with PetLoop". Never on it: the vet, a saved address. *Share as image* (≈1,080 px PNG) or *Share as PDF to print* (A4). *{name} is back home* puts the card away and keeps only description, phone and language.

Tests: `test/health/emergency_test.dart`, `emergency_kit_test.dart`, `lost_card_test.dart`, `test/home/home_emergency_test.dart`, Hebrew emergency test.

---

## 9. Health report sharing

* *Share summary* (Overview, Emergency card) and *Share this record* (record detail).
* Content: "{pet}: health summary" or "{pet}: {record}", species / breed / age / weight, "Prepared on {date} by {owner} with PetLoop", facts present (microchip, allergies, conditions, active medicines, vets, contact, notes), a Date / Kind / Record / Details table with up to 25 recent done records. **Cost is never included.**
* Footer on every page: "Written by the owner in PetLoop. It is a record of what was entered, not veterinary advice."
* Text PDF with embedded Nunito or Fredoka (right-to-left for Hebrew), multi-page; handed to the OS share sheet. The app sends nothing itself.

Tests: `test/health/health_hebrew_pdf_test.dart`, `costs_test.dart`.

---

## 10. Find a vet

**Screens:** choice (Emergency care / Long term care) · Where to look · Results · Legend sheet · Link listing sheet · Directory review (reviewers).

### 10.1 Search

* **Entry points**: side menu, Emergency sheet, sign-in screen (no account needed), first-days task.
* **Where**: *Use my location* (one fix at medium accuracy, 12 s limit, "used for this search only and is not saved") or a typed place (61 bundled Israeli localities first, then server geocoding). Fallbacks: permission denied, denied forever (*Open settings*), location off, unavailable, outside Israel. Accuracy worse than 1,500 m is flagged as approximate.
* **Radius ladders**: emergency 10 / 25 / 50 / 120 km (wider until at least 2 strong results); long term 5 / 10 / 20 km (at least 3 results). *Search up to {km} km* steps up.
* **Results, emergency mode**: *Call before you go* banner; sections *Advertising emergency service* (first two labelled *Nearest option* / *Second option*), *Emergency service not re-confirmed*, *Other vets nearby* ("Not confirmed as emergency services. Call to ask."). **Long term**: nearest first.
* **Result card**: distance, address, intake line, emergency claim with source and check date, published hours, species and services when sourced, stale note, temporarily-closed note; Call, Directions (Android `geo:` so Waze or Maps can take it; otherwise Google Maps directions), Details, Save (long term, signed in), Link (reviewers).
* **Save** pre-fills only name, phone and address into Health's vet form as the regular vet; the owner confirms there.
* **Evidence labels**:

| Label | Meaning |
|---|---|
| Listed nearby | found in a map listing; emergency care not confirmed by PetLoop |
| Emergency service advertised (· 24/7) | a curated claim with an https source, checked or confirmed on a date |
| Emergency service not re-confirmed | the claim is no longer current, sourced and checked |
| Published hours: open / closed / not published | provider's live flag, or an advertised 24/7 schedule |
| Accepting / with limits / sending elsewhere | the facility's own unexpired report (≤ 6 h) |
| Stale | not checked for over 30 days |

* **Offline behaviour**: if the function fails, the app reads the public directory views directly and ranks locally; if that fails, it uses the directory copy saved on the phone ("saved on this phone on {date}"); otherwise an offline state.
* **Demo**: made-up "Demo …" facilities around the search point; a name containing "24/7" deliberately earns no label.

### 10.2 Server side

* Edge Function `find-vet`: actions `search`, `geocode`, `regions`; authorises `findvet.search` (anonymous allowed only while *Public vet search* is on); 30 requests per 10 minutes per hashed client; daily caps of 30 Google Places calls and 300 geocodes; Google Places Nearby Search (type `veterinary_care`, up to 20, by distance, ≤ 50 km) and Geocoding (`country:IL`); only place IDs are ever stored; responses `no-store`; coordinates, queries and IPs are never logged.
* Matching listings to curated facilities: a stored place-ID link, or all of: within 120 m, name similarity ≥ 0.6 (bigram Dice after Hebrew normalisation), and same phone or same street and house number. Heuristic matches open a low-severity review item.
* Edge Function `vet-directory-weekly` (Mondays 00:00 UTC via pg_cron): re-reads each facility's own website (robots.txt respected, same host only, 10 s, 2 MB), re-stamps or downgrades claims, detects closure words, phone conflicts and new emergency evidence, opens review items. Never calls Google.
* Migration 0019 (6 Oct 2026) keeps curated vets visible to signed-in searches when public search is switched off.

### 10.3 Directory review (reviewers)

Needs `findvet.admin` plus directory-admin membership. *Needs attention* list (high → low) with Resolved / Dismiss; *Facilities* list with status and last check; actions Approve, Mark for review, Withdraw, Withdraw emergency, Correct a fact (emergency, phone, address, website, species, services, schedule; https source required); every action asks for a note. Reviewers can link a Google listing to a facility from a result card or a link-candidate item.

Seed: two pending Israeli facilities (Hebrew University Veterinary Teaching Hospital, Rishon LeZion; Vet Center, Rosh HaAyin) with claims read from their own sites on 3 October 2026 and open *verify coordinates* items.

Backend steps still pending (owner): deploy the updated `find-vet`, apply 0019, set the Google key and caps, schedule the weekly job. Full design: `docs/find_a_vet.md`.

Tests: `test/findvet/*` (4 files), `supabase/functions/_tests/*` (96 Node/Deno tests across 10 files), `supabase/tests/findvet_public_toggle_test.sql`.

---

## 11. Community: feed

* **Feed**: cards newest first, 30 at a time (more load near the end of the list), pull to refresh. Each card: avatar (tap → the member's page) and name (or "Pet lover"), "with {pet}", relative time, "Edited" when the author changed the text, a kind tag (Question, Tip, Recommendation, Lost & found; moments carry none) and "Answered" on a question with a helpful answer, text, optional photo (double tap on the photo likes), like heart with count, comment bubble with count.
* **Above the posts**: ONE filter row: a *Dogs ▾* menu (Dogs / Cats / Everything, shared with Chat and Guides, starting on the selected pet's animal; posts for everyone show under every animal), then the kind chips (All posts, Moment, Question, Tip, Recommendation, Lost & found). Search opens from the magnifier in the Community header (words anywhere in the text, on the keyboard's search key). Then the advice line, once, with *Hide* for the session. A narrowed feed with nothing to show says "No posts found". The header has search and the activity bell; Community safety is on the You page.
* **Menu** (⋯): *Edit* and *Delete* on one's own posts (with `community.feed.edit`), *Share* on every post (the phone's share sheet: "{name} on PetLoop: {text}"), *Report* (with `community.feed.post`) and *Block {name}* on others'.
* **New post** (full screen): "Everyone in the community can see this"; "What kind of post?" chips with a hint per kind (a question: "What would you like to ask other owners?"; lost and found: "Describe the animal, where and when, and how to reach you"); text up to 2,000 characters, autofocus, keeps the typed direction; *About* chips tag one of the owner's pets by name only, and the pet's animal decides under which chip the post shows; one optional photo (gallery or camera, downscaled to 1,600 px, 16:9 preview, *Remove photo*); *Post* enabled once there is text; leaving asks *Discard this post?* The community rules come first, once.
* **Edit post**: the same screen titled "Edit post", text and kind only, *Save* once something changed; "Your post was updated".
* **Likes**: optimistic, serialised per post, one per member (primary key), rollback with a snackbar on failure.
* **Post detail**: the card, *Comments*, comments oldest first (up to 500), comment field up to 1,000 characters. Under a question, its author can open ⋯ on someone's comment and *Mark as the helpful answer* (or take it back); the helpful answer moves to the top in a green frame tagged "Helpful answer". ⋯ on others' comments also reports or blocks.
* **Report**: reasons Spam or advertising / Unkind or abusive / Inappropriate or upsetting / Something else; the post is hidden for the reporter at once; three reports hide it for everyone until a moderator decides (see 12a).
* **Delete own post**: "Its comments and likes go with it. This cannot be undone."; the photo is queued for clean-up.
* **Visibility**: signed-in members see posts, comments, names and avatars, except what they reported, what three reports hid and the content of members they blocked; pets stay private (only a typed name).

Tests: `test/community/*` (11 files), including `community_feed_members_test.dart`; `supabase/tests/community_feed_profiles_test.sql`.

---

## 12. Community: chat

* **Rooms**: scope chips Dogs / Cats / Everything (starts on the selected pet's species, resets when the pet changes); 9 seeded rooms: general, puppies, training, seniors, health ("Ask other owners. For anything urgent, call your vet"), kittens, cat litter, cat behaviour, senior cats. Each card shows the latest message ("Maya: …", "You: …", "Photo" for a photo), its time (today: HH:mm, then Yesterday / date) and an unread badge (coral, "99+" cap); a room without messages shows its description. The liveliest rooms come first, then the rest in their seeded order. Pull to refresh.
* **Unread**: `chat_reads` holds when each member last read each room (`mark_chat_read()` sets it with the server clock); `chat_room_summaries` counts messages from others since then (a room never opened counts the last 3 days; at most 100 are counted). Opening a room, and every new message while it is open, marks it read.
* **Conversation**: realtime (newest 200; scrolling up loads 50 older at a time down to "This is the start of the conversation"). Messages by one person within 5 minutes form a run: name and avatar at its start, time at its end, bubbles close together. Own messages yellow at the end side, others white at the start side, mirrored in RTL. While reading older messages a coral button leads back to the latest and counts what arrived ("2 new messages").
* **Long-press a message**: six reactions (👍 ❤️ 😂 😮 😢 🐾) as a row, *Reply*, *Copy*, *Delete* (own; "It disappears for everyone in the room."), *Report* (others'; needs `community.chat.send`), *Block {name}* (others'). Reactions show as chips under the bubble with counts; tapping a chip adds or takes back the reader's.
* **Replies** quote the answered message (name + 2 lines, or "Photo"); a quoted message that is gone or hidden reads "The original message is not available".
* **Photos**: the add-photo button beside the field (gallery or camera, same picker as posts), a thumbnail with *Remove photo* above the field, a photo alone may be sent; in the bubble up to 240 px wide, tap for a full-screen viewer with pinch to zoom.
* **Sending** is optimistic: the message shows at once ("Sending…"), and on failure stays with a coral outline and "Not sent. Tap to try again." plus a snackbar with the reason; tapping offers *Try again* or *Delete*.
* **People**: tapping an avatar or a name opens the member's page (see 12b); a room can be muted from its info sheet.
* **Advice notice** at the top of every room: "Members share personal experience, not professional advice. Contact a professional" → the emergency sheet. It can be hidden per room with its close button (remembered on the phone), except in *Health questions*; the room's info sheet (ⓘ in the header) always shows it, with the room description and the community rules.
* **Limits**: 1,000 characters per message; the database refuses more than 15 messages a minute from one member ("That was quick! Please wait a minute before sending more.").

Tests: `test/community/community_chat_safety_test.dart` and the chat groups of the other community test files; `supabase/tests/community_chat_safety_test.sql`.

---

## 12a. Community: safety and moderation

* **Community rules** (5): be kind; no selling animals, ads or spam; share experience, not diagnoses; keep private details private; report what breaks the rules (three reports hide something until a moderator looks). Shown once per member and phone, before the first post, comment or chat message, with *Agree and continue*; closing the sheet sends nothing. Always readable from *Community safety* and from a room's info sheet.
* **Community safety** page (shield button in the Community header): "Blocking and reporting are private: nobody is told who did it.", the rules, *Blocked members* with *Unblock*, and for moderators *Review reports* with the waiting count.
* **Blocking** from a post's menu, a comment's ⋯ button or a message's long-press: "Their posts, comments and messages will no longer appear for you. Nobody is told." Row level security hides the blocked member's posts, comments and messages (and the counts and room previews built from them); the screens also filter at once.
* **Reporting**: posts (as before), comments (⋯ → *Report*, needs `community.feed.post`) and messages (needs `community.chat.send`), with the same four reasons. What a member reported disappears for them at once.
* **Hidden by reports**: three reports since the last moderator decision hide a post, comment or message from everyone except its author and moderators (`hidden_at`).
* **Moderators** hold the capability `community.moderate` (not in the Standard owners group; granted per person in the permissions screen; permission administrators got it with 0021). *Review reports* lists every reported item newest report first: kind, *Hidden* tag, author, time, room, text, photo, report count and reasons; *Keep* shows it again and starts a fresh count, *Remove* deletes it after "Remove it for everyone?" (its photo is queued for clean-up). Decisions are logged in `community_private.moderation_log`.
* **Rate limits** (database): 6 posts per 10 minutes, 20 comments per 5 minutes, 15 messages per minute.

---

## 12b. Community: members, activity and muting

* **Member page** (tap an avatar or a name in the feed, a comment or a chat room): avatar, name, city · number of posts, "Member since {month year}", the member's public line, their latest 50 posts (opening one keeps the page below it), and *Block {name}*; for a blocked member "You blocked this member." with *Unblock* and no posts.
* **My page**: *Edit profile* opens "About me" (up to 160 characters) and "City" (up to 40, optional) with "Other members see this. Leave anything you prefer to keep private out."; "Your profile was updated".
* **Activity** (bell in the Community header, with a yellow dot while something new arrived since the page was last opened on this phone): "{name} commented on your post", "{name} liked your post", "{name} answered your message", with the words and the time; tapping opens the post or the room above the Activity page. Blocked members' doings are left out. The same events can also arrive as push notifications (12c).
* **Muting** a room in its info sheet (ⓘ → *Mute this room*): the room shows a muted bell instead of an unread count; kept on the phone.

---

## 12c. Community push notifications

* **What arrives** on the member's phones, even with PetLoop closed: "{name} commented on your post", "{name} answered your message" (on by default) and "{name} liked your post" (off by default; at most one an hour per post), with up to 140 characters of the comment or message ("Photo" for a photo answer), in the language the phone's app shows. A newer notification about the same post or room replaces the older one.
* **Never**: about one's own doings, from a member one blocked, for a kind one switched off, without access to the feature, or while the app is open (then the Activity bell and the room list refresh instead).
* **Tapping** opens the post (fetched first if the feed has not loaded it) or the chat room; a notification that started the app opens its target once signed in.
* **Settings → Notifications** gets a *Community* card (only when push is available): *Answers to my chat messages*, *Comments on my posts*, *Likes on my posts* ("At most one a post every hour."), and "Sent to this phone even when PetLoop is closed. Members you blocked never notify you." Saved on the server; a switch goes back if saving fails.
* **Phones**: registered after sign-in, again on a new token or language; removed before sign-out; a session that ended elsewhere forgets its token so the server drops it. Android only for now (iPhone needs an Apple developer account and an APNs key).
* **Setup** (owner): Firebase project on `petloop-510512`, the Android app's four values in `env.json`, the service account key and a job secret as function secrets, migration 0023, deploy `community-push`, run `supabase/scheduling/community_push.sql` (`docs/push_notifications.md`).

Tests: `test/notifications/push_test.dart`, `supabase/functions/_tests/push.test.ts`, `supabase/tests/community_push_test.sql`.

---

## 13. Community: guides

* **Library**: 18 bundled guides (9 dog, 9 cat) in 6 categories: Getting started, Home and cleaning, Training and behaviour, Nutrition, Health and grooming, Senior care. One filter row (the animal menu, then category chips); search from the header (every typed word must appear); cards show category icon, title, summary, "N min read" (200 words/min), tags *Reviewed* (none today) / *English only*, "By {author} · Updated {date}".
* **Reader**: category pill, title, reading time, a byline ("By {author} · Updated {date} · Not reviewed by a veterinarian"), the text, then **About this guide** after it: Written by "PetLoop team — App content team, writing with an AI assistant. Not veterinarians or trainers."; Professional review "Not reviewed by a veterinarian"; Last updated 30 September 2026; Sources "None cited / General, widely accepted pet-care guidance." Then intro, sections, the yellow box "This guide is general guidance and not a substitute for advice from your veterinarian." and a *Contact a professional* button.
* **Rules enforced by tests**: no dose numbers in any guide; the cat vet guide must say "only a vet who examines them can" and "When in doubt, phone your vet practice"; Hebrew versions keep every caution, add nothing, drop nothing, are gender-neutral and have no exclamation marks.
* Guides follow the app language; an untranslated guide falls back to English with a tag. Other features deep-link to a guide (first 30 days → "Your puppy's first week at home").

| Dogs | Cats |
|---|---|
| Your puppy's first week at home · House training without the stress · Sit, stay and come · Walking nicely on a loose lead · How much and how often to feed · Foods your dog should never eat · A simple grooming routine · Knowing when to call the vet · Keeping an older dog comfortable | Your cat's first week at home · Bringing home a second cat · Setting up the litter box · How many litter boxes do you need? · Keeping litter smell and mess under control · Play and enrichment for indoor cats · When your cat keeps you up at night · Scratching and play biting · Knowing when to call the vet about your cat |

---

## 14. Store: deals

* **Store tab**: header with search (opens in place of the segments) and the heart → Saved deals; segmented *Deals | Basket*; one chip row: the animal menu (*For dogs ▾* … *All animals*; it never changes the selected pet) then the categories (All, Food, Treats, Litter & cleaning, Toys, Health, Grooming, Accessories, Beds & crates); count line and the sort chip (Biggest discount, Lowest price, Lowest unit price, Newest, Ending soon); *Share a deal* floating button.
* **Deal card**: image or category tile, "-NN %" badge (or *Expired*), animals tag, title, current and old price, unit-price pill, delivery line, save heart.
* **Deal detail**: image, pills (category, "For dogs and cats", origin *PetLoop pick* / *Shared by you* / *Shared by {name}*), expired or stale notes, price card (you save, unit price ₪/kg ₪/l or each, package, delivery, final price), seller, *Price checked {date}*, posted, ends, description, *Report as expired*, *Delete my deal* (own), **Open offer** ("Opens {host} in your browser"). Nothing is bought in the app.
* **Share a deal** (two steps: *What and the price*, then *Details (optional)*; Back on step 2 returns to step 1): title (≥ 3, ≤ 120), category, animals (default the Store's animal chip, else the selected pet's species; "All pets" = none), price now (> 0 and below the old price), price before, live "That is NN % off", optional package size and unit with unit-price hint, delivery (Not sure / Free / Paid), seller (≤ 80), https link, description (≤ 1,000), end date (today to +365). Comma decimals accepted. "Thanks! Your deal is live."
* **Rules**: discount = round((1 − price/original) × 100); unit price excludes delivery and compares only within the same unit kind; stale after 30 days; expired deals sort last; search matches every word across title, description, seller and category.
* **Server guards**: a trigger stamps `posted_at` and the sharer's name so nothing can be backdated or impersonated; the price-checked date re-stamps only when a price, delivery or package changes; curated deals (*PetLoop pick*) can only be added in the dashboard; links must be https.
* **Saved deals**: hearted deals, newest first, expired last; optimistic with rollback.
* **Report as expired**: one per member per deal; does not hide the deal; reviewed in the dashboard.
* No affiliate, referral or commission logic exists. Seed and demo sellers are invented and link to `example.com`.

Tests: `test/store/*` (15 files).

---

## 15. My basket

* **What it is**: the products bought again and again (food, litter, consumables, other) with a run-out date, a reminder before it, and a one-tap *Bought again* that also records the expense.
* **Basket view** (Store's second segment, or standalone): tiles grouped by pet, "{name} · {pet}", a *left* bar (coral when low), "bought 08.09 · ₪240 · runs out 07.10" / "ran out" / "Not bought yet", "by N g a day from feeding", a "N deals on food for dogs ›" link when live deals match, *Bought again*.
* **Product form**: name (≤ 80), pet (required), kind Food / Litter / Consumable / Other, package size (> 0, ≤ 100,000; kg, g, l, units), price (optional, ≤ 1,000,000), bought on (today default), how long a package lasts: food *By the feeding* ("About N days, by G g a day") or *My own*; other kinds an optional 1 to 3,650 days (shown in weeks when whole weeks ≥ 2). *Remove this product?* keeps past purchases in the budget.
* **Logic**: grams per day = portion × active meals per week ÷ 7; lasts = owner's value, else package grams ÷ grams per day; runs out = last bought + lasts; running low = 7 days or less (including already run out).
* **Reminder**: 5 days before run-out at 10:00, "{name} is running low"; re-planned on every change and at sign-in.
* **Bought again**: price pre-filled, date today or earlier; saved through a transactional server function with a client operation id so a retry can never record the purchase twice; the dialog locks the fields after a failure and explains why. "₪X added to the budget."
* **Home card** *Running low*: up to 3 items with "runs out today / tomorrow / in N days".

Tests: `test/budget/budget_flow_test.dart`, `supabase/tests/feature_access_test.sql` (idempotent purchase).

---

## 16. Budget

* **Budget page** (side menu, Home card): pet pills plus *All the home* (default); month switcher (next disabled on the current month); *Spent* with the total, last month's total, "↑ N % from {month}" (hidden when last month was 0), *Monthly average* ("Over the last 12 months at most. A yearly cost counts as 1/12 in every month."); a note if Health costs failed to load; bars by category (largest first); *Add expense*; the expense list with title, date, pet or *Whole home*, source tag (*manual* / *from the basket* / *from Health*), recurrence tag, amount. Health lines are read-only.
* **Expense form**: amount (> 0, ≤ 1,000,000, ₪), category (Food, Litter and consumables, Vet and medicines, Equipment, Services, Other), for *Whole home* or a pet, date (2000 to +1 year), note (≤ 120), how often Once / Every month / Every year, *Stop repeating* (sets an end date), delete with a recurring-expense warning.
* **Rules**: one-off counts in its month; monthly counts every later month on the same day (31st clamps); yearly the same month each year; nothing counts before its day arrives or after it ended. Health costs from done records are included as *Vet and medicines* and never copied, so nothing is double counted. Only ILS entries are summed. Totals in whole cents. Average = non-yearly payments in the window ÷ months + each running yearly amount ÷ 12.
* **Principle**: no comparison with other owners.
* **Home card** *This month's spending*: total, change vs last month, top 2 categories; hidden when empty.

Tests: `test/budget/budget_logic_test.dart`, `budget_flow_test.dart`.

---

## 17. The first 30 days

* **Start**: *Just arrived home?* in add-a-pet step 2 (arrival day within the last 30 days), or *Start the first 30 days* on the pet profile.
* **Model**: arrival day is day 1 (calendar days in UTC); 30 days; stages running / finished / over / closed; the Home card shows only while running.
* **Tasks** (bundled): dogs 12 (basics, rest spot, food, meal times, walk times, name tag, first vet visit, the puppy guide, microchip, vaccines, first walks, house rules); cats 11 (basics, safe room, food, meal times, first vet visit, the cat guide, microchip, vaccines, scratching, explore, play); other species 7 (home, quiet, food, meal times, first vet visit, cleaning, guides). Split into *First week* (days 1 to 7) and *Weeks 2 to 4*.
* **Automatic ticks** from real data ("Done in the app"): food set, an active feeding routine, an active walk routine, a checkup dated on or after arrival, microchip answered, an active cage-cleaning routine. Automatic ticks are never stored; manual ticks go through an atomic server function.
* **Action pills** open the right place: Store category, Feeding, Activity, Food settings, Add visit (planned checkup), Health profile, Schedule, Routine, Guides, a specific guide.
* **Page**: "Arrived home {date}", "Day N of 30", "{x/y} done", progress, the two sections, *Close the first 30 days* (confirmed; then read-only).
* **Home card**: "The first 30 days of {name}", Day N, done/total, *Next: {task}*, *Open*.

Tests: `test/firstdays/first_days_logic_test.dart`, `first_days_flow_test.dart`.

---

## 18. Reminders (phone notifications)

* **What rings**: meals, walks and medicines at their time for the next 7 days (skipped when already answered; grooming and cleaning never ring); appointments and due records the evening before at 18:00 and 2 hours before; basket items 5 days before run-out at 10:00.
* **Texts**: title "PetLoop · {pet}"; "{meal} · time to feed", "Time for a walk", "{medicine} · {dose}", "Today 18:20: General check · Park Vet Clinic", "{item} is running low".
* **Permission**: never at startup; once per phone, when the account has something to remind about, via a two-step sheet (*Turn on reminders* / *Not now*; Android: *Open Alarms & reminders* for exact timing).
* **Settings** (Settings → Notifications): master switch; per kind Meals, Walks, Medicines, Appointments and vaccinations, Basket running low; quiet hours 22:00 to 07:00 (meals, walks, basket move to 07:00; medicines and appointments never delayed); exact-time status with *Allow*; "PetLoop may not show notifications" with *Open phone settings*.
* **Behaviour**: *In 15 min* snooze action (also from the background); tapping opens Home → care page, Health → Schedule, or the basket, with the right pet selected; limits of 48 per pet group and 250 total (60 on iOS); re-planned when the language changes; cancelled on sign-out; none on web or desktop.

Tests: `test/notifications/*` (6 files).

---

## 19. Settings, language, week

* **You page** (the avatar): My pets, Budget, Settings, Community safety, About PetLoop (legal links, map credits, version), Admin tools (Feature access, Directory review, Park suggestions; administrators only), *Sign out*, *Delete account*.
* **Settings page**: three rows with the current choice as subtitle, each opening a short page: *Language* (*Follow the phone*, עברית, English; "What people write stays in the language it was written in."), *Week* (first day Saturday / Sunday / Monday; weekdays Sunday to Thursday / Monday to Friday; live preview of the weekend), *Notifications* (section 18 and the community push switches); footer "These settings are saved on this phone." Every choice applies at once.
* **Language pill** on the sign-in screens switches instantly.

Tests: `test/settings/*`, `test/l10n/*` (4 files, including a check that every Hebrew placeholder is isolated and that every key is translated).

---

## 20. Feature access administration

* **Entry**: Home → Menu → *Feature access* (also from the Welcome screen), for accounts in `access_admins` only.
* **Tabs**: **Users** (pick an account by email, toggle group memberships, set Inherit / Allow / Deny per capability, see the effective result and its reason), **Groups** (create, name ≤ 80, edit rules), **Features** (enable / disable each section for everyone; separate *Public vet search* switch), **Audit** (filters by administrator, action type and date; pages of 50; before/after details).
* **Model**: 10 features, 30 capabilities, *Standard owners* group gets everything except `access.admin` and `findvet.admin`. Precedence: feature disabled → required view → individual rule → any group deny → any group allow → deny. Enforced in the app (gates, router, hidden entries) **and** on the server (restrictive row-level policies on 24 tables, storage policies, RPC guards, Edge Function check).
* **Audit** is append-only, never expires, records administrator UUID, email snapshot, UTC time and before/after values in the same transaction, and also mirrors vet-directory review actions.
* The app refreshes access every 60 s and on resume; a failed refresh shows *Could not load account permissions* rather than keeping a stale grant.
* Pending owner steps: bootstrap seed on the live project, redeploy `find-vet`.

Tests: `test/access/*` (5 files), `supabase/tests/feature_access_test.sql`, `administration_history_test.sql`, `history_persistence_*.sql`.

---

## 21. Demo mode

* Active when the build has no Supabase settings **and** it is a debug build or `PETLOOP_DEMO=true` was passed. A release without settings refuses to start otherwise.
* Red **DEMO** banner on every screen. Account `demo@petloop.app` / `kelly1234` (user "Alex"); pets Kelly (complete: Mix, 13.6 years, 23 kg, photo, records, medicines, routines, weights, vets) and Soya (name only, day 10 of the first 30 days). Health's clock is pinned to 10 June 2025 so the sample data always looks current. Seeded feed, chat rooms, 35 deals, basket items and expenses. The demo account previews administration and directory review in memory. Nothing persists across restarts and nothing reaches a server.

---

## 22. Account deletion and file clean-up

* There is **no in-app delete-account button yet**; deletion is done by the operator (dashboard or admin API) on request.
* Deleting an account cascades every owned row (profile, pets and all pet-keyed tables, vets, posts with their likes, comments and reports, messages, shared deals, favourites, basket operations, group memberships). Rows that reference the user as an actor keep the row and null the reference. The administration audit and vet-directory actions are retained (actor UUID and email snapshot).
* Files (pet photos, documents, post photos) are queued by database triggers into `storage_cleanup_jobs`; the Edge Function `storage-cleanup` (bearer secret, up to 100 jobs per call) deletes confirmed orphans. Migration 0018 lets the queue outlive the account. The client also drains its own queue on sign-in and resume.
* Pending owner steps: deploy `storage-cleanup`, set its secret, schedule it.

Tests: `supabase/tests/account_deletion_test.sql`, `supabase/functions/_tests/storage_cleanup.test.ts`.

---

## Test inventory

| Suite | Count |
|---|---|
| Flutter widget and unit test files | 86 (about 1,090 test cases; last full run 1,257 passed) |
| Edge Function tests (Node / Deno) | 10 files, 96 tests |
| SQL tests in a disposable PostgreSQL 17 container | 8 files |
| Continuous integration | boundary check → analyze → flutter test → node tests → database harness on every pull request and push to `main`; unsigned iOS build on `main` |
