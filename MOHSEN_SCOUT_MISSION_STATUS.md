# MOHSEN SCOUT — Mission Status

Last updated: 2026-11-29 (Asia/Baku). Active engineering time is not reliably instrumented; no active-hour total is claimed.

## Repository and project boundary

- Repository: `mohsen-mozafari/mohsen-scout`
- Repository ID: `1458381104`
- URL: https://github.com/mohsen-mozafari/mohsen-scout
- Default branch: `main`
- Mission branch: `feature/mohsen-scout-research-aab-2026-11-27`
- Only MOHSEN SCOUT is in scope. No NOVA repository, branch, workflow, commit, file or setting has been accessed or changed.

## Starting point — successful Workflow #54

- Run [#54](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46038895095), run ID `46038895095`, successful.
- Baseline commit: `88c29d8d14ff4215051e31542f3e80c996315e2a`.
- App version `1.30.0`, versionCode `51`, package `me.bilt.mohsenscout`, ABI `arm64-v8a`.
- Regression tests, lint/type checks, CSS lint, Expo Doctor, Gradle Release build, V2 signature, package identity and ABI checks passed.
- Signer certificate SHA-256: `8e951f99da896948aa6af5fae37a6ae870c4263bde99ce942d3ef5fb507364de`.
- Artifact ID `15218794639`, ZIP SHA-256 `44935f5ac9c1e68a3f38696da063c71ea3cf020e0227afcc36cba02741ab8b1d`.
- Baseline APK SHA-256: `b03723b6c22c87a79dbdb033adf8a7408cc72698fe730525aa51e0ab879573ce`.
- ZIP/APK integrity checked. No physical-device or emulator installation was performed.

## Branch and commit accounting

- Latest code commit at the start of this session: `23d8834069192d477b7c48a984b05d2daa67e464`; subsequent mission commits: `6a2efae3ff92d365314580942204fccf9b1d33b1` and `47b85d6fe12583e75e4699d50db689f017b3f039`.
- Commits after the #54 baseline at this update: **13** (per GitHub compare API).
- Changed files since baseline: `MOHSEN_SCOUT_MISSION_STATUS.md`, `app/deep-research.tsx`, `lib/intelligence.ts`, `lib/research-orchestrator.ts`, `tests/intelligence.test.ts`, `tests/research-orchestrator.test.ts`.
- All development changes remain on the #54 feature branch; `main` was not changed.

## Mission counters (post-start only)

- Qualifying successful workflows: **6** — #57, #59, #61, #63, #65 and #66. Artifacts for #63, #65 and #66 were downloaded; ZIP digests and embedded APK checksums were verified. Workflow #66's downloaded artifact ZIP and embedded APK checksum were verified in this session. Each includes a meaningful implementation and regression test, passing test/static checks, a signed Release APK, package/ABI verification and a retrievable artifact.
- Failed workflows: **7** — #55, #56, #58, #60, #62, #64 and #67. #67 exposed an invalid assertion in the newly added regression (the target video lacked historical snapshots); corrected in commit `47b85d6fe12583e75e4699d50db689f017b3f039`. Workflow #68 is validating the corrected test and implementation. #55, #58, #60 and #62 are intentional TDD RED runs that reproduced defects; #56 passed Node tests but failed TypeScript lint due to a missing import. None is counted as a success.
- Verified APKs after mission start: **6**.
- Active engineering hours: not accurately measured; no 20-hour total is claimed.
- Neither requested threshold (40 qualifying successful workflows or 20 measured active engineering hours) has been met.
- Install/launch testing on a device or emulator: not performed.

## Successful post-start APKs

### Workflow #57 — evidence-cap disclosure

- Run: [#57](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46198801032), run ID `46198801032`.
- Code commit: `6bdcb986f7fe9cbde7d4bf157dfb21e61e60690d`.
- Artifact ID: `15285157563`; ZIP SHA-256: `846908d857e14b7a2e134695692cd8387fe22181d9611bda958164d4ba003a0d`.
- APK: `MOHSEN-SCOUT-1.30.0-arm64.apk`; SHA-256: `01a86e64edb42c6306e4ea09eb78c65838f520aefa1b0c8982304d5ec463d55f`.
- V2 signature, package `me.bilt.mohsenscout`, version `1.30.0`, versionCode `51` and ABI `arm64-v8a` verified.
- Downloaded ZIP passed integrity validation and the extracted APK matched the manifest hash.

### Workflow #63 — channel-ID peer baseline

- Run: [#63](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46201115822), run ID `46201115822`.
- Code commit: `c74ca08a017b25fb671e0d6c639d96a43ef75bbe`.
- Artifact ID: `15286421363`; ZIP SHA-256: `c518433f852dd86b3475216ba164375d2fc0bd5a986dac2afb8c9a19a4bd88b8`.
- APK SHA-256: `070f59262bd376221a198ebef499ca1038ec2fe48afa520525e853485213f60b`; embedded checksum matched. ZIP and APK integrity checks passed.

### Workflow #65 — publisher suffix coverage

- Run: [#65](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46201712042), run ID `46201712042`.
- Code commit: `d03a46770bf32bccff7c003e7115f35c821853e5`.
- Artifact ID: `15285952850`; ZIP SHA-256: `663a64b9c895e5447570074c2be529edcaba2c4d6f0c230f59ff9885826a5122`.
- APK SHA-256: `3c06992f9c0fa942e5336b7a161533e35889e0bea7d5ae3dda57b423f773431b`; embedded checksum matched. ZIP and APK integrity checks passed.

### Workflow #61 — freshness confidence

- Run: [#61](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46200129377), run ID `46200129377`.
- Code commit: `9f4ec9f2f80c70d87b1b0564483c1e05610f195b`.
- Artifact ID: `15285955666`; ZIP size `19,629,954` bytes; ZIP SHA-256: `27ef8581cbb7750fd87f95bf3230a72e16ee1289b8f48b8b04e1541c7f426dac`.
- APK: `MOHSEN-SCOUT-1.30.0-arm64.apk`, size `43,311,976` bytes; SHA-256: `aaaf2b80e59eb04c6ac8e2d02550b9f25c8015a13b2cc5a6a0a0d865391fcc7d`.
- V2 signature verified; signer certificate matches baseline. Package `me.bilt.mohsenscout`, version `1.30.0`, versionCode `51`, ABI `arm64-v8a`.
- Downloaded ZIP passed integrity validation and extracted APK checksum matched `SHA256SUMS.txt`.

### Workflow #59 — anchor relevance scoring

- Run: [#59](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46199424352), run ID `46199424352`.
- Code commit: `07beab7a25479b4da420f6abfc9d1ba7c8783dce`.
- Artifact ID: `15284758469`; ZIP size `19,629,957` bytes; ZIP SHA-256: `3c1093d494684eb463f6842855a0100ded54934ebd18307e5ce78d627813df5e`.
- APK: `MOHSEN-SCOUT-1.30.0-arm64.apk`; size `43,311,976` bytes; SHA-256: `d74818da81c425c8c21570e3a6e8a4d3d9652ffc971aaa6c77f5c66a73572820`.
- V2 signature verified; signer certificate matches the baseline. Package, version and `arm64-v8a` ABI checks passed.
- Downloaded ZIP passed integrity validation and its digest matched GitHub. Extracted APK hash matched `SHA256SUMS.txt`.

## Failed / diagnostic workflow records

- [#55](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46198471054): RED test exposed duplicate URLs beyond the evidence ceiling being counted incorrectly (expected 1 duplicate, actual 0).
- [#56](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46198613633): Node regression tests passed; TypeScript lint found missing import `MAX_DEEP_RESEARCH_EVIDENCE`. Fixed in `6bdcb986f7fe9cbde7d4bf157dfb21e61e60690d`.
- [#58](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46199230104): RED test proved partial anchor matches scored 100, same as complete anchor coverage; expected 65.
- [#60](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46199928044): RED test proved 3 fresh records plus 10 undated records still produced freshness 100; expected 23.

## Engineering changes completed

### 1. Bounded research evidence reports truncation

- `mergeIndependentResearchEvidence` now returns `truncatedCount`.
- Valid canonical URLs are recorded before the evidence cap is enforced. Repeated overflow URLs count as duplicates, not repeated truncations.
- Invalid records, duplicates and valid unique records omitted after the 48-source ceiling are tracked separately.
- Deep Research displays separate Persian/English warnings and explicitly states omitted sources were not reviewed by the model.
- Regression test covers the evidence cap, duplicate overflow URLs and exact truncation count.

### 2. Editorial relevance uses token coverage

- Previous logic divided the set of matching documents by a set built from those same matches, so any partial token hit gave full relevance.
- Replacement computes average per-document coverage of unique anchor tokens. Full phrase matches rank above documents containing only one anchor term.
- Regression compares fully covered sources to partial one-token matches.

### 3. Freshness confidence includes undated records

- Previous freshness and confidence ratios divided by date-bearing documents only. A small fresh subset could look fully fresh even if many matching records had no publication date.
- Replacement divides fresh records by all relevant matched records; undated sources remain visible as missing freshness evidence.
- Regression uses 3 fresh publisher records plus 10 undated context records; expected freshness is 23 and confidence is moderate rather than high.

### 4. Publisher provenance handles common multi-label country suffixes

- RED test showed `example.co.kr` and `another.co.kr` both being collapsed to `co.kr`, understating independent publisher diversity.
- The suffix registry now includes common Korean, South African, Thai, Indonesian, Kenyan, Nigerian, Philippine, Malaysian, Israeli and Pakistani multi-label domains. This is a bounded compatibility list, not a complete Public Suffix List.

### 5. YouTube peer baselines use channel identity

- New test found peer velocity grouped solely by channel display name. Two distinct channels both named `Shared channel` shared a median baseline of 200.
- The current fix keys channel-rate groups by immutable `channelId` when available; legacy name-only snapshots use a separate normalized-name namespace and cannot mix with ID-backed channels.
- Regression verifies that a target channel with no same-ID peers has no baseline or outlier ratio, even when three different channels share its display name.

## Current verification

- [Workflow #66](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46201790163), run ID `46201790163`, succeeded on commit `23d8834069192d477b7c48a984b05d2daa67e464`. All regression, lint/type, CSS, Expo Doctor, signed Gradle release, signature, package and ABI steps passed. Artifact ID `15285908188`, ZIP size `19,629,726` bytes, GitHub SHA-256 `ee9ce8fc9873f10a914c4a510dcfdf5f4d2c8572c1e7c1f91bc59d161dde00ef`. Downloaded ZIP matched that digest; APK size `43,312,624` bytes and embedded SHA256SUMS digest `8003ace01918820f9fe39094efba8499123d32f01eed9b6a513fc899c65c3a11` matched the extracted APK. ZIP integrity and APK internal ZIP structure passed. Signature/package/ABI verification is based on the successful dedicated CI steps; no local device install performed.

- Latest code commit: `9f4ec9f2f80c70d87b1b0564483c1e05610f195b`.
- [Workflow #61](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46200129377) completed successfully on the freshness-denominator fix; its APK, ZIP integrity, manifest SHA-256, V2 signature, package ID and ARM64 ABI were verified.
- [Workflow #63](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46201115822), run ID `46201115822`, is testing the channel-ID baseline fix in commit `c74ca08a017b25fb671e0d6c639d96a43ef75bbe`. Regression tests, lint/type checks, CSS lint, Expo Doctor, Android pre-build and signing setup passed; Gradle Release build is now running. No #63 APK or success is claimed yet.
- [Workflow #64](https://github.com/mohsen-mozafari/mohsen-scout/actions/runs/46201481320) was dispatched with a test-first regression for multi-label Korean domain suffixes (`example.co.kr` versus `another.co.kr`). Its final result has not yet been reconciled into this ledger; it is not counted as a success or as a verified APK.

## Architecture reviewed and limitations

- Official YouTube Data API results are treated as platform observations, not independent publisher citations.
- Independent research sources include publisher feeds, optional Firecrawl web/news search and source-text enrichment, plus Wikimedia context.
- Adaptive Deep Research is bounded to 4 follow-up rounds, 8 searches and 48 independent source records. Independent review requires a different configured provider.
- Existing regression suites cover YouTube boundaries, research prompts, evidence provenance, adaptive orchestration, autonomous queueing, persistence, performance and scoring.
- Live-source coverage depends on user-configured API keys, quota and network availability. No end-to-end live research using private user keys was performed.
- No Android emulator or physical-device bridge was available.
- Workflow #54 showed Gradle metaspace/deprecation and GitHub Actions Node 20 deprecation warnings; these remain tracked.
- This chat does not provide a persistent 20-hour coding runner or durable autonomous software agent. GitHub Actions keep executing committed jobs, but they do not independently choose and implement new engineering tasks after this session ends.

## Next actions

1. Complete Workflow #61 and validate its APK artifact, signature, package identity, ABI and hashes.
2. Verify the channel-ID baseline fix in CI and validate the resulting APK artifact.
3. Continue evidence-based fixes; update this ledger each cycle and count only distinct meaningful commits with passing tests and verified APKs.


## Active cycle — equal-timestamp YouTube snapshot protection

- Finding: both the full-history index builder and incremental index updater could replace the previous distinct snapshot with a second observation at the exact same timestamp as the latest observation. This creates a zero-duration pair, suppresses a valid channel peer velocity, and can understate or erase the channel baseline.
- Planned fix: only accept a previous snapshot whose timestamp is strictly earlier than the latest snapshot; add a regression with three peers and duplicate same-time observations, asserting the median baseline remains 200 views/day.
- Initial implementation commit: `6a2efae3ff92d365314580942204fccf9b1d33b1`. The first CI run #67 exposed an incorrect test expectation; the test was corrected in `47b85d6fe12583e75e4699d50db689f017b3f039`. Workflow #68 is pending final build validation.
- Active engineering time remains unmeasured; no duration is claimed.


## Next engineering cycle — deduplicate adaptive research queries

- Finding: `planResearchRound` excluded queries already asked in prior rounds but did not deduplicate equivalent suggestions within the same candidate batch. Duplicate model suggestions could consume multiple search slots and reduce research diversity.
- Fix: normalize and track selected queries during round planning; preserve the highest-priority form and allow the next distinct query to use the slot.
- Regression: case/whitespace-equivalent query suggestions collapse to one, while a distinct query from another purpose remains eligible.
- Validation: pending Workflow #69.
