# PetLoop · Design Document

| | |
|---|---|
| **Product** | PetLoop (repository name `pet_companion`) |
| **Document** | Design Document: product intent, information architecture, visual identity, interaction and content rules |
| **Source state** | `main` at commit `161c8d6`, 17 October 2026: the October 2026 improvement round, phases 0, 1, 3, 4 and 5 (section 2.4). First written against `a3cb239`, 7 October 2026 |
| **Companion pages** | [[Technical-Document]] · [[Feature-Breakdown]] · [[Legal-Document]] |

This page describes *why* PetLoop looks and behaves the way it does. The exact behaviour of every screen is catalogued in the [[Feature-Breakdown]]; the code and backend are described in the [[Technical-Document]].

---

## 1. Product vision

PetLoop is a warm, friendly hub for pet owners. A signed-in owner has one or more pets; the app gathers, around each pet and around the household, the things an owner actually has to keep track of: feeding and walks, medicines and vet visits, documents, emergency details, what the pets cost, what is about to run out, and a community of other owners.

The one-line promise in the code base is: *"a warm, friendly hub for pet owners: pet profiles, feeding, activity, health log, reminders, community and store."*

### 1.1 Design principles

These principles are not aspirational. Each one is visible in the shipped code, usually as a fine-print line the user can read.

