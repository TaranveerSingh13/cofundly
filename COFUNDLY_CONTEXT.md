# Cofundly — Technical & Project Context
*Reference this at the start of any coding/building session. Last updated: June 2026.*
*For outreach, events, interview scripts → see COFUNDLY_OUTREACH.md*

---

## WHO WE ARE

- **Founder:** Naman (namanpreet005@gmail.com)
- **Nationality:** Indian national, living in Dubai, UAE
- **GitHub:** TaranveerSingh13
- **Stage:** Phase 0 — validating demand. No backend yet.
- **Live site:** https://cofundly.com

---

## THE IDEA

**Cofundly** — a two-sided matchmaking directory for the UAE:
- 🚀 Founders / business owners seek investment or a partner
- 💰 Investors / partners offer capital, skills, or both
- Both sides browse, filter, and connect directly — no middlemen, no money handled on platform

**Legal positioning:** Pure matchmaker = standard commercial trade license only. No money handling, no investment advice, no agreements on platform. Framed as "networking" not "investment facilitation."

---

## PRODUCT DECISIONS (LOCKED)

| Decision | Choice | Reason |
|---|---|---|
| Name | **Cofundly** | Ownable, trademarkable, both .com and .ae free |
| Platform | **Web app** (not native) | Fastest to validate, no app store needed |
| Discovery | **Directory first**, matches later | Simpler MVP |
| Relationship types | **Invest or Partner** (2 only) | Fewer choices = clearer |
| Legal | **Pure matchmaker**, no money on platform | Avoids SCA/DFSA licensing |
| Market | **UAE first**, India later | Pain sharper in UAE, founder is there |

---

## THE PROTOTYPE

### File location
`/Users/taranveersingh/Documents/github/business/index.html`

### What it is
Single HTML file — all CSS, HTML, JavaScript in one file. No build step, no framework. Just open it or push it.

### What it contains
- Landing page (hero, how it works, trust signals, waitlist form)
- Role selection (Invest/Partner vs Seeking)
- Profile forms (adapts per role)
- Directory (browse + filter by industry, type, location)
- Profile detail modal
- Chat mock with safety reminder
- Legal disclaimer baked into footer

### Seeded data
- 8 fake founder profiles (F&B, retail, tech, beauty, logistics, education, healthcare, e-commerce)
- 6 fake investor profiles (various communities — Indian, Arab, British, African, Korean)

### Current wording on site
- Header badge: `"UAE · Launching soon"`
- Waitlist heading: `"Be the first to know when we launch"`
- Waitlist subtext: `"Cofundly is launching soon in the UAE. Join the waitlist and we'll notify you the moment it's live."`
- Profile page: `"Preview how Cofundly works — join the waitlist below to be notified when we go live."`
- Post-profile toast: `"Looks great! Cofundly is launching soon — here's a preview of who's out there →"`
- Legal disclaimer: `"Cofundly is a networking and introduction platform only. We do not handle money, hold funds, provide investment advice, or facilitate agreements."`
- Chat safety: `"Cofundly only introduces you."`

### Why "launching soon" not "early access"
"Early access" implies they can register and use it now — misleading. "Launching soon / join the waitlist" is honest. Critical for a trust-based product.

---

## HOSTING

| Item | Detail |
|---|---|
| **Platform** | GitHub Pages (free, permanent, HTTPS) |
| **Repository** | github.com/TaranveerSingh13/cofundly |
| **Branch** | main |
| **Live URL** | https://cofundly.com |
| **Backup URL** | https://taranveersingh13.github.io/cofundly/ |
| **How to deploy** | Edit index.html → `git add index.html` → `git commit` → `git push` → live in ~1 min |

---

## DOMAIN

| Item | Detail |
|---|---|
| **Domain** | cofundly.com |
| **Registrar** | Spaceship.com |
| **Purchased** | June 3, 2026 |
| **Expires** | June 3, 2027 — ⚠️ SET RENEWAL REMINDER |
| **WHOIS privacy** | ON |
| **cofundly.ae** | Still available — buy via Tasjeel.ae (~AED 129+VAT/yr) when licensed |

### DNS records in Spaceship
- 4 × A records → GitHub Pages IPs: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- 1 × CNAME: `www` → `taranveersingh13.github.io`
- CNAME file in repo root: `cofundly.com`

---

## WAITLIST / EMAIL CAPTURE

