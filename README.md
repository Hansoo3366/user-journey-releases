<!-- locale: en | source_locale: ko -->

<p align="center">
  <img src="assets/hero-banner.jpg" alt="User Journey — AI-Persona Website Findability Tester for macOS" width="100%" />
</p>

<h1 align="center">User Journey</h1>

<p align="center">
  <strong>Paste any website URL. Watch AI visitors browse it in real Chrome/Edge—and get hard numbers on where users get stuck.</strong>
</p>

<p align="center">
  <a href="https://github.com/Hansoo3366/user-journey-releases/releases/latest"><img src="https://img.shields.io/badge/Download-macOS%20Apple%20Silicon-1656e0?style=for-the-badge&logo=apple&logoColor=white" alt="Download for macOS Apple Silicon" /></a>
  <img src="https://img.shields.io/badge/Version-v0.9.2-0a733e?style=for-the-badge" alt="Version v0.9.2" />
  <img src="https://img.shields.io/badge/AI-Claude%20%C2%B7%20Gemini%20%C2%B7%20OpenAI-1c1c1c?style=for-the-badge" alt="Claude, Gemini, OpenAI" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Local%20%26%20Keychain-475569?style=for-the-badge" alt="100% Local and Keychain" />
</p>

<p align="center">
  <strong>English</strong> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a>
</p>

> [!NOTE]
> **Installer-only repository:** Source code is not public.  
> **UI Language:** The desktop interface and exported PDF reports are currently in Korean.

---

## Why User Journey?

Redesigning a navigation menu or rewriting help copy is easy—proving that visitors actually find what they need afterward is not. Recruiting human participants takes weeks, schedules slip, and running repeatable before/after checks rarely happens.

**User Journey** runs **AI visitor personas inside real Chrome or Edge browsers right on your Mac**. Enter a starting URL, define the pages or answers visitors need, and get success rates, first-click accuracy, path flow diagrams, step-by-step screenshots with AI reasoning, cross-page content contradictions, and ready-to-share **A4 PDF reports** in minutes.

- **Repeatable Before/After Proof:** Re-run identical scenarios after a navigation or copy update to measure the exact delta.
- **Evidence Over Gut Feelings:** Inspect the exact click path, screenshot, and reasoning behind every detour or abandonment.
- **100% Local & Private:** Zero developer backend or telemetry—traffic goes straight from your Mac to your target website and your chosen AI provider.

---

## How It Works in 5 Stages

<p align="center">
  <img src="assets/how-it-works.jpg" alt="User Journey 5-stage pipeline: URL & Persona, Dual-Mode Run, Human Time, Blind AI Judge, Report & PDF" width="100%" />
</p>

| Stage | What Happens | Why It Matters |
|---|---|---|
| **01. URL & Persona** | Set a target URL (Page Reach) or answer items (Information Finding) with a visitor persona. | Tests real user intent and background knowledge, not blind link crawling. |
| **02. Dual-Mode Browser Run** | Runs every scenario both **with site search** and **menus/links only**. | Exposes broken navigation structures that site search quietly hides. |
| **03. Human-Time Patience** | Sums simulated human action times (new page 8s, click 2s, search 6s, etc.). | Eliminates LLM latency noise so abandonment thresholds stay consistent. |
| **04. Blind AI Judge** | A separate judge model evaluates answers strictly from verbatim page quotes. | Prevents self-grading bias by hiding the browsing trace from the judge. |
| **05. Content Check & PDF** | Scans visited and related pages for contradictions, then builds KPIs and an A4 PDF. | Catches both hard-to-find architecture and conflicting copy across pages. |

---

## Feature Deep Dive

### 1. Up to 4× Parallel Real Browsers & Live Viewport Streaming

<p align="center">
  <img src="assets/live-exploration.jpg" alt="4x Parallel Real Browser Exploration and Real-Time AI Reasoning Timeline" width="100%" />
</p>

No HTML-only scraping shortcuts. User Journey drives your local **Google Chrome or Microsoft Edge (120+)** just like a real visitor—reading the viewport, opening dropdown menus, scrolling through sections, and typing into site search.

