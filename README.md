# 🏛 Australian Savings Account Analyzer
### Desktop Edition · v3.10.0 · VB.NET + WinForms · No browser required

A professional-grade Australian savings account comparison tool that analyses 40 savings accounts and 22 term deposit providers against your personal financial profile. All calculations run completely offline. No subscription. No ads.

**RBA Cash Rate: 4.85% p.a.** (held 8 Dec 2026 · next meeting 9 Feb 2027) · Embedded data verified: 17 December 2026

---

## Quick Start

**Step 1 — Install .NET 8 SDK** (one-time, ~220MB, free)
Download the **Windows x64 Installer**: https://dotnet.microsoft.com/download/dotnet/8.0

**Step 2 — Run build.bat**
Double-click `build.bat` in the `SavingsAnalyzer_Build` folder, or run it from a Command Prompt.
It runs steps [1]–[6], then auto-closes (no "press any key" prompt). The build log is written to
`%TEMP%\savings_analyzer_build.log`.
Output: `build\AustralianSavingsAnalyzer.exe` (~160MB self-contained, no install needed), with
`rates_override.json` copied in beside it.

> **If build.bat appears to "loop"** (re-runs every few seconds and never closes): the script
> itself exits cleanly, so an external tool is relaunching it — almost always a code editor with a
> build/watch task, or the project folder open in an IDE that rebuilds on change. Close the editor
> and run `build.bat` from a plain Command Prompt (Win+R → `cmd`). A built-in throttle also refuses
> to start if it was launched seconds earlier.

**Step 3 (optional) — Build the installer**
Run **`make_installer.bat`** to produce **`AustralianSavingsAnalyzer_Setup.exe`**. It finds NSIS on your PC, or offers to install it via `winget install NSIS.NSIS`, then compiles `installer.nsi`. No manual NSIS setup required.

---

## Giving the app to a non-technical user

There are two ways to package the app. **Option A needs nothing installed on your side** and is the recommended hand-off.

### Option A — Zero-dependency installer (recommended, no NSIS, no admin)

