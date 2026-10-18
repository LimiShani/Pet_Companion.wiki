# Pet-Loop · Main Page

**PetLoop** is a Flutter app (Android and iOS) for pet owners: a Today list of the day's care, pet profiles shared by a household, feeding and activity, health records, medicines, a yearly plan and followed problems, an emergency sheet that is the safety hub (Is it urgent?, Can they eat this?, Lost mode), a vet finder for Israel, community, dog parks, walk partners and hazard reports, a bargain store, a basket of recurring products, a household budget and a first-30-days checklist. Backend: Supabase on the free plan. English and Hebrew, right-to-left aware.

Repository: [LimiShani/Pet_Companion](https://github.com/LimiShani/Pet_Companion) · documentation state: `main` at `161c8d6`, 17 October 2026 (updated 18 October 2026 for the October 2026 improvement round, phases 0, 1, 3, 4 and 5).

## Documentation

| Page | What it answers |
|---|---|
| [[Design-Document]] | Why PetLoop looks and behaves as it does: vision and principles, research basis, information architecture, user journeys, brand, colour, type, spacing, interaction patterns, localisation and RTL, accessibility, trust and safety, design backlog |
| [[Technical-Document]] | How it is built: stack, repository layout, module composition, routing, state and session safety, repositories, access control, localisation pipeline, notifications, the migrations (0001 to 0038), authorisation model, storage, Edge Functions, build and release, CI, testing, security posture, technical debt |
| [[Feature-Breakdown]] | Every feature as shipped today, in detail: screens, rules, limits, data, tests, status (36 areas; beta-only features and planned phases marked) |
| [[Legal-Document]] | Third-party licences and IP inventory, data inventory for privacy, Terms of Use template, Privacy Policy template, the safety wording already in the product, open items for counsel |
| [[Credits]] | Map data, places, fonts, open-source software, services and the content sources of the safety lists and the yearly plan |

## Quick facts

| | |
|---|---|
| First commit | 29 September 2026 |
| Code | 36 SQL migrations up to 0038 (0032 and 0037 reserved), all applied on the live project; 5 Deno Edge Functions |
| Tests | 150 Flutter test files (1,898 tests passed at `161c8d6`), 152 Edge Function tests, 24 SQL test files (all green); all run in CI |
| Languages | English, Hebrew; every string key translated |
| Features | 36 areas; the yearly plan, insights, the safety lists and Lost mode are beta-only (the lists and the plan wait for a vet's review); phases 2 (household phase 2, sitter card) and 6 (buy again, QA) are planned; see the [[Feature-Breakdown]] overview table |
| Pending owner steps | a vet's review of the yearly plan and the two safety lists; redeploy `community-push` (Lost mode and going-now wording) and schedule it; republish the Privacy Policy 1.2; redeploy `find-vet`, deploy and schedule `storage-cleanup`; iOS signing (`docs/improvement_plan.md`, Status) |

## In-repo documents

`AGENTS.md` (team contract) · `README.md` (run, backend setup, Find a vet, Deno) · `docs/improvement_plan.md` · `docs/design_rules.md` · `docs/household.md` · `docs/gamification.md` · `docs/usage_counts.md` · `docs/yearly_plan.md` · `docs/insights.md` · `docs/health_issues.md` · `docs/safety.md` · `docs/lost_mode.md` · `docs/hazards.md` · `docs/meetups.md` · `docs/community.md` · `docs/modular_architecture.md` · `docs/feature_access_operations.md` · `docs/find_a_vet.md` · `docs/IOS.md` · `docs/code_review_2026-10-05.md` · `docs/implementation_validation_2026-10-05.md` · `docs/PetLoop_Terms_and_Safety_Draft_HE.docx` · `lib/l10n/GLOSSARY.md`
