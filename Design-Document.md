# PetLoop · Design Document

| | |
|---|---|
| **Product** | PetLoop (repository name `pet_companion`) |
| **Document** | Design Document: product intent, information architecture, visual identity, interaction and content rules |
| **Source state** | `main` at commit `a3cb239`, 7 October 2026 (168 commits since the first scaffold on 29 September 2026) |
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
| Sitters, travel, grief, sirens and lost pets | Lost-pet card and emergency kit with a "protected room" plan are shipped; sitters, travel and grief are not yet |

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
  You --> Budget[Budget]
  You --> Settings[Settings · Language / Week / Notifications]
  You --> Safety[Community safety]
  You --> About[About PetLoop]
  You --> Admin[Admin tools · admins only]
  Health --> FindVet[Find a vet]
  Home --> Emergency[Emergency sheet]
  Emergency --> FindVet
  Emergency --> Card[Emergency card and kit / lost-pet card]
```

* **Five tabs**: Home, Health, Community, Outside, Store. Tab state is preserved (indexed stack). Tapping the current tab again returns it to its root.
* **Full-screen flows** sit beside the shell, without the bottom bar: welcome, add a pet, pet profile, My pets, You, Settings and its pages, About, Admin tools, Budget, Find a vet, the composer, photo and PDF viewers.
* **The You page** (the avatar at the end of every tab's header except Health, whose row holds the pet switcher and the Emergency pill) replaces the old side menu and account sheet: My pets, Budget, Settings, Community safety, About PetLoop, Admin tools (feature access, directory review, park suggestions; administrators only), Sign out, Delete account.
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
| 0 | Profile reminder: one row, "Finish {name}'s profile", "{n} of 5 essentials still to add", one *Add* pill (the row opens the checklist, which offers *Remind me in a week*) | something essential is missing and not snoozed |
| 10 | Feeding (sage) and Activity (yellow) | always; with nothing set up, one sentence and a *Set up* pill |
| 20 | Health · Upcoming | always; "No vet saved yet…" (opens the vet picker) or "No health events yet" when empty |
| 30 | This month's spending (yellow money card): one money line, "All the home" under the title | the month has entries |
| 35 | Running low (sage money card) | a basket item runs out within 7 days |
| 40 | The first 30 days (progress, next task) | a first-days path is running |

Above the cards: a pinned top bar (brand, **Emergency** pill, account avatar), the pet row, and the hero (150 px photo ring with Breed / Age / Weight pills; a missing one reads *Add* and opens its editor). Every card follows one contract: icon, a title that owns its line, one metric block, at most one outlined pill at the end of the last line.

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

Home → **Fed** opens the meal sheet (which planned meal, whole or half portion, grams in steps of 10, time) → the Feeding card fills its calorie bar toward the goal (owner's own, or an estimate from weight, age and neutering for dogs and cats). **Walk** starts a live walk clock that survives closing the app, or logs a past one. Both pages show the week as bars and link to the routines, which are the same routines Health shows in Schedule.

### 3.3 Health

*Overview* shows only what exists: what is coming up, what needs review, medicines active today, latest weight, record counts, the vet card, and a "Start with one thing" nudge for an empty pet. *Schedule* is today / upcoming / needs review plus the medicines and routines. *History* is done records grouped by month with kind chips and search. *Insights* is the weight trend (hand-drawn line, vet visits as diamonds) and the owner's journal.

The **date decides the status**: a record dated in the future is saved as an upcoming item; a done vaccination with a *next due* date creates its own follow-up. Medicines become reminders; a dose is answered *Given now / at another time / Not given / Not sure*, one answer per reminder per day.

### 3.4 Emergency

The **Emergency** pill is always on Home and in Health. One tap opens the sheet: call, message or map the regular vet, the 24 h vet and the emergency contact; open the Emergency card; find an emergency vet nearby; the emergency kit ("3 of 6 ready"); *{name} is lost*. A second tap on the pill dials. The message to the vet is assembled from what is known (species, allergies, medicines, microchip) with removable lines and "nothing is invented".

### 3.5 Find a vet

*Emergency care* or *Long term care* → *Use my location* (one fix, "used for this search only and is not saved") or a typed place → results grouped by **evidence**: "Advertising emergency service" (with *Nearest option* / *Second option*), "Emergency service not re-confirmed", "Other vets nearby". A *Call before you go* banner and a legend explain the labels. *Save* hands the vet to Health's vet form for confirmation.

### 3.6 Community, Store, Budget

* **Community**: Feed (post with one photo, like, comment, report, delete own), Chat (realtime rooms scoped Dogs / Cats / Everything; the room list shows the latest message and an unread badge; a conversation groups each person's messages with an avatar, answers quote the message they answer, long-press reacts, answers, copies, deletes one's own, reports or blocks; photos; a message shows at once and says when it failed), Guides (18 bundled guides with an *About this guide* card stating "Not reviewed by a veterinarian"). The feed filters by animal, kind of post (Moment, Question, Tip, Recommendation, Lost & found) and words, loads as it scrolls, and lets authors edit posts and mark the helpful answer to a question. Avatars and names open a member page with a short public line and city. A bell with a dot opens *Activity* (comments, likes, answers); a shield opens *Community safety*: the rules, blocked members and, for moderators, the review of reports.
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
* Pages that show a thing are overviews of rows that open short sheets which save on their own (pet profile, Settings). Long forms show the usual fields and fold the rest behind *More details*; a form with many fields is split into steps (Add a pet, Share a deal).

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

---

## 9. Design backlog and known inconsistencies

Found during this documentation pass; none blocks use, all are worth a ticket.

| Area | Observation |
|---|---|
| Home hero | Age shows a decimal ("13.6") rather than the "about 13 years" wording used elsewhere; breed shows the raw stored "Mixed" untranslated; weight is always "kg" even for gram-weighed species. |
| Strings | The Bought-again retry note is still a hard-coded EN/HE ternary (Reset password and Feature access moved to ARB keys in October 2026). |
| Community demo | The demo feed photo is a round cut-out (`assets/images/kelly.png`), so it still looks round inside the rounded 4:3 frame; real photos fill the frame. |
| Community | No UI to edit or delete comments; one photo per post; push notifications are Android only and wait for the owner's Firebase setup. Private messages and local rooms are not planned until the owner decides. |
| Store | The form requires the deal price to be strictly below the old price, while the database allows equality. |
| Budget | Only shekel entries are counted; a non-ILS record is silently excluded. |
| Find a vet | Three review kinds lack labels in the app and show raw names; docs mention an "emergency numbers" field the region module does not have. |
| Theme | Light only; no high-contrast or dark variant. |
| iOS | Permission strings not yet localised; unsigned build only until an Apple Developer licence exists. |
| Sign-up | "By creating an account you agree to the Terms of Use and Privacy Policy" is plain text; the links and the active consent tick required by the legal draft are not implemented yet. |
