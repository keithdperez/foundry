---
title: Foundry technical research
date: 2026-12-02
status: draft
---

# Foundry: technical research (v0.1)

**Verification note:** live page fetching was unavailable in this run (web_extract backend is search-only). Everything below is from prior knowledge, with source URLs to confirm. Items marked ⚠ are the ones to check before shipping, especially anything commercial or licensing related.

## Recommendation up front

- **Storage:** markdown files on disk (YAML frontmatter, one file per entry) are the source of truth. Add a rebuildable GRDB/SQLite index only when search or lists get slow (not needed for v0.1).
- **Bible text:** bundle the public-domain **BSB** (modern English, public domain since 2023) plus **KJV/WEB** locally as SQLite. Defer ESV/CSB until monetization.
- **Original language:** bundle STEPBible-Data (CC BY 4.0) and OpenScriptures Hebrew Bible. Skip the Blue Letter Bible API.
- **App Store:** StoreKit 2 subscription later. Nothing in v0.1 blocks an individual developer.

## 1. Storage for journal entries

| Option | Obsidian-portable | Fit for v0.1 | Main drawback |
|---|---|---|---|
| Markdown files on disk | Native: the files are the vault | Best | You write your own indexing and file watching |
| SwiftData (iOS 17+) | Needs an export step; the store is opaque | Poor | Lock-in; CloudKit sync forbids unique constraints and requires optionals/defaults; schema migrations are young |
| Core Data | Same as SwiftData | Poor | Same lock-in, more boilerplate |
| GRDB (SQLite) | Needs an export step | Good as an index | Two sources of truth if it is primary |

Why markdown wins here: the stated requirement is local-first plus Obsidian export. If the files are the store, export is zero-cost, there is no sync-drift bug class, and the user can edit entries in Obsidian and see them in Foundry. Cost: you handle file coordination (`NSFileCoordinator`), external edits (poll or `DispatchSource`/`NSFilePresenter`), and search (in-memory scan is fine up to a few thousand entries).

Suggested shape:
- One file per entry: `YYYY-MM-DD-slug.md`, frontmatter with `id` (UUID), `created`, `updated`, `passages: ["John 3:16-18"]`, `tags`, `translation`. A stable `id` in frontmatter survives renames and Obsidian moves.
- Passage links as plain wikilinks or `[[John 3.16]]` so Obsidian graph/backlinks work.
- Store in the app’s Documents directory with `UIFileSharingEnabled` + `LSSupportsOpeningDocumentsInPlace`, so the folder is visible in Files and can be pointed at by Obsidian iOS. Later: a user-chosen folder via security-scoped bookmark, or iCloud Drive container.
- Phase 2: GRDB + FTS5 as a derived index keyed on `id`, rebuilt from files at launch if stale. Never the source of truth.

Links:
- GRDB: https://github.com/groue/GRDB.swift (MIT)
- SwiftData CloudKit limits: https://developer.apple.com/documentation/swiftdata
- Document-based/in-place files: https://developer.apple.com/documentation/uikit/view_controllers/providing_access_to_directories
- Obsidian file format: https://help.obsidian.md/Files+and+folders/Accepted+file+formats

## 2. Bible text: licensing and APIs

### Public domain / freely licensed (safe for commercial use)

| Text | Status | Source |
|---|---|---|
| **BSB** Berean Standard Bible | Dedicated to public domain 30 Apr 2023; includes interlinear-ish tables | https://berean.bible/ · downloads https://bereanbible.com/ · https://openbible.com/ |
| **WEB** World English Bible | Public domain. The name “World English Bible” is a trademark: don’t label modified text as WEB | https://ebible.org/web/ · https://worldenglish.bible/ |
| **KJV** | Public domain in the US. ⚠ In the UK it is under Crown letters patent (Cambridge University Press holds rights); matters if you distribute to the UK storefront | https://ebible.org/kjv/ |
| **ASV** 1901 | Public domain | https://ebible.org/asv/ |
| YLT, Darby, etc. | Public domain | https://ebible.org/ |

Bulk data (best for local-first; bundle as SQLite):
- eBible USFM/USX/plain downloads: https://ebible.org/Scriptures/
- Scrollmapper multi-translation SQL/CSV/JSON: https://github.com/scrollmapper/bible_databases (check each translation’s license; many are PD)
- BSB tables (verse text + Strong’s/morph per word): https://bereanbible.com/ (spreadsheet linked from the downloads page)

Free APIs for PD text (fine for prototyping, don’t depend on them in production):
- bible-api.com: `GET https://bible-api.com/john+3:16?translation=kjv` (no key, WEB default, rate limited ~15 req/30s) https://bible-api.com/
- getBible v2: `https://api.getbible.net/v2/kjv/43/3.json` https://getbible.net/docs
- Bolls: `https://bolls.life/get-text/KJV/43/3/` https://bolls.life/api/ (⚠ translations beyond PD may be unlicensed; avoid those)

