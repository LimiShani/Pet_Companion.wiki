# PetLoop · Legal Document

| | |
|---|---|
| **Document** | Part A: third-party licences and intellectual property inventory · Part B: data inventory for privacy compliance · Part C: Terms of Use template · Part D: Privacy Policy template · Part E: safety wording already in the product · Part F: open items for counsel |
| **Source state** | `main` at commit `161c8d6`, 17 October 2026 (Part B, Part E and Part F updated for the October 2026 improvement round; Parts A, C and D first written against `a3cb239`, 7 October 2026). The published pages in the repository, `docs/legal/privacy*.html` and `terms*.html`, are at Privacy Policy **1.2** (15 October 2026) and Terms of Use **1.1** (13 October 2026) |
| **Status** | **Draft prepared with an AI assistant from the code base. It is not legal advice.** Nothing here may be published until the placeholders are filled, the business model is settled, and an Israeli lawyer practising in technology, consumer and privacy law has reviewed it. |
| **Related** | `docs/PetLoop_Terms_and_Safety_Draft_HE.docx` (Hebrew terms-of-use draft v0.1 of 4 October 2026, with an internal operator appendix) is the authoritative Hebrew draft for the Israeli market; Part C below is its English counterpart and follows its clause structure. |
| **Companion pages** | [[Design-Document]] · [[Technical-Document]] · [[Feature-Breakdown]] |

---

# Part A · Third-party licences and intellectual property

## A.1 Direct dependencies (pubspec.yaml, versions from pubspec.lock)

Licence names were read from the LICENSE files in the local pub cache.

| Package | Version | Licence | Notes |
|---|---|---|---|
| flutter, flutter_localizations, flutter_test (SDK) | 3.35.7 | BSD-3-Clause | the engine bundles further notices (Skia, ICU, …) which Flutter's own licence page lists |
| flutter_riverpod | 3.3.2 | MIT | |
| go_router | 17.2.3 | BSD-3-Clause | |
| supabase_flutter | 2.17.2 | MIT | pulls supabase, gotrue, postgrest, realtime_client, storage_client, functions_client (all MIT) |
| flutter_local_notifications | 20.1.0 | BSD-3-Clause | |
| timezone | 0.10.1 | BSD-2-Clause | |
| shared_preferences | 2.5.5 | BSD-3-Clause | |
| intl | 0.20.2 | BSD-3-Clause | |
| cached_network_image | 3.4.1 | MIT | |
| flutter_svg | 2.3.0 | MIT | |
| image_picker | 1.2.2 | BSD-3-Clause | Android and iOS parts also carry Apache-2.0 text |
| crop_your_image | 2.0.1 | Apache-2.0 | |
| image | 4.10.1 | MIT | |
| file_picker | 11.0.3 | MIT | |
| pdf | 3.12.0 | Apache-2.0 | |
| share_plus | 12.0.2 | BSD-3-Clause | |
| url_launcher | 6.3.2 | BSD-3-Clause | |
| geolocator | 14.0.2 | MIT | brings `play-services-location` on Android (Google Play Services terms) |
| uuid | 4.6.0 | MIT | |
| firebase_core | 4.15.0 | BSD-3-Clause | push notifications; brings Firebase Android SDKs (Apache-2.0, Google APIs Terms) |
| firebase_messaging | 16.7.0 | BSD-3-Clause | push notifications |
| google_fonts | 8.1.0 | BSD-3-Clause | **used only in tests**; no runtime font download |
| flutter_lints (dev) | 6.0.0 | BSD-3-Clause | |
| http (dev) | 1.6.0 | BSD-3-Clause | |
| petloop_access (path) | 1.0.0 | first party | |

**Transitive packages**: 181 in the lockfile; MIT, BSD-2, BSD-3 and Apache-2.0 only, except four MPL-2.0 Linux-only plugin dependencies (dbus, geoclue, gsettings, gtk) that are not compiled into Android or iOS builds. No GPL or LGPL code was found.

**Native Android libraries**: AndroidX (Apache-2.0), Gson (Apache-2.0), `desugar_jdk_libs` 2.1.4 (GPL-2.0 with Classpath Exception; confirm), Google Play Services Location 21.2.0 (Google Play Services terms, not open source).

**Obligations arising**: MIT, BSD and Apache-2.0 all require that the copyright notice and licence text accompany the distribution. Flutter apps normally satisfy this through the built-in licence page (`showLicensePage` / `LicenseRegistry`). **PetLoop has no licence page yet** (see F.1).

## A.2 Fonts

| Font | Files | Licence | Copyright |
|---|---|---|---|
| Nunito | Regular, Medium, SemiBold, Bold, ExtraBold | SIL Open Font License 1.1 (`assets/fonts/OFL-Nunito.txt`) | Copyright 2014 The Nunito Project Authors (github.com/googlefonts/nunito) |
| Fredoka | Regular, Medium, SemiBold, Bold | SIL Open Font License 1.1 (`assets/fonts/OFL-Fredoka.txt`) | Copyright 2016 The Fredoka Project Authors (github.com/hafontia/Fredoka-One) |

The OFL texts ship inside the app bundle but are not displayed anywhere. The OFL permits bundling and **embedding in PDFs** (the health report and lost-pet card embed the fonts), forbids selling the fonts on their own, and reserves the font names, which PetLoop does not alter.

## A.3 Brand, illustrations and images

| Asset | Origin | Rights position |
|---|---|---|
| PetLoop mark, English wordmark, Hebrew tagline, launcher icons (`assets/brand`, Android/iOS/web icons) | traced from the owner's agreed design board (`Design Assets/PetLoop_Asset_Pack`) | first party; **"PetLoop" is not a registered trademark** (see F.3) |
| Hebrew-name wordmark פטלופ | derived from DejaVu Sans Bold (Bitstream Vera / DejaVu licence, permissive, attribution recommended) | not shipped in the app today |
| 30 UI line icons (`assets/icons`) | drawn for the asset pack | first party |
| 3 illustrated card icons and the first-days icon (`assets/images/icon_*.svg`) | asset pack, re-traced to SVG | first party |
| Sign-in banner layers (`assets/banner`) | **AI-generated** from the owner's reference image (`GENERATION_NOTES.txt`), then vectorised with vtracer 0.6.15 (MIT) | copyright status of AI-generated art varies by jurisdiction; treat as first-party work product and keep the generation notes |
| `assets/images/kelly.png` (demo pet photo) | came with the initial scaffold; **provenance undocumented** | confirm it is the owner's own photograph (F.4) |
| Sample sellers, deals and people in demo and seed data | invented; all links point to `example.com` | no third-party rights |

