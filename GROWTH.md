# stash. growth log

Goal: 100+ genuine organic Google impressions per day, then 1,000+, turning visitors into real daily users.
Site: https://stashmoney.vercel.app (free Vercel subdomain, switched 3 Dec 2026; old stash-sigma-bice.vercel.app redirects here)
Budget: zero. No ads, no bots, no fake engagement.

Every growth session: read this file, review the numbers, do the highest-impact tasks, update this file.

---

## 1. Baseline (real data only)

Source: PostHog (project 779947) and Vercel Web Analytics. Google Search Console is NOT set up yet, so Google impressions are unknown (almost certainly 0, the site is not indexed).

| Date (IST) | Website visitors | Page views | Finished setup | Top referrers | Countries |
|---|---|---|---|---|---|
| 1 Dec 2026 | 26 | 41 | 6 | Instagram, X (t.co), Reddit app, direct | IN, US, CA, IL |
| 2 Dec 2026 | 6 | 7 | 1 | Instagram, direct | IN, US, AU, ES, BR |

All time to 3 Dec: 30 visitors, 48 page views, 7 setups, 3 home-screen installs, 0 logged spends.
Social: launch reel had about 1,300 Instagram impressions and 21 likes (Instagram numbers, not website visits).

Key problems found:
- 0 logged spends: people finish setup but never log. Activation is the weakest step.
- All traffic so far is social. No search traffic yet.
- About half of visits come from Instagram's in-app browser (banner added to push "open in browser").

## 2. What tracks what (never mix these up)

| Metric | Tool | Status |
|---|---|---|
| Google impressions, clicks, CTR, keyword positions | Google Search Console | Needs Hardik: add property, send me the HTML tag |
| Bing impressions | Bing Webmaster Tools | Needs Hardik: import from GSC |
| Website visitors, referrers, pages | Vercel Analytics + PostHog | Live |
| Sign-ups (= Finished setup), installs, logged spends, tool use | PostHog events | Live. New events: "Used safe-to-spend calculator", "No-spend day tapped", "Shared no-spend progress", "Used calculator" |
| Social impressions | Instagram, X, Reddit native insights | Hardik reads them; log weekly below |
| Backlinks | GSC Links report (free) | After GSC is set up |

Conversion rate = Finished setup / unique visitors. Current: 7 / 30 = 23%.

## 3. Competitor research (3 Dec 2026)

- The "safe to spend" idea is crowded on the iOS App Store: Safe To Spend, SafeSpend, DayWallet, Lång, Spend.Control, SpotFunds, DASPR, Spendah, Weekly, Pluto, Milo and others. Most are iPhone-only, many have paid tiers or trials.
- YNAB: $14.99/month or $109/year, 34-day trial, no free plan (as of 2026). People actively search "free YNAB alternative".
- 50/30/20 calculators for India are saturated (Groww-style calculator sites, banks, insurers). Low chance to rank. Skipped.
- Most budgeting calculators divide by 30 days. stash. counts real days to payday. That's a real, explainable difference.

**stash. positioning (use everywhere):** free, works in any browser on Android and iPhone, no download, no sign-up, no bank login, data stays on your phone, one daily number.

## 4. Top 5 growth opportunities

| # | Opportunity | Why | Status |
|---|---|---|---|
| 1 | Free tools that rank and get shared (calculators, no-spend tracker) | Tools earn links and searches; competitors are apps, not web tools | 3 tools live |
| 2 | Story-driven Reels (Sundays with Nani) and follow-up series | Social is the only channel working today; stories travel worldwide | Parts 1 to 3 made |
| 3 | Reddit and community answers to real "broke before payday" questions | High-intent people, gives backlinks and AI-search mentions | Drafts below |
| 4 | Free directories and launch sites (Product Hunt, AlternativeTo, Peerlist...) | Fast, free backlinks that help Google trust a new site | Copy below |
| 5 | Product loop: no-spend streaks and shareable progress inside the app | Gives users a reason to come back and share, fixes 0 logged spends | Next build |

## 5. SEO work done

2 Dec 2026
- Home: title, meta description, canonical, OG and Twitter cards, og.png, JSON-LD (WebApplication, FAQPage), proper H1, crawlable "how it works" and FAQ section, noscript fallback.
- New: /daily-spending-calculator (India), /run-out-of-money-before-payday (guide).
- robots.txt, sitemap.xml, 404 page, cleanUrls, IndexNow key file.