### Licensed (commercial use needs permission or a paid plan)

- **ESV (Crossway).** API: `GET https://api.esv.org/v3/passage/text/?q=John+3:16` with header `Authorization: Token <key>`; also `/passage/html/`, `/passage/search/`, `/passage/audio/`. Docs: https://api.esv.org/docs/ · Terms: https://api.esv.org/ and https://www.crossway.org/permissions/esv/. Known terms (⚠ confirm): free for non-commercial; rate limits about 5,000 requests/day, 1,000/hour, 60/min; caching and display capped around 500 verses or half a book, whichever is less; no more than a limited share of a work; required copyright notice. **Commercial apps, including paid subscriptions, need a separate written agreement with Crossway.** Plan on a licensing request when monetizing, not before.
- **CSB (Holman/Lifeway/B&H).** No open API of its own. Available through API.Bible under license; Lifeway handles permissions: https://csbible.com/ and https://www.lifeway.com/en/product-family/csb-permissions (⚠ URL may differ). Treat as commercial-license-required.
- **NIV (Biblica/Zondervan/HarperCollins)**, **NLT (Tyndale)**, **NASB (Lockman)**: all require publisher agreements; free quotation allowances are small (typically 500 verses or 25% of your work) and don’t cover a Bible-reading app.
- **API.Bible (American Bible Society):** REST aggregator, `GET https://api.scripture.api.bible/v1/bibles` with `api-key` header. Includes PD texts and some licensed ones, with per-Bible terms. Free tier is non-commercial with usage caps; commercial needs a paid plan or per-publisher approval. https://scripture.api.bible/ · https://docs.api.bible/
- **Biblia (Faithlife), Bible Gateway:** Biblia API has terms limiting use; Bible Gateway has no public API. Skip.

