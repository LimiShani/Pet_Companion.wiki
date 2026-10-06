# Pet-Loop · Main Page

**PetLoop** is a Flutter app (Android and iOS) for pet owners: pet profiles, feeding and activity, health records and medicines, emergency tools, a vet finder for Israel, community, a bargain store, a basket of recurring products, a household budget and a first-30-days checklist. Backend: Supabase on the free plan. English and Hebrew, right-to-left aware.

Repository: [LimiShani/Pet_Companion](https://github.com/LimiShani/Pet_Companion) · documentation state: `main` at `231246c`, 6 October 2026.

## Documentation

| Page | What it answers |
|---|---|
| [[Design-Document]] | Why PetLoop looks and behaves as it does: vision and principles, research basis, information architecture, user journeys, brand, colour, type, spacing, interaction patterns, localisation and RTL, accessibility, trust and safety, design backlog |
| [[Technical-Document]] | How it is built: stack, repository layout, module composition, routing, state and session safety, repositories, access control, localisation pipeline, notifications, the 19 migrations, authorisation model, storage, Edge Functions, build and release, CI, testing, security posture, technical debt |
| [[Feature-Breakdown]] | Every feature as shipped today, in detail: screens, rules, limits, data, tests, status (22 areas) |
| [[Legal-Document]] | Third-party licences and IP inventory, data inventory for privacy, Terms of Use template, Privacy Policy template, the safety wording already in the product, open items for counsel |

## Quick facts

| | |
|---|---|
| First commit | 29 September 2026 |
| Code | 474 Dart files, about 97,000 lines; 22 SQL migrations; 3 Deno Edge Functions |
| Tests | 86 Flutter test files (last full run 1,257 passed), 96 Edge Function tests, 8 SQL test files; all run in CI |
| Languages | English, Hebrew; 1,750 string keys, fully translated |
| Features | 22 areas live; see the [[Feature-Breakdown]] overview table |
| Pending owner steps | apply migration 0019, redeploy `find-vet`, deploy and schedule `storage-cleanup`, iOS signing, terms and privacy links on sign-up |

## In-repo documents

`AGENTS.md` (team contract) · `README.md` (run, backend setup, Find a vet, Deno) · `docs/modular_architecture.md` · `docs/feature_access_operations.md` · `docs/find_a_vet.md` · `docs/IOS.md` · `docs/code_review_2026-10-05.md` · `docs/implementation_validation_2026-10-05.md` · `docs/PetLoop_Terms_and_Safety_Draft_HE.docx` · `lib/l10n/GLOSSARY.md`