3 Dec 2026
- New: /safe-to-spend-calculator (global: any currency, weekly, biweekly, twice-monthly, monthly pay, real days to payday).
- New: /ynab-alternative (honest comparison, Article + FAQ schema).
- New: /no-spend-challenge (interactive 30-day tracker, streaks, savings estimate, share button, saved in browser).
- New: /llms.txt for AI search engines (ChatGPT, Perplexity, Claude).
- Internal links: all pages link to all tools in the footer; home links to the tools.
- Sitemap updated to 6 URLs.

Keyword map (one main target per page):

| Page | Main keyword | Supporting |
|---|---|---|
| / | daily spending limit app | how much can I spend per day, safe to spend app free |
| /safe-to-spend-calculator | safe to spend calculator | how much can I spend per day until payday, biweekly budget calculator, paycheck to paycheck calculator |
| /daily-spending-calculator | daily spending limit calculator india | how much can I spend per day salary india |
| /no-spend-challenge | no spend challenge tracker | 30 day no spend challenge, no spend days |
| /ynab-alternative | free ynab alternative | ynab alternative no bank, budget app without bank account |
| /run-out-of-money-before-payday | run out of money before payday | salary finishes before month end |

## 6. 30-day plan

Effort: S = under 30 min, M = 1 to 2 hours, L = half a day. "Who": C = Claude can do it alone, H = Hardik must do it, C+H = Claude drafts, Hardik approves or posts.

### Week 1: get indexed and get links (days 1 to 7)

| Day | Action | Why | Expected impact | Time | Diff. | Who | Measure |
|---|---|---|---|---|---|---|---|
| 1 | Add Google Search Console, send HTML tag, submit sitemap, request indexing for 6 pages | Nothing ranks until Google indexes it | Pages indexed in 3 to 10 days | S | Easy | H then C | GSC Pages report |
| 1 | Bing Webmaster Tools (import from GSC) and open the IndexNow link | Bing also feeds ChatGPT search and DuckDuckGo | Indexed in Bing in days | S | Easy | H | Bing report |
| 1 | Post Sundays with Nani part 1 (US evening, 6 to 9 pm ET) | Social is the only working channel | 500 to 3,000 views if it lands | S | Easy | H | IG insights, IG referrer visits |
| 2 | Post part 2 + pinned comment with link | Story pulls people to the app | Visits from l.instagram.com | S | Easy | H | PostHog referrer |
| 2 | Submit to AlternativeTo (alternative to YNAB, Goodbudget, PocketGuard) | Ranks for "X alternative" searches, backlink | Steady trickle of visits | S | Easy | H (copy below) | Referrer alternativeto.net |
| 3 | Post part 3 | Completes the story, strongest CTA | Setups spike | S | Easy | H | Finished setup events |
| 3 | Peerlist + Uneed + Microlaunch listings | Free backlinks, maker audiences | 10 to 50 visits each | M | Easy | H (copy below) | Referrers |
| 4 | Reddit: answer 3 real threads in r/povertyfinance, r/personalfinanceindia, r/Frugal with genuinely useful answers; link only where allowed | High-intent readers, AI search picks Reddit up | 5 to 50 visits per good answer | M | Medium | C+H | Referrer reddit.com |
| 5 | r/InternetIsBeautiful post of the no-spend tracker (no sign-up web tool, fits the sub) | This sub loves free no-login tools | Can be thousands of visits if it hits | S | Medium | C+H | Referrer, "No-spend day tapped" |
| 6 | Build in app: spend vs no-spend graph, unspent money into savings, zero-day stars and streak | Fixes 0 logged spends, gives a reason to return | More returning users | L | Medium | C | Logged spend, Returned events |
| 7 | Review numbers, update this file | Keep what works | | S | Easy | C | |

### Week 2: launch moments (days 8 to 14)