The `Design Assets/` folder is not tracked in git and carries no licence or attribution file.

## A.4 Embedded content

| Content | Origin | Position |
|---|---|---|
| 18 care guides (EN + HE, about 1,900 lines) | drafted with an AI writing assistant under the owner's direction; no veterinary or training professional wrote or reviewed them; no sources cited | first-party text; the app states authorship, the lack of professional review and the disclaimer on every guide |
| 207 Israeli locality names, aliases and centres (`tool/data/il_localities.json`, generated into `lib/services/findvet/regions/il_localities.dart` and `supabase/functions/_shared/regions/il_localities.ts`) | OpenStreetMap (`place=city/town`, local councils), generated by `tool/gen_il_localities.py` on 10-11 October 2026; the 18 Israeli localities of Judea and Samaria have centres taken from OpenStreetMap place nodes (Ma'ale Adumim from OpenStreetMap's Nominatim) | OpenStreetMap data under the ODbL: attribution required (A.6) |
| Dog parks (about 714 in October 2026, table `dog_parks`) | OpenStreetMap `leisure=dog_park`, imported monthly by the `parks-import` Edge Function; names of unnamed parks come from the nearest OpenStreetMap street; members' corrections are added only after a reviewer approves them | OpenStreetMap data under the ODbL; the table is a Derivative Database (A.6) |
| Vet directory seed (2 facilities) | facts read from the facilities' own websites on 3 October 2026, with source URLs recorded | factual data; facilities remain *pending* until a reviewer approves |
| Israeli Ministry of Agriculture veterinarian register (data.gov.il) | **deliberately not ingested** because its terms of use were not verified | revisit before any import |
| Yearly plan of vaccines and treatments for dogs and cats (`lib/services/pet_records/plans/plan_templates.dart`, EN + HE) | written for PetLoop as general guidance, each item listing its sources: WSAVA vaccination guidelines (2024), Israel Ministry of Agriculture Veterinary Services (rabies), MSD Veterinary Manual, ESCCAP guidelines 1 and 3, Koret School of Veterinary Medicine (Hebrew University) on Spirocerca | first-party text summarising public guidance (confirm with the author that nothing was copied verbatim); **not yet reviewed by a veterinarian**; shown to the Beta testers only (`health.plans.view`) |
| *Is it urgent?* signs (18) and *Can they eat this?* list (83 foods, plants and household items) (`lib/services/safety/data/`, EN + HE) | written for PetLoop from ASPCA Animal Poison Control, MSD Veterinary Manual, Pet Poison Helpline and AVMA, listed at the top of each file and on each page ("Where this comes from") | first-party text, no amounts; **not yet reviewed by a veterinarian**; shown to the Beta testers only (`safety.lists`) |

## A.5 Third-party services and their terms