After `build.bat` runs, the `build\` folder contains **`Install.bat`** and **`Uninstall.bat`** alongside the exe. Zip the `build\` folder and send it. The recipient:

1. Unzips it anywhere and double-clicks **`Install.bat`**.
2. The app installs to `%LOCALAPPDATA%\Programs\Australian Savings Account Analyzer` (per-user — **no administrator prompt**), adds **Start Menu + Desktop shortcuts**, registers an entry in **Settings → Apps** (Add/Remove Programs), ships the current `rates_override.json`, and launches.
3. To remove: **Settings → Apps**, or run **`Uninstall.bat`**.

No .NET SDK, no NSIS, no admin rights — it uses only built-in Windows tools (`reg`, PowerShell for shortcuts). This is the easiest option because *you* don't have to install anything to produce it.

### Option B — Classic NSIS Setup.exe

For a traditional single-file `Setup.exe`, run **`make_installer.bat`** after `build.bat`. It finds NSIS on your PC, or — if it isn't installed — offers to install it for you with **`winget install NSIS.NSIS`** (one command, Windows 10/11), then compiles `installer.nsi` into `AustralianSavingsAnalyzer_Setup.exe` (Program Files install, Start Menu + Desktop shortcuts, uninstaller, shows in Add/Remove Programs). Hand that one file to any Windows user. `installer.nsi` is validated to compile cleanly; `build.bat installer` still works too if you already have NSIS on PATH.

### Portable (no install at all)

Just hand over the `build\` folder and have the recipient run `AustralianSavingsAnalyzer.exe` in place. Rates refresh by replacing `rates_override.json`.

### SmartScreen note (unsigned)

The exe and both installers are **unsigned**, so Windows SmartScreen may show *"Windows protected your PC"* on first run. That's expected — click **More info → Run anyway**. To remove the prompt entirely you'd need an EV/OV code-signing certificate (not included). If you obtain one later, sign `build\AustralianSavingsAnalyzer.exe` (and `AustralianSavingsAnalyzer_Setup.exe` if you build it) with `signtool` before distributing.

> **Where's the build log?** It's written to `%TEMP%\savings_analyzer_build.log` (kept out of the project folder to avoid an editor rebuild loop). A copy is also saved as `build\build.log` after each successful build.

---

## How It Works

### The Embedded Database
The app contains an embedded database of **40 savings accounts** and **22 term deposit providers** sourced from Canstar, Finder, Savings.com.au, term-deposit-rates.com.au, and official bank websites, verified 17 December 2026.

**Account categories:**

| Type | Description | Example |
|---|---|---|
| Honeymoon/Intro | High rate for fixed period, then reverts | Rabobank HISA — 5.90% for 4 months |
| Bonus conditions | High rate when monthly conditions met | ING Maximiser — 5.50% with deposit + transaction |
| No-conditions | Competitive ongoing rate, no strings | Judo Bank — 5.35%, nothing required |
| Age-specific | Products for specific age groups | Westpac Life — 5.50% for 18–34 year olds |
| Term deposits | Fixed rate for locked term | Gateway Bank — 5.60% for 12 months |

### The Scoring Engine
When you click **Analyse**:
1. Filters database by your age, government guarantee preference, and conditions tolerance
2. Calculates effective interest on your balance using verified formulas
3. Scores each account on interest earned, conditions met, balance caps, and usability
4. Returns top 3, ensuring no two from the same banking group

**Financial formulas (all verified):**

| Formula | Calculation |
|---|---|
| Monthly interest | `(balance × rate) ÷ 12` |
| Annual compound | `balance × ((1 + r/12)¹² − 1)` |
| 12-month projection with deposits | `P × (1+r)ⁿ + PMT × ((1+r)ⁿ − 1) / r` |
| Term deposit interest | `principal × rate × (months ÷ 12)` |

---

## Using the App

### Analyse Tab

Fill in your profile and click **Analyse & Get Recommendations**.

| Field | Notes |
|---|---|
| Full Name | Used for personalisation and profile saving |
| Age | Required — some accounts have age eligibility (e.g. 18–34) |
| Investment Amount | Your available lump sum |
| Monthly Deposit | Extra you'll add each month (0 = none) |
| Account Type | Savings Accounts or Term Deposits |
| Term Length | TD only — 3 months to 5 years (grayed out for savings) |
| Conditions Preference | Controls which accounts are shown |
| Government Guaranteed Only | Filters to ADI-protected accounts (recommended) |
| Include Age-Specific Accounts | Shows age-restricted products if you qualify |

**Conditions Preference:**
- **Any** — all accounts including honeymoon rates; best raw return but requires a diary reminder to switch
- **Easy** — excludes accounts with very demanding conditions
- **None** — only accounts where you earn the top rate with zero conditions (e.g. Judo Bank 5.35%)

**Save Profile** — saves current form values for later reload. Profiles also auto-save on every Analyse run.

### Results Tab

Top 3 recommendation cards showing:
- **Rate** — large gold display with base rate underneath
- **Honeymoon badge** — orange warning if the rate is introductory only
- **Metric rows** — Est. Monthly interest, 12-Month Projection, Interest Earned
- **Action Steps** — exactly what to do to open the account and qualify for the top rate
- **Revert reminder** — shows the rate it drops to and when you need to switch
- **Government guarantee** — confirms ADI Financial Claims Scheme status

**Export to Excel** — button (top-right) exports a 4-sheet workbook:
1. Your top 3 analysis with all calculations for your specific scenario
2. Full savings accounts database (all 40 accounts)
3. Term deposit rate matrix (all 22 providers × all 8 term lengths)
4. All 40 accounts ranked by max rate with full conditions

### Savings DB Tab
Filterable table of all 40 savings accounts. Filter by text search, honeymoon only, no-hoops only, or government guaranteed only.

### Term Deposits Tab
Rate matrix showing all 22 TD providers across all 8 term lengths (3, 6, 9, 12, 18, 24, 36, 60 months). Best 12-month rates highlighted in gold.

### Profiles Tab
Saved profiles from previous analyses. Select a row and click **Load & Re-Analyse** to instantly reload all your details. Gold row selection makes it clear which profile is highlighted.

### Settings Tab

**API Key** — optional, for AI commentary (see below).

**Fetch Live Rates** — pulls current savings rates from savings.com.au *and* the current RBA cash rate from rba.gov.au at runtime, then opens a review window comparing savings rates against the built-in database (Bank · Live Rate · Type · DB Rate · Diff · page context), with the detected RBA rate shown in the header. Two actions:
- **Save as Market Snapshot** stores the top intro/ongoing rate so the header and Market Snapshot panel reflect live data on next launch.
- **Apply to Analysis** writes the matched savings rates *and* the RBA cash rate into `rates_override.json` and applies them immediately, so recommendations and the RBA display update without a rebuild.

Detected rates are auto-matched by proximity — eyeball them against the context column before applying; manual `AccountData.vb` / `rates_override.json` editing remains the authoritative fallback.

> The current database rates are always visible on the **Savings DB** and **Term Deposits** tabs, so there's no separate "show rates" button.

---

## Current Market Rates (17 December 2026)

| Metric | Rate | Provider |
|---|---|---|
| Best Honeymoon | **6.50% p.a.** | ING Savings Booster / Ubank Save — 4 months (Rabobank 6.40%) |
| Best No-Conditions | **5.75% p.a.** | AMP GO Save / Judo Bank (Macquarie 5.50%) |
| Best Ongoing Bonus | **6.20% p.a.** | Westpac Life (18–40), IMB Reward Saver (13–29) |
| Best TD (12 months) | **5.75% p.a.** | Suncorp (Gateway + Bank Australia 5.65%) |
| Best TD (5 years) | **5.65% p.a.** | Judo Bank |
| RBA Cash Rate | **4.85% p.a.** | Held 8 Dec 2026 — next meeting 9 Feb 2027 |

---

## Light / Dark Theme
Click the **☀/✱** button (top-right header) to toggle themes. Both themes fully supported with gold selection highlighting in grids.

---

## AI Fund Manager (Optional)

> The AI commentary is optional. **All calculations and rankings run locally** — AI only adds written commentary. You can pick from several providers, including **free** ones.

### Supported providers
Choose in **Settings → Provider**:

| Provider | Cost | Notes |
|---|---|---|
| Anthropic (Claude) | Paid | Native API (`sk-ant-` key). Not included with Claude Pro — separate billing at console.anthropic.com. |
| xAI (Grok) | Paid (free credits sometimes) | OpenAI-compatible, `api.x.ai`. |
| **Groq** | **Free tier** | OpenAI-compatible, fast inference, `api.groq.com`. |
| **Google Gemini** | **Free tier** | OpenAI-compatible mode, `generativelanguage.googleapis.com`. |
| OpenAI | Paid | `api.openai.com`. |
| Custom | — | Any OpenAI-compatible endpoint (e.g. local Ollama). |

Anthropic uses its native `/v1/messages` API; every other provider uses the OpenAI-compatible
`/chat/completions` shape with a Bearer key. Provider, model, and base URL are saved in `.config.json`.

### What AI adds
Personalised overview (by name), detailed "why it fits", monthly action steps, profile-specific
cautions, a strategy tip, and a tax note. The AI does **not** change the numbers.

### Setup
1. Pick a provider in **Settings → Provider** (the base URL and a default model auto-fill).
2. Create a key with that provider (Groq and Gemini have free tiers).
3. Paste the key → **Save** → **Test** to verify. Adjust the **Model** field if needed — vendor
   model names change over time.

### Cost
Anthropic `claude-sonnet-4-6`: ~US$0.005–0.01 per analysis. Groq/Gemini free tiers: $0 within limits.

---

## Updating Rates Without Rebuilding (rates_override.json)

The app reads **`rates_override.json`** (beside the exe) at startup and overlays it on the embedded
database — so you can refresh rates without recompiling.

- Keyed by account Id (see `AccountData.vb`); all fields optional. Rates are decimals: `0.0575` = 5.75%.
- An optional **`rba`** section sets the cash rate and meeting info: `rate` (decimal), `asOf`, `nextMeeting`, `note`, `environmentDate`. The cash rate can also be filled by the live fetch; the meeting schedule is maintained here by hand.
- Edit the file and relaunch; delete it to fall back to embedded rates. Status shows in **About**.
- **Settings → Fetch Live Rates → Apply to Analysis** writes matched savings rates *and* the RBA cash rate into this file for you.
- `build.bat` copies the project-root `rates_override.json` into `build\` on each build, so the
  shipped build carries the latest rates.

---

## Data Sources & Accuracy

Rates sourced from: Canstar, Finder, Savings.com.au, Money.com.au, rba.gov.au, official bank websites.
**Embedded verification date: 17 December 2026** · current rates ride in `rates_override.json` (17 December 2026).

Note: Australian bank and comparison sites block default HTTP clients (they reject requests with no
browser User-Agent). The in-app live fetch sends browser headers to work around this, but parsed
rates are auto-detected and should be reviewed before saving. Always verify with your bank before committing.

**Government guarantee:** Australia's FCS (APRA) protects deposits up to **$250,000 per person per ADI**. BOQ, ME Bank, Virgin Money Australia, and BOQ Specialist are all the same ADI for FCS purposes.

---

## Disclaimer
Educational and informational purposes only. Not financial advice. Consult a qualified professional before making investment decisions. Rates variable — verify with your bank.

---

## Technical Details

| Item | Detail |
|---|---|
| Framework | .NET 8 WinForms, VB.NET, self-contained win-x64 |
| Config | `.config.json` beside the exe (profiles + API key) |
| Dependencies | None — no NuGet packages |
| AI model | `claude-sonnet-4-6` (Claude Sonnet 4.6) |
| XLSX export | Native Open XML writer — no Excel required |
| Icon | Embedded base64 — works in all publish modes |

---

## Version History

| Version | Date | Changes |
|---|---|---|
| **3.10.0** | 17 December 2026 | **Second live source + FCS/ADI awareness (roadmap items 5 & 12).** Fetch Live Rates now cross-checks savings.com.au against a second source (finder.com.au), with **finder** and **Cross-check** columns in the review grid flagging disagreements. The Results tab shows a **$250k-per-ADI FCS coverage warning** when your balance exceeds the guarantee, and flags recommendations that share a bank licence (CBA/Bankwest, BOQ/ME/Virgin, etc.). DB unchanged (DB_VERSION 3.3.1). |
| **3.9.0** | 17 December 2026 | **Honeymoon-churn optimiser (roadmap item 10).** New **Honeymoon-Churn Optimiser** button on the Analyse tab compares rotating through distinct 4-month intro accounts (new-customer eligibility) against holding the best no-hoops or ongoing-bonus account over 6/12/18/24 months — showing the winner, the dollar advantage, and the full rotation schedule. Respects your age + filters. Lump sum, monthly compounding; ignores monthly deposits and balance caps. DB unchanged (DB_VERSION 3.3.1). |
| **3.8.0** | 17 December 2026 | **Rate history / trend view (roadmap item 9).** New **Rate Trends** button on Settings plots any account's (or the market-best savings/TD) rate across the stored history snapshots as a hand-drawn line chart, with a direction summary and a "best time to lock" hint for TDs. Builds on the existing `rates_history.json` store; no new deps. DB unchanged (DB_VERSION 3.3.1). |
| **3.7.0** | 17 December 2026 | **Scheduled / assisted refresh (roadmap item 6).** The app now knows the RBA decision calendar (2027 schedule, hand-maintainable via `rba.meetings` in the override). New **Check for Updates** button on Settings shows rate age, the RBA cash rate, the next decision, and whether a refresh is due — with one-click Fetch. The header banner now also warns when an RBA decision has happened since your rates were set, not just on the 45-day age clock. DB unchanged (DB_VERSION 3.3.1). |
| **3.6.7** | 17 December 2026 | **Installer uses standard MUI2 theme** (app unchanged). Removed the custom navy page theme that kept leaving the finish-page checkboxes unreadable; the installer now uses standard white pages with black text (readable everywhere) while keeping the branded navy+gold bitmaps on the side panel and header. |
| **3.6.6** | 17 December 2026 | **Installer finish-page checkboxes fixed** (app unchanged). The 3.6.5 recolour passed `0x`-prefixed colours, which NSIS `SetCtlColors` silently ignores; now uses bare-hex colours on the checkbox handles read from the InstallOptions INI, so both finish-page checkboxes are readable. |
| **3.6.5** | 17 December 2026 | **Installer finish-page readability** (app unchanged). The two finish-page checkboxes rendered dark on navy because `MUI_TEXTCOLOR` doesn't reach them; a finish-page `SHOW` callback now recolours them to near-white via `SetCtlColors`. |
| **3.6.4** | 17 December 2026 | **Installer graphics** (app unchanged from 3.6.3). Replaced the dated, dithered stock NSIS wizard bitmap with clean branded 24-bit graphics — a gold building emblem on navy (`installer_assets/welcome.bmp` + `header.bmp`), compiled into `Setup.exe`. The old look came from `MUI_HEADERIMAGE` being enabled with no bitmap defined. |
| **3.6.3** | 17 December 2026 | **Display + hand-off polish.** Fixed blurry text on multi-monitor/high-DPI setups — `Sub Main` now calls `Application.SetHighDpiMode(PerMonitorV2)` with the conflicting manifest DPI entries removed (also clears the `WFAC010` build warning); the NSIS installer is `ManifestDPIAware`. The installer's finish page now opens a plain-ASCII **`Read Me First.txt`** instead of the UTF-8 `README.md` that rendered as garbled symbols; `README.md` also gained a UTF-8 BOM. |
| **3.6.2** | 17 December 2026 | **Market Snapshot age fix + real NSIS installer.** The "Best Ongoing Bonus" snapshot row was a hardcoded string that ignored your age; the whole snapshot is now computed live from the DB and filtered by your profile age + filters (so a 46-year-old no longer sees Westpac Life 18–40). New **`make_installer.bat`** builds `AustralianSavingsAnalyzer_Setup.exe` from `installer.nsi`, auto-installing NSIS via `winget` if needed — no manual NSIS setup. `installer.nsi` validated (clean compile). |
| **3.6.1** | 17 December 2026 | **Data correction — Westpac Life.** The General account was wrongly set to 6.20%; it is now the correct **5.50%** (0.10% base + 5.40% bonus, all ages, no cap). The 6.20% is a separate product, **Life Spend&Save**, which adds +0.70% on the first $150k and requires ages **18–40** + a linked Westpac Choice account + 20 card purchases/month — the age-tier entry is relabelled and age-capped at 40. Fixed in the embedded DB and `rates_override.json`. DB_VERSION → 3.3.1. |
| **3.6.0** | 17 December 2026 | Live term-deposit rates (roadmap item 2). **Fetch Live Rates** now also pulls term-deposit rates from `savings.com.au/term-deposits` (best-effort, never fails the run). The **Live Rate Review** dialog is now two tabs — **Savings** and **Term Deposits** — the TD tab showing live rate, a detected term hint, the current DB 12-month rate and the difference. **Apply to Analysis** writes matched TD rates into the `termDeposits` section of `rates_override.json` (headline rate → 12-month term) alongside savings + RBA, re-overlaid with no rebuild. Review-gated; nothing auto-applies. DB unchanged (DB_VERSION 3.3.0). |
| **3.5.0** | 17 December 2026 | Output & scenarios release (roadmap items 7–8). **Print / Save as PDF:** a Print/PDF button on the Results tab opens a branded, paginated print preview of the recommendations (profile, top savings + term deposits with projected 12-month interest, disclaimer) — choose *Microsoft Print to PDF* to save a PDF. Dependency-free (built-in GDI+/PrintDocument). **Compare Profiles:** a Compare All button on the Profiles tab shows every saved profile's top recommendation and projected outcome side by side. DB unchanged (DB_VERSION 3.3.0). |
| **3.4.0** | 17 December 2026 | Maintainability release (roadmap items 1–4). **Rate-freshness guardrail:** amber header banner + About "Data Age" row when rate data is >45 days old. **Rate Changes view:** new Settings button opens a dialog showing every rate that moved since the previous snapshot (▲/▼ deltas), backed by a new `rates_history.json`. **Override hardening:** implausible override values (≤0 or >15%) are rejected and counted instead of silently applied. **Installer finished:** `build.bat installer` now stamps the correct version, ships `rates_override.json`, cleans up on uninstall; README adds a non-technical hand-off + SmartScreen section. DB unchanged (DB_VERSION 3.3.0). |
| **3.3.0** | 17 December 2026 | Full market refresh for the +0.50% rate environment (RBA 4.35% → **4.85%**, hiked Sep & 4 Nov 2026, held 8 Dec). 24 leading savings accounts and 14 term deposits updated in the embedded DB and `rates_override.json`: honeymoon leaders now ~6.50% (ING Booster, Ubank, Rabobank 6.40%), best no-conditions 5.75% (AMP GO Save / Judo), best bonus 6.20% (Westpac Life 18–40, IMB 13–29), best 12mo TD 5.75% (Suncorp). DB_VERSION → 3.3.0, snapshot + RBA ticker updated, next meeting 9 Feb 2027. |
| **3.2.9** | 24 June 2026 | RBA cash rate now live-fetched (rba.gov.au) and runtime-overridable via the `rba` section of `rates_override.json` — Apply to Analysis persists it and refreshes the header, Market Snapshot, and About instantly; the rate also feeds the AI prompt. Removed the redundant "Show Database Rates" button (the Savings DB / Term Deposits tabs already list every rate). |
| **3.2.8** | 17 June 2026 | Tier 1.5: `rates_override.json` overlay — update rates at runtime without rebuilding (loaded at startup, copied into build by build.bat, today's rates shipped). "Apply to Analysis" button writes live-fetched rates into the override so recommendations use them. Multi-provider AI: Anthropic, xAI Grok, Groq (free), Google Gemini (free), OpenAI, or custom OpenAI-compatible endpoint. Fixed title-bar version (now from a single `APP_VERSION` constant). build.bat: log moved to `%TEMP%`, no pause / auto-close, re-entry throttle, opt-in installer. |
| **3.2.7** | 17 June 2026 | Live Rate Fetch (Tier 1): new "Fetch Live Rates" button pulls current rates from savings.com.au at runtime with a review-before-save dialog and persistent market snapshot — no rebuild needed. Fixed the savings.com.au 403 (default HttpClient had no browser User-Agent). Parser takes the highest rate per bank row (was grabbing base rate) and matches bank names at word boundaries. build.bat rewritten (single exit, ASCII-clean). Database unchanged at v3.2.6. |
| **3.2.6** | 16 May 2026 | Full database rebuild: Rabobank HISA 5.90% (was 5.65%), ING Accelerator 5.85% (was 5.65%), uBank Save 5.85% (was 5.60%), all 22 TDs updated post-RBA. Gateway Bank + Bank Australia now lead at 5.60% 12mo. Judo Bank confirmed 5.35% no conditions. Market snapshot updated. |
| 3.2.5 | 15 May 2026 | 4 new savings accounts added (Heartland MySavings, AMP GO Save, Easy Street Flex Saver, St George Maxi Saver). Rate check button renamed to "Show Database Rates". Honest description of what the button does. |
| 3.2.4 | 5 May 2026 | Profile save fixed (ProfileDto). Profiles grid dock order fixed. Export button gold tag. Rate label spacing. Gold grid row selection. RBA updated to 4.35%. Scraped rates persist. |
| 3.2.3 | 3 May 2026 | ConfigManager rewritten. Market snapshot updates after rate check. Config path fix. |
| 3.2.2 | 2 May 2026 | Icon embedded. Light/dark theme for results cards. Config path persistence fix. |
| 3.2.1 | 2 May 2026 | 8 VB.NET compiler errors fixed. |
| 3.2.0 | 2 May 2026 | Initial VB.NET WinForms release. 6-tab UI, 37 accounts, 22 TDs, Excel export, profiles, themes. |

---
*Australian Savings Account Analyzer — Desktop Edition*
*Educational use only · Not financial advice · Rates variable · Verify with your bank*