- **Automatic Dual-Mode Split (`Search Mode` vs. `Menu Only`):** Every scenario runs under both navigation modes across your chosen repeat count (default 2 repeats = 4 runs per scenario).
- **Hardware-Aware Concurrency (Up to 4×):** Automatically scales parallel browser instances to your Mac's RAM and CPU cores.
- **Live Monitoring & Pinning:** Watch real-time browser screenshots, step timelines, and AI thought bubbles as tests execute, and pin any active run to inspect closely.
- **Next-Test Queueing:** Queue another test batch while one is already running so evaluations execute back-to-back.

---

### 2. 6 Built-In Visitor & Accessibility Personas + AI Prompt Polish

Different visitors browse differently—and give up at very different speeds. Start immediately with **6 built-in personas**, or clone and customize your own.

| Category | Persona | Browsing Behavior | Patience Budget |
|---|---|---|---|
| General | **First-Time Visitor** | Unfamiliar with site layout or internal jargon | Normal (~3 min) |
| General | **Domain Expert** | Uses domain knowledge to hunt down specs and docs fast | Normal–High |
| General | **Busy Decision-Maker** | Skims key points quickly and leaves fast if buried | Low (~1 min) |
| General | **Thorough Visitor** | Reads details carefully until every condition is confirmed | High (~6 min) |
| Accessibility | **Screen-Reader User** | Browses **without screenshots**, relying purely on DOM structure, text, and labels | Accessibility audit |
| Accessibility | **Deaf / Hard-of-Hearing** | Browses **without audio**, relying on visible text and captions | Accessibility audit |

- **Two Goal Types:** Evaluate **Page Reach** (landing on a target URL) or **Information Finding** (submitting a factual answer backed by a verbatim quote from any visited page).
- **AI Prompt Polish (`~$0.01/call`):** Write rough notes for a scenario instruction or persona brief, click the sparkle icon to tighten it into clear instructions, inspect the diff, or undo in one click.

---

### 3. 3-Level Interactive Drill-Down & Shareable A4 PDF Reports

<p align="center">
  <img src="assets/journey-analytics.jpg" alt="3-Level Analytics: KPI Summary, Path Flow & Friction Hotspots, Step Replay and A4 PDF Report" width="100%" />
</p>

Move effortlessly from an executive summary down to a single click screenshot:

1. **Level 1 — Executive Summary & Scoreboard**
   - AI-authored headline and concrete recommendations (automatically falls back to deterministic rules if offline/unavailable).
   - Success rate with **Wilson 95% confidence interval**, good/warning/poor breakdown, Search vs. Menu comparison, and **trend charts** linking comparable runs across site updates.
2. **Level 2 — Path Flow Diagram & Friction Hotspots**
   - Interactive **Sankey-style flow diagram** showing direct paths, detours, and exact drop-off branches.
   - Click-count bars vs. shortest path, first-click reasoning breakdown, auto-ranked **stuck points**, and horizontal **filmstrip** previews that jump directly to any step.
3. **Level 3 — Step-by-Step Replay & A4 PDF Export**
   - Keyboard-friendly playback (`←` / `→` / `Space` auto-play) with before/after click screenshot toggles, AI thought logs, and zoomed evidence quote lightboxes.
   - Export full-batch or single-scenario **A4 PDF reports** sharing the exact same numbers and evidence explanations as the app UI.

---

### 4. Automated Site Content Consistency Check

Visitors don't only get lost because of navigation—conflicting copy across pages silently breaks trust. After every batch finishes, the judge model cross-checks visited and related pages to flag **4 content defects**:

- **Contradicting Values:** Numbers, specs, or policies that conflict between pages.
- **Inconsistent Descriptions:** Explanations of the same topic that clash in meaning.
- **Naming Mismatches:** Different labels across menus, headings, and body copy for the same thing.
- **Missing Information:** Key details visitors needed but could not find anywhere on the site.

Every finding is verified against the actual page text and linked directly to the scenarios it impacted.