### SDKs
There is no widely maintained official Swift SDK for any of these. Plain `URLSession` with `Codable` against REST is simpler than any wrapper. For local text, read your bundled SQLite via GRDB. Open-source Swift options on GitHub (⚠ unvetted, check maintenance): search “swift bible sword” for SWORD module readers; CrossWire SWORD modules (https://crosswire.org/sword/modules/) are a large text source but each module has its own license.

## 3. Original-language and context resources

| Resource | What | License | Programmatic access |
|---|---|---|---|
| **STEPBible-Data** (Tyndale House) | Tagged Greek NT (TAGNT), tagged Hebrew OT (TAHOT), lexicons (TBESG/TBESH, TFLSJ), morphology, cross-references | **CC BY 4.0**: commercial use OK with attribution | Plain-text/TSV downloads: https://github.com/STEPBible/STEPBible-Data · https://www.stepbible.org/ |
| **OpenScriptures Hebrew Bible (OSHB / morphhb)** | WLC text, lemma and morphology | Text public domain; morphology/lemma CC BY 4.0 ⚠ confirm | https://github.com/openscriptures/morphhb |
| **OpenScriptures Strong’s data** | Strong’s Hebrew/Greek dictionary | Strong’s 1890 is public domain; the OpenScriptures JSON/XML repackaging is CC BY-SA ⚠ (share-alike applies to the dataset, not your app code, but check) | https://github.com/openscriptures/strongs |
| **SBLGNT** | Greek NT text | CC BY 4.0 with SBL attribution ⚠ | https://sblgnt.com/ |
| **MorphGNT** | Morphology for SBLGNT | CC BY-SA 3.0 ⚠ | https://github.com/morphgnt/sblgnt |
| **BSB tables** | Word-level Strong’s/morph mapping aligned to the BSB | Public domain | https://bereanbible.com/ |
| **OpenBible.info cross-references** | ~340k verse cross-refs (from Treasury of Scripture Knowledge) | CC BY | https://www.openbible.info/labs/cross-references/ |
| **OpenBible.info geocoding** | Biblical place coordinates | CC BY | https://www.openbible.info/geo/ |
| **Blue Letter Bible** | Lexicons, interlinear, commentaries | Site content is copyrighted; ⚠ I could not confirm a public commercial API. Treat as unavailable for a commercial app and use the open data above instead | https://www.blueletterbible.org/ (link-out only, e.g. `https://www.blueletterbible.org/lexicon/g26/kjv/tr/0-1/`) |
| **Public-domain lexicons/commentaries** | Thayer, BDB, Easton, Matthew Henry, Treasury of Scripture Knowledge | Public domain (age) | CCEL https://ccel.org/ · https://github.com/openscriptures/ |

Practical take: STEPBible-Data plus BSB word tables gives Strong’s-linked interlinear for the whole Bible with commercially clean licensing and no network dependency. Link out to Blue Letter Bible rather than ingesting from it. Required attribution screen: list CC BY sources and links in Settings > About.

## 4. App Store submission as an individual developer

Account:
- Apple Developer Program, $99/year, individual enrollment: https://developer.apple.com/programs/enroll/. Seller name on the store is your personal legal name (an organization needs a D-U-N-S number and gets a company name).
- **EU Digital Services Act trader status:** if you distribute a paid app or subscription in the EU, Apple requires trader contact info (address, phone, email) that is shown publicly on the product page. Individuals can avoid exposing a home address with a business address or PO box if it is real and reachable ⚠ confirm current rules: https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements/
- **Small Business Program:** 15% commission instead of 30% under $1M/year proceeds. Apply: https://developer.apple.com/app-store/small-business-program/

Review guidelines that matter (https://developer.apple.com/app-store/review/guidelines/):
- **1.1 Objectionable content:** bars inflammatory religious commentary and “inaccurate or misleading quotations of religious texts.” Bundled standard translations and your own journal UI are fine; be careful with AI-generated commentary that could misquote scripture.
- **1.2 User-generated content:** only relevant if you add public sharing or community. v0.1 is private, so skip.
- **2.1 / 4.2:** app must be complete and not a thin wrapper; a native reading + journaling app passes minimum-functionality.
- **3.1.1 / 3.1.2 Subscriptions:** digital features and content must use In-App Purchase (StoreKit 2). Subscriptions must offer ongoing value, minimum period 7 days, clearly state price, duration, renewal and what’s included before purchase, include a working Restore Purchases, and link Terms of Use (EULA) and Privacy Policy in the paywall and metadata. Free trials/intro offers must be disclosed. Docs: https://developer.apple.com/app-store/subscriptions/ · https://developer.apple.com/storekit/
- **3.2.1(vi)/donations:** if you ever add tithing or donations, rules differ for nonprofits (Apple Pay for approved nonprofits; otherwise IAP). Not v0.1.
- **5.1 Privacy:** privacy policy URL required (even for a local-only app); App Privacy “nutrition label”; privacy manifest (`PrivacyInfo.xcprivacy`) with required-reason API declarations (e.g. file timestamp, UserDefaults APIs). Journal content is sensitive; local-first is a strong position. Account creation requires in-app account deletion (5.1.1(v)); avoiding accounts in v0.1 sidesteps this.
- **5.1.2(i), AI:** if you send journal text to a third-party AI service, you must disclose it and get explicit permission (guideline text updated Nov 2025 ⚠ confirm).
- **Content rights (5.2):** you need rights to every text you ship. Keep a license ledger (translation, license, attribution, source URL). This is the most likely rejection reason for a Bible app using unlicensed translations.
- **Age rating:** answer the updated questionnaire; a Bible app is usually 4+ or 9+ depending on mature content answers.
- **Export compliance:** set `ITSAppUsesNonExemptEncryption = NO` unless you add non-standard crypto.
- **TestFlight:** external testing requires a beta app review; internal testing doesn’t.

Checklist to ship v0.1: privacy policy URL, support URL, screenshots, age rating, license ledger and in-app attribution page, privacy manifest, review notes explaining Bible sources.

## Sequence

1. v0.1: markdown store, bundled BSB + KJV/WEB SQLite, STEPBible interlinear, no accounts, no IAP.
2. Pre-monetization: contact Crossway (ESV) and Lifeway (CSB) for commercial terms; add StoreKit 2 subscription; EU trader info.
3. Later: GRDB FTS5 index, iCloud Drive vault, optional Obsidian vault folder picker.

## Addendum (Dec 2026): preferred translations — CSB, NKJV, AMP

Keith's personal-usage versions, all commercially licensed (none public domain):

- **CSB** (Holman Bible Publishers / Lifeway): free quotation up to 500 verses with restrictions, but *app distribution* requires a written license from Holman/Lifeway. Contact through lifeway.com permissions.
- **NKJV** (Thomas Nelson / HarperCollins Christian Publishing): quotation allowed (≤500 verses, visible credit line); bundling full text in an app requires a HarperCollins license agreement.
- **AMP** (Lockman Foundation / HarperCollins): strictest of the three — quotations limited (≤500 verses, no more than half a book); full-text app inclusion needs Lockman written permission.

Practical implication for v0.1 roadmap: ship with public-domain WEB/BSB at launch, design a TranslationProvider abstraction so CSB/NKJV/AMP drop in via licensed bundles/APIs once agreements are signed. License negotiations belong in the pre-launch checklist, not the v0.1 build. Keep a license-ledger doc recording which translation came from whom and under what terms — App Store review and publisher audits both care.