| Service | Use | Terms to observe |
|---|---|---|
| Supabase (Auth, Postgres, Storage, Realtime, Edge Functions, pg_cron, Vault), free plan | the entire backend | Supabase Terms of Service and DPA; choose and record the project region (data-transfer disclosure); free-plan pause after 7 days of inactivity |
| Google Places API (New) Nearby Search and Geocoding API | server side only, from `find-vet` | Google Maps Platform Terms: show the "Google Maps" attribution (done), do not cache content other than place IDs (done; place IDs older than 12 months should be refreshed), restrict the API key, keep within quota (daily caps of 30 and 300) |
| Google Firebase Cloud Messaging (Spark plan) | delivers the community push notifications: the phone's token and the notification text (who, kind, up to 140 characters) pass through it | Firebase Terms and Data Processing terms; disclose Google as a processor in the Privacy Policy; the service account key stays a function secret |
| Google Maps, Waze, WhatsApp, the phone dialler and SMS app | opened by the user through links | no data is sent by PetLoop; the user acts in the other app |
| OpenStreetMap Overpass API (overpass-api.de; maps.mail.ru's public instance as a fallback) | one query a month from `parks-import` (01:00 UTC on the 3rd) for the dog parks and nearby street names | the instances' usage policies: few and light requests, an identifying User-Agent `PetLoopParksImport/1.0` with a Referer to the project; no personal data is sent |
| OpenStreetMap Nominatim | one lookup by hand while generating the localities list | Nominatim usage policy (no bulk or repeated use) |
| Deno runtime | Edge Functions | MIT |
| GitHub Actions | CI | GitHub terms |
| Facility websites | read weekly by the directory job | robots.txt is respected, only the facility's own domain is fetched, identified user agent `PetLoopDirectoryCheck/1.0` |

---

## A.6 OpenStreetMap data (ODbL)

**Credit wording (as shipped):**

- English: *Map data © OpenStreetMap contributors*
- Hebrew: *נתוני מפה © OpenStreetMap contributors* ("OpenStreetMap contributors" stays in English, as the OpenStreetMap Foundation asks)
- Settings → About PetLoop: *Dog parks: map data © OpenStreetMap contributors, available under the Open Database License (ODbL).* / *גינות כלבים: נתוני מפה © OpenStreetMap contributors, לפי רישיון ODbL.*

**Where it appears:** at the bottom of the Parks list (Community → Outside → Parks), on every park page, and in Settings → About PetLoop. The About line is shown to every account, without a permission check, because it is a licence notice.

**Licence:** OpenStreetMap data is © OpenStreetMap contributors and available under the Open Data Commons Open Database License (ODbL) 1.0 (https://www.openstreetmap.org/copyright, https://opendatacommons.org/licenses/odbl/1-0/).

**What it means for PetLoop:**

| Use | ODbL position | What we do |
|---|---|---|
| Showing parks and places in the app | a *Produced Work* | attribution only (above) |
| The `dog_parks` table (OpenStreetMap parks + street names + approved member corrections) and the localities list | a *Derivative Database* | used inside PetLoop only. **If it is ever offered to others** (an export, an open API, a data dump, another company), it must be offered under the ODbL, or as the changes against OpenStreetMap |
| Members' park suggestions | contributions mixed into the Derivative Database | the Terms should say members license their corrections so they can be kept under the ODbL (F.16) |
| The localities list in the public GitHub repository (`tool/data/il_localities.json` and the generated files) | a Derivative Database published with the source code | it is distributed, so it falls under the ODbL; state that in the repository (F.15) |

---

# Part B · Data inventory (basis for the privacy policy and for Israeli privacy-law compliance)

## B.1 Categories of personal data

| Category | Fields | Where stored | Who can see it |
|---|---|---|---|
| Community profile | optional public line (≤ 160 characters) and city (≤ 40), member since, number of posts | `profiles`, view `community_members` | **all signed-in members** |
| Account | email, password hash (Supabase Auth), display name, user id | Supabase Auth and `profiles` | the user; **the display name is visible to every signed-in member** (feed, chat); administrators see every account's email in the Feature access screen |
| Pet records | name, species, breed, birth date (exact or approximate), sex, neutering, weight, photo, icon, archive and snooze dates | `pets`, bucket `pet-photos` | owner only |
| Pet health | records with clinic, product, notes, cost, and the yearly-plan item a planned record came from (`plan_item`); documents (images, PDFs); medicines; dose log with the user's display name; observations and weights; care settings, meals and walks | Health, care and documents tables; bucket `pet-documents` | owner and the members of the pet's household (0030) |
| Followed problems | title (e.g. "Limping, right front leg"), start date, optional body area, open/resolved, the Quick log entries linked to it, **up to 4 photos per entry** | `health_issues`, `health_observations.issue_id`, `health_documents.observation_id`; bucket `pet-documents` | owner and household members; shared only by the owner as a PDF through the share sheet |
| Household | households, members and their role (owner / carer), who invited whom and when, open invitations (an 8-character code, valid 7 days), who logged each meal, walk or note (`logged_by`) | `households`, `household_members`, `household_invites`, `care_logs.logged_by`, `health_observations.logged_by` | the members of the household see the people, the shared pets and everything recorded about them |
| Usage counts | per account and day, how many times each of 18 fixed kinds of action happened (e.g. "care logged: 3"); no device ids, screens, text, or pet, deal or post ids | `usage_counts` (no API access for members) | permission administrators, only as totals across all accounts (`usage_summary`) |
| Crash reports | the error, app version, phone system, what the app was doing, the account if signed in | `crash_reports` (0024) | permission administrators |
| Lost alerts | the pet's name and kind (copied), the town (locality code), last-seen time, the place text (a public place, not an address), the owner's note, the post's language, status; the public post itself carries the pet's kind, breed, the lost card's description, time, place and note, and optionally the pet's photo (copied into `community-photos`), **never the phone number or an address** | `lost_alerts`, `community_posts` (kind `lost_found`), `push_outbox` (`lost_nearby`) | the alert: the pet's household; the post: all signed-in members; the push: members the server links to the town by their own activity (a saved dog park, an open partner ad, a post there in the last 60 days) |
| Hazard reports | the kind (caterpillars, poison bait, broken glass, dog inspectors, other), the city or a dog park, a note (≤ 140), the author's id, time and votes ("still there" / "not there any more") | `hazard_reports`, `hazard_votes` | members with `community.hazards.view` see the report without the author's name; a member's own votes are visible only to them |
| Post city and place | the city a post is about (`locality_code`, from the member's city by default) and, on a recommendation, the place's name (≤ 80) | `community_posts` (0036) | all signed-in members |
| Activity summaries (rewards foundation, no screens yet) | pet milestones, care rhythm, helped marks, community level, and for coupon users the shopper tier, coupons claimed and purchase events | 0029 tables | the user; the community level is shown to others only as the level; the shopper tier to nobody else |
| Emergency and contacts | vets (name, phone, WhatsApp flag, address, hours, notes); emergency contact person (name, phone); microchip number; allergies and conditions; kit notes; lost-pet card draft (description, area, last seen, **the owner's phone number**, photo) | `vets`, `health_profiles`, `emergency_kit_items`, `lost_pet_cards` | owner only; the lost-pet card is only ever shared by the owner through the share sheet |
| Community | posts (text, typed pet name, photo), comments, likes, chat messages (text, photo, the message answered), emoji reactions, reports with reason (posts, comments, messages) | community and chat tables; bucket `community-photos` | **all signed-in members**, except content hidden for its reporter, content of members the viewer blocked, and content hidden by three reports (then only its author and moderators); reports are visible only to the reporter, moderators and the operator |
| Push notifications | the phone's FCM token, platform and app language per account; the member's notification choices; queued notifications (recipient, who, kind, target, up to 140 characters of the comment or message) kept a week after sending | `push_devices`, `push_preferences`, `push_outbox`; the notification text passes through Google Firebase Cloud Messaging | the user (devices, choices); the queue is server-only |
| Community safety | members the user blocked; when the user last read each chat room; moderators' keep/remove decisions (moderator id, item, time) | `user_blocks`, `chat_reads`, `community_private.moderation_log`; whether the user agreed to the community rules and which room notes they hid are kept on the phone only | blocks and read markers: the user only (a blocked member is not told); the moderation log: the operator |
| Store | shared deals with the sharer's name, favourites, "expired" reports | store tables | deals are visible to all members; favourites and reports to the user |
| Budget and basket | expenses, basket items, purchase operations | `expenses`, `basket_items`, `basket_purchase_operations` | owner only |
| First days | arrival date, ticked tasks | `pet_first_days` | owner only |
| Access and audit | group memberships, individual rules, **audit rows with administrator UUID, email snapshot, UTC time and before/after values** | access tables | administrators only; the audit is append-only and never expires |
| Vet search | search centre coordinates or a typed place, radius, language | **not stored**; sent to the Edge Function and forwarded to Google Places / Geocoding; the client IP is hashed with a daily salt for rate limiting and never stored raw | |
| Device settings | language, week layout, notification switches, quiet hours, weekly-summary day and time, "asked" flag, running-walk start, cached vet directory copy, Outside's chosen area, the week's shown insight, the day's usage tally, "Done" presses waiting to be recorded (at most 48 hours) | `shared_preferences` on the phone | the device |
| Scheduled notifications | pet name, meal/medicine/appointment titles, doses, clinic, tap target | the operating system's notification store | the device; cleared on sign-out |

No third-party analytics, advertising identifiers, crash-reporting or tracking SDKs are present; crash reports and usage counts stay in PetLoop's own Supabase database. The insight line and the weekly summary are computed on the phone and send nothing. No data is sold.

## B.2 Device permissions

| Permission | Platform | Purpose and limits |
|---|---|---|
| Notifications, exact alarms, boot | Android (`POST_NOTIFICATIONS`, `SCHEDULE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`); iOS notifications | reminders; asked once, only when there is something to remind about |
| Location | Android coarse and fine; iOS when-in-use | Find a vet: one fix on the user's tap, medium accuracy, 12 s limit, "used for this search only and is not saved" |
| Camera, photo library, photo library add | iOS strings; Android system pickers (no permission declared) | pet photos, post photos, health documents, saving the lost-pet card |
| Internet | Android | Supabase, images, links |

## B.3 Processors, recipients and transfers

| Recipient | Role | Data | Location |
|---|---|---|---|
| Supabase Inc. | processor (hosting, auth, storage, functions) | everything in B.1 except device-only data | the project's chosen region (**record it**; if outside Israel, disclose the transfer) |
| OpenStreetMap Overpass servers (FOSSGIS e.V. for overpass-api.de; VK for maps.mail.ru) | not a processor: they receive only the monthly dog-park query from the Supabase function | no personal data | Germany; Russia (fallback only) |
| Google LLC (Maps Platform) | processor for the search request | search centre coordinates, radius, language, region, typed place text; no user id, no email | United States and Google's global infrastructure |
| Veterinary facilities' websites | none (read-only fetch by the server) | no user data | |
| Other apps on the device (dialler, SMS, WhatsApp, Maps, Waze, browser, share targets) | independent controllers | whatever the user chooses to hand over | the user's device |
| Other members | | display name, posts, comments, messages, shared deals | |

## B.4 Retention and deletion

| Data | Retention today | Deletion path |
|---|---|---|
| Account and all owned rows | until the account is deleted | **no in-app deletion**; the operator deletes the account on request (dashboard or admin API); the database then cascades every owned row |
| Files (photos, documents) | until the clean-up worker removes them | queued by trigger on row deletion, including after account deletion; the `storage-cleanup` function must be deployed and scheduled (not yet) |
| Pets | archive keeps everything; *Delete for good* removes the pet, its records, reminders, documents and photos | in app |
| Posts, chat messages and shared deals | until deleted by the author or removed by a moderator | in app (posts, chat messages, deals); comments have no deletion UI yet |
| Dose log | 45-day window in the app view; rows are kept | |
| Administration audit | **indefinite, append-only**, including the administrator's email snapshot after account deletion | documented policy; requires a legal basis and a retention statement |
| Vet-search quota rows | pruned after 2 days (hashed keys only) | automatic |
| Usage counts | **400 days** (stated in Privacy Policy 1.2) | `usage_private.housekeeping()`, scheduled daily; deleted with the account |
| Hazard reports and votes | shown for 7 days; deleted 30 days after they expire | `community_private.hazards_housekeeping()` on every new report and nightly; deleted with the account; the author can delete their own |
| Lost alerts | kept after closing (status found or cancelled); no clean-up job | deleted with the pet or the account; a cancelled alert nobody answered takes its post with it |
| Followed problems and entry photos | until deleted | deleting a problem keeps its entries; deleting an entry, a pet or the account removes the photos through the clean-up queue |
| Cached vet directory copy, settings | on the device until uninstall or sign-out | |
| Supabase backups | per Supabase plan | |

## B.5 Security measures (as implemented)

Row-level security on every table combining ownership and capability; private storage buckets with owner-folder paths and short signed URLs (24 h, 6 h, 10 min); owner-rights database internals in private schemas behind checked wrappers; no service-role key in the client; permission tables unwritable by clients; append-only audit; session-bound writes; idempotent purchases; constant-time secret comparison and rate limiting in Edge Functions; no logging of coordinates, queries or IPs; a release cannot silently run as a demo. Not yet: multi-factor authentication for administrators, a documented incident-response procedure, disabling Android Auto Backup, penetration testing.

## B.6 Israeli privacy law notes (for counsel)

The Hebrew draft's appendix and its source list point to the items an Israeli operator must assess under the Protection of Privacy Law and Amendment 13 (in force August 2025): whether the database requires registration or notification, whether a privacy protection officer must be appointed (the July 2026 position paper of the Privacy Protection Authority is cited), the Data Security Regulations level for a database holding contact details, photographs, location-related data and free-text health notes about animals, breach-notification duties, and consent mechanics (an unticked box, versioned terms, a stored record of user id, version and time). Pet medical data is not human health data, but an owner's phone number, address fragments, photos, location and messages are personal data.

Suggested consumer-protection points for the Store (from the Hebrew draft): identify the seller before any transaction, distance-selling cancellation rights, no cancellation fee where the law forbids it, mark used goods. Today PetLoop sells nothing; it links out.

---

# Part C · Terms of Use (English template)

> Template for counsel. Square brackets mark facts to complete. The Hebrew draft (`docs/PetLoop_Terms_and_Safety_Draft_HE.docx`, v0.1, 4 October 2026) is the governing Israeli-market text; this English version mirrors its twenty clauses. Clauses about selling goods, subscriptions, veterinary consultation and AI tools are conditional on features that **do not exist today** and should be removed or kept inactive until they do.

**Details to complete before publication**: operator's full legal name; company or dealer number; address; service email; safety-report email; appeals email; security-report email; phone; support hours; links to the Privacy Policy, Purchase and Cancellation terms and Community Rules; effective date.

### 1. Who operates PetLoop and what these Terms cover
The PetLoop application and its related website are operated by [legal name and identifier], [address] (the "Operator"). These Terms govern the use of the services actually offered. The Privacy Policy explains separately how personal data is processed. Where a feature requires an account, use is subject to active acceptance of these Terms at sign-up. Nothing in these Terms limits rights or liabilities that cannot be waived by law; where a mandatory provision conflicts with these Terms, the law prevails.

### 2. What the service is
PetLoop provides tools to keep information about pets (profiles, health records, schedules, reminders, budget), to communicate with other members (feed and chat), to read general guides, to find and compare offers published by members and by the Operator, and to search for veterinary facilities. Features may change. Any payment, material limitation or additional condition will be shown before the relevant action. Except where the Operator explicitly offers a service as its own provider, third-party providers and sellers act independently and are identified in the interface.

### 3. Age and accounts
Accounts are for persons aged 18 and over. You must provide accurate details, not impersonate anyone, and only add information about a pet you own or are authorised to manage. Keep your credentials private and report suspected unauthorised access to [address]. You are responsible for actions you performed or authorised; this does not make you automatically liable for unauthorised actions not caused by your fault. The Operator may require proportionate verification where fraud or a security risk is suspected.

### 4. Licence and service integrity
The Operator grants you a personal, limited, non-exclusive licence to use the service in accordance with these Terms. You may not attack the service, bypass permissions, take over accounts, disrupt the service, upload malicious code, collect other people's personal data without authorisation, run abusive automated scanning or exploit vulnerabilities. Responsible disclosure of a security vulnerability may be sent to [security address].

### 5. Conduct rules and prohibited use
Prohibited: threats, extortion, repeated harassment, targeted humiliation, personal insults, sexual harassment, incitement to violence or hatred, exposing private information without authorisation, stalking, impersonation, fraud and content unlawful under applicable law; intimate or sexual content without consent, child exploitation material, and material depicting or encouraging cruelty to animals; illegal animal trade, organising fights, selling prohibited or counterfeit goods, prescription medicines or regulated substances without the required authorisation, deceptive fundraising, fake reviews, hidden commercial relationships, spam, knowingly false reports, and evading a block through another account. These rules apply equally to private chat, usernames, profile pictures, groups, reviews and listings. Fair criticism of a product, provider or the Operator, including harsh criticism based on a genuine experience, is not in itself a violation.

### 6. Your content and rights
You keep your rights in content you upload and are responsible for having the right to publish it. Do not upload another person's details, images or documents without a lawful basis; remove unnecessary details from health documents. Solely to operate the service, you grant the Operator a non-exclusive licence to store, display according to the sharing settings, transmit to recipients you choose, and technically process your content. This licence does not permit selling your content, using it in advertising, or training an AI model for independent use without a lawful basis and separate consent where required. Private messages are not public content. Deleting content stops its display within the Operator's control, subject to lawful and proportionate retention of evidence, backups and transaction records as described in the Privacy Policy; content already delivered to a recipient may remain with them.

### 7. Reports, review and enforcement
You may report a message, member, review, product or provider through the in-app reporting tool (today: posts, comments, chat messages and expired deals) or at [address]. The Operator reviews reports according to risk, context, reliability and history, and acts reasonably and proportionately: hiding content, limiting messaging, suspending a feature or account, or ending use. In cases of danger, threats, harm to a minor, fraud or serious violation, immediate temporary measures may be taken without prior warning. Unless safety or law prevents it, you will be told of the action and its reason and may request a review at [appeals address]. A reporter's identity is not disclosed to the reported member except with consent or under a legal duty. The Operator does not undertake continuous human monitoring or detection of every violation; published response times are [complete according to actual capacity]. The service is not an emergency line: in immediate danger to a person in Israel call the police at 100.

### 8. Private communication and meeting safely
You may block another member from their post, comment or message; their content then no longer appears for you and they are not told (unblock under *Community safety*). Muting is not yet implemented. Do not contact a member again through another account. Never share payment details, passwords or verification codes in chat. Exercise care when meeting, handing over an animal or paying someone you do not know. Private messages are reviewed only in the cases and manner described in the Privacy Policy. The chat is not end-to-end encrypted and is not presented as such.

### 9. Health information and reminders
General information, community content, health tracking and reminders are not a diagnosis, a prescription or a substitute for a veterinary examination. Do not change treatment, give a medicine or set a dose on the basis of general information in the app. In an animal emergency contact a veterinarian or an emergency clinic immediately rather than waiting for a chat reply. Enter data as accurately as you can and verify dates and instructions with the treating professional. Delivery of a reminder may be affected by device permissions, connectivity and faults; keep a backup for important medical dates. The Operator does not guarantee that every reminder will arrive, without prejudice to its legal responsibility for designing and operating the service.

### 10. Veterinarians and service providers
Find a vet shows facilities from PetLoop's own curated directory and from map listings, labelled by the source and date of what is shown. A label such as "Emergency service advertised" means the facility advertised it on its own website on the stated date; it is not a promise of availability, expertise or outcome. Calling a facility does not confirm anything; only the facility can tell you whether it can receive your pet. Any paid promotion or referral arrangement would be clearly marked (none exists today). Professional decisions are between you and the provider.

### 11. AI tools and automatic recommendations
*Conditional: no AI feature runs in the app today. The bundled guides were drafted with an AI writing assistant and say so on every guide.* Any AI-generated output would be labelled as such, may be wrong, incomplete or outdated, and must not be relied on for diagnosis, dosing or urgent medical decisions. Prices, links and availability must be verified with the seller.

### 12. Store and the seller's role
PetLoop does not sell goods. The Store lists offers shared by members or curated by the Operator and links to the seller's own site; any purchase is made with that seller under its terms. Before relying on an offer, verify the seller's identity, the price, delivery and cancellation terms on the seller's site. Members who share an offer must give accurate details and a genuine https link, and must disclose any commercial relationship. The Operator may remove an offer that appears expired, misleading, dangerous or unlawful. *If the Operator later sells goods or brokers transactions, the alternative seller clauses of the Hebrew draft (A: Operator as seller; B: third-party seller) must be activated and consumer distance-selling rules applied.*

### 13. Payments and subscriptions
*Conditional: PetLoop is free and has no payments or subscriptions.* Should a subscription be offered, its total price, term, renewal, cancellation method and end date will be shown before joining; consent to a new charge is never inferred from use of a free feature; closing or blocking an account does not by itself forfeit refunds, product warranties or the right to transaction records.

### 14. Privacy, permissions and account deletion
Personal data is processed under applicable law and the Privacy Policy at [link]. Acceptance of these Terms is not blanket consent to marketing, continuous location, data sharing or future purposes. Health profiles, documents and precise location are limited by appropriate privacy settings; sharing happens by your choice. You may request account closure and handling of your data through [method in the product or by email]; deletion is subject to lawful and proportionate retention duties, which will be explained. Rights of access, correction and deletion are honoured where the law requires.

### 15. The Operator's intellectual property
The software, brand and design are the Operator's or its licensors'. They may not be copied or used beyond what is permitted or allowed by law. This clause grants the Operator no ownership of user content or of third-party rights.

### 16. Availability and faults
Maintenance, changes and faults may occur. The Operator will act reasonably to reduce harm and will give notice of planned material interruptions where possible. You may keep copies of essential information under your control (the app exports health summaries as PDF). No absolute availability or unlimited data retention is promised.

### 17. Liability
Each party is responsible for its acts and omissions under the law. The Operator does not automatically adopt member content and does not generally guarantee an independent provider's obligations; its responsibility for third-party content or services is judged by law, its involvement, its representations and the information given to it. To the extent permitted by law only, the Operator is not liable for indirect damage or speculative lost profit lacking sufficient legal connection to an act within its responsibility. Nothing here excludes liability for bodily injury, wilful misconduct, deceit, breach of privacy or data-security duties, or the Operator's negligence where the law does not allow limitation, nor any consumer remedy that cannot be waived. No blanket monetary cap is included.

### 18. Violations and damage to third parties
If you breach these Terms or the law through your fault and damage results, compensation may be sought under the law on the basis of proven damage and causation; defence costs only where reasonable and permitted. No automatic liability for every claim, and none for acts of the Operator or of others outside your responsibility. Before any settlement intended to bind you, you will have a reasonable opportunity to respond.

### 19. Ending use and changing these Terms
You may stop using the service and close your account without prejudice to obligations and rights from existing transactions. Safety blocks follow clause 7. Where safe and lawful, a way to obtain purchase records and personal data remains available even when community access is blocked. Material changes to these Terms are announced in advance and prominently with a reasonable effective date, except urgent changes required by law or to prevent danger; where new consent is required it is obtained explicitly; changes do not apply retroactively to vested rights; continued use is not consent to a new data purpose or a new charge.

### 20. Law, contact and disputes
Israeli law governs the service intended for Israel, subject to other mandatory provisions where applicable. Disputes may be raised with the Operator at [contact details]; doing so does not limit the right to apply to a court or competent authority and does not shorten any limitation period. Jurisdiction is determined by law. No waiver of class proceedings or of statutory remedies. If a provision is invalid the rest continues to apply as far as the law allows; non-enforcement in one case permits no further violations.

---

# Part D · Privacy Policy (English template)

> Written against the data inventory in Part B. Square brackets must be completed; statements in *italics* describe gaps that must be closed or disclosed before publication.

**Controller**: [legal name, identifier, address, privacy contact email]. **Effective**: [date]. **Version**: [n].

**1. What we collect and why**

| Data | Purpose | Legal basis (to be confirmed by counsel) |
|---|---|---|
| Email, password, display name | create and secure your account; show your name to other members | performance of the agreement |
| Pet profiles, health records, documents, medicines, meals, walks, weights, observations, budget, basket, first-days progress | the core service: keeping your pets' information for you | performance of the agreement |
| Vets, emergency contact, microchip, allergies, conditions, lost-pet card draft | the Emergency features; everything is optional | performance of the agreement; your choice to enter it |
| Posts, comments, likes, chat messages, shared deals, reports | the Community and Store features | performance of the agreement; reports also serve safety |
| Device location (once, on your tap) or a typed place | Find a vet search only | consent given at the moment of the tap |
| Notification settings, language, week layout, running walk, directory copy | on your device only, to run the app | performance of the agreement |
| Administration audit (administrator id, email snapshot, time, before/after) | security and accountability of permission changes | legitimate interest / legal duty (confirm) |
| Household members, roles and invitations; who logged what | sharing a pet's care with the people you invite | performance of the agreement; your choice to invite or join |
| Followed problems and their entry photos | keeping a problem's history for you and your vet | performance of the agreement |
| Lost alerts (town, place, time, note, the pet's public facts and photo) and the resulting public post | telling members nearby that your pet is missing | your choice at the moment you start it (confirm the basis for the push to members chosen by their activity in that town) |
| Hazard reports and votes; a post's city and a recommendation's place | warning and informing members nearby | performance of the agreement |
| Usage counts (how many times a day each of a fixed list of actions happened) | learning which features help; improving the app | legitimate interest (confirm); kept 400 days |
| Crash reports | fixing faults | legitimate interest (confirm) |

We do not use third-party analytics, advertising identifiers or crash-reporting services, and we do not sell personal data. *The published policy (1.2) already covers usage counts, activity summaries and crash reports; it does not yet mention households, followed problems, Lost mode, hazard reports or a post's city and place (F.17).*

**2. Who can see what.** Your pets and everything about them are visible only to you and to the people you invited into your household (and you see theirs once you join); every member of a household can read and record everything about its pets, and sees who recorded what. Your display name, your posts, comments and chat messages, and deals you share are visible to every signed-in member. Reports are visible to you, to community moderators and to us; a reported member is not told who reported them. Members you block, and the fact that you blocked them, are visible only to you. A lost-pet card is shared only by you, through your phone's share sheet, and shows only what you confirmed (the microchip number and your vet are never on it).

**3. Where the data is kept.** Our backend is operated by Supabase in [region]. *If the region is outside Israel, disclose the transfer and its safeguards.* Photos and documents are stored in private storage and served through time-limited links.

**4. Processors and third parties.** Supabase (hosting, authentication, storage, functions). Google (Places and Geocoding) receives only the search centre coordinates or the place you typed, the radius, language and region, never your identity. Links you open (seller sites, maps, dialler, SMS, WhatsApp) take you to third parties under their own policies; PetLoop sends nothing itself. Websites of veterinary facilities are read by our server weekly to check their published information; no user data is involved.

**5. Retention.** Your data is kept while your account exists. Deleting a pet removes its records, reminders, documents and photos. Deleting a post removes its comments and likes and queues the photo for deletion. *Account deletion: today you request it at [email]; we delete the account, which removes all your records, and queue your files for deletion.* The administration audit is retained [period / indefinitely] for security and accountability, including an administrator's email at the time of the action. Rate-limiting records are hashed and pruned after two days.

**6. Your rights.** Access, correction and deletion of your data as the law provides; most of it you can view and edit directly in the app and export as a PDF health summary. Contact [privacy email]. *Response time: [complete].* You may complain to the Privacy Protection Authority.

**7. Security.** Row-level access rules on every table, private storage with short-lived links, encrypted transport, no analytics SDKs, server-side verification of every permission, an append-only administration log. No system is perfectly secure; in the event of a breach affecting you we will act as the law requires.

**8. Children.** PetLoop is for adults (18+). We do not knowingly collect data from minors.

**9. Reminders and notifications.** Reminders are scheduled on your phone and contain your pet's name and the titles you entered. They are not sent through our servers. You control them in Settings and they are cleared when you sign out.

**10. Changes.** We will announce material changes in the app with an effective date and, where required, ask for your consent again.

---

# Part E · Safety and disclaimer wording already in the product

These lines are shipped in English and Hebrew and are placed beside the action they qualify. They form the factual basis for clauses 9 to 12 above.

| Where | Text |
|---|---|
| Emergency card, every emergency hand-off | "You make the call or send the message yourself. PetLoop never contacts anyone on its own, and it does not replace veterinary advice." |
| Message to the vet | "Nothing is sent until you press send in that app. In an emergency, calling is faster." / "Lines with nothing to say are left out; nothing is invented." |
| Medicine form | "The app stores what you enter. It never suggests a dose." |
| Medicine reminders | "A reminder nobody answers waits under Needs review. It is never counted as missed." |
| Record dose | "If you are unsure about a dose, ask your vet." |
| Insights and Quick log | "What you noticed, in your own words. The app does not interpret it." / "Looks urgent? Contact the vet" |
| Insight line (Health Overview, Beta only) | e.g. "{pet}'s walks were shorter than last month. Worth a word with your vet if it goes on." (at most one a week, never a diagnosis) |
| Emergency sheet (the safety hub) | "Call first. The rows below help you decide and prepare." / "Call to confirm they are open" / "Lists and signs are general guidance, not a diagnosis. When in doubt, call." |
| Is it urgent? (Beta only, vet review pending) | "Any of these means going to a vet now. Call on the way." / "Where this comes from" (the sources) |
| Can they eat this? (Beta only, vet review pending) | answers *Safe* / *A little* / *Dangerous* / *Ask your vet*, no amounts / "Eaten already? Call even if all seems fine." / "Not sure? Call the vet" |
| Yearly plan (Beta only, vet review pending) | "A common plan for dogs in Israel. Your vet may suggest another." / "The plan follows these sources. Your vet knows {pet} best." / "Not a substitute for your vet's advice." |
| Lost mode | "A public place, not an address" / "People in {town} who use PetLoop get one notification. Sightings come as comments." / "If nobody answered yet, the post is removed too." |
| Hazard reports | "Reports from members, gone after a week." / "Shown to members around here for a week." |
| Every exported PDF | "Written by the owner in PetLoop. It is a record of what was entered, not veterinary advice." |
| Record cost | "What you paid. It stays with your records and is left out of anything you share with a vet." |
| Emergency kit | "Your own list, not official guidance. During an emergency follow the Home Front Command's instructions." |
| Lost-pet card | "Nothing is posted by the app. You choose where the card goes. The microchip number and your vet are never on it." / "This looks like an exact address… Not your home address." / mandatory tick "Show this phone number on the card" |
| Community chat and comments | "Members share personal experience, not professional advice. Contact a professional" |
| Health chat room | "Ask other owners. For anything urgent, call your vet" |
| Every guide | "Written by PetLoop team — App content team, writing with an AI assistant. Not veterinarians or trainers." / "Not reviewed by a veterinarian" / "This guide is general guidance and not a substitute for advice from your veterinarian." |
| Post composer | "Everyone in the community can see this" |
| Report a post | "We hide the post for you right away and review it." |
| Find a vet | "Call before you go. Opening hours and '24/7' do not tell us whether they can take your pet right now." / "Found in a map listing. Emergency care is not confirmed by PetLoop." / "Calling does not mark anything as confirmed. Only the facility can tell you whether it can take your pet now." / "Not confirmed as emergency services. Call to ask." / "It is used for this search only and is not saved." / attribution "Map listings: Google Maps" |
| Deal detail | "Opens {host} in your browser" / "This price was checked a while ago. It may have changed." |
| Settings | "These settings are saved on this phone." / "What people write stays in the language it was written in." |
| Sign-up | "By creating an account you agree to the Terms of Use and Privacy Policy." (the two names link to the published pages in the app's language; no tick box) |
| Demo | red "DEMO" banner; "Sample data: these places are made up…" |

---

# Part F · Open items for counsel and the owner

1. **Licence page.** Add Flutter's licence page (or a Settings → About → Licences entry) so the MIT/BSD/Apache notices and the two OFL texts are actually displayed. Add the DejaVu notice if the Hebrew wordmark ships.
2. **Consent on sign-up.** The footer now links to the published Terms and Privacy Policy; still open: an unticked acceptance box and a stored record of user id, terms version and time (the Hebrew draft's appendix, item 1), and asking existing members again when a version changes (Privacy 1.0 → 1.2, Terms 1.0 → 1.1 in October 2026).
3. **Trademark.** "PetLoop" is unregistered. Clear the name (the Hebrew draft also mentions a variant spelling, PEERTLOOP, that must be resolved) and consider filing in Israel for classes covering software and online services.
4. **Image provenance.** Confirm `assets/images/kelly.png` is the owner's own photo or replace it; keep the banner generation notes as evidence of first-party creation.
5. **Locality data source.** Resolved on 10-11 October 2026: the list was regenerated from OpenStreetMap (207 localities, see A.4 and A.6).
6. **Account deletion.** Self-service deletion is built (*Delete account* on the You page, migration 0025). Still open: publish the retention statement for the administration audit, which deliberately survives deletion and keeps an email snapshot, and decide what happens to a household's other members and shared pets when the owner deletes the account (the pets go with the owner today).
7. **Moderation duties.** Implemented in 0021: blocking, deleting one's own chat messages, reports on comments and messages, automatic hiding after three reports, an in-app review queue for moderators (`community.moderate`) with keep/remove and a decision log, written Community Rules shown before a first post, and rate limits. Still open: mute, deletion UI for comments, a complaints and appeals channel with published response times, and written Community Rules. The Hebrew appendix sets suggested (non-statutory) targets: automatic acknowledgement immediately, high-risk alert immediately, ordinary complaint within one to two working days, appeal within seven working days; it also advises limiting open chat while there is no on-call reviewer.
8. **Privacy-law assessment** under Amendment 13: database registration or notification, privacy officer, security level, breach procedure, data-processing agreements with Supabase (and Google), transfer disclosure, retention schedule.
9. **Personal data in the repository.** A real administrator email is hard-coded in `supabase/seed/access_admin_bootstrap.sql`, `supabase/tests/feature_access_test.sql` and the docs; move it to a secret or a placeholder before the repository is shared.
10. **Google Maps Platform compliance.** Keep the attribution, restrict the API key to the Edge Function, refresh stored place IDs older than 12 months, and review the terms if any provider content is ever cached.
11. **Store business model.** Before any commission, affiliate link or direct sale: seller identification, consumer cancellation rules, supplier agreements, payment-provider tokenisation (never store card data), and the alternative seller clauses in the Hebrew draft.
12. **Insurance.** Cyber and privacy, technology professional liability, product liability if selling or importing, directors' cover; verify exclusions and limits with a broker.
13. **Accessibility.** Assess against the Israeli accessibility regulations (RTL, screen reader, text scaling, reporting and blocking actions) and publish an accessibility statement.
14. **Scenarios to pre-plan** (Hebrew appendix item 8): account takeover, vet impersonation, photo theft, coordinated reviews, leaked documents, adoption scams, violent meetings, double charges, expired food, product recall, a medical reminder that never fired, a lost-pet card exposing a home, a bug exposing a profile after a block, an over-privileged employee, a cloud provider outside Israel, launch in another country. Each needs an owner, a preventive control, a reporting channel and a response.
15. **OpenStreetMap attribution and licence.** The credit is shown (A.6) but is plain text: the OpenStreetMap Foundation's attribution guidelines ask for a link to https://www.openstreetmap.org/copyright where the medium allows, so make the credit tappable. Add a line to the repository README that the localities data and the dog-parks import use OpenStreetMap data under the ODbL. Before sharing the `dog_parks` data outside the app, apply the ODbL share-alike terms.
16. **Members' map corrections.** Add a clause to the Terms (section 6) that park suggestions are licensed so PetLoop may keep and share them under the ODbL as part of the parks data.
17. **Privacy Policy after 1.2.** Version 1.2 (15 October 2026: a "Usage counts" row and the 400-day retention; 1.1 added activity summaries and store partners) must be **republished** (`docs/legal_pages.md`). It does not yet describe: households (members see and record everything about shared pets, and who logged what), followed problems with entry photos, Lost mode (a public post with the pet's facts and photo, pushes to members chosen by their own activity in a town), hazard reports and votes, a post's city and a recommendation's place. Add them before those features leave the beta, with their retention (B.4).
18. **Medical content stance.** The yearly plan (`plan_templates.dart`), *Is it urgent?* (`urgent_signs.dart`) and *Can they eat this?* (`food_safety.dart`) are general guidance written by the PetLoop team from public sources (ASPCA Animal Poison Control, MSD Veterinary Manual, Pet Poison Helpline, AVMA, WSAVA, Israel Ministry of Agriculture Veterinary Services, ESCCAP, Koret School of Veterinary Medicine), listed in the app. They give no doses or amounts, always lead to calling the vet, carry fine print ("general guidance, not a diagnosis"; "Not a substitute for your vet's advice"), and are capability-gated to the Beta testers until a **veterinarian has reviewed** every entry in both languages. Counsel to confirm: the wording of the disclaimers, Terms clause 9 covering these features, the reviewer's name and date shown in the app, and the liability position for a "Safe" or "A little" answer. Note that while `beta_auto_join` is on, every new account joins the Beta testers, so the unreviewed content reaches every member in practice; switch it off, or keep the group closed, before a public launch.
19. **Lost mode pushes.** Members are chosen for a "pet missing near you" push from what they did in a town (saved a dog park, an open partner ad, a post there in the last 60 days); the in-app text says "People in {town} who use PetLoop get one notification", which is broader than the rule. Align the wording, disclose the inference in the Privacy Policy, and add a Settings switch (the server keeps `push_preferences.lost_nearby`, on by default, but the app shows none).
20. **Household sharing.** Terms (section 3 says "a pet you own or are authorised to manage") and Privacy should cover inviting other adults, what a Carer can see and do, minors in a household (accounts are 18+), and removing a member.
21. **Usage counts.** Confirm the legal basis (legitimate interest) and the 400-day retention under Amendment 13; the counts are per account, not anonymous.

### Sources consulted for the Hebrew draft (4 October 2026)
Amendment to the Standard Contracts Law on exemptions for bodily injury or malice (Knesset); Privacy Protection Authority Q&A on Amendment 13, position paper on privacy officers (July 2026) and data-security Q&A; Ministry of Agriculture veterinarians register (data.gov.il); Consumer Protection Authority guidance on cancellations; Israel Police complaint and emergency pages (100, 105); Commission for Equal Rights guidance on website and application accessibility.
