# Foundry monetization research (2026-12-02)

Question: how do faith/devotional apps price, and can a solo dev run freemium + subscription on a journaling-first Bible study app?

## 1. Competitor pricing (US, iOS, Nov 2026)

| App | Monthly | Annual | Trial | Free tier |
|---|---|---|---|---|
| Hallow | $9.99 | $69.99 (Friends & Family $119.99, up to 6) | Free trial on all individual plans (length not stated on help page) | Hundreds of prayers, Rosary, Bible in a Year; paid unlocks more prayers, challenges, music, Music Radio |
| Dwell (audio Bible) | $9.99 | $59.99 (Duo $89.99, Family $109.99); lifetime listed ~$399.99 on Play | 7 days | Mostly trial-gated |
| Glorify | $6.99–$9.99 (both listed) | $41.99–$69.99 (both listed) | Intro offers; length unconfirmed | Free download; much sits behind Glorify Plus |
| Pray.com | Annual-first (monthly only via a Verizon deal) | Not confirmed from a primary source | ~3 days | Radio, daily verse, podcasts, community, Bible text; premium = sleep stories, prayer plans, music |
| Abide | $9.99 | $39.99 (30-day refund) | Free trial | 1 short daily meditation, few sleep stories |
| Logos | Plus $4.99, Premium $9.99, Pro ~$12.50 | Plus $49.99, Premium $99.99 | 14 days (Explore) | Free account, 40+ books, notes, limited free AI uses |
| Adjacent: Day One (journaling) | none | Silver $49.99, Gold $74.99 (AI) | Free trial | Unlimited entries, unlimited journals, prompts, templates, E2E sync from 1 device; 1 photo/entry |

Takeaways:
- Annual sits at $40–$70, monthly at ~$10. Annual is about 6–7 months of the monthly price.
- Trials run 3–14 days. 7 days is the most common.
- Content-heavy apps (Hallow, Dwell, Abide, Pray) charge for content volume. Day One shows that a journaling tool can keep unlimited entries free and charge for media, sync and AI.
- Caveat: the Glorify (devotional) price comes from a third-party review of the App Store listing. glorify.com/pricing is an unrelated design tool, so ignore it.

## 2. Conversion benchmarks

Faith-specific, audited data is essentially absent. What exists:
- A startup blog claims faith apps convert 5–10% of free users versus 3–5% for meditation apps. It cites no primary data, so treat it as anecdotal.
- RevenueCat 2026 (all apps): median download-to-trial is 6.9% for Health & Fitness, with a top-quartile above 23%. Median trial-to-paid is 37.7% for Health & Fitness and 34.2% for North America. Median D35 download-to-paid is 2.9% for Health & Fitness.
- Trial length: trials of 5–9 days have a median trial-to-paid of 37.4%, versus 25.5% for trials of 4 days or less and 42.5% for 17–32 days.
- Planning assumption (my inference, not sourced): 1–3% of installs reach paid. A faith app with a daily habit might reach the top of that range.

## 3. Is freemium + subscription viable for a solo dev?

Yes, with conditions.
- Pro: RevenueCat gives a solo dev subscriptions, paywall experiments and benchmarks without backend work. The faith audience is habit-driven. Pew data cited in the blog says 52% of highly religious Americans use apps to read scripture.
- Con: the big players spend on content (audio, celebrity narrators) and marketing (Hallow raised $105M). A solo dev can't match content volume. Free Bible apps (YouVersion, Lectio 365, Our Daily Bread) set a "free" expectation for scripture and devotionals.
- Foundry's edge is not content volume. It is user-owned journaling: the user's own data, which creates retention and switching cost. Monetize that, not a content library.
- Risk: charging for the journal itself conflicts with the "user-owned" pitch. Day One shows the viable shape: core journaling stays free and unlimited, and you charge for convenience and power.

## 4. Plausible free/paid line for Foundry

Free forever (builds trust and habit):
- Scripture reading and basic Bible study
- Unlimited journal entries, local-first, export (Markdown/PDF/JSON). Never hold users' words hostage.
- A daily reflective prompt, plus a basic set of prompt packs
- Basic reminders

Paid, "Foundry Plus" (suggest ~$4.99/mo or ~$39.99/yr, below Hallow/Dwell, near Abide/Day One):
- Multi-device sync with E2E encryption (Day One's pattern; the recurring cost is infra)
- Full library of guided reflection series and prompt packs (Lectio, Ignatian, etc.), topic and passage studies
- Media in entries (photos, audio, handwriting), widgets and themes
- Search across all entries, tagging, "year in review" and "on this day" resurfacing
- Optional higher tier later for on-device or AI-assisted reflection (Day One Gold is $74.99 and Logos gates AI by usage)

Tactics:
- Use a 7-day trial, with the paywall after the first completed entry or series, not at install.
- Offer annual by default, plus lifetime ($79–$149) once there's a base. Dwell and others offer lifetime.
- Add a gift or "pay it forward" option and a scholarship-style discount. Abide and Glorify do both, and it suits a faith audience.
- Ship the paywall late. Monetization is deferred, so build entitlements (free/plus flags) into the data model now.

Open questions for Keith: sync as paid (cost-justified) versus free; whether any AI feature fits the faith audience's expectations; and a one-time purchase versus subscription for solo-dev simplicity.

## Sources
- https://help.hallow.com/en/articles/2880438-how-much-does-the-subscription-cost
- https://play.google.com/store/apps/details?hl=en&id=app.hallow.android
- https://apps.apple.com/us/app/dwell-audio-bible/id1343917374
- https://versedawn.com/bible-app-subscription-prices.html
- https://help.pray.com/hc/en-us/articles/4415869111057-How-does-the-Pray-com-free-trial-work
- https://help.pray.com/hc/en-us/articles/4416621897105-Is-Pray-com-free
- https://www.quietamen.com/prayer/guides/glorify-app-review
- https://bibleinyear.com/blog/best-daily-devotional-apps
- https://christianmeditation.com/best-christian-prayer-apps/
- https://help.abide.com/hc/en-us/articles/23119147863955-How-Much-Does-Abide-Cost
- https://help.abide.com/hc/en-us/articles/44408536044435-Abide-Free-vs-Premium-Overview
- https://apps.apple.com/us/app/logos-bible/id336400266
- https://app.logos.com/pricing?sso=false
- https://www.logos.com/logos-explore-pricing
- https://dayoneapp.com/guides/premium-subscription/day-one-pricing-features-guide/
- https://www.revenuecat.com/state-of-subscription-apps
- https://www.startupheist.com/the-prayscreen-playbook-90-days-to-50k-mrr-on-organic-tiktok/