---

### 5. Transparent 4-Pillar Metrics & Built-In Cost Ledger

Every metric is paired with a plain-language calculation basis (for example, *"16 of 18 runs · excludes 2 zero-click successes"*).

| Pillar | Tracked Metrics |
|---|---|
| **Goal Achievement** | Success rate (Wilson 95% CI), target page reach rate, journey score (0–100) |
| **Path Efficiency** | First-click accuracy, path efficiency (shortest ÷ actual clicks), detour ratio, median clicks |
| **Friction & Search** | Abandonment rate, backtrack rate, friction score, search usage & search hit rate |
| **Measurement Reliability** | Clean completion rate, evidence mismatch rate, pending-review rate |

---

## Supported Models & Cost Transparency

Tests run directly under your own API keys. **Estimated runtime and USD cost appear before you launch**, and actual calls, tokens, and spend are logged by day and by test on the **Usage** screen (retained even if you delete old test records).

| Role | Default Model | Supported Providers |
|---|---|---|
| Exploration · Report Narrative · Prompt Polish | `Claude Opus 5.5` | Anthropic (Claude), Google (Gemini), OpenAI |
| Semantic Judging · Site Content Check | `Claude Sonnet 5.5` | Anthropic (Claude) |

- **Typical Exploration Cost:** Running 1 scenario × 4 runs (2 Search + 2 Menu Only) with `Claude Opus 5.5` typically costs **$0.30–$2.00**.
- **Additional Costs:** Post-run Site Content Check adds roughly **$0.20** (2–4 min) per batch; AI Prompt Polish costs **~$0.01** per call.
- You can explore with Gemini or OpenAI models, while **semantic judging and site content checks currently require an Anthropic API key**.

---

## Download & Install

Grab the latest `.dmg` from [**GitHub Releases**](https://github.com/Hansoo3366/user-journey-releases/releases/latest).

### macOS (Apple Silicon · macOS 12+)

1. Open `User.Journey_<version>_aarch64.dmg` and drag **User Journey.app** into `/Applications`.
2. Because the build is not Apple-notarized yet, macOS Gatekeeper flags it as "damaged" on first launch. Clear the quarantine flag **once** in Terminal:

```sh
xattr -cr "/Applications/User Journey.app"
```

- **Browser Requirement:** **Google Chrome** or **Microsoft Edge (120+)** must be installed on your Mac.
- **Not Yet Supported:** Intel Macs and Windows installers are not yet available.

---

## 4-Step Quick Start

1. **Enter Your Website URL:** On first launch, enter the starting URL to test (e.g. `https://www.example.com`). Scenarios and history stay cleanly isolated per site.
2. **Add Your API Key:** Enter your Claude, Gemini, or OpenAI API key in the next onboarding step (or skip and add it later in Settings).
3. **Author Scenarios:** Open **New Test** to define target pages or information items, visitor goals, and personas.
4. **Run & Share:** Check the cost/time estimate, watch live exploration in real time, then inspect results or export an A4 PDF report for your team.

---

## Privacy, Security & Limitations

- **Zero Backend, Zero Telemetry:** No data is ever sent to a developer server. All network traffic goes directly from your Mac to your target website and your chosen AI provider.
- **Local-First Storage:**
  - API keys live exclusively in **macOS Keychain** and are never written to reports.
  - Run logs and screenshots stay strictly on your Mac: `~/Library/Application Support/dev.userjourney.desktop/`
- **Pages That Cannot Be Tested:** Pages behind authentication/login walls, aggressive bot-protection (WAF), or CAPTCHA gates cannot be explored.
- **Reading Results:** AI personas are diagnostic tools for site structure and clarity—not a replacement for live user analytics.

---

## Feedback & Attribution

- Bug reports, feature ideas, and questions: [GitHub Issues](https://github.com/Hansoo3366/user-journey-releases/issues)
- Typography: Uses [Pretendard](https://github.com/orioncactus/pretendard) (SIL Open Font License 1.1) in the app interface and PDF reports.