| Item | Detail |
|---|---|
| **Service** | Formspree |
| **Form ID** | xykaygyq |
| **Endpoint** | https://formspree.io/f/xykaygyq |
| **Email field name** | `email` |
| **Where signups go** | namanpreet005@gmail.com |
| **Status** | Live and confirmed working |
| **Code location** | `const FORMSPREE_ID = "xykaygyq";` in index.html |

---

## ANALYTICS

| Item | Detail |
|---|---|
| **Service** | Google Analytics 4 |
| **Measurement ID** | G-MVEPTRJH3E |
| **Status** | Live and tracking |
| **Where to check** | analytics.google.com → Cofundly → Reports → Realtime |
| **Page behavior data** | Takes 24–48 hours to appear |
| **What to watch** | Visitors from Dubai, time on page (2+ min = interested), source (FB/LinkedIn/direct) |

---

## GITHUB CLI

| Item | Detail |
|---|---|
| **Installed** | Yes (Homebrew) |
| **Authenticated as** | TaranveerSingh13 (keyring, HTTPS) |
| **Scopes** | admin:public_key, gist, read:org, repo |

---

## GIT COMMIT HISTORY

| Hash | What changed |
|---|---|
| `68802df` | Cofundly prototype — first deploy |
| `051fdba` | Wire up Formspree waitlist (ID: xykaygyq) |
| `ac7581c` | Replace 'prototype' with 'launching soon' wording |
| `32d0c0b` | Add custom domain cofundly.com (CNAME file) |
| `8b6e602` | Wording fix (reverted — changed too many things) |
| `f4ac529` | Revert wording changes — restore previous version |
| `497774d` | Fix waitlist wording — honest launch messaging |
| `be45748` | Add Google Analytics G-MVEPTRJH3E |

---

## IMPORTANT ACCOUNTS

| Service | Login | Details |
|---|---|---|
| GitHub | TaranveerSingh13 | Hosts the site |
| Formspree | namanpreet005@gmail.com | Form ID: xykaygyq |
| Google Analytics | namanpreet005@gmail.com | ID: G-MVEPTRJH3E |
| Spaceship | — | cofundly.com — expires June 3, 2027 |

---

## WHAT'S NOT BUILT YET (Phase 1 — after validation)

When demand is proven, build:
- **Backend + database** → Supabase or Firebase (recommended)
- **Real authentication** → email + Google login
- **Saved profiles** → real data, not demo
- **File storage** → for Emirates ID / trade licence uploads
- **Real messaging** → not the mock chat we have now
- **Manual verification flow** → Naman manually reviews IDs at start
- **UAE trade license** → free zone: IFZA, Meydan, or SHAMS (~AED 5,750–12,500/year)
- **Bank account + payment gateway** → Telr or PayTabs for UAE

---

## PHASE ROADMAP

### Phase 0 (NOW) — Validate demand (~$0)
Prove 30–50+ people want this before building anything real.
→ See COFUNDLY_OUTREACH.md for the full plan

### Phase 1 — Build real product
Real backend, real accounts, real data. Get trade license.

### Phase 2 — Monetise
Automated KYC, subscriptions, verified badges, service provider partnerships, native app.

### Phase 3 — Scale
- Trademark "Cofundly" in UAE (~AED 750–1,500)
- Buy cofundly.ae (Tasjeel.ae, ~AED 129+VAT flat/year)
- Expand beyond UAE
- India corridor play

---

## KEY DECISIONS EXPLAINED

### Why web app not native app
No app store approval, no license needed to distribute, instant updates, just share a link. Build native in Phase 2 after validation.

### Why no patent
"App that matches business partners" = a business idea, not a novel technical invention. Patent offices reject these. Even if granted, can't afford to enforce it. Real protection = being first to build trust with real users. Trademark the NAME after validation.

### Why no trade license yet
Building and testing the prototype is fine without a license. License needed when charging money or formally operating as a UAE business. Validation is free.

### Why pure matchmaker model (no money on platform)
The moment you handle money or give investment advice → SCA/DFSA financial license required (expensive, complex). Staying as a pure introducer = standard commercial license only.

### Why Cofundly not BizPartner/PartnerUp
BizPartner and PartnerUp — .com domains both taken, generic words can't be trademarked, can never fully own them. Cofundly — both .com and .ae were free, trademarkable, fully ownable. SEO comes from the tagline: *"Find a business partner or investor in the UAE"* — Google reads content not brand names.