| Day | Action | Why | Expected impact | Time | Diff. | Who | Measure |
|---|---|---|---|---|---|---|---|
| 8 | Custom domain (about 100 to 800 INR/year), switch canonicals and sitemap, 301 redirect old URL | Backlinks should point at the address you keep | Better trust long term | M | Easy | H buys, C switches | GSC |
| 9 | Show HN: "Show HN: A daily spending number that counts real days to payday" | Technical crowd likes simple, private, no-login tools | 0 to 2,000 visits, high variance | S | Medium | C+H | Referrer news.ycombinator.com |
| 10 | Indie Hackers product page + build story post | Backlink + founder audience | 20 to 100 visits | M | Easy | C+H | Referrer |
| 11 | dev.to article: how stash works offline with no backend (PWA + localStorage) | Dev backlink, ranks for PWA terms | Slow, compounding | M | Easy | C+H | Referrer dev.to |
| 12 | Product Hunt launch (Tuesday or Wednesday, 12:01 am PT) | Big one-day spike + strong backlink | 100 to 1,000 visits on the day | L | Medium | H with C copy | Referrer producthunt.com |
| 13 | Reel: "the 30-day rule is lying to you" (real days vs 30 days) | Short, shareable, explains the edge | Views + visits | M | Easy | C makes, H posts | IG insights |
| 14 | Review + update file | | | S | Easy | C | |

### Weeks 3 and 4: content that compounds (days 15 to 30)

| When | Action | Why | Who | Measure |
|---|---|---|---|---|
| Every 3 days | One new useful page: "biweekly budget calculator", "how much should I spend on food per day", "first salary budget plan", "payday routine checklist", "what to do when you're broke before payday" | Each page is a new way to be found | C | GSC impressions per page |
| Daily, 20 min | Answer 1 to 2 real questions on Reddit or Quora with no link unless it truly helps | Trust + mentions in AI search | H (C drafts on request) | Referrers |
| 2 per week | Reels: second story series (e.g. "Leo's side of the story") and quick tips from the tools | Social keeps feeding the funnel | C makes, H posts | IG insights, visits |
| Weekly | LinkedIn post from Hardik about building and real numbers | Network of first-salary people | H (C drafts) | LinkedIn views, referrer |
| Day 21 | Check GSC queries; rewrite titles of pages with impressions but CTR under 2% | Cheap win once data exists | C | CTR |
| Day 30 | Full review: what worked, what to double down on | | C | All |

Realistic expectations: Google takes 2 to 6 weeks to show a new site, and 2 to 3 months to rank. 100 daily Google impressions by day 30 is possible but not guaranteed; social and community traffic will arrive first.

## 7. Ready-to-post content (needs Hardik's approval before posting)

### Reddit comment template (r/povertyfinance, r/Frugal, r/personalfinanceindia)
Use only on threads where someone asks how to stop running out before payday. Change the numbers to theirs.

> What helped me most was ignoring my bank balance and working out one number instead: (paycheck minus bills due before next payday minus whatever I want to save) divided by the actual days until payday. Not 30, the real count. If you get 1,800 every two weeks, have 900 in bills and save 150, that's 750 over 14 days, so about 53 a day.
>
> Then the rule is just: if I go over today, tomorrow's number shrinks a bit. If I spend nothing, it grows. One big day doesn't wreck the month, it just spreads out.
>
> I ended up building a free calculator for this because I kept doing it on my phone's notes app: stashmoney.vercel.app/safe-to-spend-calculator (no sign-up, nothing saved on a server). But honestly a notes app works too.

### r/InternetIsBeautiful post
Title: `A free 30-day no-spend challenge tracker. Tap a day, get a star, see what you saved. No sign-up, saves in your browser.`
Link: https://stashmoney.vercel.app/no-spend-challenge

### r/SideProject / Indie Hackers post
Title: `I built a budgeting app with no sign-up, no bank login and one number. 7 people used it in week one. Here's what I learned.`

> I kept running out of money before payday, and every budgeting app wanted me to categorize everything or connect my bank. So I built stash.: you enter pay, payday, bills and savings once, and it shows how much you can spend today.
>
> A few decisions I made on purpose:
> - It counts the real days until payday. A lot of calculators divide by 30, which is wrong for most people mid-month and very wrong on biweekly pay.
> - Savings come out first and only count once you actually move them.
> - If your income comes in short, it says that's an income gap, not you failing at budgeting.
> - Everything stays in your browser. No account.
>
> Week one: 30 visitors, 7 finished setup, 0 logged a spend. That last number is the real lesson. Setup works, the daily habit doesn't yet. Next I'm adding no-spend streaks and a simple spent vs not-spent chart.
>
> It's free: stashmoney.vercel.app. I'd love brutal feedback on why you'd stop using it.

