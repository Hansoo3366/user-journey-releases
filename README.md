<!-- locale: en | source_locale: ko -->

# User Journey

**English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

A macOS desktop app that tests how easily visitors can find target pages and answers on any public website. Enter a starting URL, define scenarios and personas, and AI visitors explore your site in a real Chromium browser—recording success rate, first-click accuracy, stuck points, step-by-step reasoning, and A4 PDF reports.

> **Distribution Notice:** This repository distributes **installers only**; the source code is not public.  
> **UI Language Note:** The desktop interface and exported PDF reports are currently in Korean.

---

## Download & Install

Download the latest `.dmg` from [**GitHub Releases**](https://github.com/Hansoo3366/user-journey-releases/releases/latest).

### macOS (Apple Silicon · macOS 12+)

1. Open `User.Journey_<version>_aarch64.dmg` and drag **User Journey.app** to `/Applications`.
2. Because the app is not Apple-notarized, macOS Gatekeeper flags it as "damaged" on first launch. Run the following command once in Terminal to clear the quarantine attribute:

```sh
xattr -cr "/Applications/User Journey.app"
```

- **Not yet supported:** Intel Macs and Windows installers are not available yet.

---

## Requirements

- **Browser:** **Google Chrome** or **Microsoft Edge (120+)** installed on your Mac.
- **AI API Key:** An API key from Anthropic (Claude), Google (Gemini), or OpenAI. Entered inside the app and stored exclusively in your macOS Keychain.
  - Default explorer model is `Claude Opus 5.5` (switchable to Gemini or OpenAI models in Settings).
  - Semantic judging (**Information Finding**) and automated **Site Content Checks** currently use Anthropic (`Claude Sonnet 5.5`).

---

## Quick Start

1. Launch the app and enter the starting URL of the website to evaluate (for example, `https://www.example.com`).
2. Add your AI provider API key in the next onboarding step (or skip and add it later in Settings).
3. Create scenarios under **New Test**:
   - Choose **Page Reach** (reach a target URL) or **Information Finding** (extract an answer with a verbatim quote), and assign a preset persona (4 general + 2 accessibility: screen-reader & deaf/hard-of-hearing) or your own custom persona.
4. Check the estimated runtime and API cost, then start the test. Watch live browser viewports while it runs, and review results or export an A4 PDF report when finished.

---

## What It Measures

- **Dual-Mode Testing:** Runs every scenario both **with site search enabled** and **navigation-only (menus/links)** across your repeat count (default 2 repeats = 4 runs per scenario).
- **Human-Time Patience Budget:** Sums simulated human action times (new page 8s, click 2s, type search 6s, etc.) instead of fluctuating LLM latency; runs end as abandoned when exceeding the persona's patience (~1, 3, or 6 min).
- **Metrics & Replay:** Success rate, target reach rate, first-click accuracy, path efficiency, median clicks, stuck points, path flow diagram, and step-by-step screenshots with AI thoughts.
- **Automated Site Content Check:** Scans visited and related pages after each test for contradicting figures, inconsistent explanations, naming mismatches, and missing details.

---

## Cost & Limitations

- **API Spend:** Requests run directly under your own API key. With `Claude Opus 5.5`, running 1 scenario × 4 runs typically costs **$0.30–$2.00**, plus roughly **$0.20** per batch for the automatic site content check. Estimated costs appear before launch, and actual spend is logged in the **Usage** screen.
- **Unsupported Pages:** Cannot explore pages requiring login, strict anti-bot/WAF challenges, or CAPTCHAs.
- **Interpreting Results:** AI personas highlight structural and labeling findability issues; they do not replace real visitor analytics.

---

## Privacy & Local Data

- No developer backend or telemetry server is involved. All traffic goes directly from your Mac to your target website and your chosen AI provider.
- Test logs and screenshots stay strictly on your machine: `~/Library/Application Support/dev.userjourney.desktop/`
- API keys are stored only in macOS Keychain and are never included in exported reports.

---

## Feedback & Attribution

- Report bugs or ask questions via [GitHub Issues](https://github.com/Hansoo3366/user-journey-releases/issues).
- Uses the [Pretendard](https://github.com/orioncactus/pretendard) typeface (SIL Open Font License 1.1) in the app UI and PDF reports.
