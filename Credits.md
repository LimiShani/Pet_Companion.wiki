# PetLoop · Credits

PetLoop is built on other people's data, fonts and open-source software. This page credits them. Licence details, obligations and open items are in the [[Legal-Document|Legal document]] (Part A).

## Map data: OpenStreetMap

**Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)**, available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

| What | How it uses OpenStreetMap |
|---|---|
| Dog parks (Community → Outside → Parks) | parks tagged `leisure=dog_park` in Israel and around the Israeli localities of Judea and Samaria, imported once a month through the [Overpass API](https://overpass-api.de/) (fallback: maps.mail.ru's public instance); unnamed parks take the name of the nearest OpenStreetMap street |
| Localities (Find a vet, dog parks, walk and play partners, Lost mode, hazard reports, a post's city and *Near me*) | the 207 Israeli cities, towns and local councils, with their names and centres, from OpenStreetMap place data (one centre looked up with [Nominatim](https://nominatim.openstreetmap.org/)) |

The app shows the credit at the bottom of the Parks list, on every park page and in Settings → About PetLoop:

- English: *Map data © OpenStreetMap contributors*
- Hebrew: *נתוני מפה © OpenStreetMap contributors*

## Places: Google Maps

Find a vet searches for clinics and hospitals with the Google Places API (New) and the Geocoding API, and shows the **Google Maps** attribution next to those results. Directions open in Google Maps or Waze.

## Fonts

| Font | Use | Licence |
|---|---|---|
| [Nunito](https://github.com/googlefonts/nunito) · Copyright 2014 The Nunito Project Authors | Latin text | SIL Open Font License 1.1 |
| [Fredoka](https://github.com/hafontia/Fredoka-One) · Copyright 2016 The Fredoka Project Authors | Hebrew text, headings | SIL Open Font License 1.1 |

Both are bundled in the app and embedded in the PDFs it creates (health summary, lost-pet card).

## Open-source software

PetLoop is written in [Flutter](https://flutter.dev/) (BSD-3-Clause) and uses, among others:

| Package | Licence |
|---|---|
| flutter_riverpod | MIT |
| go_router | BSD-3-Clause |
| supabase_flutter (supabase, gotrue, postgrest, realtime_client, storage_client, functions_client) | MIT |
| flutter_local_notifications, timezone | BSD-3-Clause, BSD-2-Clause |
| firebase_core, firebase_messaging | BSD-3-Clause |
| shared_preferences, intl, url_launcher, share_plus, image_picker | BSD-3-Clause |
| cached_network_image, flutter_svg, image, file_picker, geolocator, uuid | MIT |
| crop_your_image, pdf | Apache-2.0 |

The server side runs on [Deno](https://deno.com/) (MIT) in Supabase Edge Functions. Images were vectorised with [vtracer](https://github.com/visioncortex/vtracer) (MIT). The full list with versions, transitive packages and native Android libraries is in [[Legal-Document|Legal document]] A.1.

## Services

| Service | What it does for PetLoop |
|---|---|
| [Supabase](https://supabase.com/) | accounts, database, file storage, realtime chat, server functions, schedules |
| [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging) | delivers push notifications to phones |
| [OpenStreetMap Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) | the monthly dog-park download |
| [Google Maps Platform](https://mapsplatform.google.com/) | Find a vet search |
| [GitHub](https://github.com/) and GitHub Actions | code hosting, this wiki, the iOS build |

## Content

- **Care guides** (dogs and cats, English and Hebrew) were written by the PetLoop team with the help of an AI writing assistant. No veterinarian or professional trainer wrote or reviewed them, and the app says so on every guide.
- **Vet directory facts** (opening claims, emergency service) are read from each facility's own website, with the source address kept.
- **Yearly plan, *Is it urgent?* and *Can they eat this?*** (October 2026, shown to beta testers until a veterinarian has reviewed them) were written by the PetLoop team as general guidance from these sources, which the app lists beside the content:

| Source | Used for |
|---|---|
| [ASPCA Animal Poison Control Center](https://www.aspca.org/pet-care/animal-poison-control) | foods and plants to avoid, urgent signs |
| [MSD Veterinary Manual](https://www.msdvetmanual.com/) | emergencies and first aid, poisoning, rabies, spirocercosis |
| [Pet Poison Helpline](https://www.petpoisonhelpline.com/) | poisons, urgent signs |
| [AVMA](https://www.avma.org/resources-tools/pet-owners/emergencycare) | pet first aid in an emergency |
| [WSAVA vaccination guidelines (2024)](https://wsava.org/global-guidelines/vaccination-guidelines/) | the vaccines of the yearly plan |
| Israel Ministry of Agriculture, Veterinary Services | rabies vaccination (required by law for dogs, recommended for cats) |
| [ESCCAP guidelines](https://www.esccap.org/guidelines/) 1 and 3 | worm control, fleas and ticks |
| Koret School of Veterinary Medicine, Hebrew University | the "park worm" (Spirocerca lupi) in Israel |

- **Brand, icons and illustrations** were made for PetLoop. The sign-in banner art was generated with an AI image tool from the owner's reference design, then traced to vector shapes.
