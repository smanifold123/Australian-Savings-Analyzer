## v3.10.0 — 17 December 2026

Second live source + FCS/ADI awareness (roadmap items 5 and 12 — the last two open items). No database
change (DB_VERSION stays 3.3.1); no new dependencies.

### Item 5 — second live source + reconciliation
- **Fetch Live Rates** now also pulls a **second savings source** (finder.com.au) and cross-checks it
  against the primary (savings.com.au). The Live Rate Review's Savings tab gains a **"finder"** column
  and a **"Cross-check"** column that shows **✓ agree** or an amber **⚠ differ X.XX** when the two
  sources disagree by more than 0.10 pts — so a single page's proximity-parse mistake is easy to catch
  before applying. Best-effort: comparison sites are JS-heavy, so if finder returns nothing the run
  continues with no cross-check (the header says so).
- Engine: `LiveRateResult.Rates2` / `Source2Url` and a new `FetchSavingsSource2()` that reuses the
  proven `ParseLiveRates` extractor.

### Item 12 — FCS / $250k-per-ADI awareness
- The Results tab now shows an **amber guarantee-coverage warning** whenever your balance exceeds the
  **$250,000 FCS guarantee per ADI**: it states that amounts over $250k with one ADI aren't
  government-guaranteed, and how many **separate ADIs** you'd need (~$250k each) to stay fully covered.
