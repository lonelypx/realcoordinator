# realcoordinator.com — Full Design Concept Document

> **Design Philosophy: "Trust-First, Action-Forward"**
> Every visual and interaction decision flows from two principles: make users *feel safe*, and make the next step *frictionless*.

**Version:** 1.0 | March 2026
**Prepared by:** Multi-Agent Design Brainstorm (UX Architecture · India Market · Conversion · Visual Design)
**Status:** Final Concept — Ready for Development Handoff

---

## Table of Contents

1. [Design Philosophy](#1-design-philosophy)
2. [Brand Identity](#2-brand-identity)
3. [Color System](#3-color-system)
4. [Typography](#4-typography)
5. [Navigation Architecture](#5-navigation-architecture)
6. [Homepage Layout](#6-homepage-layout)
7. [Property Search & Results Page](#7-property-search--results-page)
8. [Property Detail Page](#8-property-detail-page)
9. [BrickShare Investment Interface](#9-brickshare-investment-interface)
10. [Mobile UX Rules](#10-mobile-ux-rules)
11. [Component Library](#11-component-library)
12. [Trust Signal System](#12-trust-signal-system)
13. [Interaction & Animation Principles](#13-interaction--animation-principles)
14. [Performance Standards](#14-performance-standards)
15. [Accessibility Standards](#15-accessibility-standards)
16. [Page-by-Page Design Decisions](#16-page-by-page-design-decisions)

---

## 1. Design Philosophy

### Core Statement

realcoordinator.com is **India's most trusted real estate platform** — not just a listing portal. The design must communicate that difference in the first 3 seconds a user lands on any page.

Indian real estate users have been burned by fake listings, unresponsive agents, and opaque processes on existing platforms. **Trust is the #1 conversion barrier** — not price, not features. The design resolves this at every level: visual credibility, legal transparency, human accountability.

### The Two Principles

**Trust-First:** Verification signals, legal badges, real agent identities, regulatory compliance markers — these are not footnotes or footer content. They live at the top of every page, every card, every transaction flow.

**Action-Forward:** Every page has one dominant next action. WhatsApp over forms. Sticky CTAs over buried buttons. One-tap loan application over multi-step redirects. The design removes friction, not features.

### What This Design Is Not

- Not a generic property portal (99acres / MagicBricks aesthetic)
- Not a startup-trendy product with purple gradients and bouncy animations
- Not a feature-overloaded dashboard that requires a tutorial
- Not built for desktop-first Indian users who actually own mid-range Androids

### Personality Attributes

| Attribute | Expression |
|-----------|-----------|
| **Trustworthy** | Deep navy authority, regulatory badges always visible |
| **Premium** | Warm amber accents, Sora headings, generous white space |
| **Indian** | Amber is auspicious; warm white bg (not clinical white); WhatsApp as primary channel |
| **Intelligent** | Context-switching search, EMI chips inline, AI price insights |
| **Human** | Real agent photos, verified faces, conversational copy |

---

## 2. Brand Identity

### Logo & Wordmark

- Wordmark: **realcoord** in Sora Medium — no camel case, no capitals
- The **"coord"** portion is set in amber (#F59E0B) to signal the platform's role as a coordinator
- Full name "realcoordinator.com" used in footers and legal documents only
- Logo minimum size: 120px wide on desktop, 96px on mobile
- Clear space: 1× the height of the "r" on all sides

### Tagline

> *"One Platform. Everything Real Estate."*

Used in hero sections and investor materials. Never on property listing pages (too distracting from the primary action).

### Voice & Tone

- Direct, not corporate. "Check if this property is legally clear" not "Initiate Legal Verification Service"
- Numbers over vague claims. "₹57,000/month EMI" not "Affordable home loans available"
- Human, not automated. "Ravi usually replies within 2 hours" not "Agent response time: fast"
- Confident, not pushy. "Invest from ₹50,000" not "Start your wealth journey today!!!"

---

## 3. Color System

### Philosophy

Color has a single job: encode meaning. Decorative color use destroys trust signals. Every color in this system has an exclusive purpose — using green outside of verification contexts, for example, erodes the entire trust architecture.

### Primary Palette

| Role | Color Name | Hex | Usage Rule |
|------|-----------|-----|-----------|
| **Primary** | Deep Navy | `#0F1F3D` | Headers, navbars, primary text, authority elements |
| **Accent / CTA** | Amber | `#F59E0B` | Call-to-action buttons, BrickShare branding, logo accent — ONLY |
| **Verified / Safe** | Emerald | `#059669` | Legal verified badge, RERA confirmation, success states — ONLY |
| **Background** | Warm White | `#F7F6F2` | Page background — warmer than pure white, reduces mobile eye strain |
| **Surface** | Pure White | `#FFFFFF` | Card backgrounds, input fields, modals |
| **Links / Info** | Blue | `#185FA5` | Hyperlinks, informational badges, secondary actions |

### Secondary Palette

| Role | Color Name | Hex | Usage Rule |
|------|-----------|-----|-----------|
| **Body Text** | Dark Charcoal | `#1A1A1A` | Primary body text on white |
| **Muted Text** | Medium Gray | `#6B7280` | Labels, metadata, timestamps |
| **Border** | Light Gray | `#E8E6DF` | Card borders, dividers, input borders |
| **Error / Alert** | Coral Red | `#DC2626` | Error states, form validation, price drops |
| **Warning** | Warm Orange | `#D97706` | Countdown timers, expiring listings |

### Color Discipline Rules

1. **Green = Verified only.** If green appears anywhere that is not a verification badge, it is a design error.
2. **Amber = CTA and BrickShare only.** Amber on non-CTA decorative elements dilutes button visibility.
3. **Navy = Authority frames.** Navbar, hero section, section headers that establish context.
4. **Never use pure black (#000000)** — use `#1A1A1A` for softer, more legible body text.
5. **Background is warm white `#F7F6F2`**, not `#FFFFFF` — the warmth signals premium, reduces glare on mobile.

### Semantic Color Usage by Module

| Module | Primary Color Usage |
|--------|-------------------|
| Find a Property | White surfaces, navy headings, emerald verified badges |
| Agent Hub | Blue agent tags, gray metadata, navy headings |
| Property Marketing | Navy + amber promotional badges |
| BrickShare | Amber card backgrounds, amber CTAs, navy text |
| Loan Marketplace | Blue lender logos, navy interest rates, emerald approved |
| Legal Help | Emerald verification badges, navy legal documents |

---

## 4. Typography

### Font Pairing

| Role | Font | Weight | Size Range |
|------|------|--------|-----------|
| **Display / Hero** | Sora | 600 | 32px – 48px |
| **Section Headings** | Sora | 500 | 20px – 28px |
| **Card Titles** | Sora | 500 | 14px – 18px |
| **Body Text** | DM Sans | 400 | 14px – 16px |
| **Labels / Metadata** | DM Sans | 400 | 11px – 13px |
| **Numbers / Prices** | Sora | 600 | 16px – 32px |
| **CTA Buttons** | DM Sans | 500 | 13px – 15px |

### Font Loading

```
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@500;600&family=DM+Sans:wght@400;500&display=swap" rel="stylesheet">
```

- Preload both fonts to prevent layout shift
- System font fallbacks: `-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`
- Never load font weights not in the above table — each weight is an additional HTTP request

### Why Not Inter or Roboto

Inter and Roboto are excellent fonts — for SaaS dashboards and developer tools. They signal "tech product." Sora signals "modern Indian brand with financial credibility" — geometric, warm, slightly playful without sacrificing professionalism. DM Sans pairs with it as a neutral body face that prioritises legibility at 13px on mid-range Android screens.

### Type Scale

```
Hero Title:        48px / Sora 600 / line-height 1.2
Section Title:     28px / Sora 500 / line-height 1.3
Card Title:        18px / Sora 500 / line-height 1.4
Body Large:        16px / DM Sans 400 / line-height 1.7
Body Regular:      14px / DM Sans 400 / line-height 1.6
Price Display:     24px / Sora 600 / line-height 1.0
Badge / Label:     12px / DM Sans 500 / line-height 1.0
Micro Text:        11px / DM Sans 400 / line-height 1.4
```

---

## 5. Navigation Architecture

### Design Principle

Users think in goals, not platform modules. "I want to buy a home" — not "I want Module 1." The navigation exposes user intent, not internal platform structure. The 6 modules are the engine; the navigation shows the driver's seat.

### Desktop Navigation Structure

```
[Logo: realcoord]    Buy ▾    Rent ▾    Invest ▾    Sell    Agents    [Login]    [List Property ►]
```

**Primary nav items:** 4 intent-based items (Buy, Rent, Invest, Sell) + Agents
**Right-side CTAs:** Login (outline button, navy) | List Property (filled amber button)

#### Mega-Menu: "Buy"

```
┌─────────────────────────────────────────────────────┐
│  🏢 Flats & Apartments     🏠 Houses & Villas        │
│  🏗️ New Projects           🏞️ Plots & Land           │
│  🏪 Commercial Spaces      🔑 Rental Homes           │
│                                                      │
│  Popular searches:                                   │
│  2BHK Bangalore · 3BHK Hyderabad · Plots Pune       │
└─────────────────────────────────────────────────────┘
```

Each mega-menu item has: icon + 2-word label. Never text-only dropdowns.

#### Mega-Menu: "Invest (BrickShare)"

```
┌─────────────────────────────────────────────────────┐
│  🧱 Live Opportunities      📊 My Portfolio          │
│  📋 How BrickShare Works   ⚖️ SEBI Compliance        │
│                                                      │
│  Currently funding:                                  │
│  Whitefield Residency · ₹62L of ₹80L · 9 days left  │
└─────────────────────────────────────────────────────┘
```

### Mobile Navigation Structure

**NO hamburger menus.** Hamburger menus lose 40% of navigation interactions on Indian mobile users.

Instead: **Persistent bottom navigation bar** — always visible, 5 items.

```
┌──────────────────────────────────────────────┐
│  🏠 Home   🔍 Search   🧱 Invest   🏦 Loans   👤 Account │
└──────────────────────────────────────────────┘
```

- Active state: icon + label in navy, with a 2px navy underline
- Inactive state: icon + label in `#6B7280`
- The BrickShare (🧱 Invest) tab uses amber for its icon when active — the only exception in the bottom nav

**Mobile top bar (minimal):**

```
[☰ Menu (only for secondary links)]    [Logo]    [🔔 Notifications]    [Login]
```

The top hamburger on mobile reveals only secondary items: About, Help, Legal, Blog. Primary navigation is the bottom bar.

### Sticky Behaviour

- Desktop navbar: sticky on scroll, with a white background and a subtle 1px bottom border appearing on scroll
- Mobile bottom bar: always fixed to bottom — never scrolls away
- On property detail pages (mobile): bottom bar is **replaced** by the agent contact sticky bar

---

## 6. Homepage Layout

### Hero Section

**Background:** Deep navy `#0F1F3D` with a subtle abstract city-grid illustration (SVG, not a photo). The illustration shows city blocks, roads, and building footprints in navy-on-navy tones — structural without being photographic.

**Why abstract illustration, not photos?**
Stock photos of smiling families or glossy apartments communicate "generic portal." An abstract city grid communicates "data, infrastructure, intelligence" — which is what this platform actually is.

```
┌─────────────────────────────────────────────────────────────────┐
│  [Trust badge]  SEBI · RERA · KYC Verified Platform             │
│                                                                  │
│  India's most trusted                                            │
│  real estate platform.                                           │
│                                                                  │
│  [  Buy  ] [  Rent  ] [ Invest ] [ Sell ]  ← mode tabs          │
│                                                                  │
│  ┌────────────────────────────────────────────┐                  │
│  │ 🔍 Search city, area, or project...  [→]  │                  │
│  └────────────────────────────────────────────┘                  │
│                                                                  │
│  Popular: Bangalore · Mumbai · Hyderabad · Pune · Chennai        │
└─────────────────────────────────────────────────────────────────┘
```

**Mode-switching behaviour:**
- Clicking "Buy" → search placeholder: *"Search city, area, or project"*
- Clicking "Rent" → search placeholder: *"Find your next home — city or locality"*
- Clicking "Invest" → search box **morphs** into a returns calculator widget: *"Enter investment amount → see projected 5-year returns"*
- Clicking "Sell" → reveals seller CTA form: *"Enter your property details and get a free valuation"*

This mode-switching hero is the single most differentiating interaction on the platform.

### Trust Bar (below hero, always visible)

```
✓ Legally Verified Listings    SEBI Compliant    20+ Banks    RERA Registered
```

White background, 4 icon+text trust items. Horizontal on desktop, 2×2 grid on mobile.

### Section Structure (Homepage, Top to Bottom)

| Section | Purpose | Notes |
|---------|---------|-------|
| Hero + Search | Entry point for all user intents | Mode-switching search widget |
| Trust Bar | Immediate credibility signal | 4 trust items |
| Featured Properties | Engage buyers immediately | 6 cards, horizontal scroll on mobile |
| BrickShare Spotlight | Educate + attract investors | 2–3 live funding cards with progress bar |
| Browse by Property Type | Visual navigation for browsers | 8 icon cards |
| Browse by City | Quick city selection | 6 city tiles with property count |
| Price Trends Snapshot | Intelligence signal | Simple 12-month chart for top 3 cities |
| Why realcoordinator.com | Trust-building section | 3 columns with icons |
| Agent CTA | Agent acquisition | "Are you an agent? Grow with us →" |
| Footer | Navigation + legal | All 6 modules, popular searches, social |

---

## 7. Property Search & Results Page

### Layout (Desktop — 3 Column)

```
┌──────────────┬────────────────────────────┬──────────────────┐
│ Filter Panel │   Property Cards Grid      │   Live Map       │
│   (240px)    │   (flex, fills space)      │   (380px)        │
└──────────────┴────────────────────────────┴──────────────────┘
```

### Filter Panel Design

Filters are grouped and collapsible. Default state shows most-used filters expanded:

**Always expanded (above the fold):**
- Budget slider with quick-select chips: `Under 30L · 30–60L · 60L–1Cr · 1Cr–2Cr · 2Cr+`
- BHK toggle: `1RK · 1BHK · 2BHK · 3BHK · 4BHK · 4+BHK`
- Possession status: `Ready · Under Construction · New Launch`

**Collapsible sections:**
- Property Type (Flat / House / Villa / Plot / Commercial)
- Area in sqft (range slider)
- Posted By (Owner / Agent / Builder)
- Amenities (checkbox grid, 12 items)
- `Show Legally Verified Only` toggle — unique to this platform

**Filter discipline:** Never more than 3 clicks to apply any filter. Every active filter shows as a removable chip in the top bar.

### Property Card Design

The 3-second rule: every card answers three questions instantly.

```
┌─────────────────────────────────┐
│  [Property Hero Photo]          │
│  [Featured ⭐] [Legally Verified ✓] │
│─────────────────────────────────│
│  ₹65 Lakhs      ₹4,482/sqft     │
│  3 BHK · 1,450 sqft · Whitefield│
│  ~₹48,000/month EMI ›           │
│─────────────────────────────────│
│  [Photo] Ravi Sharma · 4.8★      │
│  Responds in 2 hrs              │
│─────────────────────────────────│
│  [WhatsApp]           [Save ♡]  │
└─────────────────────────────────┘
```

**Card badges (top-left of photo):**
- `Legally Verified ✓` — emerald background
- `Featured ⭐` — amber background
- `New 🆕` — blue background
- `Price Dropped ↓` — coral red background
- Never more than 2 badges on a single card

**EMI chip:** A tappable chip showing `~₹48,000/month EMI` — opens the inline EMI calculator on tap, links to Loan Marketplace.

**Mobile card:** Same information, but compare/save actions appear only on swipe-left. Primary visible actions: WhatsApp (full-width green button) + Save (icon only).

### Live Map Panel

- Property pins colour-coded by price range
- Clicking a pin: mini property card popup with photo, price, WhatsApp button
- Layer toggle buttons: `Properties · Metro · Schools · Hospitals · IT Parks`
- Radius search: drag to draw a circle filter
- **Mobile:** Map is opt-in. A "Show Map" button at the top of results. Map does NOT auto-load on mobile.

### Search Results Top Bar

```
Bangalore > Whitefield > Buy > Residential      843 properties
[2 BHK ×] [Under ₹60L ×] [Ready to Move ×]      Sort: Relevance ▾
```

---

## 8. Property Detail Page

### Page Architecture

The property detail page is the decision page. Every element either builds trust or accelerates action.

```
[Sticky Summary Bar — always visible on scroll]
  Property title | ₹85 Lakhs | 📞 Call | 💬 WhatsApp | 🔖 Save

[Media Gallery — full width]
  Photos | Video Tour | 360° View | Floor Plan | Site Map

[Two-column layout below gallery]
  LEFT: Property Details                RIGHT: Agent Contact Panel (sticky)
  ─────────────────────                ──────────────────────────────────
  • Key specs (price, BHK, area)       • Agent photo + name + agency
  • Trust & verification bar           • ⭐ 4.8/5 · 34 deals · 2hr response
  • Description                        • 📞 Call Now
  • Amenities grid                     • 💬 WhatsApp
  • Location map + locality score      • 📅 Schedule Visit
  • Price & market intelligence        • 🎥 Request Video Tour
  • EMI + loan calculator              • Apply for Loan →
  • Schedule visit widget
  • Similar properties
  • BrickShare prompt (conditional)
```

### Trust & Verification Bar (unique feature)

Placed immediately below the price/specs, before anything else:

```
┌─────────────────────────────────────────────────────────────────┐
│ ✅ Legally Verified    🏛️ RERA: KA-01-2023-12345    📸 Pro Photos │
│ 🤝 Agent KYC Complete                                            │
│                                          [Get Full Legal Report — ₹3,500 →] │
└─────────────────────────────────────────────────────────────────┘
```

### Locality Score Card

A data table unique to this platform — no competitor offers this:

| Parameter | Score |
|-----------|-------|
| Connectivity | 8.2 / 10 |
| Schools Nearby | 9.1 / 10 |
| Healthcare | 7.4 / 10 |
| Shopping | 8.8 / 10 |
| Safety Index | 7.9 / 10 |
| **Overall Livability** | **8.3 / 10** |

### EMI Calculator (embedded, section 9 of detail page)

```
Property Price:  ₹85,00,000  [pre-filled, locked]
Down Payment:    [━━━━━━━●━━━] 20% = ₹17,00,000
Loan Amount:     ₹68,00,000  [auto-calculated]
Interest Rate:   [━━●━━━━━━━] 8.5%  (current SBI)
Tenure:          [━━━━━●━━━━] 20 years

Monthly EMI:  ₹59,210         ← large, prominent, amber
Total Interest: ₹74,10,400
Total Paid:   ₹1,42,10,400

[Compare Loans from 20+ Banks →]  ← amber CTA
```

### BrickShare Cross-Sell Prompt (conditional)

Shown only when property value > ₹50 Lakhs:

```
┌────────────────────────────────────────────────────────────┐
│ 💡 Can't afford the full ₹85 Lakhs?                        │
│ Invest in a similar property from ₹50,000 with BrickShare. │
│ Earn rental income + profit on sale. SEBI-structured.      │
│                         [Explore BrickShare Investments →] │
└────────────────────────────────────────────────────────────┘
```

Background: very light amber `#FFFBEB`. Border: amber `#F59E0B`.

### Mobile Property Detail Page (critical differences)

The agent contact panel is **not a right-column sidebar** on mobile. It is a **sticky bar pinned to the bottom of the viewport**:

```
┌──────────────────────────────────────────────────────┐
│   📞 Call     💬 WhatsApp     🏦 Apply Loan           │
└──────────────────────────────────────────────────────┘
```

This bar replaces the mobile bottom nav on this page only. It is always visible. Studies on similar platforms show 40% drop in conversions when this bar is not sticky.

---

## 9. BrickShare Investment Interface

### Visual Identity Separation

BrickShare is not a property listing feature. It is a **fintech investment product** that happens to be backed by real estate. Its visual identity must feel different — and safer — than the regular property browsing experience.

**BrickShare color identity within the platform:**
- Card backgrounds: warm amber gradient `#FFFBEB → #FEF3C7`
- Card border: `#F59E0B` (amber)
- CTA button: `#F59E0B` background with `#0F1F3D` text
- Progress bar fill: `#B45309` (deep amber)
- All text: dark navy for maximum contrast

### Investment Opportunity Card Design

```
┌─────────────────────────────────────────────────────┐
│  [Property Photo]              [● Live]             │
│                                                     │
│  Whitefield Residency, Bangalore                    │
│  Grade A · 3BHK · Legally Verified ✓                │
│                                                     │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━                 │
│  ████████████████████░░░░░░░     68% funded          │
│  ₹62L raised of ₹80L target      9 days remaining   │
│                                                     │
│  ┌─────────────┬──────────────┬────────────────┐    │
│  │ 8.2%        │ 18%          │ 77             │    │
│  │ Rental Yield│ Target IRR   │ Investors       │    │
│  └─────────────┴──────────────┴────────────────┘    │
│                                                     │
│  Minimum Investment: ₹50,000                        │
│  [         Invest Now ▶         ]                   │
└─────────────────────────────────────────────────────┘
```

### Investment Flow (Step-by-Step UX)

Every step in the investment flow must display the SEBI compliance badge — not once, but on every screen.

```
Step 1: Review Opportunity
  ├── Property details + 3 independent valuations
  ├── Legal due diligence report (downloadable)
  ├── SPV company details (CIN, registered address)
  └── [SEBI Compliant Structure ✓] badge — prominent

Step 2: Select Investment Amount
  ├── Slider: ₹50,000 → ₹25,00,000
  ├── Live calculation: "You will own X% of this property"
  ├── Projected returns table (conservative / moderate / optimistic)
  └── [SEBI Compliant] badge

Step 3: KYC Verification
  ├── PAN Card upload
  ├── Aadhaar verification
  ├── Bank account details
  └── [KYC Required by SEBI ✓] badge

Step 4: Payment via Escrow
  ├── Funds go to third-party escrow account
  ├── Released only when property is 100% funded
  ├── Escrow trustee name displayed prominently
  └── [SEBI Escrow Protected ✓] badge

Step 5: Confirmation
  ├── Digital share certificate (PDF)
  ├── SPV shareholding record
  └── WhatsApp confirmation + portal notification
```

### BrickShare Dashboard (investor view)

```
My Portfolio

Total Invested: ₹2,50,000    Current Value: ₹2,78,000    Total Returns: ₹28,000 (+11.2%)

┌──────────────────────────────────────────────────────────────────┐
│  Property              Invested    Current    Returns   Status   │
│  Whitefield Residency  ₹1,00,000   ₹1,14,000  +14%    Active    │
│  Jubilee Hills Villa   ₹1,50,000   ₹1,64,000  +9.3%   Active    │
└──────────────────────────────────────────────────────────────────┘

Dividends Received (last 4 quarters):
Q4 2025: ₹4,200   Q3 2025: ₹3,900   Q2 2025: ₹3,750   Q1 2025: ₹3,600

[Download Annual Statement]   [View All Transactions]
```

---

## 10. Mobile UX Rules

### Device Target

Design for **mid-range Android** (4GB RAM, 720p display, intermittent 4G). Flagship iPhone performance will follow — the reverse is not true.

Reference device: Redmi Note series, Samsung Galaxy A-series.

### Performance Constraints

| Metric | Target |
|--------|--------|
| Initial page load (first paint) | < 1.0 second on 4G |
| Property search results | < 1.5 seconds |
| Property detail page | < 2.0 seconds |
| Initial HTML + CSS | < 300KB |
| Images (hero photo) | WebP, max 80KB |
| Maps | Opt-in only, not auto-loading |
| Videos | Tap-to-play only, no autoplay |
| Fonts | Preloaded, max 2 families |

### Interaction Patterns

**Tap targets:** Minimum 44×44px for all tappable elements. WhatsApp button minimum height 48px.

**Scroll behaviour:**
- Search results: Infinite scroll with lazy loading (20 cards per batch)
- Property detail: Smooth scroll with sticky summary bar
- Homepage sections: Horizontal scroll for property card rows (not carousels with arrows)

**Gestures:**
- Swipe left on property card: reveals Compare and More Options
- Swipe up on image gallery: enters fullscreen mode
- Pull-to-refresh on search results

**Bottom navigation replacement rules:**
- On property detail page: bottom nav replaced by Agent Contact bar (Call · WhatsApp · Apply Loan)
- On BrickShare investment flow: bottom nav replaced by step progress + Next Step button
- On checkout/payment: bottom nav hidden entirely

### Mobile-Specific Components

**Search bar behaviour on scroll:**
- On homepage: large hero search bar
- After scrolling past hero: a compact floating search bar appears at the top of the viewport
- Tap the compact bar: expands the full search interface

**Filter sheet on mobile:**
Filters open as a **bottom sheet** (slides up from bottom, covers 80% of screen), not a left sidebar. Filter sheet has:
- Sticky "Apply Filters" button at the bottom
- "Clear All" link at the top right
- Smooth animation: 250ms ease-out

---

## 11. Component Library

### Buttons

```
Primary (Amber fill):     background #F59E0B · text #0F1F3D · border-radius 8px · height 44px
Secondary (Navy outline): background transparent · border #0F1F3D · text #0F1F3D
Ghost (White outline):    Used on dark (navy) backgrounds only · border white · text white
WhatsApp button:          background #25D366 · text white · with WhatsApp icon
Danger:                   background #DC2626 · text white
Disabled:                 opacity 0.4 · no hover effect · cursor not-allowed
```

All buttons have:
- `border-radius: 8px`
- `font: DM Sans 500`
- `height: 44px` (touch-safe)
- `transition: background 150ms ease, transform 100ms ease`
- Active state: `transform: scale(0.98)`

### Badges / Chips

```
Legally Verified:   background #D1FAE5 · text #065F46 · border #059669 · with ✓ icon
RERA Registered:    background #DBEAFE · text #1E40AF · border #185FA5
Featured:           background #FEF3C7 · text #92400E · border #F59E0B
New:                background #DBEAFE · text #1E40AF
Price Dropped:      background #FEE2E2 · text #991B1B · with ↓ icon
BrickShare Live:    background #D1FAE5 · text #065F46 · pulsing dot
```

All badges:
- `border-radius: 4px` (not pills — pills are for filters)
- `font: DM Sans 500 · 11px`
- `padding: 3px 8px`

### Cards

**Property Card:**
- `border-radius: 12px`
- `border: 1px solid #E8E6DF`
- `background: #FFFFFF`
- `box-shadow: none` (flat design)
- Hover state: `border-color: #185FA5` + `transform: translateY(-2px)` on desktop only

**BrickShare Card:**
- `border-radius: 12px`
- `border: 1.5px solid #F59E0B`
- `background: linear-gradient(135deg, #FFFBEB, #FEF3C7)`
- Never mixed in the same grid row as regular property cards

**Agent Card:**
- `border-radius: 12px`
- `border: 1px solid #E8E6DF`
- Always includes: photo (round, 48px), name, rating, deals count, response time

### Form Inputs

```
Height: 44px
Border: 1px solid #E8E6DF
Border-radius: 8px
Focus border: #185FA5 (2px)
Error border: #DC2626
Placeholder color: #9CA3AF
Font: DM Sans 400 · 14px
```

### Progress Bar (BrickShare)

```
Track: background #FEF3C7 · height 8px · border-radius 4px
Fill: background #B45309 · animated fill on page load (0 → actual % over 800ms)
Percentage label: DM Sans 500 · 13px · right-aligned above bar
```

### EMI Calculator Widget

Embedded on property detail pages. Not a popup — it scrolls into view.

- Sliders use the amber thumb colour for all adjustable inputs
- Output (monthly EMI) displayed in `Sora 600 · 28px · amber #F59E0B` — the largest number on the page
- Below the EMI: `[Compare Loans from 20+ Banks →]` amber CTA button

---

## 12. Trust Signal System

### Trust Hierarchy

Trust signals have a hierarchy. The closer to the money, the more verification signals appear.

| Level | Context | Trust Signals Required |
|-------|---------|----------------------|
| Homepage | Browse intent | Platform-level: SEBI, RERA, 20+ Banks, KYC |
| Search results | Comparison intent | Per-listing: Verified badge, Agent KYC |
| Property detail | Decision intent | Full trust bar: Legal, RERA, Pro photos, Agent verified + CTA to get full report |
| BrickShare flow | Investment intent | SEBI badge on every step screen |
| Loan application | Financial intent | RBI compliance note, bank logos, SSL signal |

### The "Legally Verified" Badge System

Three levels of verification, each with a distinct visual:

**Level 1 — Agent Verified** (minimum for all listings):
- Blue badge: `Agent KYC Complete ✓`
- Agent has submitted ID proof, license

**Level 2 — Listing Verified** (optional for regular listings):
- Amber badge: `Listing Reviewed ✓`
- Platform team has checked listing accuracy (photos match, price reasonable, property exists)

**Level 3 — Legally Verified** (mandatory for BrickShare, optional for regular):
- Emerald badge: `Legally Verified ✓`
- Empanelled lawyer has conducted title search, encumbrance check, legal opinion
- Clicking the badge shows a modal with the lawyer's name, bar council number, and date of verification

### SEBI Compliance Display

On all BrickShare pages, the following must appear above the fold:

```
┌─────────────────────────────────────────────────────────┐
│ ⚖️ SEBI-Compliant Structure                             │
│ Each property is held in a separate SPV (Pvt Ltd).     │
│ Max 199 investors per property. Private Placement only. │
│ Your investment is protected by Companies Act 2013.     │
└─────────────────────────────────────────────────────────┘
```

This is not a footer disclaimer. It is a visible feature.

---

## 13. Interaction & Animation Principles

### Philosophy

Animations serve one of two purposes: (1) communicate state change, or (2) provide spatial context. Decorative animations that don't do either are removed.

### Approved Animations

| Animation | Duration | Easing | Purpose |
|-----------|----------|--------|---------|
| Page transition | 200ms | ease-out | Spatial context |
| Card hover elevation | 150ms | ease | State change |
| Search mode switch | 300ms | ease-in-out | Mode communication |
| Bottom sheet open | 250ms | cubic-bezier(0.4, 0, 0.2, 1) | Spatial context |
| BrickShare progress bar fill | 800ms | ease-out | Attention, urgency |
| Badge fade-in on scroll | 400ms | ease | Progressive reveal |
| Sticky bar appearance | 150ms | ease | State change |

### Explicitly Forbidden

- Parallax scrolling (causes motion sickness, poor performance on mid-range Android)
- Looping background animations
- Auto-playing videos
- Spinning loaders longer than 1 second (show skeleton screens instead)
- Bounce or elastic easing on real estate data (looks unprofessional)

### Skeleton Loading

All property cards use skeleton loading (not spinners):

```
[Gray block — photo area        ]
[Gray block — title             ]
[Short gray block — price       ]
[Two small gray blocks — details]
```

Skeleton shimmer: `animation: shimmer 1.5s infinite` with a subtle linear gradient sweep.

---

## 14. Performance Standards

### Page Weight Budgets

| Page | Max Initial HTML+CSS | Max JS (parsed) | Target LCP |
|------|---------------------|-----------------|-----------|
| Homepage | 150KB | 120KB | < 2.5s |
| Search Results | 200KB | 180KB | < 2.0s |
| Property Detail | 180KB | 150KB | < 2.0s |
| BrickShare Opportunity | 120KB | 100KB | < 1.5s |
| Loan Marketplace | 100KB | 80KB | < 1.5s |

### Image Optimisation Rules

- All property photos: WebP format, served via CDN
- Thumbnail (card): 400×280px, max 40KB
- Hero/gallery (detail page): 1200×800px, max 150KB, lazy loaded except first image
- Agent photos: 100×100px, circular crop, max 15KB
- Map tiles: Opt-in on mobile (not auto-loaded)

### Critical Rendering Path

1. HTML with inline critical CSS (above-fold styles only)
2. Font preload tags (Sora + DM Sans)
3. First property card images preloaded
4. All JS deferred or async
5. Maps, videos, third-party widgets: lazy loaded on interaction

---

## 15. Accessibility Standards

### Minimum Compliance: WCAG 2.1 Level AA

| Requirement | Implementation |
|-------------|---------------|
| Colour contrast (text on background) | All body text: minimum 4.5:1 ratio |
| Amber text on white | Never — amber is for buttons/accents only (fails contrast as text) |
| Focus indicators | 2px blue outline on all interactive elements |
| Alt text | All property images have descriptive alt text |
| Form labels | All inputs have visible labels (not placeholder-as-label) |
| Touch targets | Minimum 44×44px |
| Screen readers | All badges and icons have aria-label |
| Price display | Never use colour alone to communicate price changes |

### Language & Localisation

- Default language: English (Indian)
- Spelling: Indian English (colour not color, lakhs not lacs)
- Number format: Indian system (lakhs and crores, not millions)
  - ₹10,00,000 → displayed as "₹10 Lakhs"
  - ₹1,00,00,000 → displayed as "₹1 Crore"
- Date format: DD MMM YYYY (e.g., 12 Mar 2026)
- All monetary values prefixed with ₹ (never "Rs." or "INR" on display)

---

## 16. Page-by-Page Design Decisions

### Homepage

| Decision | Rationale |
|----------|-----------|
| Abstract city illustration, not photos | Photos = generic portal. Illustration = platform intelligence |
| Mode-switching search widget | The single most differentiating UX interaction on the platform |
| Trust bar immediately below hero | Trust is the conversion barrier — resolve it at first scroll |
| BrickShare spotlight on homepage | Investor segment discovery — not hidden in a sub-menu |
| No chatbot/pop-up on load | Pop-ups destroy first impression on mobile |

### Search Results

| Decision | Rationale |
|----------|-----------|
| Map is opt-in on mobile | Map tile loading on 4G causes 2–4s additional load time |
| "Show Legally Verified Only" toggle | Unique differentiator; trust-conscious buyers self-select |
| EMI chip on every card | Converts price anxiety into affordability clarity |
| WhatsApp as primary card CTA | 3–4× conversion rate over contact forms in Indian market |
| Max 2 badges per card | More than 2 badges = visual noise, not trust |

### Property Detail

| Decision | Rationale |
|----------|-----------|
| Trust bar before description | Legal status matters more than property description for Indian buyers |
| Locality Score Card | No competitor offers this — differentiates on intelligence |
| Sticky agent contact bar on mobile | 40% conversion drop without this |
| EMI calculator section 9, not a popup | Inline calculators convert better; popups interrupt the decision flow |
| BrickShare cross-sell only above ₹50L | Below ₹50L, buyers are not BrickShare candidates |

### BrickShare

| Decision | Rationale |
|----------|-----------|
| SEBI badge on every investment step | Repeated exposure to compliance signals reduces investment anxiety |
| Funding progress bar as hero element | Creates urgency without false scarcity |
| Amber card identity, not regular white | Fintech product, not a listing — must feel different |
| Returns shown conservatively first | Trust is built by underpromising, not overpromising |
| Escrow trustee named prominently | Indian HNIs need to know who holds their money |

### Agent Hub

| Decision | Rationale |
|----------|-----------|
| Real agent photos mandatory | Buyers trust faces; anonymous icons don't convert |
| Response time displayed on every card | Sets expectation and creates social accountability |
| "34 deals closed" stat | Proof of track record without requiring reviews to load |
| Subscription tier badge | Pro/Premium badges signal commitment level to buyers |

---

## Appendix A — Design File Checklist

Before any page goes to development, the following must exist in the design file:

- [ ] Desktop layout (1440px viewport)
- [ ] Tablet layout (768px viewport)
- [ ] Mobile layout (390px viewport — iPhone 14 equivalent)
- [ ] Mobile layout (360px viewport — Android mid-range)
- [ ] All interactive states: default, hover, active, focus, disabled, error
- [ ] Empty states (no search results, no saved properties, no portfolio items)
- [ ] Loading states (skeleton screens for all card types)
- [ ] Dark mode consideration (not required for v1, but colour tokens must be defined)
- [ ] Accessibility annotations (tab order, aria-labels, contrast ratios)

---

## Appendix B — Developer Handoff Notes

### CSS Architecture

Use CSS custom properties (variables) for all design tokens:

```css
:root {
  /* Colors */
  --color-navy: #0F1F3D;
  --color-amber: #F59E0B;
  --color-emerald: #059669;
  --color-warm-white: #F7F6F2;
  --color-white: #FFFFFF;
  --color-blue: #185FA5;
  --color-text-primary: #1A1A1A;
  --color-text-secondary: #6B7280;
  --color-border: #E8E6DF;

  /* Typography */
  --font-display: 'Sora', -apple-system, sans-serif;
  --font-body: 'DM Sans', -apple-system, sans-serif;

  /* Spacing */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 48px;

  /* Radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
}
```

### Component Naming Convention

```
Block:     .property-card
Element:   .property-card__price
Modifier:  .property-card--featured
           .property-card--brickshare
           .property-card--loading
```

### Technology Stack Recommendation

| Layer | Technology | Reason |
|-------|-----------|--------|
| Frontend | Next.js 14 (App Router) | SSR/SSG for SEO on property pages |
| Styling | Tailwind CSS | Utility-first, fast prototyping |
| State | Zustand | Lightweight, no Redux overhead |
| Search UI | Elasticsearch + custom hooks | Full-text + geo-spatial |
| Maps | Mapbox GL JS | Cost-effective vs Google Maps at scale |
| Images | Cloudinary | Auto WebP, lazy loading, CDN |
| Analytics | Mixpanel | Event-level funnel tracking |
| Mobile App | React Native | Code share with web components |

---

*realcoordinator.com — Design Concept Document v1.0*
*Confidential | March 2026 | Prepared for internal product and development teams*