| Principle | What it means in the product |
|---|---|
| **The owner is the author.** The app records; it never interprets. | No health score, no diagnosis, no dose suggestion, no behaviour "anxiety" labels. Fine print on every relevant screen: "The app stores what you enter. It never suggests a dose." / "What you noticed, in your own words. The app does not interpret it." |
| **PetLoop never acts on the owner's behalf.** | Calls, SMS, WhatsApp, maps, sharing: the app only opens the other app with text pre-filled. "You make the call or send the message yourself. PetLoop never contacts anyone on its own, and it does not replace veterinary advice." |
| **Nothing is counted as missed.** | An unanswered medicine reminder sits under *Needs review* for 7 days and then leaves. "No row means no answer, not a missed dose." |
| **No comparison with other owners.** | Budget shows the owner's own totals and averages only. "Published 'average costs' are personal cases, not a yardstick." |
| **Evidence, not claims.** | Find a vet labels every result by the *source* of what it says (map listing, facility website checked on a date, facility's own report valid until a time). Nothing in the app ever says a clinic is "available now". |
| **Pets are private; people choose what to share.** | Pet records, photos and documents are owner-only. Community shows only a typed pet name. The lost-pet card never carries the microchip number, the vet or a home address, and requires an explicit tick to print a phone number. |
| **Hebrew is a first-class language, and nobody is addressed as a man or a woman.** | Gender-neutral Hebrew rules (action nouns on buttons, impersonal instructions), ICU plurals with a dual form, isolation marks around names, mirrored layouts, Fredoka for Hebrew letters. |
| **Free-plan friendly.** | Supabase free tier, no paid add-ons, Google Places capped per day, fonts bundled, guides bundled in the binary. |
| **Honest demo.** | Without a backend the app runs on seeded in-memory data behind a red DEMO banner; a release cannot silently become a demo. |

### 1.2 Who it is for

Pet owners in Israel first (region module `IL`, shekel currency, Sunday-first week, Hebrew default), with the structure to add countries later. Dogs and cats are the primary species; birds, rabbits, reptiles and "other" are supported with their own routines, icons and emergency-kit wording. Accounts are for adults (the legal draft sets 18+).

### 1.3 Research basis

The feature set follows a qualitative study of public Israeli pet-owner discussion from 2021 to 2026 (`docs/Israel_Pet_Community_Research_2021-2026 (1).html`, 31 threads across Stips, Tapuz, Reddit). Its twelve themes map onto the product as follows:

| Research theme | Product response |
|---|---|
| Health and vet access; "community answers are not a diagnosis" | Advice notice in every chat room and under every post; guides carry author, date, review status and sources; Find a vet evidence labels |
| Budget and surprise costs | Budget per pet and per home; one-off / monthly / yearly recurrence; yearly cost counted as 1/12 each month; no comparison with others |
| Food choice, pack size, availability | Store unit price (₪/kg, ₪/l), delivery and final price, "price checked" date with a 30-day stale note; Basket run-out dates from the feeding rate |
| Cleaning, smell, litter | Litter & cleaning category, cat litter chat room, three litter guides, litter routines |
| Behaviour, sleep, safety; contradictory peer advice | Behaviour journal with neutral levels, report flow on posts, "Contact a professional" link |
| Adoption and the first weeks | *The first 30 days* checklist per species, started from add-a-pet |
| Multi-pet households, start with dogs and cats | Pet selector everywhere, Dogs / Cats / Everything scopes, species-tagged deals, 9 dog + 9 cat guides |
| Sitters, travel, grief, sirens and lost pets | Lost-pet card, Lost mode (an alert to the neighbourhood) and the emergency kit with a "protected room" plan are shipped; a card for a sitter is planned (improvement round phase 2); travel and grief are not yet |

---

## 2. Information architecture

### 2.1 Structure

```mermaid
flowchart TD
  Splash[Splash] --> Login[Sign in / Create account]
  Login -->|no pets| Welcome[Welcome: add my first pet]
  Welcome --> AddPet[Add a pet · 4 steps + All set]
  Login -->|has pets| Shell
  AddPet --> Shell
  subgraph Shell[Five-tab shell]
    Home[Home]
    Health[Health · Overview / Schedule / Records]
    Community[Community · Feed / Chat / Guides]
    Outside[Outside · Partners / Parks]
    Store[Store · Deals / Basket]
  end
  Shell --> You[You page · the avatar]
  You --> MyPets[My pets]
  You --> Household[Household]
  You --> Budget[Budget]
  You --> Settings[Settings · Language / Week / Notifications]
  You --> Safety[Community safety]
  You --> About[About PetLoop]
  You --> Admin[Admin tools · admins only]
  Health --> FindVet[Find a vet]
  Home --> Emergency[Emergency sheet · the safety hub]
  Emergency --> FindVet
  Emergency --> Urgent[Is it urgent? / Can they eat this?]
  Emergency --> Lost[Lost mode]
  Emergency --> Card[Emergency card and kit / lost-pet card]
```

* **Five tabs**: Home, Health, Community, Outside, Store. Tab state is preserved (indexed stack). Tapping the current tab again returns it to its root.
* **Full-screen flows** sit beside the shell, without the bottom bar: welcome, add a pet, pet profile, My pets, You, Settings and its pages, About, Admin tools, Budget, Find a vet, the composer, photo and PDF viewers.
* **The You page** (the avatar at the end of every tab's header except Health, whose row holds the pet switcher and the Emergency pill) replaces the old side menu and account sheet: My pets, Household, Budget, Settings, Community safety, About PetLoop, Admin tools (feature access, directory review, park suggestions, usage counts; administrators only), Sign out, Delete account.
* **Find a vet** opens from the Health Overview's vet card, the Emergency sheet and the sign-in screen.
* The rules behind this structure are in the repository's `docs/design_rules.md` (the October 2026 streamline).
* **Back behaviour**: from any tab root other than Home, back goes to Home; only Home leaves the app. Android 14 predictive back is handled.
* **Every entry point is capability-gated.** A tab, card, menu entry or action the account may not use simply does not appear, and the router redirects direct links to Home. See the [[Technical-Document]] for the access model.

### 2.2 The pet is the context

Almost every screen acts on the *selected pet*. Home shows the pet pills (avatar and name, a dashed "+" to add a pet; tapping the photo opens the profile). Health shows one **pet switcher** chip ("Kelly ▾") that opens *Which pet?* with the pets, *Open {name}'s profile* and *Add a pet*. A small dot on a pill or on the chip means the pet still has missing essentials.

The Store and Community filter by **animal** with a menu chip ("For dogs ▾", "Dogs ▾") and never change the selected pet. Budget's chip adds an extra scope, *All the home*, for costs that belong to the household rather than to one pet.

### 2.3 Home as a host

Home does not know about features. Each module registers cards with an order, and Home renders the ones the account may see:

| Order | Card | Shown when |
|---|---|---|
| −10 | **Today**: one list for all pets (meals, walks, routines, doses with a tick; basket products running low, the first 30 days' next step and missing essentials with a chevron); "{day} · {done} of {total} done" beside the title | the account can see any of its sources |
| 10 | Feeding (sage) and Activity (yellow) | always; with nothing set up, one sentence |
| 20 | Health · Upcoming | always; "No vet saved yet…" (opens the vet picker) or "No health events yet" when empty |
| 30 | This month's spending (yellow money card): one money line, "All the home" under the title | the month has entries |
| 40 | The first 30 days (progress, next task) | a first-days path is running |

Above the cards: a pinned top bar (brand, **Emergency** pill, account avatar), the pet row, and the hero (150 px photo ring with Breed / Age / Weight pills; a missing one reads *Add* and opens its editor; a pet shared in a household carries the avatars of its people as a badge). Since the Today list (October 2026) the cards are **status only**: icon, a title that owns its line, one metric block and a trailing chevron; the card is the button and opens its page, and no card carries a pill. The daily actions are ticks on Today rows. The *Running low* card and the separate profile reminder row left Home; their rows are in Today. Home has no "+".

### 2.4 The October 2026 improvement round

Approved by the owner on 15 October 2026 (`docs/improvement_plan.md` in the repository; the screens are on the owner's design canvas (private), https://claude.ai/artifact/LYBq7u2gD5N2G5gfp5CRRG). Phases 0, 1, 3, 4 and 5 are built; phase 2 (household phase 2 and the sitter card) and phase 6 (buy again, QA) are not started. The direction is five moves:

| Move | What it means | Where it shows |
|---|---|---|
| **The day comes first** | One Today list on Home for all pets, with who did what. Ticks live there; the illustrated Home cards keep their layout and colours but show status only | Home (Today card), the *Done* button in reminder notifications |
| **One plus per tab** | One floating "+" per tab opens a short sheet of rows; every "add" button moved behind it. Home has none | Health, Community, Outside, Store (Add sheets) |
| **One safety door** | The Emergency sheet is the safety hub: Call now, Is it urgent?, Can they eat this?, Lost mode, Emergency card and kit, Find a clinic | The Emergency pill (Home, Health) and "Looks urgent?" in the Quick log |
| **Colour says where** | Each part of the app has a colour on icon discs, tags and nav icons only (section 4.2) | Everywhere |
| **New features land in existing rooms** | No new tab, no new Home card | The yearly plan in the Health "+" and Coming up; follow a problem on the Overview and in Records; the insight line on the Overview; going out now and hazards on Outside; near me as a Community chip; usage counts in Admin tools |

Content that needs a veterinarian's review (the yearly plan, the urgent signs, the foods and plants list) ships behind capabilities granted to the *Beta testers* group only, so it can be switched on for everyone later without an app release.

---

## 3. Core journeys

### 3.1 First run

1. **Sign in / Create account.** Illustrated banner (dog, cat, bird, foliage) on coral, a language pill showing the *other* language, email and password fields that are always left-to-right. A "Pet emergency? Find a vet" link works without an account.
2. **Welcome** when the account has no pets: three reasons to add a pet (photo, vet's number, allergies), *Add my first pet*, archived pets with *Restore*, *Sign out*.
3. **Add a pet** in four steps, each saved as it goes so "Finish later" never loses work:
   1. *Who is joining the family?* Picture (camera, gallery with a round crop, or one of 13 drawn icons on 4 backgrounds), name, kind (Dog, Cat, Bird, Rabbit, Reptile, Other). The pet exists after this step.
   2. *About {name}.* Age (exact date or "About N years/months"), weight (kg, or grams for birds and reptiles), sex, neutered, breed or *Mixed or not sure*, and *Just arrived home?* which starts the first 30 days.
   3. *{name}'s vet.* Regular vet (essential) and emergency vet (optional).
   4. *Health basics.* Allergies, conditions, microchip.
   5. *All set.* "{name} is ready", "3 of 5 essentials filled", *Go to {name}'s dashboard*, *Add another pet*.

### 3.2 The daily loop

Home → **Today**: one tick on a meal row logs the planned meal with the usual portion, a tick on a walk row logs the planned walk (30 minutes), a dose row records *Given now*; a tick can be undone within the hour, and a done row says when and who ("07:40 · Dana"). The same answer can be given from the reminder notification's **Done** button, even with the app closed. For anything else, the Feeding card opens the Feeding page (log a meal: which planned meal, whole or half portion, grams in steps of 10, time; the calorie bar toward the goal, the owner's own or an estimate from weight, age and neutering for dogs and cats) and the Activity card the Activity page (a live walk clock that survives closing the app, or a past walk). Both pages show the week as bars and link to the routines, which are the same routines Health shows in Schedule.

### 3.3 Health

*Overview* shows only what exists: at most one calm insight sentence a week ("{pet}'s walks were shorter than last month. Worth a word with your vet if it goes on."), what is coming up (a record from the yearly plan says so), what needs review, the vet card, the health profile, one row per problem the owner follows, latest weight, record counts, and a "Start with one thing" nudge for an empty pet. *Schedule* is today / upcoming / needs review plus the medicines and routines. *Records* is done records grouped by month with kind chips and search, the weight trend (hand-drawn line, vet visits as diamonds), the owner's journal and a chip per followed problem. Everything new starts from the Health "+": Quick log, Follow a problem, Record, Appointment or due date, Medicine, Care routine, Yearly plan.

The **date decides the status**: a record dated in the future is saved as an upcoming item; a done vaccination with a *next due* date creates its own follow-up. Medicines become reminders; a dose is answered *Given now / at another time / Not given / Not sure*, one answer per reminder per day.

### 3.4 Emergency

The **Emergency** pill is always on Home and in Health, and "Looks urgent?" in the Quick log opens the same sheet. Since phase 4 the sheet is the app's **one safety door**:

| Part | Content |
|---|---|
| Title | "{name} · Emergency" and "Call first. The rows below help you decide and prepare." |
| Peach card | the contact to call first (the 24 h clinic, else the regular vet, else the emergency contact): name, address, "Call to confirm they are open", a round Directions button, one full-width **Call now** |
| One white card of rows (health discs) | the other contacts with round Message and Call buttons · **Is it urgent?** · **Can {name} eat this?** · **Lost mode** ("{name} is missing · 2 sightings" while an alert is open) · **Emergency card and kit** · **Find a clinic nearby** |
| Fine print | "Lists and signs are general guidance, not a diagnosis. When in doubt, call." |

*Is it urgent?* keeps Call now pinned above a list of signs that all mean "go now"; no sign has its own button. *Can they eat this?* is a search with a three-level answer per animal (Safe, A little, Dangerous in ink with a warning icon, never red) and a call button, with no amounts and no calculator. *Lost mode* is two steps (where and when; what people will see) and then one alert page with the sightings and *{name} is home*. The message to the vet is assembled from what is known (species, allergies, medicines, microchip) with removable lines and "nothing is invented".

### 3.5 Find a vet

*Emergency care* or *Long term care* → *Use my location* (one fix, "used for this search only and is not saved") or a typed place → results grouped by **evidence**: "Advertising emergency service" (with *Nearest option* / *Second option*), "Emergency service not re-confirmed", "Other vets nearby". A *Call before you go* banner and a legend explain the labels. *Save* hands the vet to Health's vet form for confirmation.

### 3.6 Community, Store, Budget

* **Community**: Feed (post with one photo, like, comment, report, delete own), Chat (realtime rooms scoped Dogs / Cats / Everything; the room list shows the latest message and an unread badge; a conversation groups each person's messages with an avatar, answers quote the message they answer, long-press reacts, answers, copies, deletes one's own, reports or blocks; photos; a message shows at once and says when it failed), Guides (18 bundled guides with an *About this guide* card stating "Not reviewed by a veterinarian"). The feed filters by animal, kind of post (Moment, Question, Tip, Recommendation, Lost & found) and words, loads as it scrolls, and lets authors edit posts and mark the helpful answer to a question. Avatars and names open a member page with a short public line and city. A bell with a dot opens *Activity* (comments, likes, answers); a shield opens *Community safety*: the rules, blocked members and, for moderators, the review of reports. A *Near me* chip narrows the feed to posts about places within 10 km; a post can say which city it is about, a recommendation can name its place, and search groups the recommended places above the posts (no ratings, no booking, no map).
* **Outside**: *Partners* (walk and play ads) leads with a "Going out soon?" card that tells people who saved a park "I'm leaving in 25 min" for 90 minutes; one line above the Partners and Parks lists says how many hazard reports (caterpillars, poison bait, glass, inspectors) are near this week and opens their list, where members vote *Still there* / *Not there any more*. No map and no author names on hazards.
* **Store**: member-shared and curated deals with discount badge, unit price and final price; *Share a deal* form; saved deals; *Open offer* leaves the app. Nothing is bought in PetLoop.
* **My basket**: the products bought again and again, a "left" bar, run-out date from the feeding rate, *Bought again* which also records the expense, and deals links by category.
* **Budget**: month switcher, spent vs last month, 12-month average, bars by category, the expense list with *manual / from the basket / from Health* tags.

### 3.7 The first 30 days

A per-species checklist (12 dog, 11 cat, 7 other tasks) split into *First week* and *Weeks 2 to 4*. Some tasks tick themselves from real data ("Done in the app") and others open the right page with a pill (Store, Feeding, Guides, Add visit). It can be closed early and becomes a read-only summary.

---

## 4. Visual identity

### 4.1 Brand

The logo is a paw whose main loop forms an infinity-shaped "oo" in the wordmark, traced from the agreed design board. Rules from the brand pack (`Design Assets/PetLoop_Asset_Pack/README.md`):

* Full-colour logo on light backgrounds; white version on coral or dark.
* **Never mirror the logo**, even on Hebrew screens; the Hebrew horizontal logo places the symbol to the right.
* Clear space of about one paw-toe width; symbol at 24 px or more, English horizontal logo at 150 px or more, Hebrew at 130 px or more.
* Brown monochrome mark for favicons and tiny sizes.
* "PetLoop" is always written in Latin letters, in both languages.
* All logo lettering is outlined paths; no fonts or network needed to render it.

The Home top bar degrades gracefully: full logo → wordmark only → mark only, shrinking the brand before it ever shrinks the Emergency pill.

### 4.2 Colour

The five brand colours plus derived tokens (`lib/theme/app_colors.dart`):

| Token | Hex | Role |
|---|---|---|
| **coral** | `#F56F51` | headers, brand loop |
| coralDeep | `#CC603E` | services category, deeper accents |
| coralDark | `#C4502F` | buttons, links, primary (4.5:1 against white) |
| **yellow** | `#FFD27A` | activity card, selected nav pill, money card |
| **sage** | `#A7B882` | feeding card, running-low card, "reviewed" band |
| peach | `#E8AC73` | vet category, third card colour |
| **brown** | `#5B4636` | labels, strokes, on-surface-variant |
| ink | `#4A3829` | body text |
| **cream** | `#FFF7E9` | background |

Surface containers step from white through `#FFFBF0`, `#FFF3D6`, `#FDEFC9` to `#FBE9BD`. Outline `#9A7B4F`, outline variant `#E7D9B5`, error `#B3261E`.

Rules that have bitten us and are now written into the team contract: never small text in coral on cream (too light); never white text on yellow; text is ink or brown.

Category colours in Budget: food sage, litter yellow, vet peach, equipment coral, services coralDeep, other brown.

**Colour by area** (phase 0 of the October 2026 round; `AppArea` in `lib/theme/app_area.dart`, rules in `docs/design_rules.md`). Every part of the app has a colour from the palette:

| Area | Disc and tag fill | Deep variant (unselected nav stroke) |
|---|---|---|
| Care (feeding, walks, routines, the pets) | coral tint `#FBD0C3` (`AppColors.coralTint`) | coralDeep `#CC603E` |
| Health (records, medicines, vets, emergency) | peach `#E8AC73` | `#A86A2E` |
| Community and Outside | sage `#A7B882` | `#6E8248` |
| Store, Budget and the basket | yellow `#FFD27A` | `#A27613` |
| You (the account) | neutral `#EADFCB` (`AppColors.neutral`) | `#8A7A63` |

* The colour sits only on **icon discs** (`AreaDisc`: an ink line icon in a 34 px circle), **tags** (`AppTag.area`) and the **bottom-bar icons**: the selected tab's icon on a pill of its area's fill, in ink, with a bold ink label; the others stroked in the area's deep variant (3:1 on white), labels brown. Ink on every area fill passes 4.5:1 (checked by a test).
* Text is never coloured by area: ink or brown only. The coral header stays coral everywhere; yellow still means "selected" for chips and segmented controls; the three illustrated Home cards (Feeding sage, Activity yellow, Health peach) keep their colours.
* A new disc goes where a row already shows a round icon, not on every row.

There is **no dark theme**.

### 4.3 Typography

Two bundled families under the SIL Open Font License; no network fonts are ever fetched.

* **Nunito** (400 to 800) for Latin letters and digits.
* **Fredoka** (400 to 700) as the fallback for Hebrew letters; weight 800 renders as 700.

Type scale (`AppText`):

| Style | Size / weight | Used for |
|---|---|---|
| appTitle | 23 / 800 | page headers |
| petName | 24 / 800 | hero |
| metric | 30 / 800 | the big number on a card |
| metricSmall | 28 / 800 | |
| pillValue | 18 / 800 | Breed / Age / Weight pills |
| cardTitle | 15 / 700 | |
| body | 14 / 600 | |
| secondary | 13 / 600 | |
| label | 12 / 700 | |
| navLabel | 11 / 700 | bottom bar |
| button | 15 / 800 | |

### 4.4 Shape and spacing

| Token | Value |
|---|---|
| Screen margin | 20 |
| Card padding | 16 / 14 |
| Card gap | 12 |
| Card radius | 28 |
| Surface radius | 24 |
| Field radius | 18 |
| Shell / bottom bar top radius | 28 |
| Header bottom radius | 44 |
| FAB clearance | 96 |
| Primary button height | 52 |
| Minimum tap target | 44 to 48 |

Component themes: stadium-shaped filled and outlined buttons in coralDark (outlined border 2 px); white filled text fields with no border and a 2 px coral focus ring; white cards at elevation 0; white chips that turn yellow when selected; floating ink snackbars; cream bottom sheets with a `#E7D9B5` drag handle; cream dialogs; coral progress indicators; coral AppBar with centred white title where a plain AppBar is used at all.

### 4.5 Iconography and illustration

* **30 brand line icons** (`assets/icons/*.svg`), colour-inheriting; Material rounded icons elsewhere. Directional chevrons exist in both directions so RTL screens pick the right one.
* **13 drawn pet icons** (two dogs, two cats, parrot, budgie, two rabbits, turtle, gecko, hamster, fish, paw) on yellow, sage, peach or white, suggested by species. Drawn in code, stored as `icon:background`.
* **Three illustrated card icons** (feeding, activity, health) chosen by the owner for the Home cards; 210 px round discs, shown at 64 px or less. Line icons stay in use everywhere else.
* **Sign-in banner**: regenerated layered components (background and accents as SVG, dog, cat, bird and foliage as PNG) on an 840×672 canvas, bottom corners rounded, at most 40 % of the screen height. Drawn for Hebrew, so it is mirrored on left-to-right screens while the logo stays unmirrored. The bird is hidden on screens with a back button.
* **Rule for new art**: vector only (SVG); PNG only where a platform demands it (launcher icons, photos).

---

## 5. Interaction and content patterns

### 5.1 Page anatomy

* A **coral header** is the first child of the body on every screen (no AppBar): one title row (title, optional back, actions, the avatar on tab roots) and at most one **segmented control** (Overview / Schedule / Records; Feed / Chat / Guides; Partners / Parks; Deals / Basket). Search opens from a magnifier in the header, in place of the segments.
* Under the header, at most **one filter row**: a menu chip for a single choice (animal, sort, distance) then toggle chips for categories.
* Content on cream, in big rounded cards (yellow, sage, peach, white), fully rounded pills, generous spacing. One tag component (`AppTag`), one segmented control, sizes only from `AppText`.
* Pages that show a thing are overviews of rows that open short sheets which save on their own (pet profile, Settings). Long forms show the usual fields and fold the rest behind *More details*; a form with many fields is split into steps (Add a pet, Share a deal, Lost mode).
* **One "+" per tab.** Health, Community, Outside and Store each have exactly one floating "+" (`AddFab`, 56 px, coral dark, white plus; a screen reader hears "Add to Health") on every segment; Home has none. It opens the tab's **Add sheet**: a title and short rows, each an area disc, a label and at most one quieter line, contributed by the modules and hidden without their capability. No other "add" button sits on a tab's pages; an empty state still invites with one action, and a button that carries context stays (the park page's "Post a meetup here", "Log weight", the Budget page's "Add expense"). Rows today: see [[Feature-Breakdown]] section 36.
* **Small news is one line.** Something worth noticing sits as one line (area disc, a sentence, one link or chevron) at the top of the page it belongs to, and shows nothing when there is nothing to say: the hazard line above the Partners and Parks lists ("2 hazard reports near you this week."), the insight sentence at the top of the Health Overview (at most one per pet per week, calm wording, never a diagnosis).

### 5.2 States

| State | Pattern |
|---|---|
| Loading on Home cards | silent 56 px blank, no spinner |
| Loading elsewhere | centred spinner |
| Empty | `EmptyState`: friendly line + one action ("No records yet", "Nothing scheduled yet" + *Add to the schedule*) |
| Error | `EmptyState` with cloud-off icon, the reason and *Try again*; on Home cards "Could not load. Tap to try again." |
| Gone | "This post is no longer available / It may have been deleted." |
| Unavailable feature | lock icon, "Feature unavailable" |
| No connection (Find a vet) | the directory copy saved on this phone, dated |
| Demo | red DEMO banner at the top end of every screen; sample data labelled as made up |

### 5.3 Writing tone

Warm and plain. Sentence case, no jargon, no exclamation marks outside greetings. Empty states invite rather than scold ("Add walk times to follow the activity" instead of 0/0). Confirmations state consequences ("Its comments and likes go with it. This cannot be undone."). Fine print sits next to the action, never hidden in long terms.

### 5.4 Saving and undo

* Forms with unsaved changes ask *Discard changes?* on back.
* Likes, saved deals, ticks and pet edits are **optimistic**: the screen changes first, writes are serialised per item, and the UI rolls back with a snackbar if the write fails.
* A retry after a failed *Bought again* locks the fields and reuses the same price and date so the purchase is never recorded twice.
* Delete always asks first; destructive pet removal offers **Archive** as the suggested option.

### 5.5 Notifications

Reminders are an extension of the schedule, not a marketing channel.

* The app never asks for permission at startup. It asks once, with a two-step sheet (*Reminders, right on time* → on Android, *One more thing: on the minute* for exact alarms), the first time the account has something to remind about.
* Meals, walks and medicines ring at their time for the next 7 days; appointments the evening before at 18:00 and 2 hours before; basket items 5 days before they run out at 10:00.
* Title "PetLoop · {pet}"; bodies like "{meal} · time to feed", "{medicine} · {dose}".
* Settings: master switch, a switch per kind, quiet hours 22:00 to 07:00 (meals, walks and basket move to 07:00; medicines and appointments are never delayed), "In 15 min" snooze action, a plain explanation when the OS may not show notifications.
* Meal, walk and medicine reminders carry **Done** beside *In 15 min*: the answer is recorded as a Today tick would record it, even when the app was closed (it waits on the phone until the app opens).
* One **weekly summary** per pet ("Kelly's week": walks done of planned, doses given of planned, the next due record) on the weekday and time chosen in Settings; nothing is called missed, and with nothing to say there is no notification.
* Community pushes (comments, answers, likes, partner ads at a saved park, Lost mode alerts nearby) come from the server. Lost mode alerts are on by default; the server keeps a per-member switch (`push_preferences.lost_nearby`), but Settings has no switch for it yet.
* Tapping opens the right page for the right pet.

---

## 6. Localisation and right-to-left design

* **Languages**: English and Hebrew. The default is *Follow the phone* (Hebrew only when the phone's first locale is Hebrew). The language pill on the sign-in screens and the Settings page switch instantly and persist.
* **Direction** follows the locale. Email, password, phone numbers, URLs, "-40 %" and chip numbers are isolated as left-to-right. Text people typed keeps its own direction. Charts' time axes are never mirrored. Logout and walking icons mirror; logos and "?" never do.
* **Numbers, dates, money** are the same in both languages: `dd.MM.yy`, `HH:mm`, "₪179" in English and "179 ₪" in Hebrew, integers and decimals in the locale pattern.
* **The week** defaults to the Israeli week (Sunday first, Sunday to Thursday are weekdays) in both languages; Monday-first with Monday to Friday is the alternative. Health's schedule and the routines' day pickers follow it.
* **Hebrew wording rules** (`lib/l10n/GLOSSARY.md`, approved by the owner): buttons are action nouns (שמירה, הוספה), instructions are impersonal or from "us", "you" only in forms spelled the same for everyone, a pet may be male or female, no prefix glued to a name (עבור קלי, not לקלי), Hebrew quotation marks and gershayim, "PetLoop" in Latin letters, each language named in its own script. The glossary fixes about 70 terms (Home · Health · Community · Store = בית · בריאות · קהילה · חנות, and so on).
* **Content language**: guides follow the app language and fall back to English with an "English only" tag; what members write is never translated.
* 1,750 string keys live in per-feature ARB files; every key has a Hebrew translation (every `untranslated.json` is empty).

---

## 7. Accessibility

* Tap targets of at least 44 px everywhere, 48 px for pills.
* Semantics labels on icon-only controls ("Emergency contacts for Kelly. No phone number saved yet"; "The weekend: Friday, Saturday").
* `coralDark` was chosen for a 4.5:1 contrast against white; small text is never coral on cream.
* Text never gets a fixed width or height; rows use `Expanded` / `Flexible` with ellipsis or `Wrap`, and a narrow-screen test suite guards it.
* Known gaps: no dark theme; no formal dynamic-type or screen-reader audit yet; iOS permission texts are English only until `he.lproj` is added on a Mac.

---

## 8. Trust and safety in the design

The disclaimers are part of the interface, placed beside the action they qualify. The full list is in the [[Legal-Document]]; the design rules are:

1. Every health screen that stores something the owner entered says so ("The app stores what you enter. It never suggests a dose.").
2. Every hand-off to another app says who presses send ("Nothing is sent until you press send in that app. In an emergency, calling is faster.").
3. Every PDF carries the footer "Written by the owner in PetLoop. It is a record of what was entered, not veterinary advice."
4. Every community surface where advice could be mistaken for expertise carries "Members share personal experience, not professional advice. Contact a professional", and every guide states who wrote it and that it was not reviewed by a veterinarian.
5. Find a vet never claims availability; labels name their evidence and date, and the legend is one tap away.
6. The lost-pet card warns when the area looks like an exact address and requires an explicit tick before a phone number is printed.
7. The emergency kit is "Your own list, not official guidance. During an emergency follow the Home Front Command's instructions."
8. Medical content the app ships (the yearly plan, *Is it urgent?*, *Can they eat this?*) is general guidance: it lists its sources, gives no doses or amounts, always leads to calling the vet, and stays with the Beta testers until a veterinarian has reviewed it. The Emergency sheet says "Lists and signs are general guidance, not a diagnosis. When in doubt, call."; the plan says it is a common plan and the vet may suggest another.
9. Insights and the weekly summary never interpret or alarm: one calm sentence a week at most, "worth a word with your vet if it goes on"; an unanswered reminder is never called missed.
10. Lost mode's post never carries the phone number or an address, and asks for a public place rather than an address.

---

## 9. Design backlog and known inconsistencies

Found during this documentation pass; none blocks use, all are worth a ticket.

| Area | Observation |
|---|---|
| Home hero | Age shows a decimal ("13.6") rather than the "about 13 years" wording used elsewhere; breed shows the raw stored "Mixed" untranslated; weight is always "kg" even for gram-weighed species. |
| Strings | The Bought-again retry note is still a hard-coded EN/HE ternary (Reset password and Feature access moved to ARB keys in October 2026). |
| Add sheets | The rule is 3 to 6 rows per sheet, but the Health "+" shows 7 rows for an account with `health.plans.view` (Quick log, Follow a problem, Record, Appointment or due date, Medicine, Care routine, Yearly plan). |
| Lost mode | No Settings switch for the "pet missing near you" push yet (the server's `push_preferences.lost_nearby` exists). |
| Community | No UI to edit or delete comments; one photo per post; push notifications are Android only and wait for the owner's Firebase setup. Private messages and local rooms are not planned until the owner decides. |
| Store | The form requires the deal price to be strictly below the old price, while the database allows equality. |
| Budget | Only shekel entries are counted; a non-ILS record is silently excluded. |
| Find a vet | Three review kinds lack labels in the app and show raw names; docs mention an "emergency numbers" field the region module does not have. |
| Theme | Light only; no high-contrast or dark variant. |
| iOS | Permission strings not yet localised; unsigned build only until an Apple Developer licence exists. |
| Sign-up | "By creating an account you agree to the Terms of Use and Privacy Policy" is plain text; the links and the active consent tick required by the legal draft are not implemented yet. |