- It also flags **shared bank licences** among your recommendations — e.g. Commonwealth Bank + Bankwest,
  or BOQ + ME + Virgin — because splitting a balance between brands on the same ADI licence adds no
  cover. Groupings are indicative (verify against APRA's ADI list).
- Engine: new `FcsInfo` module (`FcsCap`, `AdiGroupOf()`), covering the stable shared licences (CBA,
  Westpac Group, NAB, BOQ, Bendigo & Adelaide); unknown brands are treated as their own ADI.

---

## v3.9.0 — 17 December 2026

Honeymoon-churn optimiser (roadmap item 10) — the last of the three planned v3.7.x features. No database
change (DB_VERSION stays 3.3.1); no new dependencies.

### Churn optimiser
- New **"Honeymoon-Churn Optimiser"** button on the Analyse tab opens a dialog that compares three
  strategies over a chosen horizon (6/12/18/24 months) for a lump-sum balance (prefilled from your
  profile amount):
  1. **Honeymoon churn** — rotate through distinct intro ("honeymoon") accounts, highest intro rate
     first, each used once (new-customer eligibility), for its intro period; any leftover months park in
     the best no-hoops account.
  2. **Hold best no-hoops account** for the whole horizon.
  3. **Hold best ongoing-bonus account** for the whole horizon.
- Shows the **winner**, the dollar advantage of churning vs the best single account, and the full
  **rotation schedule** (each block's bank, rate, months, and interest), plus each strategy's total
  interest, end balance, and annualised effective rate.
- Respects the current profile's **age and Govt-only / Include-age-specific filters** (same eligibility
  rule as the recommendations, so e.g. a 46-year-old won't be offered an 18–40 intro account).
- Engine: new `ChurnOptimiser` module + `ChurnResult` / `ChurnStrategy` / `ChurnBlock` types; lump-sum
  monthly compounding via the existing `Calc.FutureValue`.
- **Honest scope:** models a lump sum with monthly compounding; it does **not** model monthly deposits or
  per-account balance caps, and it assumes you meet each account's monthly conditions and new-customer
  eligibility. Intro rates revert — the whole point of churning is to move before they do. Verify rates
  and eligibility with each bank.

---

## v3.8.0 — 17 December 2026

Rate history / trend view (roadmap item 9). No database change (DB_VERSION stays 3.3.1); no new
dependencies.

### Rate Trends
- New **"Rate Trends"** button on the Settings tab opens a trend viewer: pick **Market best (Savings)**,
  **Market best (Term Deposit)**, or **any individual account**, and see its rate plotted across the
  stored history snapshots as a hand-drawn GDI+ line chart (gold line + points, % gridlines, first/last
  date labels). No new charting dependency.
- A summary line reads the direction since the first snapshot (▲/▼/→, change in percentage points) and,
  for term deposits, adds a **"best time to lock"** hint — rising rates suggest waiting for a higher
  fixed rate; falling rates suggest locking a term now.
- Built directly on the existing history store (`rates_history.json` + `CaptureHistory()` from v3.4.0),
  which already records every account's rate per dated snapshot (last 12 kept). Trends fill in over time
  as rates are applied on different dates; the chart degrades gracefully with 0 or 1 snapshots.
- Engine additions: `RatesOverride.AccountTrend()` / `MarketBestTrend()` / `TrendSummary()` and the
  `TrendSeries` / `TrendPoint` types.

---

## v3.7.0 — 17 December 2026

Scheduled / assisted refresh (roadmap item 6). No database change (DB_VERSION stays 3.3.1); no new
dependencies.

### RBA-meeting-aware refresh advice
- The app now knows the **RBA decision calendar** (seeded with the 2027 schedule: 9 Feb, 23 Mar, 4 May,
  22 Jun, 10 Aug, 21 Sep, 2 Nov, 14 Dec — verify against rba.gov.au). It's hand-maintainable via a new
  optional `"meetings": ["yyyy-MM-dd", …]` array in the `rba` section of `rates_override.json`.
- New **"Check for Updates"** button on the Settings tab: shows your rate-data age, the RBA cash rate,
  the next scheduled RBA decision, and whether a refresh is advised — with a one-click **"Fetch Live
  Rates now"** straight into the existing review/apply flow.
- The header **staleness banner now also fires on the RBA signal**: if an RBA decision has occurred
  since your rates were last set (so the cash rate may have moved), it shows "⚠ RBA met *date* — refresh
  recommended", not just the >45-day age nudge. The stronger RBA reason takes priority over the age clock.
- Engine additions: `RbaInfo.MeetingDates` + `NextMeetingDate()` / `MeetingPassedSince()`, and
  `RatesOverride.RefreshAdvice()` / `RefreshAdviceShort()` / `RefreshAdvised`.

Note: an automatic Windows Scheduled-Task reminder (`schtasks`) was scoped as optional for this item and
is deferred — the in-app check covers the need, since the advice shows every time you open the app.

---

## v3.6.7 — 17 December 2026

Installer: dropped the dark theme for the stock MUI2 look. **App functionally identical to 3.6.3.**

- The custom navy page theme (`MUI_BGCOLOR`/`MUI_TEXTCOLOR`) kept leaving the finish-page checkboxes
  dark and unreadable, and MUI2 fights every attempt to recolour those specific controls. Removed the
  custom theme entirely: the installer now uses standard MUI2 pages — **white background, black text,
  readable everywhere**, including the two finish-page checkboxes.
- Kept the branded 24-bit graphics (gold building emblem on navy) on the welcome/finish side panel and
  the page header, so it still looks on-brand. Removed the now-unused `FinishShow` callback and the
  `InstallOptions.nsh` include.

---

## v3.6.6 — 17 December 2026

Installer finish-page checkboxes — actually fixed. **App functionally identical to 3.6.3.**

- The 3.6.5 recolour was a no-op: it passed colours as `0xE6EDF8` / `0x0B1D3E`, but NSIS `SetCtlColors`
  wants **bare hex** (`E6EDF8`, no `0x` prefix) — so nothing changed and the checkboxes stayed dark.
- Now reads each checkbox's window handle from the InstallOptions INI (`Field 4` = Run, `Field 5` =
  Show-Readme — confirmed against the MUI2 source) and `SetCtlColors` them to near-white on navy with
  bare-hex colours. Compiles with zero warnings.

---

## v3.6.5 — 17 December 2026

Installer finish-page readability. **App functionally identical to 3.6.3** (same exe, DB_VERSION 3.3.1).

- The two finish-page checkboxes ("Launch…" and "Open 'Read Me First'") rendered in dark text on the
  navy page because MUI2's `MUI_TEXTCOLOR` doesn't reach those controls. Added a finish-page `SHOW`
  callback (`FinishShow`) that reads the checkbox control handles and `SetCtlColors` them to the header
  text colour (near-white on navy) so they're readable. Required `!include InstallOptions.nsh` and the
  `INSTALLOPTIONS_READ` macro (the `MUI_INSTALLOPTIONS_*` forms were removed from MUI2).

---

## v3.6.4 — 17 December 2026

Installer appearance. **App is functionally identical to 3.6.3** (same exe, same DB_VERSION 3.3.1);
only the NSIS installer's graphics changed.

- Replaced the dated, dithered stock NSIS wizard bitmap with **clean, branded 24-bit graphics** that
  match the app — a gold classical-building emblem on a navy gradient (`installer_assets/welcome.bmp`
  164×314 and `installer_assets/header.bmp` 150×57). The welcome/finish side panel and the inner-page
  header now render crisply with no dithering.
- Root cause of the old look: `installer.nsi` enabled `MUI_HEADERIMAGE` but never defined a bitmap for
  it, and set no welcome/finish bitmap — so NSIS fell back to its default dithered image. Both are now
  defined. The bitmaps are compiled into `Setup.exe`, not installed on the target.
- Note: NSIS wizards are system-DPI-aware (via `ManifestDPIAware` from 3.6.3), not per-monitor-v2, so
  the one-time installer can still soften if dragged across monitors with different scaling. The app
  itself is per-monitor-v2 (3.6.3) and stays sharp.

---

## v3.6.3 — 17 December 2026

Display + hand-off polish. No database change (DB_VERSION stays 3.3.1); no new dependencies.

### Crisp rendering across monitors (DPI)
- The app declared PerMonitor-V2 DPI in the manifest but never called
  `Application.SetHighDpiMode` — the combination that leaves WinForms "DPI-aware" yet blurry when the
  window moves to a second monitor with different scaling (and the source of the `WFAC010` build
  warning). Fixed: `Sub Main` now calls `Application.SetHighDpiMode(PerMonitorV2)` first, and the
  conflicting DPI entries were removed from `app.manifest` so that call takes effect. Text stays sharp
  across mixed-DPI monitors, and the build warning is gone.
- The NSIS installer is now `ManifestDPIAware true`, so the Setup wizard itself renders crisply on
  high-DPI / multi-monitor setups.

### Readme opens clean (encoding)
- The installed `README.md` opened with garbled symbols — it was UTF-8 without a BOM, so editors
  auto-detected it as a CJK codepage. The installer's finish page now opens a new, plain-ASCII
  **`Read Me First.txt`** (end-user focused: getting started, refreshing rates, data location,
  uninstall) that renders correctly in any editor. `README.md` also gained a UTF-8 BOM so it's detected
  correctly if opened directly. Both are shipped by the NSIS installer and the zero-dependency
  `Install.bat`.

### Confirmed working
- Live **term-deposit** rates (v3.6.0) verified in the field: Fetch Live Rates populates the
  Term Deposits tab in the review dialog, and Apply writes them to the override.

---

## v3.6.2 — 17 December 2026

Market Snapshot age fix + turnkey NSIS installer. No database change (DB_VERSION stays 3.3.1);
no new dependencies.

### Market Snapshot respects your profile (bug fix)
- The **Best Ongoing Bonus** row in the Market Snapshot was a **hardcoded string** ("Westpac Life
  18–40 …") — it never read the DB or your age, so it headlined an age-restricted account a 46-year-old
  can't open. The whole snapshot (ongoing-bonus, no-hoops, and both TD rows) is now **computed live
  from the database** and **filtered by your profile age** and the Govt-only / Include-age-specific
  toggles, using the same age rule as the recommendations. It updates the moment you change the age or
  those filters, and after a live-rate apply. The honeymoon/no-hoops rows still show a saved live
  market snapshot when you have one.
- Net effect for an age outside 18–40: the snapshot now shows the best bonus account you can actually
  open (e.g. ING Maximiser 6.20%) instead of Westpac Life Spend&Save 18–40.

### Real NSIS installer, without hand-installing NSIS
- New **`make_installer.bat`**: builds `AustralianSavingsAnalyzer_Setup.exe` from `installer.nsi`. It
  locates `makensis` on PATH or in the standard NSIS folders, and if NSIS isn't present it offers to
  install it via **`winget install NSIS.NSIS`**, then compiles. Run `build.bat` first, then
  `make_installer.bat`.
- `installer.nsi` validated (compiles clean, zero warnings): fixed the Add/Remove "size" to ~158 MB,
  removed unused section-description macros, version default → 3.6.2.
- Two hand-off options now: the **NSIS Setup.exe** (machine-wide, Start Menu + Desktop shortcuts, shows
  in Add/Remove Programs) or the existing zero-dependency **`Install.bat`** (per-user, no admin).

---

## v3.6.1 — 17 December 2026

Data correction — Westpac Life. DB_VERSION → 3.3.1; no new dependencies.

- **Westpac Life (General)** was incorrectly set to **6.20%** with a 1.00% base and no caveats. The
  true General rate is **5.50% p.a.** (0.10% base + 5.40% standard bonus), all ages, no balance cap,
  linked Westpac Choice account required. Corrected in both the embedded DB and `rates_override.json`.
- The **6.20%** figure belongs to a *different* product — **Westpac Life Spend&Save** — which adds a
  **+0.70%** bonus on the first **$150,000** and requires **ages 18–40**, a linked Westpac Choice
  account, and **20 Debit Mastercard purchases/month**. The age-tier entry (previously mislabelled
  "18–29", age-capped at 34, $30k cap) is now **"Life Spend&Save (18–40 yo)"** with MaxAge 40 and the
  $150k Spend&Save cap, and its rate breakdown corrected (base 0.10% + 6.10% bonus).
- Effect: for profiles outside 18–40 (and for anyone comparing), Westpac Life now correctly shows
  **5.50%**, not the age-restricted 6.20%. Source: westpac.com.au, Dec 2026.

**Build tooling:** `build.bat` now uses an **atomic `mkdir` single-instance lock** instead of the old
check-then-write marker file. The marker had a race: two launches at the same instant both passed the
`if exist` check before either wrote the marker, so both ran — sharing one log and one `build\` folder,
and the loser printed a spurious `BUILD FAILED` even though the other instance produced a good exe.
`mkdir` makes the check-and-create one indivisible step, so a second concurrent (or rapid) launch is
refused cleanly. Also dropped the stale "v3.2" label from the build log/title. No app code or data
change — the built exe is identical.

---

## v3.6.0 — 17 December 2026

Live term-deposit rates release — roadmap item 2. No database change (DB_VERSION stays 3.3.0);
no new dependencies; single-file publish only.

### Live TD rates in the review dialog (item 2)
- **Fetch Live Rates** now also pulls **term-deposit** rates from `savings.com.au/term-deposits`,
  in addition to savings rates and the RBA cash rate. The TD fetch is best-effort and never fails
  the run — if the page is unreachable or the layout changed, savings results still show.
- The **Live Rate Review** dialog is now **two tabs — Savings and Term Deposits**. The TD tab shows
  Bank, live rate, a detected term hint (e.g. "12 month"), the current DB 12-month rate, the
  difference, and the page context for verification.
- **Apply to Analysis** now writes matched TD rates to the `termDeposits` section of
  `rates_override.json` (headline rate → the 12-month term, the canonical comparison term used across
  the app) alongside savings and RBA, then re-overlays onto the in-memory DB with no rebuild.
- Parser notes: proximity match over the built-in TD bank list, word-boundary bank matching, highest
  plausible rate in the bank's row, bounded 3.0–6.5%. Suggestions only — nothing auto-applies; you
  verify against the source before clicking Apply. (Cannot be unit-tested from the build sandbox,
  which can't reach the site; it mirrors the proven savings parser.)

### Housekeeping
- `APP_VERSION` → 3.6.0 (title bar + About); vbproj, Install.bat, build.bat and installer.nsi version
  strings updated to match.
- Roadmap items 5 (second live source + reconciliation) and 6 (assisted/scheduled RBA-day refresh)
  remain for a future release.

---

## v3.5.0 — 17 December 2026

Output & scenarios release — roadmap items 7 and 8. No database change (DB_VERSION stays 3.3.0);
no new dependencies.

### Print / Save as PDF (item 7)
- New **Print / PDF** button on the Results tab (next to Export to Excel). Opens a branded,
  paginated print preview of the current analysis: your profile, the top savings accounts and term
  deposits with projected 12-month interest and end balance, and the disclaimer.
- To save a PDF, pick **Microsoft Print to PDF** in the print dialog — no third-party library.
- Implemented with the built-in `System.Drawing.Printing.PrintDocument` + GDI'+' drawing in a new
  `ReportPrinter` class; multi-page output is handled automatically.

### Compare Profiles side by side (item 8)
- New **Compare All** button on the Profiles tab opens a comparison grid: for every saved profile it
  computes the top-ranked account and the projected outcome — savings over 12 months (including
  monthly deposits), term deposits over the profile's chosen term — showing Profile, Amount, Type,
  Best account, Rate, Interest and End balance.
- Uses the existing scoring and `Calc` engine; the canonical `TermDeposit.GetRate(term)` provides the
  TD rate per term.

### Housekeeping
- `APP_VERSION` → 3.5.0 (title bar + About); vbproj, Install.bat, build.bat and installer.nsi version
  strings updated to match.
- Roadmap items 2, 5, 6 remain for the next release (live-fetch expansion: TD rates in the review
  dialog, second source + reconciliation, assisted RBA-day refresh).

---

## v3.4.0 — 17 December 2026

Maintainability release implementing roadmap items 1–4, plus a finished installer for
non-technical hand-off. No database change (DB_VERSION stays 3.3.0).

### Rate-freshness guardrail (item 1)
- `AccountData.DB_DATE_ISO` added (machine-readable date); `RatesOverride.DaysOld()` / `IsStale`
  compute data age from the override `updated` date, falling back to the embedded DB date.
- When rates are older than ~45 days, the header subtitle turns amber and shows
  "⚠ rates N days old — refresh recommended"; the About panel gains a "Data Age" row.

### Rate Changes view (item 3) + history store (item 9 groundwork)
- Each time rates are applied, a dated snapshot of every account's rate is appended to
  `rates_history.json` (beside the exe; last 12 snapshots kept; same-date launches don't duplicate).
- New **View Rate Changes** button on the Settings tab opens a dialog listing every account whose
  rate moved since the previous snapshot, largest change first, with ▲/▼ deltas.

### Override hardening (item 4)
- Override values outside a plausible 0–15% range are now rejected (kept as embedded) and counted.
- `RatesOverride.OutOfRangeCount` + `Status` surfaced; the About "Rates Override" row notes any
  ignored values.

### Installer (distribution)
- **Zero-dependency installer added** (`Install.bat` / `Uninstall.bat`, copied into `build\` by
  build.bat): per-user install to `%LOCALAPPDATA%\Programs`, Start Menu + Desktop shortcuts,
  Add/Remove Programs entry, ships `rates_override.json`. Needs **no NSIS and no admin** — uses only
  built-in Windows tools. This is the recommended hand-off; NSIS is now optional.
- `installer.nsi` (classic Setup.exe, optional): version is passed from build.bat (`/DAPP_VERSION`),
  ships `rates_override.json`, welcome text corrected to 40 accounts, and uninstall removes
  `rates_override.json` / `rates_history.json` / `.config.json`. Only builds when NSIS is installed
  and you run `build.bat installer`.
- The build log (`%TEMP%\savings_analyzer_build.log`) is now also copied to `build\build.log` after a
  successful build, so it's findable next to the exe.
- README gains a "Giving the app to a non-technical user" section: Setup.exe hand-off, an unsigned
  **SmartScreen** note (More info → Run anyway; optional signtool step if a cert is obtained later),
  and a portable no-installer alternative.

### Housekeeping
- `APP_VERSION` → 3.4.0 (title bar + About); vbproj AssemblyVersion/FileVersion → 3.4.0.
- No new NuGet dependencies; single-file publish unchanged.
- Roadmap items 2, 5, 6, 7, 8 remain for the next release.

---

## v3.3.0 — 17 December 2026

### Full market rate refresh (first since the September & November 2026 RBA hikes)

The embedded database and `rates_override.json` are updated to the market as verified
17 December 2026. This is a full release, not a between-release override patch.

**RBA cash rate → 4.85% p.a.**
- Hiked in September and on 4 November 2026; **held at 4.85% on 8 December 2026** (unanimous).
- `RBA_RATE`, the `RbaInfo` defaults, the header ticker, the market snapshot and the AI prompt
  all now read 4.85%. Next Monetary Policy Board decision: **9 February 2027**.

**Savings accounts (24 leaders updated)**
- Honeymoon/intro leaders now ~6.50%: ING Savings Booster and Ubank Save (6.50% intro, 4 months),
  Rabobank HISA (6.40% intro → 4.30% ongoing), Bankwest Easy Saver (6.25%).
- Best ongoing no-conditions: **5.75%** — AMP GO Save and Judo Bank; Macquarie 5.50% (to $250k).
- Best ongoing bonus: **6.20%** — Westpac Life (18–40) and IMB Reward Saver (13–29); BOQ Future
  Saver (14–35) 6.25%; ING Maximiser 5.90%.

**Term deposits (14 providers updated)**
- Best 12-month: **Suncorp 5.75%** (Gateway + Bank Australia 5.65%).
- Macquarie leads short terms (3mo 5.25%, 6mo 5.45%); Judo leads long (24/36mo 5.60%, 60mo 5.65%).

**Housekeeping**
- `DB_VERSION` → 3.3.0, `DB_DATE` → 17 December 2026, `APP_VERSION` → 3.3.0 (title bar + About).
- Market snapshot panel rows and the "Current Market Rates" table in the README refreshed.
- No new NuGet dependencies; single-file publish unchanged; `rates_override.json` mirrors the
  embedded refresh and is copied into `build\` by `build.bat`.

---

## v3.2.9 — 24 June 2026

### RBA cash rate: live fetch + runtime override

The RBA cash rate, decision date, and next-meeting note are no longer hardcoded in the UI.
They now flow from a single `RbaInfo` holder that is:

- **Overlaid at startup** from a new optional `rba` section in `rates_override.json`
  (`rate`, `asOf`, `nextMeeting`, `note`, `environmentDate`) — so you can update the cash rate
  and meeting schedule without rebuilding.
- **Fetched live**: "Fetch Live Rates" now also pulls the current cash rate from rba.gov.au
  (best-effort, never fails the run) and shows it in the Live Rate Review dialog. **Apply to
  Analysis** writes the cash rate into the override's `rba` section and refreshes the header
  ticker, the Market Snapshot RBA row, and the About panel immediately.
- The numeric rate also feeds the AI commentary prompt, so AI analysis uses the current rate.

The shipped `rates_override.json` now reflects the cash rate held at 4.35% on 16 Jun 2026 with the
next decision on 11 Aug 2026.

> Note: the meeting *schedule* is a fixed RBA calendar and isn't scraped — keep `nextMeeting` in
> the override file. Everything else (the rate itself) can come from the live fetch.

### "Show Database Rates" button removed

It duplicated the Savings DB / Term Deposits tabs (which already list every embedded rate), so it's
gone. "Fetch Live Rates" now sits on its own in the Settings panel. The Settings log still shows the
database summary and override status.

### Notes

- App version → **3.2.9**. Embedded DB stays at 3.2.6 (16 May 2026); current rates ride in the
  override and the live fetch.
- Still no new NuGet dependencies.

---

## v3.2.8 — 17 June 2026

### Tier 1.5 — Runtime rate overrides (update rates without rebuilding)

The app now reads a `rates_override.json` file beside the exe at startup and overlays its
values onto the embedded database. This is the authoritative way to keep rates current
between releases — no recompile needed.

- **`rates_override.json` loader.** Keyed by account Id (see `AccountData.vb`); every rate
  field is optional (`MaxRate`, `BaseRate`, `BonusRate`, `IntroRate`, `PostIntroRate` for
  savings; `R3`–`R60` for term deposits). Rates are `Double` fractions (`0.0575` = 5.75%).
  Malformed or missing files are ignored — the embedded database stays intact.
- **"Apply to Analysis" button** added to the Live Rate Review dialog. After a live fetch,
  this writes the matched rates into `rates_override.json` and reapplies them immediately, so
  recommendations use the live values (previously the live fetch only updated the snapshot panel).
- **Today's rates shipped.** A `rates_override.json` with rates verified 17 June 2026 is now
  included and copied into `build\` by `build.bat`. The About panel shows the override status.

### Free / alternative AI providers

The AI commentary feature is no longer Anthropic-only. Settings now has a **provider
selector** supporting Anthropic (Claude), xAI (Grok), Groq, Google Gemini, OpenAI, and any
custom OpenAI-compatible endpoint.

- Free options: **Groq** and **Google Gemini** both offer free tiers.
- Anthropic uses its native `/v1/messages` API; all other providers use the OpenAI-compatible
  `/chat/completions` shape (Bearer auth). Provider, model, and base URL persist in `.config.json`.
- Presets auto-fill the base URL and a sensible default model; **Test** validates the selected
  provider. The `sk-ant-` key check now applies only when Anthropic is selected.

### Notes

- App version → **3.2.8**. Embedded DB stays at **3.2.6** (16 May 2026); current rates ride in
  the override file, surfaced as "Rates Override" in About.
- **Rates-override date now shown consistently:** when an override is active, the header subtitle shows "Rates: {override date}", and both the header and the About "Rates Override" row refresh after **Apply to Analysis** (previously they kept the startup values while the log showed the newer applied date/count).
- Still no new NuGet dependencies — provider calls use built-in `System.Net.Http`.
- **Version display fix:** the window title bar previously showed `DB_VERSION` (3.2.6) instead of the app version. Added a dedicated `APP_VERSION` constant in `AccountData.vb`; the title bar, both header subtitles, and the About "Version" row now all read from it, so they can't drift apart again. (DB version stays separate and still shows 3.2.6.)
- **build.bat hardened:** writes its log to `%TEMP%\savings_analyzer_build.log` (not the project folder, so an editor/file-watcher can't re-trigger on it); deletes the old exe before publishing so success/failure is unambiguous; NSIS installer is opt-in (`build.bat installer`); no `pause` prompt (the window auto-closes), and a re-entry throttle refuses to start if the script was already launched seconds earlier. If a build *loop* persists, the cause is external (an IDE build/watch task or wrapper relaunching it) — run build.bat from a plain Command Prompt with no editor open.
- Verify provider model names against each vendor's current list (they change); the model field
  is editable.

---

## v3.2.7 — 17 June 2026

### Live Rate Fetch (Tier 1) — in-app rate checking without a rebuild

The app can now pull current rates from savings.com.au at runtime, review them against
the built-in database, and persist a market snapshot — no recompilation required.

**What changed:**

- **New "Fetch Live Rates" button** (Settings tab, beside "Show Database Rates"). Performs
  a live HTTP request to savings.com.au and parses the current rate table.
- **Fixed the 403 problem.** The previous failure was *not* hard bot-blocking — the default
  .NET `HttpClient` sends no browser `User-Agent`, which the site rejects. `FetchLiveRates()`
  now sends real browser headers (`User-Agent`, `Accept`, `Accept-Language`) plus gzip/deflate
  decompression. Result: HTTP 200 with the full page (~1.0 MB).
- **Review dialog before anything is saved.** Fetched rates appear in a modal grid
  (Bank · Live Rate · Type · DB Rate · Diff · page Context). Nothing is applied unless you
  click *Save as Market Snapshot*.
- **Snapshot persistence.** Saving writes the top intro + top ongoing rate into
  `.config.json` via the existing `ScrapedSnapshot`, so the header and Market Snapshot panel
  show live data on next launch. Manual `AccountData.vb` editing remains the fallback.

**Parser notes:**

- Bank names are matched at word boundaries (so "ING" no longer matches inside "savings").
- Takes the **highest** plausible rate within a bank's row, not the first — comparison
  tables list Base Rate before Max Rate, so the first match was the base rate (this is why
  early testing showed Rabobank at 3.45% instead of 5.35%).
- Sanity-bounded to 3.0–7.5%; results are auto-detected by proximity and meant for review,
  not blind trust.

### Build script

- **`build.bat` rewritten.** Removed the duplicate "BUILD SUCCEEDED" banner, consolidated to
  a single exit path, added `setlocal`, and stripped all non-ASCII characters (the em-dash /
  box-drawing glyphs were rendering as mojibake under non-UTF-8 codepages).

### Notes

- App version → **3.2.7**. Database version unchanged at **3.2.6** (16 May 2026) — this
  release adds a feature, not new rate data.
- No new NuGet dependencies (live fetch uses built-in `System.Net.Http`).

---

## v3.2.6 — 16 May 2026

### Full Database Rebuild — Savings & Term Deposits

**Sources:** Canstar (15/05/2026), Finder (15/05/2026), Savings.com.au (16/05/2026), Money.com.au (15/05/2026), official bank websites.

**Savings accounts updated (40 total):**

| Account | Old Rate | New Rate | Notes |
|---|---|---|---|
| Rabobank HISA | 5.65% intro | **5.90% intro** | Highest in market — 4 months, up to $250k |
| ING Savings Accelerator | 5.65% intro | **5.85% intro** | From 15 May 2026, reverts to 4.80% |
| uBank Save Account | 5.60% intro | **5.85% intro** | From 12 May 2026, requires Spend account |
| Judo Bank Personal Savings | 5.35% | **5.35% confirmed** | No conditions — market leader ongoing |
| ING Savings Maximiser | 5.50% | **5.50% confirmed** | With conditions |
| Suncorp Growth Saver | 5.50% | **5.50% confirmed** | From 15 May |
| Westpac Life (18-34) | 5.50% | **5.50% confirmed** | Up to $30k |
| CommBank NetBank Saver | 5.00% intro | **5.20% intro** | Special offer, limited time |
| NAB iSaver | 5.00% intro | **5.25% intro** | From 11 May |
| Macquarie Savings (intro) | 5.00% | **5.10% 4mo** | Then 4.25% ongoing |
| MyState Hello Saver | 5.15% | **5.40% intro** | From 14 May |
| AMP GO Save | 5.10% | **5.10% confirmed** | No conditions, up to $500k |
| ANZ Plus Save | ~4.75% | **4.95% confirmed** | No conditions ongoing |

**Term deposits updated — all 22 providers:**

| Provider | Old 12mo | New 12mo | Notes |
|---|---|---|---|
| Gateway Bank | 5.60% | **5.60% confirmed** | Market leader (equal) |
| Bank Australia | 5.60% | **5.60% confirmed** | Market leader (equal), from 20 May |
| Heartland Bank | 5.55% | **5.55% confirmed** | Top-tier, up to $1M |
| Rabobank | 5.55% | **5.50%** | Slight correction |
| Great Southern Bank | 5.55% | **5.50%** | Update |
| Judo Bank | 5.35% | **5.35% confirmed** | Finder Award winner 2026 |
| ANZ | 5.25% | **5.25% confirmed** | Best of big 4 |
| CommBank | 5.20% | **5.20% confirmed** | Special offer |
| NAB | 5.05% | **5.05%** | Effective 11 May |
| Westpac | 5.05% | **5.05%** | Special offer existing customers |
| Bendigo Bank | 5.10% | **5.10% confirmed** |  |
| All others | varied | +0.25% applied | Standard RBA pass-through |

**Market snapshot updated:**
- Best Honeymoon: 5.90% (was 5.65%)
- Best TD 12mo: 5.60% Gateway + Bank Australia (was 5.40% Heartland)

---

## v3.2.5 — 15 May 2026

### Database & Features
- 4 new savings accounts: Heartland MySavings (5.00% no conditions), AMP GO Save (5.10%), Easy Street Flex Saver (5.00%), St George Maxi Saver (5.10% intro 6mo)
- Rate check button renamed "Show Database Rates" — accurate description of what it does
- Fixed misleading "contact the developer" message — now shows where to verify rates yourself

---

## v3.2.5 — 15 May 2026

### Database Updates (verified 15 May 2026)
**Savings accounts — 40 total (3 new):**
- New: **Heartland Bank MySavings** — 5.00% p.a. no conditions, tiered up to $2M, min age 14 (launched Feb 2025, raised with RBA hikes)
- New: **AMP Bank GO Save** — 5.10% p.a. no conditions, up to $500k, from 11 May 2026
- New: **Easy Street Flex Saver** — 5.00% p.a. no conditions, up to $3M, from 13 May 2026
- New: **St George Maxi Saver** — 5.10% p.a. intro 6 months (new customers), reverts to 1.25%, linked account + $50/mo required
- Updated: ING Savings Accelerator 5.85% (was 5.65%), ING Savings Maximiser 5.50% (was 5.25%), MyState Hello Saver 5.40% (was 5.15%), Suncorp Growth Saver 5.50% (was 5.25%)

**Term deposits — all 22 providers updated post-RBA hike:**
- Heartland Bank TD 12mo: **5.55%** (was 5.40%) — confirmed market leader
- Gateway Bank 12mo: 5.60%, Bank Australia 12mo: 5.60%
- ANZ 12mo: **5.25%** (was 4.75%) — major correction
- CommBank 12mo: **5.20%** special offer (was 5.10%)
- Bendigo Bank 12mo: **5.10%** (was 4.75%) — major correction
- All other providers updated ~+0.25% in line with RBA hike
- Rabobank 5yr: 5.70% confirmed (largest balance tiers)
- DB_DATE updated to 15 May 2026

### Bug Fixes
- **Rate check button** — renamed from "Scrape Live Rates Now" to "Check Rate Database". Now honestly shows a connectivity test result + top 8 DB rates. Previous scraper was broken: all AU comparison sites (savings.com.au, finder.com.au, canstar.com.au) return HTTP 403 to non-browser requests, and the naive regex was picking up wrong bank rates from comparison tables (e.g. Heartland showing 5.65% — that was Rabobank's rate appearing nearby in stripped HTML).

### Why the old scraper failed
Australian financial comparison sites use bot-blocking (Cloudflare, custom 403) and JavaScript rendering — the actual rate data is injected by JS after page load, not present in the raw HTTP response. A desktop app cannot reliably scrape these sites without a full browser engine.

---

# Australian Savings Account Analyzer — Changelog

---

## v3.2.4 — 5 May 2026

### Bug Fixes
- **Profile save finally fixed** — root cause identified as `System.Text.Json` VB.NET `Decimal` serialization bug. Introduced `ProfileDto` class using `Double` for monetary fields (`Amount`, `MonthlyDeposit`) with explicit `CDbl`/`CDec` conversion. Profiles now persist correctly across sessions.
- **Profiles grid renders correctly** — fixed WinForms dock order in Profiles tab. Grid (`DockStyle.Fill`) must be added before heading/button bars (`DockStyle.Top`); reversed order caused header to overlap grid, hiding all rows.
- **Export to Excel button disappears on theme switch** — `ApplyThemeToContainer` identified gold buttons by `BackColor` comparison which is unreliable after rendering. Fixed by tagging gold buttons with `.Tag = "gold"` in `StyleGoldButton()`; theme switcher now checks tag and skips those buttons entirely.
- **Rate label text overlap ("Verified · Base" hidden under rate)** — Georgia 20pt font renders ~30px tall but `y += 32` left only 2px clearance. Increased to `y += 40` for savings cards and `y += 44` for TD cards.
- **Grid row selection invisible in light theme** — selection colour was `BgElevated` (slightly lighter navy), invisible against white background. Changed to **gold background / navy text** for all grids in both themes.

### New Features
- **Explicit Save Profile button** — added to Analyse tab below the Analyse button; saves current form values immediately without needing to run an analysis. Profile count shown in Profiles tab heading ("Saved Profiles — 2 saved").
- **Scraped rates persist across sessions** — `ScrapedSnapshot` class stores last-scraped date, top honeymoon rate, and top ongoing rate in `.config.json`. Restored on next launch via `RestoreSnapshot()`.
- **Market snapshot updates after scraping** — named labels (`lblSnapshotRate0–5`, `lblSnapshotSub0–5`, `lblSnapshotDate`) update live after a successful scrape. "Scraped" wording replaced with clean date/time format.
- **RBA Cash Rate updated to 4.35%** — RBA raised rates 25bp on 5 May 2026 (8-1 vote). Updated `AccountData.RBA_RATE`, header ticker, Market Snapshot RBA row, About panel, DB_DATE, and README. RBA row always restores to confirmed current rate on launch.
- **About panel layout fixed** — right-side value labels now use a single `rightCard.Resize` handler that repositions all labels correctly. Previous per-row `Resize` handlers never fired because child panels started at width=0.
- **Comprehensive README** — full rewrite covering: quick start, how the database works, account categories, scoring engine and formulas, tab-by-tab usage guide, AI Fund Manager (what it adds, cost, setup), data sources, government guarantee details, technical specs.

### Data Updates
- RBA Cash Rate: **4.10% → 4.35%** (raised 5 May 2026, 8-1 board vote)
- DB_DATE updated to 5 May 2026
- Next RBA meeting: June 2026 (further hikes forecast to 4.70% by end 2026)

---

## v3.2.3 — 3 May 2026

### Bug Fixes
- **`Application.StartupPath` not available in Engine.vb** — `System.Windows.Forms.Application` not in scope outside WinForms context. Replaced with `Directory.GetCurrentDirectory()` fallback.
- **`Private Shared` invalid in Module** — `Shared` keyword is meaningless inside VB.NET Modules (everything is already implicitly shared). Removed from config path function.
- **ConfigManager rewritten** — replaced fragile `JsonNode` mutation with strongly-typed `ConfigData` class. `Public` visibility required for `System.Text.Json` reflection.
- **API payload JSON** — replaced `Dictionary(Of String, Object)` serialization (caused boxing issues) with explicit JSON string construction using `JEsc()` helper.
- **API Test button** — rewrote to use direct `HttpClient` POST instead of full `CallApi` path (which tried to parse response as JSON, failing on plain text responses).

### New Features
- **Market snapshot rows update after scraping** — named `lblSnapshotRate0/1` and `lblSnapshotSub0/1` labels update with live scraped bank names and rates.
- **Config file path shown in Settings** — log box shows exact path of `.config.json` for debugging persistence issues.
- **`Environment.ProcessPath` for config path** — uses actual exe location rather than temp extraction directory, ensuring config persists between runs in single-file publish mode.

### Data Updates
- RBA Cash Rate messaging updated to reflect May 5 decision probability.

---

## v3.2.2 — 2 May 2026

### Bug Fixes
- **Icon not showing** — single-file publish mode extracts to a temp directory that changes every run. Icon now embedded as base64 string in source code, loaded from `MemoryStream` at runtime — no file path lookup needed.
- **Light theme results cards dark** — `AddMetricRow`, `AddRec`, `AddCardHeading`, `AddFieldLabel`, `AddField` all used hardcoded `Theme.White`, `Theme.TextMuted`, `Theme.BgElevated`. Replaced with `ThemeState.CurText`, `ThemeState.CurMuted`, `ThemeState.CurCard`.
- **Theme toggle re-renders results** — `OnThemeToggle` now calls `ShowResults()` to rebuild dynamic controls fresh rather than attempting to recolour them in-place.
- **Config path persists** — `ResolveConfigPath()` now uses `Environment.ProcessPath` (actual exe directory) as priority, avoiding temp-dir config loss.
- **Version mismatch in title bar** — hardcoded `"v3.2"` replaced with `$"v{AccountData.DB_VERSION}"`.

### New Features
- **Light/dark theme toggle fully working** — `ApplyThemeToContainer` recursively walks all form controls updating backgrounds, text colours, grid styles, and button colours per theme.
- **Live Rate Scraper (no API key)** — `ScrapeCurrentRates()` fetches from savings.com.au and canstar.com.au using realistic browser User-Agent. Parses 20 known bank names and nearby rate patterns. Falls back to second source if fewer than 3 results.
- **Header banner updates after scrape** — turns green with `Rates verified: [date]`.

---

## v3.2.1 — 2 May 2026

### Bug Fixes (all compiler errors)
- **BC30481/BC30460** — `MainForm` split across two files without `Partial` keyword. Added `Partial` to both `MainForm_Part1.vb` and `MainForm_Part2.vb`. Added `End Class` to Part1.
- **BC36637** — `??(i)` C# null-coalescing operator invalid in VB.NET. Replaced with explicit `If ... IsNot Nothing` blocks and `CType(..., JsonArray)(i)` indexing.
- **BC30201** — `For Each step In steps` — `step` is a reserved VB.NET keyword (used in `For i = 0 To 10 Step 2`). Renamed loop variable to `stepText` in both files.
- **BC30002** — `Imports System.Text.Json.Linq` doesn't exist. Changed to `System.Text.Json.Nodes`.
- **BC30451 'Path'** — missing `Imports System.IO` in MainForm_Part1.vb.
- **BC30456 StyleGoldButton/StyleComboBox** — Theme module methods renamed from short forms (`Gold`, `Cmb`) to full names matching MainForm calls.
- **BC30040** — `Get : Return x : End Get` single-line property bodies invalid. Expanded all to multi-line.
- **BC30205/BC30087** — Single-line `If condition Then value` chained with `ElseIf` on next line invalid. Converted to proper block `If ... Then / ElseIf ... Then / End If`.
- **vbNewLine obsolete** — replaced all `vbNewLine` with `Environment.NewLine`.
- **BC30593 Private Shared** — `Shared` invalid inside Module. Removed.

---

## v3.2.0 — 2 May 2026 (Initial Desktop Release)

### New Application
Complete rewrite from web PWA to standalone VB.NET WinForms desktop application.

### Features
- **6-tab UI**: Analyse, Results, Savings DB, Term Deposits, Profiles, Settings
- **37 savings accounts** + **22 term deposit providers** embedded as VB.NET arrays
- **Scoring engine** — filters by age, government guarantee, conditions preference; ranks by effective interest; deduplicates by banking group
- **Term deposit support** — 8 term lengths (3, 6, 9, 12, 18, 24, 36, 60 months); full rate matrix display
- **Results cards** — top 3 recommendations with rate, conditions, metrics, action steps, honeymoon reminders, ADI guarantee status
- **Excel export** — 4-sheet workbook (analysis, savings DB, TD matrix, all accounts ranked)
- **Profile save/load** — JSON persistence via ConfigManager
- **Navy + gold theme** — matching web PWA aesthetic
- **Light/dark theme toggle** — ☀/🌙 button in header
- **NSIS installer script** — Modern UI, Start Menu + Desktop shortcuts, uninstaller
- **build.bat** — logs to `build.log`, checks .NET SDK, runs `dotnet publish`, optional NSIS
- **No external packages** — native XLSX writer (Open XML), System.Text.Json for config/API, System.Net.Http for scraping and API calls
- **Self-contained** — single win-x64 exe (~160MB), no runtime required on target machine

### Financial Formulas
- Monthly: `(balance × rate) / 12`
- Annual compound: `balance × ((1+r/12)¹²−1)`
- Future value with deposits: `P×(1+r)ⁿ + PMT×((1+r)ⁿ−1)/r`
- Term deposit simple: `principal × rate × (months/12)`

---

## v3.0.x — April 2026 (Web PWA)

Web-based Progressive Web App built with HTML/CSS/JavaScript.

- 37 savings accounts + 18 term deposit providers
- Claude AI fund manager commentary (Anthropic API)
- PWA offline support, light/dark theme, Excel export (SheetJS)
- `launch.bat` with local server, Python GUI launcher
- Fixed: infinite loop from duplicate `DOMContentLoaded` handlers
- Fixed: UNC path issues in `launch.bat`