### Show HN
Title: `Show HN: Stash – a daily spending number that counts real days to payday`

> stash. is a single-file PWA (vanilla JS, localStorage, service worker). You enter take-home pay, payday, bills and savings; it shows a daily safe-to-spend number and recalculates as you log spends. No backend, no account, no bank connection.
>
> The one idea I care about: divide by the real number of days until your next payday, not 30, and take savings out first. Overspending lowers the remaining days slightly instead of "breaking" a monthly budget.
>
> Free tools without the app: /safe-to-spend-calculator and /no-spend-challenge. Feedback on the maths or edge cases (irregular pay, mid-cycle setup) very welcome.

### X thread
1. `most budget apps lie to you by dividing your money by 30. you don't get paid every 30 days. here's the 1-line formula I use instead 🧵`
2. `(paycheck − bills due before payday − savings − already spent) ÷ actual days until payday. that's what's safe to spend today.`
3. `example: 1,800 every 2 weeks, 900 bills, 150 saved = 750. divide by 14 days, not 30. that's 53/day, not 25/day. huge difference.`
4. `the magic part: overspend today and tomorrow's number shrinks a little. spend nothing and it grows. one expensive night doesn't ruin the month.`
5. `I made a free calculator for it, no sign-up: stashmoney.vercel.app/safe-to-spend-calculator`

### LinkedIn post (Hardik)
> My first salary felt huge on day one and vanished by the 20th. Not because I was reckless, but because my bank balance included rent, bills and savings that were never really mine to spend.
>
> So I built stash., a free app that shows one number: what you can safely spend today until payday. No sign-up, no bank login, your data stays on your phone.
>
> Week one: 30 people tried it, 7 set it up. The honest lesson: setting a budget is easy, the daily habit is hard. That's what I'm building next.
>
> If you're in your first job, try it and tell me what's confusing: stashmoney.vercel.app

### Directory copy (AlternativeTo, Peerlist, Uneed, Microlaunch, SaaSHub, Product Hunt)
- Name: stash.
- Tagline (60 chars): `One daily number: what you can safely spend until payday`
- Short description: `stash. is a free daily budget app. Enter your pay, payday, bills and savings once and get one number: how much you can spend today. No sign-up, no bank login, data stays on your phone. Works in any browser on iPhone and Android.`
- Categories: Personal finance, Budgeting, Productivity
- Alternative to: YNAB, Goodbudget, PocketGuard, Spendee, Money Manager
- Tags: free, no sign-up, privacy, PWA, budgeting, daily budget

### Outreach message (for newsletter writers or bloggers who list free money tools)
> Hi NAME, I read your post on LINK and liked the point about POINT. I built a small free tool that might fit a future list: a safe-to-spend calculator that counts the real days until payday instead of 30 (stashmoney.vercel.app/safe-to-spend-calculator). No sign-up or tracking of amounts. No worries at all if it's not a fit. Hardik

## 8. Experiments log

| Date | Experiment | Result | Keep? |
|---|---|---|---|
| 1 Dec | Launch reel on Instagram | ~1,300 IG impressions, 26 visitors that day, 6 setups | Yes, social works |
| 1 Dec | X launch video + Reddit post | Some t.co and Reddit visits | Small |
| 2 Dec | In-app browser banner | Too early to tell | Watch "Copied link from in-app browser" |
| 3 Dec | Sundays with Nani story reels (3 parts) | Pending | |
| 3 Dec | 3 new SEO tool pages + llms.txt | Pending indexing | |

## 9. Pending (needs Hardik)

- [ ] Google Search Console HTML tag (biggest blocker for measuring Google)
- [ ] Bing Webmaster Tools import
- [ ] Open IndexNow link once: https://api.indexnow.org/indexnow?url=https://stashmoney.vercel.app/safe-to-spend-calculator&key=ea711395de278d03cfae30643cc36554
- [x] Free domain: moved to stashmoney.vercel.app (3 Dec). Old address redirects. Make the redirect 308 in Vercel
- [ ] Approve and post the drafts above

## 10. Future opportunities

- Second story series and a "Leo explains the number" tip series.
- More calculators: biweekly budget, food budget per day, first salary plan, emergency fund timeline.
- Shareable streak cards from the app (image a user can post).
- Hindi versions of the India pages if Indian search picks up.
- Referral: "send your friend their daily number" link that opens the calculator pre-filled.
