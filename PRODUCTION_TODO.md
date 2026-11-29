# Shadowbound — Production Roadmap

> Status: In development. Google Play Console payment is intentionally paused; no paid services or purchases are required for the work tracked here.
> Goal: prepare a polished, stable, legally publishable Android dark-fantasy game.

## Phase 0 — Project control and baseline
- [x] Confirm the existing Flutter/Bonfire project structure.
- [x] Confirm the Android application ID and Shadowbound branding baseline.
- [x] Confirm a debug APK can be built and installed (user-tested).
- [ ] Record the exact current build/version and run a clean CI build.
- [ ] Add a repeatable release-readiness checklist and keep this file updated.

## Phase 1 — Product foundation and visual identity
- [x] Inventory current source files, packages, fonts, images, audio, and map assets (initial repository inventory).
- [ ] Create an asset provenance register: origin, author, license, attribution, commercial-use permission.
- [ ] Identify and replace any unlicensed or unsuitable assets before commercial release.
- [ ] Finalize Shadowbound logo, app icon, splash art, palette, typography, and UI style (icon/splash foundation exists; final artwork still pending).
- [ ] Redesign the main menu for mobile-first dark-fantasy presentation.
- [ ] Review loading, pause, settings, game-over, and level-complete screens for consistency.
- [ ] Verify accessibility: readable text, contrast, touch targets, and scalable layouts.

## Phase 2 — Gameplay and retention
- [ ] Map current gameplay loop, controls, combat, damage, health, enemies, bosses, and level exits.
- [ ] Fix gameplay bugs and edge cases; add automated tests where practical.
- [ ] Improve player movement, attack feedback, hit feedback, enemy telegraphs, and combat balance.
- [ ] Improve dungeon layout, lighting, environmental storytelling, and performance.
- [ ] Add a clear progression loop: levels, rewards, unlocks, and save/resume behavior.
- [ ] Add onboarding/tutorial guidance and player feedback for objectives.
- [ ] Test on low/mid-range Android devices and different aspect ratios.

## Phase 3 — Monetization and privacy (only after core game quality)
- [ ] Choose an ad provider and verify current SDK requirements and policies.
- [ ] Integrate test ads only; never click live ads during development.
- [ ] Add optional rewarded ads at player-controlled reward points.
- [ ] Add carefully frequency-capped interstitial ads only at natural breaks.
- [ ] Keep ads out of active combat and avoid accidental taps.
- [ ] Decide whether in-app purchases are genuinely needed; defer if not.
- [ ] Implement consent, privacy disclosures, data-safety inventory, and a public privacy policy.
- [ ] Verify child-directed audience and content-rating obligations before enabling ads.

## Phase 4 — Android production engineering
- [ ] Verify package ID, versioning, app label, icons, splash, permissions, and target SDK.
- [ ] Configure secure release signing without committing keystores or passwords.
- [ ] Build and validate a release Android App Bundle (AAB).
- [ ] Check app size, startup time, crashes, memory use, and offline behavior.
- [ ] Add crash diagnostics only with appropriate privacy disclosures and consent.
- [ ] Verify backup, network security, and exported Android components.
- [ ] Run dependency and license checks; remove unused packages and permissions.

## Phase 5 — Store and release readiness
- [ ] Prepare store title, short/full descriptions, feature graphic, screenshots, and app icon.
- [ ] Prepare accurate content rating, target audience, ads declaration, data safety, and privacy policy.
- [ ] Recruit eligible closed-test participants and complete Google Play's current testing requirements.
- [ ] Collect feedback, fix release-blocking defects, and repeat regression tests.
- [ ] Submit production access/review when eligible and financially ready.
- [ ] Roll out gradually and monitor crashes, reviews, retention, and monetization.

## Release gates
- [ ] No unresolved critical/high-severity crashes or progression blockers.
- [ ] Commercial rights documented for every shipped asset and dependency.
- [ ] Privacy policy and Play declarations match actual SDK/data behavior.
- [ ] Release AAB signed, reproducible, and tested.
- [ ] Closed testing and Play Console requirements completed.
- [ ] User explicitly approves any paid service, purchase, or Play Console fee.

## Working rules
- Keep development at zero additional spend unless the user explicitly approves a cost.
- Do not claim a phase is complete without code changes and a successful build/test where applicable.
- Preserve original upstream MIT notices and add required third-party attributions.
- Never put signing keys, API secrets, ad unit secrets, or personal data in Git.
- Update checkboxes only when verified.
