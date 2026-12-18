# Banyan — Product Requirements Document (PRD)

| Field | Value |
|---|---|
| Document | Banyan PRD |
| Version | v2.3 |
| Status | **Approved by Vaibhav Khanna, 19 Dec 2026** (final approved version; sign-off record in §16). OQ-33, OQ-34 and OQ-36 stay with Bolt for the tech spec |
| Owner / author | Atlas (Product Manager) |
| Approver | Vaibhav Khanna (CEO, Roro; sole user) |
| Team | Pixel (design), Nova (frontend, `banyan-web`), Bolt (backend, `banyan-api`, Python/FastAPI), Sentinel (QA) |
| Date | 19 Dec 2026 |
| Supersedes | Banyan PRD v2.2 (16 Dec 2026), which superseded v2.1 (16 Dec 2026), v2.0 (18 Oct 2026) and v1.0 and v1.1 (NIFTY 500 daily-ranking dashboard with 0–100 scores) |
| Related documents | CR-01 feasibility study (`docs/banyan-cr01-feasibility-v1.0.md`, Bolt). Its universe counts and liquidity figures still apply; its NSE/BSE file, filing and announcement sources are **superseded by D-10**. Atlas's broker-API and hosting research (§10.1–§10.4, checked 16 Dec 2026). The banyan-api tech spec, banyan-web tech spec, design spec and test plan (v1.x) are **out of date** and need new versions that match this PRD. Team reviews of v2.2 were posted in the Product Team group chat on 16 Dec 2026: Nova (frontend) and Sentinel (QA), whose points are folded into this version, and Bolt (backend) and Pixel (design; `docs/banyan-prd-v2.2-design-review.md`), whose points go into the tech specs and the design spec (§15.3). |

> **Precedence.** This PRD is the source of truth for product scope and decisions. Bolt's tech spec (`banyan-api`) is the source of truth for data sources, data model, formulas still marked TBD here (DCF, the rebound trigger, confidence), and the API contract, once it is updated to v2.x. Items marked **Decided** in §14 and §15 must appear in the tech specs before they are signed off.

> **Not investment advice.** Banyan is a private, internal research tool for one person. It does not place orders and is not offered to anyone else.

---

## 1. Overview

**Banyan** is a private stock-alert tool for Indian equities with one user, Vaibhav Khanna. He doesn't want to open a dashboard every day or get daily nudges. Banyan watches the whole listed market in the background and **messages him on Telegram only when it judges there is a real buy opportunity**. It then follows each trade until it closes.

**How it works.**
1. **Screen.** Every listed NSE and BSE stock is checked against Vaibhav's **hard rules** (for example market cap, Graham Number, DCF value, Piotroski F-score). A stock that fails any enabled rule never gets an alert.
2. **Watch.** Stocks that pass every rule go on a **watchlist**.
3. **Trigger.** Banyan sends an alert only when a watchlist stock shows a **rebound signal** (for example the price reclaims its 20- or 50-day average on above-average volume), so it isn't catching a falling knife, and only when the risk/reward is acceptable.
4. **Follow up.** For open trades, Banyan sends follow-ups for target hit, stop-loss hit, a sell-early nudge when the reason for the trade breaks, and the 4-week time stop.
5. **Keep score.** Banyan keeps two track records: its own (every alert) and Vaibhav's (the trades he took).

**MVP focus:** swing trades in small caps, aiming for about +15% in 2 to 4 weeks. Long-term picks, monitoring his holdings and penny stocks are later phases (§13).

### 1.1 What changed from v1.x
| v1.x (superseded) | v2.0 |
|---|---|
| NIFTY 500, NSE only | All listed NSE + BSE stocks, deduped by ISIN; alerts focus on small caps |
| Daily ranked BUY/HOLD/AVOID list with 0–100 scores | No daily list and no score: hard rules, then a watchlist, then a rebound trigger, then an alert |
| Explicitly no alerts | Telegram alerts are the main interface |
| 3-year price backfill, weekly fundamentals snapshot | Long price history plus **point-in-time** fundamentals history |
| No backtesting | Backtest gate plus paper trading before any live alert |
| Dashboard is the product | Dashboard supports the alerts: open and past alerts, track records, rules, watchlist, stock detail |

The v1.x conventions (story, requirement and risk IDs, gates, Definition of Ready and Done, versioning, the SEBI risk R-01, the private repos, the free-only policy, the disclaimer) carry over.

### 1.2 What changed from v2.0
| Area | v2.0 | v2.1 |
|---|---|---|
| Data source (OQ-01, R-02) | Open: accept NSE terms risk, use a broker API, or license data | **Decided (D-10):** market data from a broker data API; NSE and BSE are never contacted. Upstox is primary (₹0); Kite Connect (₹500/month) and Dhan (₹499 + taxes/month) are paid fallbacks needing approval |
| Fundamentals sourcing | Point-in-time from parsed NSE XBRL filings | From the broker fundamentals API; **gap:** no filing dates, so figures count as public 45 days after a quarter end and 60 days after a year end (D-15); limited depth (§10.2) |
| Hosting (OQ-16) | Open | **Decided (D-11):** ₹0 architecture on Firebase Spark, GitHub Actions and the Telegram Bot API (§10.3) |
| Price rules (OQ-13) | Proposed | **Decided (D-12):** price rules checked at entry only |
| Open questions | 30 open, with proposed defaults | All 30 decided on 16 Dec 2026 (§15); 6 new open questions (OQ-31–OQ-36) from the data and hosting gaps |
| Risks and requirements | R-01–R-13, FR-01–FR-38, NFR-01–NFR-14 | Same IDs, reworded where needed; added R-14–R-18, FR-39–FR-44, NFR-15–NFR-16 |

### 1.3 What changed from v2.1
| Area | v2.1 | v2.2 |
|---|---|---|
| Backtest fundamentals dating (OQ-31) | Open: approximate as-of dates proposed | **Decided (D-15):** a figure counts as public 45 days after a quarter end and 60 days after a financial year end, never the period end itself; Banyan saves its own dated snapshots from day one (FR-45) |
| Delisted stocks (OQ-32) | Open: accept the bias or find a source | **Decided (D-16):** cannot be covered; every backtest report discloses survivorship bias (FR-46) and the go-live gate needs an extra safety margin. **Margin values are proposed, not yet signed off** (§13.4, OQ-37) |
| Broker account (OQ-35) | Open | **Decided (D-17):** the existing Upstox account in Vaibhav's wife's name, with her consent, for Phases 0 to 2; Vaibhav opens his own before or at go-live. Added risk R-19 and the Phase 0 preconditions (§13.5), including that the account must not be inactive |
| IDs | Up to R-18, FR-44, D-14, OQ-36 | Added R-19, FR-45 to FR-48, D-15 to D-17, OQ-37; amended D-03, R-04, R-14, FR-04, FR-05, FR-31, FR-43, NFR-04 |


### 1.4 What changed from v2.2
| Area | v2.2 | v2.3 (approved) |
|---|---|---|
| Status | Ready for team review | **Approved by Vaibhav Khanna, 19 Dec 2026** (§16) |
| Gate safety margin (OQ-37) | Margin values proposed, awaiting sign-off | **Approved by Vaibhav on 16 Dec 2026:** win rate at least the bar + 5 percentage points; maximum drawdown at most 0.8 × the limit (D-19, §13.4) |
| Frontend review (Nova) | Server-style login wording; access rules not spelled out | Login reworded for Firebase Authentication (US-01, FR-01); allow-list by user ID (UID), sign-ups off, App Check on (FR-41, NFR-07, NFR-08); no private data in hosted files (NFR-08); Firestore rules validate the rule format and rule-set saves are atomic (US-02, FR-11); dashboard edits limited to status, fill price and quantity on open alerts (US-07, FR-22); Telegram link tested in the phone's normal browser (US-11 AC4). Nova's items 3, 7 and 9 go to the tech specs (§15.3) |
| QA review (Sentinel), 12 points | First usable day, Covid deadlines, restatements, TTM EPS and Piotroski availability, history length, hold-out period, drawdown sizing, minimum alert counts, overlapping runs, missed polls, test bot and allow-list key not pinned | All 12 folded in: FR-04 and §8.7 (first usable day with worked examples; Covid-extended deadlines; TTM EPS and Piotroski availability), FR-46 (restatement disclosure), FR-31, FR-47 and US-13 AC5 (unseen hold-out period), FR-49 (one run at a time and backups), FR-50 (missed poll shown within 24 hours), FR-51 (separate test bot and chat), FR-52 (minimum alerts per confidence level), NFR-17 (drawdown model), FR-41 (allow-list by user ID), and the short-history check in OQ-11, R-14 and the Phase 0 gate |
| Fundamentals history depth | "About 4 years" from Upstox samples | Vaibhav expects full history. The Phase 0 spike measures the real depth, including small caps. If it is short, Upstox stays primary and the team finds a **free** second source for older financials and brings options to Vaibhav before the backtest pass bar is set (§10.2, R-14, OQ-11) |
| Product name | "Banyan" | Banyan stays the working name; the name is still open, with a shortlist of EquityWits, Cedwyn and Radryn (D-20, OQ-38) |
| Team reviews | — | Nova and Sentinel reviewed v2.2 and their points are in this version. Bolt and Pixel also posted v2.2 reviews on 16 Dec 2026; their points go into the tech specs and the design spec (§15.3) |
| IDs | Up to R-19, FR-48, NFR-16, D-17, OQ-37 | Added D-18 to D-20, FR-49 to FR-52, NFR-17, OQ-38, §8.7 and §15.3; IDs from v2.2 unchanged |


## 2. Goals and non-goals

### 2.1 Goals
- **G1 — Signal, not noise.** Alert only on setups that pass every enabled hard rule, show a rebound and have acceptable risk/reward. No daily digests and no "nothing today" messages.
- **G2 — Actionable alerts.** Each alert contains everything needed to decide: entry, stop-loss, target, confidence, liquidity, reasons and a link to the dashboard.
- **G3 — Vaibhav controls the rules.** Vaibhav can add, edit, enable and disable hard rules without code changes.
- **G4 — Trade follow-through.** Every alert is followed until it closes (target, stop, sell-early, or time stop).
- **G5 — Honest track records.** Banyan's record and Vaibhav's are measured separately, both broken down by confidence.
- **G6 — Proven before live.** No live alert goes out before a point-in-time backtest that Vaibhav has reviewed and that meets the agreed bar, followed by a paper-trading period.
- **G7 — Zero-cost operation.** Free tools and data only. Anything paid needs Vaibhav's approval with an exact cost.

### 2.2 Non-goals (MVP)
- Placing orders, broker trading integration or any trading automation (read-only broker *data* access is the market-data source, D-10; no trading endpoints, scopes or tokens are used).
- Daily digests, scheduled nudges or "no opportunity today" messages.
- Intraday, real-time or tick data (end-of-day data is enough for the MVP; see OQ-06).
- WhatsApp, SMS, email or push alerts (WhatsApp was rejected because each message costs money).
- Multiple users, sharing or any public or third-party use (R-01).
- Long-term picks, monitoring his holdings and penny stocks (later phases, §13).
- Paid data, tools or hosting unless Vaibhav approves them.
- Native mobile apps (Telegram is the mobile interface).

## 3. Persona

**Vaibhav Khanna, owner and only user.**
- CEO of Roro, short on time; won't open a dashboard daily and doesn't want daily nudges.
- Invests in Indian equities on his own account; wants swing-trade ideas in small caps.
- Sizes how much capital to put in by Banyan's **confidence rating**, so the rating must be meaningful and tracked.
- Wants plain-language reasons and is willing to drill into data on the dashboard when an alert arrives.
- Sets the hard rules himself and approves the backtest bar, every phase gate and any spend.

## 4. Scope (MVP)

### 4.1 In scope
| Area | Description |
|---|---|
| Universe | All listed NSE and BSE equities (main board and SME), deduped by ISIN, taken from the broker's instrument files (D-10). Primary listing for display is NSE if listed there, otherwise BSE. Alerts are limited to small caps (definition OQ-15). |
| Price data | Long end-of-day history per exchange from the broker data API (Upstox: daily candles from Jan 2000, NSE and BSE) and daily updates after the close. CR-01's deeper NSE history (Nov 1994) is not used (D-10). |
| Fundamentals | Annual and quarterly statements (income statement, balance sheet, cash flow, standalone and consolidated), shareholding, key ratios and corporate actions from the broker fundamentals API, stored with the date Banyan fetched them. Backtests need these **as known at the time**; in backtests each figure counts as public only 45 days after its quarter end or 60 days after its financial year end (D-15), and Banyan saves its own dated snapshots from day one (FR-45). |
| News & announcements | Per-stock news from the broker news API (last 7 days only) for the watchlist and open alerts, plus Google News headlines for a limited set. Exchange announcements are not accessed (D-10), so announcement-driven nudges are limited (§10.2). |
| Rules engine | A user-configurable list of hard filters joined by AND; the default rules in §8.1. |
| Watchlist & trigger | Stocks passing the rules are put on a watchlist automatically; a rebound trigger (§8.4) generates the alert. |
| Alerting | Free Telegram bot: buy alerts, follow-ups, and the inline buttons "I bought" and "Skip". |
| Trade tracking | Hypothetical record for every alert; Vaibhav's record for trades he marked "I bought" (with his actual fill price). |
| Web dashboard | Open and past alerts, both track records, the rules page, the watchlist, and stock detail pages (price chart, fundamentals over time, news). Private, single-user login. |
| Backtest & paper trading | A backtest engine over several years of point-in-time data; a paper-trading mode. |
| Repositories | Private GitHub repos `banyan-api` (Python/FastAPI) and `banyan-web` on Vaibhav's personal account `v4ibh4v`. |
| Time | All market logic, schedules and displayed times in IST (Asia/Kolkata). |

### 4.2 Out of scope (MVP)
Order placement; intraday data; non-Telegram channels; multi-user; public use; penny stocks; long-term picks; holdings monitoring; paid items without approval; any direct request to NSE or BSE websites, files or APIs (D-10); scraping sites against their terms (for example screener.in).

## 5. User stories

"IST" means Asia/Kolkata time. Story IDs are referenced by the functional requirements (§6) and the test plan. Acceptance criteria use Given/When/Then.

### BAN-US-01 — Private login
*As Vaibhav, I want the dashboard locked to me so that nobody else can see it.*
- **AC1.** Given I am not logged in, when I open any dashboard page except login, then I see the login screen and no data is shown, because Firestore refuses to return any data to a request that is not signed in as Vaibhav's allow-listed user ID (there is no server or API on Spark, §10.3).
- **AC2.** Given the correct email and password for Vaibhav's account, when I submit them, then Firebase Authentication signs me in and I land on the dashboard home.
- **AC3.** Given a wrong email or password, then I stay on the login screen with a generic error and I am not signed in.
- **AC3a.** Given a Firebase Authentication account that is not Vaibhav's allow-listed user ID (for example a second account), when it signs in, then Firestore refuses every read and write and no data is shown. Sign-ups are off, so no new account can be created from the login screen.
- **AC4.** Given I am logged in, when I log out, then I am signed out on that device and any further request requires login again. Session lifetime is defined in the tech spec (OQ-20).

### BAN-US-02 — Manage hard rules
*As Vaibhav, I want to add, edit, enable and disable hard rules so that I control which stocks can ever be alerted.*
- **AC1.** Given the rules page, then every rule is listed with its field, operator, value, whether it is enabled, and when it was last changed, and the page states that enabled rules are joined by AND.
- **AC2.** Given the rule builder, when I add a rule, then I can pick a field from the field catalogue, an operator (>, ≥, <, ≤, =, ≠) and a value that is either a number (with its unit, e.g. ₹ crore) or another field (e.g. "Graham Number > Current price").
- **AC3.** Given an invalid rule (unknown field, missing value, a value with the wrong unit or type), when I save it, then it is rejected with a clear message. Because the rules page writes straight to Firestore, the Firestore security rules enforce this rule format as well as the page, and the field catalogue is a Firestore document published by the run.
- **AC4.** Given I edit, enable or disable a rule, then the change is saved with a new rule-set version and takes effect at the next scheduled run; the page shows "next scheduled run (about HH:MM IST)", because GitHub Actions scheduled runs can start late.
- **AC7.** Given two rule edits saved close together (for example from two browser tabs), then each save writes the new rule and its new rule-set version in one atomic Firestore write, so neither edit is lost and version numbers never collide or skip.
- **AC5.** Given a new install, then the five default rules in §8.1 are present and enabled.
- **AC6.** Given the field catalogue, then P/E is available, so that a rule like "P/E ≤ 50" can be added later without code changes.

### BAN-US-03 — Hard rules are absolute
*As Vaibhav, I want a stock that fails any enabled rule to never be alerted so that my filters are respected.*
- **AC1.** Given a stock that fails at least one enabled rule on the evaluation date, then no buy alert is generated for it, in live, paper and backtest modes alike.
- **AC2.** Given a stock with no data for a field used by an enabled rule, then it is treated as failing that rule (proposed default, OQ-14) and the reason is shown as "No data".
- **AC3.** Given any stock, then its detail page shows pass or fail for each enabled rule, with the value used and its as-of date.

### BAN-US-04 — Watchlist
*As Vaibhav, I want to see which stocks currently pass all my rules so that I know what Banyan is watching.*
- **AC1.** Given an evaluation run, then every in-scope stock passing all enabled rules is on the watchlist, and every stock failing any rule is off it.
- **AC2.** Given the watchlist page, then each stock shows the date it was added, its key rule values, its liquidity label and its trigger status (waiting / triggered / blocked by risk/reward).
- **AC3.** Given a stock leaves the watchlist, then the page records the date and the rule it failed (visible in the history view).
- **AC4.** Joining or leaving the watchlist does **not** send a Telegram message.

### BAN-US-05 — Buy alert on rebound
*As Vaibhav, I want an alert only when a watched stock shows a rebound with acceptable risk/reward so that I am not catching a falling knife.*
- **AC1.** Given a watchlist stock, when the rebound trigger defined in the tech spec (§8.4) fires for the evaluation date, and the risk/reward meets the minimum (OQ-10), and the stock passes the liquidity minimum, then exactly one buy alert is sent on Telegram.
- **AC2.** Given the trigger fires but the risk/reward is below the minimum, then no alert is sent and the setup is logged as "skipped: poor risk/reward" on the dashboard.
- **AC3.** Given a stock with an open alert, then no new buy alert is sent for it until that alert closes (re-alert policy, OQ-26).
- **AC4.** Given a day with no qualifying setup, then no message of any kind is sent.

### BAN-US-06 — Alert content
*As Vaibhav, I want each alert to carry everything I need so that I can decide from my phone.*
- **AC1.** Given a buy alert, then it contains: stock name, symbol and exchange; suggested entry price; stop-loss; exit target (about +15%) and the 2–4 week horizon; confidence (Low / Medium / High); a liquidity label; plain-language reasons; a dashboard link; the "Not investment advice" line; and the inline buttons "I bought" and "Skip" (format in §9).
- **AC2.** Given the confidence rating, then it comes from the documented number of aligned conditions (OQ-09), and the alert lists the conditions that aligned.
- **AC3.** Given the reasons, then each one is generated from stored data by template, and each matches a value shown on the stock's detail page.
- **AC4.** Given all prices in an alert, then they are in ₹ and the data date is shown in IST.

### BAN-US-07 — "I bought" and "Skip"
*As Vaibhav, I want to tell Banyan whether I took the trade so that my own record is accurate.*
- **AC1.** Given a buy alert, when I tap "I bought", then the bot asks for my fill price (default: the suggested entry) and optionally the quantity, and records the trade as mine.
- **AC2.** Given a buy alert, when I tap "Skip", then the alert is marked "Skipped by Vaibhav"; it stays in Banyan's record and is excluded from mine.
- **AC3.** Given I tapped the wrong button, then I can change it or edit my fill price on the dashboard until the alert closes. From the dashboard, only the status (bought / skipped), fill price and quantity can be changed, and only while the alert is open; the entry, stop-loss and target, and any closed alert, cannot be edited from the browser. The Firestore security rules enforce this.
- **AC4.** Given a button press from any Telegram chat other than Vaibhav's allow-listed chat ID, then it is ignored and logged.

### BAN-US-08 — Follow-up alerts
*As Vaibhav, I want follow-ups on open trades so that I know when to exit.*
- **AC1. Target hit.** Given an open alert, when the price reaches the target (per the price-check basis, OQ-06), then a "Target hit" message is sent and the alert closes as a win at the target.
- **AC2. Stop-loss hit.** Given an open alert, when the price reaches the stop-loss, then a "Stop-loss hit" message is sent and the alert closes as a loss at the stop.
- **AC3. Sell-early nudge.** Given an open alert, when the reason behind the trade breaks, then a "Consider selling early" message names the reason. Reasons that count as breaking: bad results, promoter selling (a fall in promoter holding in the latest quarterly shareholding), an increase in promoter pledging (only if a free source is found, OQ-36), volume drying up, or the stock failing a hard rule (rules that count as "continuing" rules, D-12). The alert stays open until Vaibhav acts or another exit happens.
- **AC4. Time stop.** Given an open alert at the end of 4 weeks (20 NSE trading sessions, proposed; OQ-27) without hitting the target or the stop, then an "Expired: time stop" message is sent and the alert closes at that day's close.
- **AC5.** Given an alert I marked "I bought", then the follow-ups apply to my trade too, and I can record my actual exit price; if I don't, my exit defaults to Banyan's exit price.
- **AC6.** Follow-ups are sent for every open alert, including ones I skipped, and are marked "(skipped)" so I can see how they would have played out (proposed; OQ-29).

### BAN-US-09 — Banyan's track record
*As Vaibhav, I want Banyan's record on every call so that I can judge whether to trust it.*
- **AC1.** Given the track-record page, then Banyan's record includes **every buy alert sent, including ones I skipped**, using the hypothetical entry and exit rules (OQ-19).
- **AC2.** Given the record, then it shows win rate, average return and average holding days, overall and for each confidence level (Low / Medium / High), plus the number of alerts behind each figure.
- **AC3.** Given live, paper and backtest results, then they are reported separately and never mixed.

### BAN-US-10 — My track record
*As Vaibhav, I want my own record on the trades I took so that I can see my real results.*
- **AC1.** Given the track-record page, then my record includes **only alerts I marked "I bought"**, using my fill price and my exit price (or Banyan's exit price when I didn't record one).
- **AC2.** Given the record, then it shows win rate, average return and average holding days, overall and for each confidence level, with the number of trades behind each figure.

### BAN-US-11 — Alerts on the dashboard
*As Vaibhav, I want to see open and past alerts so that I can review them in one place.*
- **AC1.** Given the alerts page, then open alerts show the stock, alert date, entry, stop, target, confidence, current price (last close), days held and my status (bought / skipped / no response).
- **AC2.** Given past alerts, then each shows how it closed (target / stop / time stop / sold early), the exit price, the return and the holding days.
- **AC3.** Given the dashboard link in a Telegram alert, when I tap it (and I'm logged in), then the alert's detail view opens.
- **AC4.** Given the link is opened from Telegram on a phone, then the test covers opening it both in Telegram's built-in browser and in the phone's normal browser, because the built-in browser may not keep the login. If the built-in browser asks for login every time, the design adds a hint to open the link in the normal browser.

### BAN-US-12 — Stock detail page
*As Vaibhav, I want a full picture of a stock so that I can check an alert's reasoning.*
- **AC1.** Given a stock, then its page shows a price-history chart (close, 20/50/200-day averages, volume) with ranges up to the full stored history.
- **AC2.** Given a stock, then fundamentals over time are shown (e.g. EPS, BVPS, ROA, cash flow from operations, debt, margins), each with the period it covers and the date it became known (the filing date where the source gives one, otherwise the assumed public date under D-15, or the first-seen date from Banyan's own snapshots).
- **AC3.** Given a stock, then recent news items (from the broker news API; exchange announcements are not used, D-10) are listed with date (IST), source and category.
- **AC4.** Given a stock, then its rule results (US-03 AC3), Graham Number, DCF value, Piotroski F-score with the result of each of the 9 tests, liquidity label and any alert history are shown.
- **AC5.** Any missing value is labelled "No data", never shown as zero.

### BAN-US-13 — Backtest
*As Vaibhav, I want the rules and trigger tested on years of history before going live so that I'm not trusting an untested system.*
- **AC1.** Given a rule set, trigger and exit parameters, when a backtest runs over the agreed period (OQ-11), then it uses only data available on each simulated date: prices up to that date, and **fundamentals treated as public only from their assumed public date (FR-04, D-15): 45 days after the quarter end or 60 days after the financial year end, or the later SEBI Covid-extended deadline for 2020–21, never the period end itself** (not the latest figures).
- **AC2.** Given the universe used, then it includes stocks that were later delisted or suspended (**not possible, decided in D-16:** the broker data has no history for delisted stocks, so the report must disclose survivorship bias plainly (FR-46) and the go-live gate adds a safety margin, §13.4), and includes transaction costs and slippage assumptions documented in the tech spec.
- **AC3.** Given the results, then the report shows the number of alerts, win rate, average return and average holding days per confidence level, plus exit reasons, maximum drawdown and results by year, with the parameter set and code version recorded.
- **AC4.** Given the same inputs and parameter set, then rerunning the backtest gives identical results.
- **AC5.** Given the backtest period, then it is split into earlier tuning years and a later **unseen hold-out period**. The trigger, stop and other parameters are tuned only on the tuning years, and the gate result is measured only on the hold-out period (FR-31, FR-47).

### BAN-US-14 — Paper trading
*As Vaibhav, I want a paper-trading period so that I can see live behaviour before real alerts.*
- **AC1.** Given paper mode, then alerts are generated on live data and delivered tagged **[PAPER]** (OQ-12), and are recorded in a separate paper record.
- **AC2.** Given paper mode, then follow-ups and the track records work exactly as they will live.

### BAN-US-15 — Go-live gate enforced
*As Vaibhav, I want live alerts impossible until I approve so that nothing slips out early.*
- **AC1.** Given the system has not been switched to live by Vaibhav's recorded approval, then no untagged (live) buy alert can be sent; attempts are blocked and logged.
- **AC2.** Given the go-live switch, then it is allowed only after the backtest gate and the paper-trading gate (§13) are both signed off, and the approval is stored with its date.

### BAN-US-16 — Data freshness and failure visibility
*As Vaibhav, I want to know if data is stale so that Banyan never alerts on bad data.*
- **AC1.** Given every dashboard page except login, then "Data as of &lt;date&gt;" and the time of the last refresh (IST) are shown.
- **AC2.** Given a failed or partial daily refresh, then no new buy alerts are generated from that run, the failure is visible on the dashboard, and one Telegram system notice is sent at most once per failure day (OQ-28).
- **AC3.** Given an NSE trading holiday or weekend, then no evaluation runs and no message is sent.

### BAN-US-17 — Disclaimer
*As Vaibhav, I want the tool's nature to be explicit everywhere.*
- **AC1.** Given any dashboard page (including login) and every Telegram buy alert, then "Not investment advice" is shown.

## 6. Functional requirements

Priority: **M** = Must for MVP (Phases 0–3), **S** = Should, **L** = Later phase.

| ID | Requirement | Pri | Stories |
|---|---|---|---|
| **Access** ||||
| FR-01 | Single-user login with Firebase Authentication (email and password) on Firebase Spark; Firebase keeps the signed-in session in the browser (no HttpOnly session cookie, because Spark has no server); logout; every dashboard page except login protected, with access to data enforced by the Firestore security rules (FR-41). | M | US-01 |
| **Data** ||||
| FR-02 | Universe of all listed NSE and BSE equities (main board and SME) from the broker's instrument files (Upstox NSE and BSE JSON), deduped by ISIN; primary listing NSE if listed there, otherwise BSE; prices stored per exchange. | M | US-04 |
| FR-03 | Long end-of-day price history per exchange from the broker data API (Upstox: daily candles from Jan 2000, at most one decade per request) and daily updates after the close, with corporate-action adjustment (source: broker corporate-actions API, OQ-21). | M | US-12, US-13 |
| FR-04 | Fundamentals history from the broker fundamentals API (annual and quarterly income statement, balance sheet and cash flow, standalone and consolidated, with line-item detail where offered), each stored with its period, basis, **fetch date** and, where the source provides one, **filing date**; ratios computed by Banyan from the line items. **Assumed public date (D-15):** the period end plus 45 days for a quarter and plus 60 days for a financial year (a quarter that ends a financial year counts as year end); the period end itself is never used. A figure is usable from the first trading session after that date. If Banyan's own snapshots (FR-45) show a later first-seen date, the later date applies. **First usable day:** a figure whose assumed public date is D is *not* usable in the evaluation on D (even if D is a trading day); it is first usable in the evaluation of the first NSE trading session strictly after D. **Covid extensions (D-18):** for periods where SEBI extended the filing deadline in 2020–21, the assumed public date is the later of the 45/60-day date and the extended deadline. **Trailing twelve-month EPS** counts as available only once its latest quarter is usable. **Piotroski F-score** counts as available only once both year t and year t−1 are usable. Worked examples are in §8.7. | M | US-03, US-13 |
| FR-05 | Latest-fundamentals snapshot (broker API first; other free sources in §10 only for gaps) used for live screening; never used in a backtest (a backtest uses only the assumed public dates in FR-04). | S | US-03 |
| FR-06 | News polled from the broker news API (last 7 days only) for the watchlist and open alerts in the nightly run, with one optional midday poll if the Actions budget allows (§10.3); Google News headlines for a limited set. Exchange announcements are not accessed (D-10). | M | US-08, US-12 |
| FR-07 | News items mapped to event types by fixed keyword rules (e.g. results, promoter selling, auditor resignation); headline sentiment from a free local model with its version pinned (OQ-23). Pledge events only if a source is found (OQ-36). | S | US-08 |
| FR-08 | Compute indicators per stock per day: 20/50/200-day moving averages, volume vs its average, median daily traded value, share of sessions traded. | M | US-05, US-12 |
| **Rules engine** ||||
| FR-09 | Rule = field + operator (>, ≥, <, ≤, =, ≠) + value (a number with its unit, or another field); enabled rules are joined by AND; rules can be added, edited, enabled, disabled and deleted. | M | US-02 |
| FR-10 | A field catalogue that includes at least: market cap, current price, Graham Number, DCF intrinsic value, 200-day average, Piotroski F-score, P/E, EPS, BVPS, ROE, debt/equity, promoter holding and pledge, and liquidity metrics. Adding a field is a backend change; using it in a rule is not. | M | US-02 |
| FR-11 | Every rule change creates a new rule-set version; each evaluation, alert and backtest stores the rule-set version it used. The dashboard saves a rule change and its new rule-set version in one atomic Firestore write, and the Firestore security rules reject any rule that does not match the rule format (US-02 AC3, AC7). | M | US-02, US-13 |
| FR-12 | Ship with the default rules in §8.1 enabled. | M | US-02 |
| FR-13 | A stock that fails any enabled rule (including "No data" under OQ-14) never generates a buy alert. | M | US-03 |
| **Watchlist and trigger** ||||
| FR-14 | After each daily evaluation, the watchlist = in-scope stocks (small cap, OQ-15; liquidity minimum, OQ-04) passing all enabled rules; joins and exits are logged with their dates and reasons. | M | US-04 |
| FR-15 | Rebound trigger on watchlist stocks per §8.4, with its parameters versioned and tuned in the backtest. | M | US-05 |
| FR-16 | Entry, stop-loss and target computed per §8.5; setups below the minimum risk/reward are skipped and logged, not sent. | M | US-05 |
| FR-17 | Confidence Low / Medium / High from the count of aligned conditions (§8.6); the conditions are listed in the alert. | M | US-06 |
| FR-18 | Liquidity label per stock from median daily traded value and the share of sessions traded (thresholds OQ-04). | M | US-06 |
| FR-19 | At most one open alert per stock; re-alert policy per OQ-26. | M | US-05 |
| **Telegram** ||||
| FR-20 | Free Telegram Bot API; messages only go to Vaibhav's allow-listed chat ID; the bot token is stored as a secret, never in either repo. | M | US-06, US-07 |
| FR-21 | Buy-alert message per the §9 template, with the inline buttons "I bought" and "Skip". | M | US-06 |
| FR-22 | "I bought" records the trade and asks for the fill price (and optional quantity); "Skip" marks it skipped; both can be edited on the dashboard. Dashboard edits are limited by the Firestore security rules to status, fill price and quantity, and only while the alert is open; entry, stop-loss, target and closed alerts cannot be edited from the browser (US-07 AC3). | M | US-07 |
| FR-23 | Follow-up messages: target hit, stop-loss hit, sell-early nudge (with its reason), time-stop expiry. | M | US-08 |
| FR-24 | Messages are sent only after the evening evaluation (and news polls for sell-early nudges); no daily digest or empty-day message. | M | US-05 |
| **Track records** ||||
| FR-25 | Banyan's record: every buy alert sent, **including skipped ones**, using the hypothetical entry and exit rules (OQ-19). | M | US-09 |
| FR-26 | Vaibhav's record: **only** alerts he marked "I bought", using his fill price and exit price (defaulting to Banyan's exit). | M | US-10 |
| FR-27 | Both records report win rate, average return and average holding days, overall and per confidence level, with counts; live, paper and backtest results are kept separate. | M | US-09, US-10 |
| **Dashboard** ||||
| FR-28 | Pages: Alerts (open and past), Track records, Rules, Watchlist (including skipped setups), Stock detail, Backtest reports, System status. | M | US-04, US-09–US-13 |
| FR-29 | Stock detail: price chart (close, 20/50/200-day averages, volume, full-history ranges; available for the watchlist, open and recent alerts and skipped setups rather than all ~4,900 stocks, per §10.3), fundamentals over time with the period, as-of date and filing date where known, news, rule results, Graham Number, DCF, Piotroski breakdown, liquidity. | M | US-12 |
| FR-30 | "Data as of" and last refresh time (IST) on every page except login; "No data" for missing values; "Not investment advice" on every page including login. | M | US-16, US-17 |
| **Backtest and release control** ||||
| FR-31 | Backtest engine: point-in-time (prices to date D, fundamentals by filing date ≤ D, using the assumed public dates in FR-04, always stated in the report), a universe of the stocks the broker lists (delisted stocks cannot be covered, D-16), documented costs and slippage, deterministic output, report per US-13 AC3. **Unseen hold-out period required:** the period is split into earlier tuning years and a later hold-out period; the trigger and other parameters are tuned only on the tuning years, and the results used for the gate are measured only on the hold-out period, which the tuning never saw. The report states the split dates. | M | US-13 |
| FR-32 | Mode switch: backtest → paper → live. Paper alerts are tagged [PAPER]; live requires Vaibhav's recorded approval after both gates. | M | US-14, US-15 |
| **Scheduler** ||||
| FR-33 | Daily evaluation after the broker's end-of-day candles are available (proposed start 7:00 PM IST, retries until 10:00 PM IST) on NSE trading days only (calendar from the broker's market-information API, to verify), started by a GitHub Actions scheduled workflow (D-11); idempotent; every run logged with status (`ok`, `running`, `delayed`, `failed`, `partial`). | M | US-16 |
| FR-34 | On `failed` or `partial`, no new buy alerts are generated; follow-ups use the last good data, and the failure is shown on the dashboard and sent once on Telegram. | M | US-16 |
| **Safety** ||||
| FR-35 | No order-placing or trading code paths in either repo. | M | — |
| **Later phases** ||||
| FR-36 | Long-term picks (a separate rule set and horizon). | L | — |
| FR-37 | Monitoring his holdings (holdings entered manually or imported; rule-break and news alerts on holdings). | L | — |
| FR-38 | Penny-stock alerts, gated per §13. | L | — |
| **Data source and hosting (added v2.1)** ||||
| FR-39 | No code path requests nseindia.com, bseindia.com or their subdomains. Enforced by a CI check on URLs and hostnames and by a Sentinel test. | M | — |
| FR-40 | Market data sits behind a provider-neutral interface. Upstox is the default adapter; Angel One (free, unverified), Kite Connect and Dhan adapters are fallbacks. Switching to a paid provider needs Vaibhav's approval with the exact cost (NFR-11). | M | — |
| FR-41 | The dashboard runs on Firebase Hosting with Firebase Authentication restricted to Vaibhav's one account; Firestore security rules deny everything else. The allow-list is Vaibhav's Firebase Authentication **user ID (UID)**, not his email address: the Firestore rules allow reads and writes only when the signed-in UID equals the allow-listed UID, and deny everything else. New sign-ups are turned off, and Firebase App Check (free) is turned on. Sentinel tests the rules in the free local Firebase emulator in CI before any deploy: no login gets no access, a second account gets no access, and the allow-listed UID gets access. Only the small serving set (rules, watchlist, alerts, trades, track records, per-stock detail exports) lives in Firestore. | M | US-01, US-11, US-12 |
| FR-42 | A free-tier headroom check each run (GitHub Actions minutes used, Firestore reads and writes, Hosting transfer) is shown on System status; a Telegram notice goes out once when any ceiling passes 80%. | S | US-16 |
| FR-43 | Every value that depends on the fundamentals approximation is labelled (for example "assumed public date" or "No data"); each backtest report states the 45 and 60 day rule and carries the survivorship-bias disclosure (FR-46). | M | US-12, US-13 |
| FR-44 | Telegram notice 30 days before the broker's read-only token expires (Upstox Analytics Token: 1 year), and a failed-run notice if the token is rejected. | M | US-16 |
| FR-45 | From day one Banyan saves its own dated snapshots of every fundamentals fetch: the values, the fetch date and a first-seen date for each period. Snapshots are never overwritten and are kept in the store of record and in backups. Paper and live use the first-seen date. | M | US-12, US-13 |
| FR-46 | Every backtest report opens with a plain-language bias disclosure covering: (a) **survivorship bias**: delisted and suspended stocks are not covered, so the results probably look better than real trading would; and (b) **restated figures**: the broker statements probably hold restated values, so even correctly dated figures may not be what was known at the time. It also states the size of the universe tested, the 45/60-day rule with the Covid-extended deadlines used (D-18), and the tuning and hold-out dates. | M | US-13 |
| FR-47 | The Backtest gate report (Phase 1) compares the existing metrics, win rate and maximum drawdown, with the agreed bar plus the safety margin in §13.4, and shows pass or fail for each. The gate is judged **only on the unseen hold-out period** (FR-31), never on the years used for tuning. Maximum drawdown uses the position-sizing model in NFR-17, and a confidence level with too few alerts is reported as "insufficient data" (FR-52). Live mode cannot be enabled if any fails (US-15). | M | US-13, US-15 |
| FR-48 | Switching the broker account (D-17) is a configuration change: a new read-only Analytics Token goes into the encrypted secret store and the old token is revoked on the Upstox Developer Apps page. The first run after the switch is reviewed for differences (universe count, last closing prices). | M | — |
| **Added in v2.3 (team reviews)** ||||
| FR-49 | **One run at a time, with backups.** Every scheduled workflow that reads or writes the store of record (evening run, retries, weekly fundamentals refresh, Telegram polling) shares one GitHub Actions concurrency group, so two runs never overlap and a later run waits for the earlier one. Each successful run keeps the previous versions of the database file: the last 7 dated copies, so the data, including the snapshots in FR-45, can be rolled back. The Actions cache is only a speed-up. | M | US-16 |
| FR-50 | **Missed-poll visibility.** The time of the last successful Telegram poll is recorded and shown on System status. If no poll has succeeded for long enough that button presses could be lost, System status shows a missed-poll warning **within 24 hours** of the last successful poll, because Telegram keeps unread updates for 24 hours. | M | US-07, US-16 |
| FR-51 | **Separate test bot and chat.** QA and automated tests use their own Telegram test bot and test chat ID, never Vaibhav's real bot or chat. Paper trading uses the test bot unless Vaibhav chooses otherwise. | M | US-07, US-14 |
| FR-52 | **Minimum alerts per confidence level.** A minimum number of alerts per confidence level is agreed with Vaibhav together with the pass bar (OQ-11). At the gate, a confidence level with fewer alerts than the minimum is reported as "insufficient data", not as pass or fail, and the gate cannot pass on that level until the minimum is met or Vaibhav accepts the shortfall in writing. | M | US-09, US-13 |

## 7. Non-functional requirements

Numeric targets not given here are TBD in the tech specs and must be set before tech-spec sign-off.

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Timeliness | Buy alerts and follow-ups from the evening run are sent the same evening (IST). Bolt sets the target in the tech spec. |
| NFR-02 | Correctness | Zero buy alerts for stocks failing an enabled rule; zero live alerts before go-live approval. Both are covered by automated tests. |
| NFR-03 | Reproducibility | Every evaluation, alert and backtest stores the rule-set version, trigger/parameter version, code version and data as-of dates; reruns on the same data give identical output. |
| NFR-04 | Point-in-time integrity | No look-ahead: backtests use only data available on each simulated date (fundamentals keyed by the assumed public date: period end plus 45 days for a quarter, plus 60 days for a financial year, never the period end itself). Sentinel tests this explicitly, for example that figures for the year ended 31 Mar are not visible on or before 30 May. |
| NFR-05 | Reliability | Runs are idempotent; NSE trading holidays and weekends are skipped (broker market-information calendar); retries until 10:00 PM IST; failures are visible; the last good data is kept. |
| NFR-06 | Time | All market logic and schedules use Asia/Kolkata, independent of the host clock and its daylight-saving changes. |
| NFR-07 | Security | Password managed by Firebase Authentication, which stores it hashed; dashboard access allow-listed by Firebase user ID (UID), not email (FR-41); Telegram bot token, the broker token and any API keys only in secret stores (GitHub encrypted secrets, local .env files), never in either repo; the broker token is the read-only Analytics Token; the bot only answers the allow-listed chat ID. |
| NFR-08 | Privacy | Private repos on `v4ibh4v`; no public access to the dashboard; hosting per D-11 (Firebase Authentication allow-listed to Vaibhav's user ID (UID), not his email; sign-ups off; App Check on; Firestore rules deny all other access). **No private data in hosted files:** everything served from Firebase Hosting is public, so no price history, fundamentals, alerts, trades, exports or other private data is shipped as a static file; all data is read from Firestore under the security rules. |
| NFR-09 | Storage | SQLite (WAL mode) or Parquet read with DuckDB (free) remains the primary store; schema stays Postgres-compatible. CR-01's 3–5 GB estimate assumed full exchange files and must be re-measured for broker candles. Between runs the file lives outside git (OQ-34); Firestore holds only the small serving set (Spark limit 1 GiB). |
| NFR-10 | Provider limits | API calls stay below the provider's limits (Upstox standard APIs: 50 requests/second, 500/minute, 2,000 per 30 minutes per API group); backfill is paced to about 1,500 requests per 30 minutes; HTTP 429 is handled with backoff because repeated breaches can suspend access. |
| NFR-11 | Cost | Free tools, data and hosting only; any paid item needs Vaibhav's written approval with an exact cost before use. |
| NFR-12 | Accessibility | Status labels in text (not colour alone); chart series distinguished by line style. |
| NFR-13 | Maintainability | CI (lint and tests) on every PR in both repos; PR review before merge to `main`. |
| NFR-14 | Compliance posture | "Not investment advice" everywhere; single user; no third-party distribution (R-01). |
| NFR-15 | Free-tier headroom | Stay within Firebase Spark and GitHub Free ceilings with at least 20% headroom: under 1,600 Actions minutes a month, under 16K Firestore writes and 40K reads a day. No Blaze plan, no card on the Firebase project; exceeding a ceiling is handled by D-11's upgrade path with approval, never silently. |
| NFR-16 | Read-only access | Only read-only broker credentials are stored; trading-scope tokens are never created or stored (FR-35). |
| NFR-17 | Drawdown model | Maximum drawdown is computed on one defined equity curve: a fixed starting capital, an equal fixed amount per alert (or a fixed share of capital), a stated maximum number of positions open at the same time, alerts skipped when that limit or the cash is used up, and idle cash earning nothing. The sizing values are proposed by Bolt in the tech spec and agreed with Vaibhav with the pass bar (OQ-11), so two implementations give the same drawdown. |

## 8. Screening and alert logic

### 8.1 Default hard rules (enabled at install)
| # | Field | Operator | Value |
|---|---|---|---|
| 1 | Market cap | > | ₹3,000 crore |
| 2 | Graham Number | > | Current price |
| 3 | Intrinsic value (DCF) | > | Current price |
| 4 | Current price | < | 200-day moving average |
| 5 | Piotroski F-score | > | 5 (i.e. 6 or more) |

*Considered and removed for now:* P/E ≤ 50. The rule builder must support adding it back (US-02 AC6).

**Decided (D-12, OQ-13, 16 Dec 2026).** Rule 4 (price below the 200-day average) and the rebound trigger can conflict after entry: a successful rebound can take the price above the 200-day average. Price-based rules are checked **at entry only**. Only fundamental rules (1, 2, 3 and 5: market cap, Graham Number, DCF, Piotroski) count as "continuing" rules for the sell-early nudge.

### 8.2 Graham Number
**Graham Number = √(22.5 × EPS × BVPS)**
- EPS: trailing twelve-month earnings per share; BVPS: book value per share, both from the latest statements known at the evaluation date (fundamentals source and alignment: §10.2). EPS and BVPS need shares outstanding, which the broker API does not document (OQ-36). The choice between standalone and consolidated figures is for Bolt to define (OQ-07).
- If EPS ≤ 0 or BVPS ≤ 0, the Graham Number is undefined and rule 2 **fails**.

### 8.3 Piotroski F-score (0–9)
One point for each test passed, comparing the latest fiscal year (t) with the previous one (t−1):

| Group | # | Test (1 point if true) |
|---|---|---|
| Profitability | 1 | ROA > 0 (net income ÷ total assets at the start of the year) |
| | 2 | Cash flow from operations (CFO) > 0 |
| | 3 | ROA(t) > ROA(t−1) |
| | 4 | CFO > net income (quality of earnings) |
| Leverage and liquidity | 5 | Long-term debt ÷ total assets lower than in t−1 |
| | 6 | Current ratio higher than in t−1 |
| | 7 | No new shares issued in the year |
| Operating efficiency | 8 | Gross margin higher than in t−1 |
| | 9 | Asset turnover (revenue ÷ total assets at the start of the year) higher than in t−1 |

The score needs two consecutive years of fundamentals from point-in-time data. How to handle banks and financials (where the current ratio and gross margin don't apply) and missing tests is open (OQ-18). The detail page shows each test's result.

### 8.4 Rebound trigger (to be tuned in the backtest)
A watchlist stock triggers when it shows a confirmed rebound, for example: **the close moves back above its 20- or 50-day moving average on volume above its recent average.** The exact definition (which average, the confirmation, the volume multiple and lookback, any minimum time on the watchlist) is fixed by Bolt in the tech spec and tuned in the backtest (OQ-08), with the chosen parameters versioned.

### 8.5 Entry, stop-loss, target, risk/reward
- **Entry:** suggested entry price based on the trigger day's close (method OQ-19).
- **Target:** about **+15%** from entry, expected within **2 to 4 weeks**.
- **Stop-loss:** method TBD by Bolt (e.g. below the recent swing low or the reclaimed average), tuned in the backtest (OQ-10).
- **Risk/reward:** (target − entry) ÷ (entry − stop). Setups below the minimum (OQ-10) are **skipped** and logged.
- **Time stop:** closes at the end of 4 weeks if neither the target nor the stop is hit (OQ-27).

### 8.6 Confidence and liquidity labels
- **Confidence (Low / Medium / High)** comes from **how many supporting conditions align** beyond the hard rules (for example how strong the volume confirmation is, how much the margin of safety over Graham/DCF is, how high the F-score is, positive news, sector trend). The list of conditions and the counts for each level are OQ-09, validated in the backtest by checking that win rates differ by level. Vaibhav sizes his capital by this rating.
- **Liquidity label** comes from the median daily traded value over 60 sessions (summed across exchanges) and the share of sessions traded. CR-01 proposes ₹1 crore median as the starting minimum (OQ-04); the label bands are TBD.

### 8.7 When a fundamental figure can first be used (worked examples)

Rule (FR-04, D-15): the **assumed public date** D is the period end plus 45 days for a quarter, or plus 60 days for a financial year (or the later SEBI Covid-extended deadline, D-18). A figure is **first usable in the evaluation of the first NSE trading session strictly after D**. The evaluation on D itself never uses it, even when D is a trading day. Trading days follow the NSE trading calendar.

| # | Period | Assumed public date D | What happens next | First usable in the evaluation of |
|---|---|---|---|---|
| 1 | Quarter ended 30 Jun 2025 | 14 Aug 2025 (Thursday, a trading day) | The next day, 15 Aug 2025 (Friday), is Independence Day, a market holiday; 16–17 Aug are the weekend | **Mon 18 Aug 2025.** Not on 14 Aug |
| 2 | Financial year ended 31 Mar 2025 | 30 May 2025 (Friday, a trading day) | 31 May–1 Jun are the weekend | **Mon 2 Jun 2025.** Not on 30 May |
| 3 | Quarter ended 30 Sep 2025 | 14 Nov 2025 (Friday, a trading day) | 15–16 Nov are the weekend | **Mon 17 Nov 2025** |
| 4 | Financial year ended 31 Mar 2021 (Covid extension) | Extended deadline 30 Jun 2021 (Wednesday), later than 30 May 2021 | 1 Jul 2021 is a trading day | **Thu 1 Jul 2021** |

Holiday dates are from the NSE holiday list for the year; the Phase 0 spike confirms the broker's market calendar gives the same days.

**Derived figures.**
- **Trailing twelve-month (TTM) EPS** on a date uses the four quarters ending with the latest quarter that is usable on that date. It becomes available only when that latest quarter is usable. Example: TTM EPS for the twelve months to 30 Jun 2025 needs the Jun 2025 quarter, so it is first usable on Mon 18 Aug 2025 (row 1).
- **Piotroski F-score** for year t compares year t with year t−1, so it is available only once both years are usable. Year t−1 is always usable before year t, so in practice it is available from the first usable day of year t. Example: the F-score for FY2025 against FY2024 is first usable on Mon 2 Jun 2025 (row 2). If year t−1 is missing, the score is "No data" and the rule fails (OQ-14).

## 9. Alert message formats (mock)

*Illustrative layout only. The stock and prices are fictional and are not results.*

**Buy alert**
```
🌳 BANYAN — BUY ALERT                         [PAPER] (paper mode only)
EXAMPLECO Ltd (NSE: EXAMPLECO)   Small cap
Data as of 16 Oct 2026, NSE close (IST)

Entry:      ₹412 (suggested)
Stop-loss:  ₹388
Target:     ₹474 (+15%), within 2–4 weeks
Risk/reward: 2.6
Confidence: MEDIUM (4 of 6 conditions aligned)
Liquidity:  Medium (median daily value ₹X cr)

Why:
• Passes all 5 of your rules (Graham ₹X > price, DCF ₹X > price, F-score 7)
• Closed back above its 50-day average on 1.8× average volume
• Still below its 200-day average: room to recover
• No negative news in the last 7 days

Details: <dashboard link>
Not investment advice.
[ I bought ]  [ Skip ]
```

**Follow-ups**
```
✅ TARGET HIT — EXAMPLECO  ₹474 reached (+15%) after 12 trading days. Alert closed.
🛑 STOP-LOSS HIT — EXAMPLECO  ₹388 reached (−5.8%). Alert closed.
⚠️ CONSIDER SELLING EARLY — EXAMPLECO  Reason: promoter holding fell 2.1 points (quarterly shareholding, Sep 2026 quarter). Alert still open.
⌛ TIME STOP — EXAMPLECO  4 weeks passed without target or stop. Closed at ₹431 (+4.6%).
```
After "I bought": *"Got it. What was your fill price? Reply with a number, or tap [Use ₹412]."*

## 10. Data sources and hosting

**Decision D-10 (16 Dec 2026):** Banyan gets all market data from a broker data API. It never requests anything from NSE or BSE websites, files or APIs, so the exchanges' terms of use (the old R-02) are not in play for personal, single-user use. Source URLs below were opened on 16 Dec 2026. Anything marked "documented" comes from the provider's docs and has **not been called yet**; the Phase 0 data spike (§13) must confirm it.

### 10.1 Verified provider pricing and limits (checked 16 Dec 2026)

| | **Upstox API (primary)** | **Zerodha Kite Connect (fallback, paid)** | **Dhan Data API (fallback, paid)** |
|---|---|---|---|
| Cost | **₹0.** "All trading + data APIs are free of cost." The standard plan costs nothing; Upstox Plus (paid) only adds live-feed connections, depth and expired derivatives, none needed here. | Personal plan free but has **no market or historical data**. Connect plan **₹500/month per API key** includes historical and live data. From Oct 2026, 500 credits (₹500) if brokerage is ₹2,000 or more in a month; that depends on Vaibhav's trading and is not assumed. | Trading API free. **Data API ₹499 + taxes/month** (includes complete daily data and a Company Info API). The old free-if-you-trade offer was **discontinued**. Pro Traders ₹999 + GST. |
| Historical candles | V3 API. **Daily, weekly, monthly from Jan 2000**; minute and hour from Jan 2022. Daily: at most 1 decade per request, so about 3 requests per stock for the full history. | Daily candles on the paid plan; depth not stated in the docs. | Complete daily data on the Data API; request and depth limits not verified. |
| Instrument list | Free JSON files: complete, NSE, BSE (start-of-day list) plus a separate suspended-instruments file. Each stock has ISIN, symbol, instrument key and a security type. | Instruments dump via the API (not verified in detail). | Instrument master (not verified in detail). |
| Rate limits | Standard APIs 50/second, 500/minute, 2,000 per 30 minutes, **per API group** (candles, fundamentals and quotes each have their own allowance). Bulk quotes take up to 500 instruments per request and count as one request. | Historical candle: 3 requests/second. Quote: 1/second. | Data APIs: 5 requests/second. Quote: 1/second. |
| Auth | **Analytics Token:** read-only, free, **valid 1 year**, one per account, no redirect login and no static IP needed for market data, fundamentals and news. | Access token expires **every trading day** and needs the login flow again. | Access token; renewal rules not verified. |
| Account | Needs an Upstox account: the existing account in Vaibhav's wife's name, with her consent, for Phases 0 to 2, then Vaibhav's own before or at go-live (D-17). Opening is ₹0 and AMC is ₹0 in year 1, then ₹300 + 18% GST (about ₹354) a year for a non-BSDA account (Upstox pages, checked 16 Dec 2026). | Needs a Zerodha account. | Needs a Dhan account and funds in it to subscribe. |
| Sources | upstox.com/trading-api/ · upstox.com/developer/api-documentation/rate-limiting/ · …/analytics-token/ · …/v3/get-historical-candle-data/ · …/instruments/ | support.zerodha.com/…/historical-data-and-live-market-data-payment-plan · …/kite-connect-api-faqs · kite.trade/docs/connect/v3/historical/ · kite.trade/docs/connect/v3/exceptions/ | dhan.co/support/platforms/dhanhq-api/what-are-the-available-api-subscription-plans-and-how-can-i-subscribe-to-them/ · …/is-the-dhanhq-data-api-subscription-free-if-i-execute-a-minimum-number-of-trades-every-month/ · …/what-are-the-api-rate-limits-for-dhan/ |

**Order of use.** Upstox first (₹0). Angel One SmartAPI is a free second option: its homepage says "FREE APIs", but Atlas did not check its limits or historical depth this time. Kite Connect (₹500/month) and Dhan Data API (₹499 + taxes/month) are paid and **need Vaibhav's approval with the exact cost before any use** (NFR-11).

### 10.2 Data sources by need, and the gaps

| Need | Source (D-10) | Status |
|---|---|---|
| Universe | Upstox instrument JSON (NSE_EQ and BSE_EQ), deduped by ISIN; suspended list. CR-01 counted 4,944 ISINs from exchange lists, so the broker list must be reconciled against it. | Documented; not called |
| Daily prices and history | Upstox historical candles (daily from Jan 2000); daily update by bulk quotes (500 instruments per request, about 10 requests for the universe) or latest candles. | Documented. Unknown: whether candles are corporate-action adjusted; volume field in bulk quotes |
| Fundamentals | Upstox Fundamentals API (launched 11 May 2026): income statement (yearly or quarterly), balance sheet, cash flow, all standalone or consolidated, with line-item detail on request (fs=true); share holdings by quarter; key ratios; profile with sector; corporate actions. Its own limits: 50/second, 500/minute, 2,000 per 30 minutes per endpoint, same for every user. | Documented; sample responses show about 4 years of annual data (the real depth is measured in the Phase 0 spike; see gap 2) |
| Corporate actions | Upstox Corporate Actions API (dividend, bonus, split, rights with ex-dates) | Documented; not called |
| News | Upstox News API: last 7 days only, up to 30 instruments per request. Google News RSS for a limited set. | Documented. Weaker than exchange announcements |
| Sector | Upstox company profile (sector only, no industry) | Documented |
| Sentiment | VADER or FinBERT, free, run locally (OQ-23) | Not benchmarked |
| Fallbacks | Angel One SmartAPI (free, unverified), Kite Connect and Dhan (paid). yfinance `.NS` only for NSE price or snapshot gaps (unofficial; `.BO` rejected in CR-01). screener.in stays excluded because its terms forbid this use. | — |

**Fundamentals: what v2.0 said and where it now stands.** v2.0 required fundamentals "dated by filing date, from parsed NSE filings" in D-03, D-09, US-13, FR-04, FR-31, NFR-04, the Phase 0 and Phase 1 gates and risks R-03 and R-10. D-10 rules out NSE and BSE as sources, so all of those have been reworded to point at the broker API and the 45 and 60 day rule (D-15). The go-live gate itself (D-03) stands: no live alerts before a backtest on fundamentals as known at the time, now with a safety margin (§13.4). **Gaps in the new sourcing:**

1. **No filing dates.** The Upstox statements carry only a period label (for example "Mar 2025"), not the date the figures became public, and probably show restated values (disclosed in every backtest report, FR-46). A strict point-in-time backtest is not possible from this source, so **decided (D-15):** the backtest assumes figures became public 45 days after a quarter end and 60 days after a financial year end, and Banyan saves its own dated snapshots from day one. Some look-ahead remains for late filers and restated figures (R-14).
2. **Limited depth.** Upstox price candles go back to Jan 2000, but the Upstox Fundamentals API (launched May 2026) shows only about 4 annual periods in its sample responses. Vaibhav expects full history (19 Dec 2026). **Phase 0 measures the real depth** of annual and quarterly statements per company, including small caps and SME stocks. If the depth is full, nothing more is needed. If it is short, **Upstox stays the primary source**, and the team looks for a **free** second source only for the older financials, then brings the options to Vaibhav before the backtest pass bar is set (OQ-11). Any paid source needs his approval with the exact cost (NFR-11). If the depth really is about 4 years, then after one year for Piotroski's t−1 and the 45/60-day lag, all five rules can be scored for roughly 2.5 years, before the unseen hold-out period is taken out (Sentinel). The usable length is checked after the spike, before Vaibhav is shown a pass bar.
3. **Piotroski inputs.** Documented line items cover revenue, operating profit, net profit, total assets and liabilities, current assets and liabilities, equity capital and cash flow from operations. **Gross margin, long-term debt and shares issued are not documented**, so tests 5, 7 and 8 need proxies (OQ-18, OQ-36).
4. **Shares outstanding** are not documented. Without them market cap (rule 1), EPS and BVPS (rule 2) cannot be computed from statements. Key ratios give only the current P/E and P/B (OQ-36).
5. **Delisted stocks.** The instrument files list stocks available today. History for delisted or suspended stocks is probably not retrievable, so survivorship bias cannot be removed. **Decided (D-16):** disclose it in every backtest report and require an extra safety margin at the go-live gate.
6. **No source** for exchange announcements, promoter pledge, ASM/GSM and trade-to-trade lists, or the AMFI classification (OQ-15, OQ-22, OQ-36).
7. **Small caps and SME** coverage of the fundamentals API is unknown.

**Liquidity context (CR-01, a single day, 16 Oct 2026):** 1,464 of 3,043 NSE and 3,573 of 4,324 BSE equities traded less than ₹1 crore that day. Most of the universe is thinly traded, so the liquidity minimum matters.

### 10.3 ₹0 hosting architecture (proposed for Bolt and Nova review; D-11)

| Part | Design | Why it is free |
|---|---|---|
| Scheduler and compute | GitHub Actions scheduled workflows in the private `banyan-api` repo: the evening run (about 7:17 PM IST, with idempotent retries at 8:17 and 9:17 PM), a weekly fundamentals refresh, and Telegram polling. Cron supports an IANA timezone (Asia/Kolkata). Off-the-hour minutes avoid GitHub's start-of-hour delays. | GitHub Free private repos include compute worth $12 a month (about 2,000 Linux minutes at $0.006). With no payment method on file, usage is blocked at the limit, so there is no surprise bill. |
| Market data | Upstox Analytics Token, stored as an encrypted GitHub secret. | Free, read-only, valid 1 year. |
| Store of record | SQLite or Parquet file, kept as an asset on a private GitHub Release (each file under 2 GiB, no total size limit), downloaded, updated and re-uploaded by each run. The Actions cache (10 GB per repo) is only a speed-up. Not committed to git. | Release assets are not metered; artifacts (500 MB) are too small. (OQ-34) |
| Serving store | Cloud Firestore on Spark: rules and versions, watchlist, alerts, trades, track records, and per-stock detail exports for the watchlist, open and recent alerts and skipped setups. Only changed documents are written. | Spark: 1 GiB stored, 20K writes and 50K reads a day. |
| Dashboard | `banyan-web` as a static app on Firebase Hosting. Firebase Authentication (email and password, sign-ups off) for Vaibhav only; Firestore rules deny every other user. The rules page writes to Firestore and the next run picks the change up (US-02 AC4). | Hosting: 10 GB stored, 360 MB a day. Authentication email sign-in is free on Spark. |
| Alerts and buttons | Telegram Bot API. Sending happens in the evening run. Button presses are collected with getUpdates by the evening run and a few short polling workflows a day; Telegram keeps unread updates for 24 hours. | The Bot API is free. |
| What Spark cannot do | **Cloud Functions and Cloud Storage for Firebase are Blaze only** (card required), so there is no server, no HttpOnly session cookie and no instant webhook on Spark. | — |

**Rough free-minute budget (estimates for Bolt to confirm in the spike).** One-off backfill: about 4,900 stocks × 3 requests = 14,800 candle requests, which at 2,000 per 30 minutes takes about 3.7 hours, so run it **once from a local machine**, not on Actions. Evening run: about 10 to 20 minutes (bulk quotes, news, fundamentals only for candidates that pass the cheap rules). Weekly fundamentals refresh: about 20 to 30 minutes. Polling: 1 minute each. Expected total about 400 to 800 of 2,000 minutes a month.

**Limits and the upgrade path.**

| Limit | What happens | Upgrade path (needs Vaibhav's approval if it costs money) |
|---|---|---|
| Button presses are handled in batches, not instantly | "I bought" and the fill-price question wait for the next poll (OQ-25) | Free: a Cloudflare Workers webhook (free plan 100,000 requests a day; whether it needs a card was not checked). Paid: Firebase Blaze Cloud Functions |
| No server-side session | Firebase Authentication tokens replace the HttpOnly cookie; a rules mistake would expose data (R-18) | Blaze Cloud Functions or Cloud Run (card) |
| Stock detail only for a few hundred stocks | US-12 is met for watchlist, alert and skipped-setup stocks, not for all ~4,900 | Larger serving store (Blaze Firestore or another DB; alternatives not verified) |
| 2,000 Actions minutes | Runs stop at the limit | Run the job on Vaibhav's own machine with cron, or a paid GitHub plan |
| Upstox Analytics Token expires after 1 year | Data stops | Renew the token (FR-44) |
| Upstox changes terms or pricing | Data stops or costs money | Fallback providers in §10.1 |

### 10.4 Checked sources (16 Dec 2026)
- Firebase plans and limits: firebase.google.com/pricing
- GitHub Actions billing, runner rates and artifact and cache storage: docs.github.com/en/billing/concepts/product-billing/github-actions
- GitHub Actions limits, cron interval and delays: docs.github.com/en/actions/reference/limits and docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows
- GitHub release asset limits: docs.github.com/en/repositories/releasing-projects-on-github/about-releases
- Upstox fundamentals, news and corporate actions: upstox.com/developer/api-documentation/announcements/company-fundamentals-api/ and the get-income-statement, get-balance-sheet, get-cash-flow, get-share-holdings, get-key-ratios, get-corporate-actions and get-news pages
- Telegram update retention: core.telegram.org/bots/api
- Cloudflare Workers free plan: developers.cloudflare.com/workers/platform/pricing/
- Upstox API usage policy (token sharing, private use): upstox.com/developer/api-documentation/api-usage-policy/
- Upstox inactive-account rules: upstox.com/market-talk/inactive-trading-account-explained/ and assets.upstox.com/website/forms/policy-for-treatment-of-dormant-account.pdf
- Upstox account charges: upstox.com/open-demat-account/ and upstox.com/brokerage-charges/
- Upstox rules and regulations (credentials): upstox.com/files/rules-and-regulations-securities.pdf

## 11. Success metrics

No performance targets are set in this PRD. The backtest pass bar is agreed with Vaibhav (OQ-11) before the Backtest gate, plus the safety margin in §13.4 (OQ-37).

| # | Metric | Target | Source |
|---|---|---|---|
| SM-1 | Buy alerts sent for stocks failing an enabled rule | 0 | Tests, alert log |
| SM-2 | Live (untagged) alerts sent before go-live approval | 0 | Alert log |
| SM-3 | Backtest reviewed by Vaibhav and meeting the agreed bar plus the safety margin (§13.4), on point-in-time fundamentals | Signed off | Backtest report |
| SM-4 | Paper-trading period completed and reviewed | Signed off | Paper record |
| SM-5 | Live results compared with backtest and paper results, by confidence level | Reported monthly; tolerance agreed with Vaibhav | Track records |
| SM-6 | Confidence levels are meaningful (win rate rises from Low to High) | Checked in backtest and paper; no fixed target | Track records |
| SM-7 | Open alerts with every follow-up delivered (target / stop / time stop) | All | Alert log |
| SM-8 | Alert volume stays "rare" (no daily nudges) | Expected monthly range agreed with Vaibhav after the backtest | Alert log |
| SM-9 | Trading days with evaluation completed or visibly failed by 10:00 PM IST | Every trading day | Run log |
| SM-10 | Spend without Vaibhav's approval | None | This PRD |
| SM-11 | Free-tier headroom (Actions minutes, Firestore operations, Hosting transfer) | At least 20% spare every month | System status |

## 12. Risks and mitigations

| ID | Risk | Impact | Mitigation |
|---|---|---|---|
| R-01 | **Regulatory (SEBI):** any public or third-party use of Banyan's alerts or recommendations would require SEBI Research Analyst / Investment Adviser registration. | High | Single user, private, password-protected; Telegram allow-listed to Vaibhav's chat only; "Not investment advice" on every page and alert; public use is out of scope and would need legal review and registration first. |
| R-02 | **Data-provider terms and access (replaces the v2.0 NSE terms-of-use risk):** Vaibhav's decision (D-10, 16 Dec 2026) is that NSE's terms of use do not apply because use is personal and Banyan never contacts NSE or BSE. The remaining exposure is the broker provider: its API terms (not reviewed in this pass), a free plan turning paid, a withdrawn endpoint, or the account or token being closed. | Medium | Never call NSE or BSE (FR-39, CI check); personal single-user use only (R-01); provider-neutral data layer with fallbacks (FR-40, §10.1); any paid fallback needs Vaibhav's approval (NFR-11); Upstox's API usage policy was read on 16 Dec 2026 (see R-19). Counsel review was offered and not requested. |
| R-03 | **Data quality:** missing or stale fundamentals for small caps; broker statements are summaries (standalone vs consolidated, banks and financials, restated figures); unadjusted prices around corporate actions if the candles are not adjusted; incomplete Piotroski inputs (§10.2). | High | Ratios computed by Banyan; "No data" fails a rule (OQ-14); reconciliation checks and a guard against implausible price moves; sample audits by Sentinel; Phase 0 data spike measures coverage before the build commits to the source. |
| R-04 | **Survivorship and look-ahead bias in backtests:** testing only today's listed stocks, or using restated or latest fundamentals, inflates results. | High | Universe from the broker's instrument files plus whatever delisted history exists (limited, see R-14); fundamentals dated by the 45 and 60 day rule (D-15); latest figures banned from backtests; survivorship disclosure and gate margin (D-16); a no-look-ahead test (NFR-04). |
| R-05 | **Liquidity:** small and SME stocks can be thin; the entry, stop and target may not be achievable; large SME lot sizes. | High | Liquidity minimum and label in every alert; slippage in the backtest; trade-to-trade and surveillance-list stocks excluded (OQ-22). |
| R-06 | **Penny stocks (future phase):** pump-and-dump schemes, manipulation, very low liquidity, wide spreads, frequent surveillance actions. | High | Out of scope; only enter that phase after good short-term live results and separate rules, with Vaibhav's approval (§13). |
| R-07 | **Overfitting:** tuning the trigger, stop and confidence to the past. | Medium | Unseen hold-out period required in the backtest and at the gate (FR-31, FR-47); few parameters; paper trading before live; compare live results with the backtest (SM-5). |
| R-08 | **End-of-day only:** stops and targets hit intraday are detected late; there are gap-downs through the stop. | Medium | Use the day's high and low for checks (OQ-06), model gaps in the backtest, and flag the limitation in follow-ups. |
| R-09 | **Source breakage:** the broker API changes endpoints, formats or limits; Upstox rate-limit breaches can suspend access; yfinance breaks if used. | Medium | Retries with backoff, throttling below limits (NFR-10), failure visibility, no alerts on failed runs, fallback providers (§10.1). |
| R-10 | **Fundamentals-history effort:** the fundamentals ingester and the date-alignment method are the largest work item and on the critical path to the go-live gate. Less parsing than XBRL, but the data is thinner (§10.2). | Medium | Plan it as the first major build item; start with the fields the default rules need; run the Phase 0 spike first. |
| R-11 | **Host availability:** resolved by D-11 for the evening run (GitHub Actions, no personal machine needed). Residual: scheduled runs can be delayed or dropped at busy times, and button presses are handled in batches (R-17). | Low | Idempotent retries at later times; failure notice; see R-17. |
| R-12 | **Over-reliance:** Vaibhav acts on the confidence rating without context. | Medium | Reasons and data gaps visible; track records per confidence level; disclaimer. |
| R-13 | **Credential exposure:** the bot token, password or broker token leak through a repo. | Medium | Private repos; secrets outside version control; free secret scanning in CI where available. |
| R-14 | **Broker-only data gaps for backtests:** no filing dates, possibly only about 4 years of statement history (samples; real depth measured in Phase 0), no delisted stocks, and no documented shares outstanding, gross margin, long-term debt or shares issued (§10.2). Decided handling: fundamentals count as public 45 days after a quarter end and 60 days after a financial year end (D-15); delisted stocks cannot be covered (D-16). **Residual:** companies that file later than 45 or 60 days, and restated figures, still leak some look-ahead; survivorship bias remains, so results probably look better than real trading. | High | The 45 and 60 day rule; Banyan's own dated snapshots from day one (FR-45) so paper and live use true first-seen dates; survivorship disclosure in every report (FR-46); extra safety margin at the go-live gate (§13.4, approved, D-19); Phase 0 spike measures the other gaps and the real fundamentals depth, including small caps; if the depth is short, Upstox stays primary and free second-source options for older financials go to Vaibhav before the pass bar is set (§10.2 gap 2); short-history check before the pass bar (OQ-11); restated figures disclosed (FR-46, D-18); Covid-extended deadlines for 2020–21 (D-18); every report states the limits (FR-43). |
| R-15 | **Token and credential expiry:** the Upstox Analytics Token lasts 1 year and there is only one per account; if it lapses or is revoked, data stops. | Medium | 30-day expiry notice (FR-44); failed-run notice; the token is read-only (NFR-16); renewal needs the account holder's login (R-19). |
| R-16 | **Free-tier ceilings:** GitHub Actions ($12 of compute, about 2,000 Linux minutes, 500 MB artifacts), Firestore (1 GiB, 20K writes and 50K reads a day), Hosting (360 MB a day). Hitting one stops runs or writes. | Medium | Budget in §10.3; headroom check (FR-42); NFR-15; local backfill; upgrade path needs approval. |
| R-17 | **Scheduling and button latency:** GitHub scheduled runs can be delayed or dropped under load and run at most every 5 minutes; "I bought" and "Skip" are processed in batches (Telegram keeps updates 24 hours). | Medium | Retries; off-the-hour schedules; polling windows; webhook upgrade path (§10.3); the dashboard can edit fill prices (US-07 AC3). |
| R-18 | **Serverless dashboard security:** Firebase Spark has no server for HttpOnly sessions; a Firestore rules error could expose Vaibhav's trades and rules. | Medium | Deny-by-default rules allowing only his user ID; rules tests in CI (Sentinel); no public sign-up; review before Phase 2 (OQ-33). |
| R-19 | **Family broker account (grey area):** Phases 0 to 2 use the Upstox account in Vaibhav's wife's name. Upstox's API usage policy says to keep the API key, secret and tokens private and "not share them with anyone", and to use market data "for your own private use only". Nothing in Upstox's pages allows or forbids a family member's account, so the use is a grey area, and Upstox could revoke the token. The account may also be inactive (24 months without trades) and need reactivation before a token can be obtained (unverified). | Medium | The account holder generates the Analytics Token herself, with her recorded consent; her password, PIN and OTP are never shared. The token is read-only, stored only in GitHub encrypted secrets, and used privately by Banyan. Vaibhav opens his own account before or at go-live (D-17, FR-48) and the old token is revoked. Preconditions in §13.5. Optional: ask support@upstox.com to confirm in writing. |

## 13. Release phases

No calendar dates; dates are agreed in the sprint plan.

| Phase | Scope | Exit gate (sign-off) |
|---|---|---|
| **0. Foundations** | D-10 and D-11 decided (done, 16 Dec 2026); preconditions in §13.5 met, then the read-only Analytics Token (D-17); **data spike** (call the Upstox APIs and measure: universe count against CR-01's 4,944, candle adjustment, fundamentals depth (annual and quarterly, per company, including small caps and SME; if short, free second-source options for older financials go to Vaibhav before the pass bar is set) and coverage for small caps and SME, shares outstanding, delisted history; report to Vaibhav; the OQ-31 and OQ-32 rules are decided, the spike measures how much they matter); repos and CI; local backfill; fundamentals ingester and date alignment; news; indicators; rules engine; field catalogue; Firebase dashboard skeleton with login. | Data audit passed (Sentinel); spike report reviewed by Vaibhav; usable backtest history length checked after the spike, with the hold-out period taken out, before the pass bar is proposed (OQ-11); dated fundamentals available for the agreed backtest period (Bolt, Sentinel). |
| **1. Backtest** | Backtest engine; tune the trigger, stop, risk/reward minimum and confidence; reports by confidence level. | **Hard go-live gate, part 1:** backtest run on **fundamentals as known at the time (each figure treated as public 45 days after its quarter end or 60 days after its financial year end, D-15), not the latest figures**, over the agreed period, judged only on the unseen hold-out period (FR-31, FR-47), with the bias disclosure in the report (FR-46); results reviewed by Vaibhav and **meeting the bar agreed with him plus the safety margin in §13.4** (OQ-11, OQ-37). Sign-off: Vaibhav. |
| **2. Paper trading** | Live data; [PAPER]-tagged Telegram alerts and follow-ups; buttons; both track records; full dashboard. | Paper period (length OQ-12) completed; results reviewed against the backtest; no critical or major bugs; zero rule-violating alerts. Sign-off: Sentinel, then Vaibhav. |
| **3. Live alerts (MVP)** | The go-live switch is turned on by Vaibhav; live alerts for small-cap swing trades. | Vaibhav's recorded approval (US-15). Ongoing: monthly review of live results vs backtest (SM-5). |
| Later A | Monitoring his holdings (included earlier only if simple; e.g. rule-break and news nudges on holdings he enters by hand). | Separate PRD addendum. |
| Later B | Long-term picks (separate rule set and horizon). | Separate PRD addendum and backtest. |
| Later C | Penny stocks. | Only after good short-term live results (criteria OQ-30), with documented pump-and-dump and liquidity controls and Vaibhav's approval. |

### 13.1 Definition of Ready (story / ticket)
- Linked to a BAN-US story and FR IDs.
- Acceptance criteria in Given/When/Then and testable.
- Design reference (UI work) and API contract (API work) available.
- Dependencies known; no unresolved blocking open question.
- No paid dependency, or Vaibhav's approval with the exact cost recorded.
- For data work: the source is consistent with the D-10 decision (broker API only; no NSE or BSE requests).

### 13.2 Definition of Done
- Merged to `main` via an approved PR with green CI.
- Tests added and passing (pytest for the API; Playwright for the UI where applicable); the backtest has tests for determinism and no look-ahead.
- Acceptance criteria verified; mapped test-plan checks pass.
- No secrets in either repo; no order-placing code paths.
- "Not investment advice" on affected pages and messages; times in IST; "No data" for missing values.
- Docs updated (spec, README, changelog); rule-set and parameter versions recorded.

### 13.3 Document versioning
Documents live in `/docs` and are named `banyan-<doc>-v<major>.<minor>.md`. Minor versions are for clarifications; major versions are for scope or logic changes. Approved versions are never edited in place; each change creates a new version with a Document history entry and re-approval by the affected sign-offs.

### 13.4 Backtest gate safety margin (D-16)

**Approved by Vaibhav on 16 Dec 2026 (D-19, OQ-37).** Delisted stocks cannot be covered, so the backtest probably looks better than real trading would. To allow for that, the Backtest gate (Phase 1, part 1) is cleared only if the result beats the agreed bar (OQ-11) by an extra margin. The margin uses only metrics the PRD already defines (US-13 AC3) and adds no new metric.

| Existing metric | Agreed bar (OQ-11) | Approved margin | Gate threshold |
|---|---|---|---|
| Win rate (hit rate), overall and for each confidence level the bar covers | B | **+ 5 percentage points** | at least B + 5 points |
| Maximum drawdown | D (the largest drawdown Vaibhav accepts) | **one-fifth stricter** | no more than 0.8 × D |

*Illustration only, not agreed numbers:* a bar of 55% win rate becomes 60%, and a drawdown limit of 20% becomes 16%. Average return, number of alerts and holding days stay as agreed under OQ-11, with no extra margin. The margin applies to the Phase 1 backtest only, measured on the unseen hold-out period (FR-47). Maximum drawdown is computed with the position-sizing model in NFR-17. The values are judgement calls: the spike cannot measure the bias, because the missing stocks are missing. Vaibhav approved these values on 16 Dec 2026. The gate report shows each metric, its bar, its threshold and pass or fail (FR-47).

### 13.5 Phase 0 entry preconditions (D-17)

1. **Account is not inactive.** Upstox marks an account inactive after 24 months with no trading activity; updating email, mobile or address counts as activity. Before any token is generated, confirm in the Upstox app that the wife's account is not inactive. If it is, it must be reactivated first (in-person or video verification, confirm or update details, KRA status check; the 24-month clock then restarts). Whether an inactive account can still produce an Analytics Token is unverified.
2. **Consent.** The account holder's consent to use her account for read-only market data is recorded in writing before the token is generated.
3. **Token handling.** She generates the Analytics Token herself on the Upstox Developer Apps page. The token goes only into GitHub encrypted secrets, never into a repo or a chat. Her login password, PIN and OTP are never shared.
4. **Own account.** If Banyan works, Vaibhav opens an Upstox account in his own name before or at go-live (opening ₹0, AMC ₹0 in year 1, then about ₹354 a year for a non-BSDA account). This paid item is pre-agreed in principle; the exact fee is confirmed and recorded at opening (NFR-11). The token is then swapped (FR-48).

## 14. Decisions recorded

| ID | Decision | Source |
|---|---|---|
| D-01 | Telegram bot (free) is the alert channel; WhatsApp is rejected because of its per-message cost. | Interview, 18 Oct 2026 |
| D-02 | **Banyan's track record counts every alert it sends, including ones Vaibhav skipped. Vaibhav's record covers only the trades he took** ("I bought"). | Interview, 18 Oct 2026 |
| D-03 | **Hard go-live gate:** no live alerts until the backtest runs on fundamentals as they would have been known at the time (not the latest figures) and passes the bar agreed with Vaibhav **plus the safety margin in §13.4** (D-16). *Amended 16 Dec 2026:* "from parsed NSE filings" is removed (D-10); "as known at the time" means the period end plus 45 days for a quarter or 60 days for a financial year (D-15). | Interview, 18 Oct 2026; amended 16 Dec 2026 |
| D-04 | Default rules are as in §8.1; P/E ≤ 50 was considered and removed for now, and the builder must support it. | Interview, 18 Oct 2026 |
| D-05 | End-of-day data is enough for the MVP. | Interview, 18 Oct 2026 |
| D-06 | Swing trades are the MVP focus; long-term picks and monitoring his holdings are later phases unless they're simple. | Interview, 18 Oct 2026 |
| D-07 | Free tools and data only; anything paid needs Vaibhav's approval with an exact cost. | Carried from v1.1 |
| D-08 | Two private repos on `v4ibh4v`: `banyan-api` (Python/FastAPI) and `banyan-web`. | Carried from v1.1 |
| D-09 | Fundamentals-history ingestion is on the critical path before the Backtest phase, not a later phase, because of D-03. This resolves CR-01 decision 3. *Amended 16 Dec 2026:* the source is the broker fundamentals API, not NSE XBRL filings (D-10). | Atlas, from D-03; amended 16 Dec 2026 |
| D-10 | **Market data source.** NSE's terms of use do not apply, because Banyan is for personal use and never contacts NSE or BSE. All market data comes from a broker data API: **Upstox API (primary, ₹0)**, with Zerodha Kite Connect (₹500/month) and Dhan Data API (₹499 + taxes/month) as paid fallbacks that need Vaibhav's approval before use. Resolves OQ-01; rewrites R-02. | Vaibhav, 16 Dec 2026 |
| D-11 | **Hosting.** Free for now, on Firebase. Architecture: Firebase Hosting and Authentication, Firestore (Spark plan), the evening scan on a GitHub Actions scheduled workflow in the private repo, and the Telegram Bot API (§10.3). No Blaze plan or card without approval. Resolves OQ-16. | Vaibhav, 16 Dec 2026 |
| D-12 | **Price rules are checked at entry only.** Fundamental rules (market cap, Graham Number, DCF, Piotroski) continue to count for sell-early nudges. Resolves OQ-13. | Vaibhav, 16 Dec 2026 ("Default is fine") |
| D-13 | **All other open questions (OQ-02 to OQ-30, except those restated above): the proposed defaults are accepted.** Each is marked decided on 16 Dec 2026 in §15. Items that default to "Bolt to define" become tech-spec obligations (§15.1); numeric bars Vaibhav must still sign off (OQ-11, OQ-12, OQ-30) are noted as such. | Vaibhav, 16 Dec 2026 ("For all other questions - Default is fine") |
| D-14 | Consequence of D-10 recorded by Atlas: sources for NSE filings, announcements, bhavcopy and exchange lists are replaced by the broker API (§10.2), and the gaps this creates are tracked as R-14 and OQ-31 to OQ-36. The gaps were settled by Vaibhav on 16 Dec 2026 in D-15 to D-17. | Atlas, 16 Dec 2026 |
| D-15 | **Backtest fundamentals dating (OQ-31).** A figure counts as public 45 days after each quarter end and 60 days after each financial year end (period end plus the lag, never the period end itself), usable from the next trading session. Examples: the quarter ended 30 Jun is public from 14 Aug, and the year ended 31 Mar from 30 May; each is usable from the next trading session after that date. Banyan saves its own dated fundamentals snapshots from day one (FR-45). Amends D-03; updates R-14, FR-04, FR-05, FR-31, FR-43, NFR-04. | Vaibhav, 16 Dec 2026 |
| D-16 | **Survivorship bias (OQ-32).** Delisted stocks cannot be covered. (a) Every backtest report must disclose survivorship bias plainly (FR-46). (b) The go-live gate requires clearing the agreed bar by an extra safety margin. The margin values in §13.4 (win rate + 5 points, drawdown limit 0.8 × the agreed limit) were proposed by Atlas and **approved by Vaibhav on 16 Dec 2026 (D-19)**. | Vaibhav, 16 Dec 2026 (decision); margin values approved 16 Dec 2026 |
| D-17 | **Broker account (OQ-35).** Phases 0 to 2 use the existing Upstox account in Vaibhav's wife's name, with her consent, for the read-only Analytics Token. If Banyan works, Vaibhav opens an Upstox account in his own name before or at go-live (opening ₹0, AMC ₹0 in year 1, then about ₹354 a year; a paid item pre-agreed in principle). Preconditions: §13.5. Risk: R-19. | Vaibhav, 16 Dec 2026 ("lets start with my wife's account and if things are working I will create an account under my name") |
| D-18 | **Date-lag clarifications and bias disclosure (Sentinel's review).** (a) A figure is first usable in the evaluation of the first trading session strictly after its assumed public date (§8.7). (b) For 2020–21 periods with a SEBI Covid extension, the assumed public date is the later of the 45/60-day date and the extended deadline: 31 Mar 2020 → 31 Jul 2020; 30 Jun 2020 → 15 Sep 2020; 31 Mar 2021 → 30 Jun 2021 (SEBI circulars of 24 Jun 2020, 29 Jul 2020 and 29 Apr 2021). No extension was found for the Sep 2020 and Dec 2020 quarters. (c) The backtest report discloses that broker data probably holds restated figures (FR-46). (d) TTM EPS and Piotroski availability as in §8.7. | Vaibhav approved (b) and (c), 19 Dec 2026 (defaults Atlas stated, no objection); (a) and (d) Sentinel, accepted by Atlas |
| D-19 | **Gate safety margin values (OQ-37).** Win rate at least the agreed bar + 5 percentage points; maximum drawdown at most 0.8 × the agreed limit (§13.4). | Vaibhav, 16 Dec 2026 ("Approved on the safety margin") |
| D-20 | **Product name.** Banyan stays the working name, and the repos stay `banyan-api` and `banyan-web`. The name can change later. Shortlist: EquityWits, Cedwyn and Radryn (OQ-38). | Vaibhav, 19 Dec 2026 ("stay with what we have"; "we can change the name later but keep this as an option") |
| D-21 | **PRD approval.** Banyan PRD v2.3 is approved. Repos may be created after approval; code waits for the tech spec sign-off. | Vaibhav, 19 Dec 2026 ("PRD is approved") |

## 15. Open questions and resolutions

On 16 Dec 2026 Vaibhav accepted the proposed defaults for all of OQ-01 to OQ-30 and made the decisions on OQ-01 (D-10), OQ-13 (D-12) and OQ-16 (D-11). The proposed default is kept in the resolution where it was accepted as written. Where the data and hosting research changed the answer, the change is stated.

| ID | Question | Resolution | Owner | Converted to | Decided |
|---|---|---|---|---|---|
| OQ-01 | **NSE terms of use clause 9** (CR-01 decision 1): accept the risk for throttled personal use, switch prices to a broker data API (Upstox / Angel One), or go licensed? Includes the BSE terms (not reviewed). | **Decided (D-10).** Prices, fundamentals, corporate actions and news come from a broker data API; NSE and BSE are never contacted. Upstox is primary (₹0); Kite Connect and Dhan are paid fallbacks needing approval. Counsel review not requested. | Vaibhav (Counsel) | D-10, R-02, FR-02, FR-03, FR-39, FR-40, NFR-10 | 16 Dec 2026 |
| OQ-02 | News as a separate signal next to the alert logic or inside it (CR-01 decision 2)? | Decided: separate. News feeds reasons, the sell-early nudge and possibly a confidence condition; not in the trigger until the backtest shows it helps. | Atlas | FR-06, FR-07 | 16 Dec 2026 |
| OQ-03 | Fundamentals history via XBRL as its own phase (CR-01 decision 3)? | Decided by D-09 (amended): ingestion stays on the critical path in Phase 0, now from the broker fundamentals API instead of NSE XBRL. Date alignment is OQ-31. | Atlas, Bolt | D-09, FR-04, R-10 | 16 Dec 2026 |
| OQ-04 | Liquidity minimum of ₹1 crore median daily traded value (60 sessions, ≥ 90% of sessions traded) as the starting threshold (CR-01 decision 4)? Bands for the liquidity label? | Decided: ₹1 crore median daily traded value (60 sessions, at least 90% of sessions traded) as the starting minimum; label bands and tuning in the tech spec and the backtest. | Atlas, Bolt | FR-14, FR-18; tech spec | 16 Dec 2026 |
| OQ-05 | Where are NSE results filings after Dec 2024 (SEBI integrated-filing format?), and how deep is BSE coverage? This affects whether the backtest period reaches the present. | Closed, no longer applies: NSE filings are not used (D-10). Replaced by the Phase 0 spike on the broker fundamentals depth and coverage. | Bolt | D-10, OQ-31; Phase 0 | 16 Dec 2026 |
| OQ-06 | Do stop and target checks need intraday data? With end-of-day data, use the day's high and low or the close? How should gaps through the stop be handled? | Decided: end-of-day high and low checks, alerts in the evening; reviewed after paper trading. | Bolt, Vaibhav | FR-23, R-08; tech spec | 16 Dec 2026 |
| OQ-07 | DCF method: inputs and assumptions (cash-flow base FCF vs earnings, growth rate and how long, terminal growth, discount rate, net debt, share count, standalone vs consolidated, handling negative cash flow, how often it's recomputed). Same basis questions for EPS and BVPS in the Graham Number. | Decided: Bolt defines the DCF, EPS and BVPS basis in the tech spec; Vaibhav reviews. Inputs are limited to what the broker statements give (§10.2). | Bolt | Tech spec (§15.1) | 16 Dec 2026 |
| OQ-08 | Exact rebound trigger: 20 vs 50-day average, confirmation, volume multiple and lookback, minimum days on the watchlist. | Decided: tuned in the backtest. | Bolt | FR-15; tech spec | 16 Dec 2026 |
| OQ-09 | Confidence model: which conditions count, and how many make Low / Medium / High. | Decided: Bolt defines the conditions; checked in the backtest. | Bolt, Atlas | FR-17; tech spec | 16 Dec 2026 |
| OQ-10 | Stop-loss method and the minimum risk/reward for a setup to be sent. | Decided: tuned in the backtest. | Bolt | FR-16; tech spec | 16 Dec 2026 |
| OQ-11 | Backtest pass bar and the period length ("several years"), including cost and slippage assumptions and the out-of-sample split. | Decided as a process: Atlas and Bolt propose the pass bar, period, costs and out-of-sample split at the Phase 0 exit; **Vaibhav still signs off the numbers** at the Backtest gate. No figures are fixed yet; the gate also adds the safety margin in §13.4 (approved, D-19). *Added v2.3:* before the pass bar is proposed, the usable history length is checked against the Phase 0 depth measurement (including the fundamentals depth, §10.2 gap 2), after taking out the year Piotroski needs and the unseen hold-out period (FR-31). The proposal also fixes the hold-out split, the minimum alerts per confidence level (FR-52) and the drawdown sizing values (NFR-17). | Vaibhav, Atlas | Phase 1 gate | 16 Dec 2026 |
| OQ-12 | Paper-trading length; are paper alerts sent to Telegram (tagged [PAPER]) or kept on the dashboard only? | Decided: paper alerts go to Telegram tagged [PAPER]; the length is agreed with Vaibhav at the Backtest gate. | Vaibhav | US-14, FR-32 | 16 Dec 2026 |
| OQ-13 | Which rules are checked at entry only and which are "continuing" (rule 4 conflicts with a successful rebound)? | **Decided (D-12):** price-based rules at entry only; fundamental rules continuing. | Vaibhav, Atlas | D-12, §8.1 | 16 Dec 2026 |
| OQ-14 | Does a stock with "No data" for a rule's field fail that rule? | Decided: a stock with "No data" for a rule's field fails that rule. | Vaibhav | FR-13, US-03 AC2 | 16 Dec 2026 |
| OQ-15 | Definition of "small cap" (SEBI/AMFI rank 251+ vs a ₹ band) alongside the ₹3,000 crore floor; source not verified. | Decided: use the AMFI semi-annual list once verified. It is not an NSE or BSE source, but it is not verified. Fallback if it is unusable: rank by Banyan's own market-cap calculation, which needs shares outstanding (OQ-36). | Atlas, Bolt | FR-14; OQ-36 | 16 Dec 2026 |
| OQ-16 | Hosting: local machine vs a free-tier host, so that the evening run, the Telegram buttons and the dashboard link work when his machine is off. | **Decided (D-11):** free hosting on Firebase with the architecture in §10.3. | Bolt, Vaibhav | D-11, §10.3, FR-41, NFR-08, NFR-15 | 16 Dec 2026 |
| OQ-17 | Sector/industry source (not verified). | Decided: Upstox company profile (sector only). Industry is not available from it. To be confirmed in the spike. | Bolt | §10.2 | 16 Dec 2026 |
| OQ-18 | Piotroski for banks and financials, and handling missing tests. | Decided: Bolt proposes the treatment of banks and financials and missing tests, including proxies for the inputs the broker data lacks (§10.2). | Bolt | Tech spec (§15.1); OQ-36 | 16 Dec 2026 |
| OQ-19 | Hypothetical fill and exit rules for Banyan's record (entry at the next session's open vs the suggested price, and same-day hits of both the stop and the target). | Decided: Bolt defines the hypothetical fill and exit rules; the same rules in backtest, paper and live; Sentinel verifies. | Bolt, Sentinel | FR-25; tech spec | 16 Dec 2026 |
| OQ-20 | Session lifetime / expiry for the dashboard login (carried from v1.1). | Decided: defined in the tech spec. Under D-11 the session is a Firebase Authentication session (OQ-33). | Bolt | US-01; OQ-33 | 16 Dec 2026 |
| OQ-21 | Corporate-action source for adjustments (not verified). | Decided: use the Upstox Corporate Actions API for adjustments. Whether the candles are already adjusted is unknown and is checked in the spike. | Bolt | FR-03; §10.2 | 16 Dec 2026 |
| OQ-22 | Exclude ASM/GSM surveillance and trade-to-trade stocks from alerts (lists not verified)? | Decided: exclude ASM, GSM and trade-to-trade stocks. No broker source is documented, so until one is found Banyan excludes suspended instruments and non-normal security types in the Upstox instrument files (to verify). | Atlas, Bolt | R-05; OQ-36 | 16 Dec 2026 |
| OQ-23 | Headline sentiment model: VADER vs FinBERT, benchmarked on ~200 labelled headlines. | Decided: Bolt benchmarks VADER and FinBERT on about 200 labelled headlines. | Bolt | FR-07; tech spec | 16 Dec 2026 |
| OQ-24 | Holdings monitoring: is it simple enough for the MVP (holdings entered by hand), or later? | Decided: later phase, unless trivial. | Vaibhav, Atlas | §13 Later A | 16 Dec 2026 |
| OQ-25 | Telegram bot setup: Vaibhav creates the bot via BotFather and shares the chat ID; long polling vs a webhook. | **Decided with a change:** the default of long polling is not possible without an always-on process. Instead, getUpdates polling runs inside the scheduled workflows, so button presses are handled in batches. Free upgrade path: a Cloudflare Workers webhook (§10.3). | Bolt, Vaibhav | FR-20, FR-22, R-17 | 16 Dec 2026 |
| OQ-26 | Re-alert policy: after an alert closes or is skipped, how soon can the same stock alert again? | Decided: Bolt proposes a cooldown; tuned in the backtest. | Bolt | FR-19; tech spec | 16 Dec 2026 |
| OQ-27 | Time stop: is "4 weeks" 20 trading sessions or 28 calendar days? | Decided: 20 NSE trading sessions. | Vaibhav | US-08 AC4 | 16 Dec 2026 |
| OQ-28 | Should data failures send a Telegram system notice (one per failure day), or only show on the dashboard? | Decided: one Telegram notice per failure day. | Vaibhav | FR-34 | 16 Dec 2026 |
| OQ-29 | Should skipped alerts get follow-ups too (marked "(skipped)")? | Decided: yes. Skipped alerts get follow-ups, marked "(skipped)", and still count in Banyan's record. | Vaibhav | FR-23, FR-25 | 16 Dec 2026 |
| OQ-30 | Criteria for "good short-term results" before the penny-stock phase. | Decided as a process: criteria are set with Vaibhav after the live review; nothing is fixed now. | Vaibhav, Atlas | §13 Later C | 16 Dec 2026 |

### 15.1 Tech-spec obligations from accepted defaults
Bolt's tech spec v2.x must define, and Vaibhav must review: the DCF method and EPS/BVPS basis (OQ-07); the rebound trigger (OQ-08); the confidence conditions (OQ-09); the stop-loss method and minimum risk/reward (OQ-10); Piotroski for banks and missing inputs (OQ-18); hypothetical fill and exit rules (OQ-19); session handling under Firebase Authentication (OQ-20); the re-alert cooldown (OQ-26); the liquidity label bands (OQ-04); and the data-source adapter, the D-15 fundamentals dating and snapshot store, and the storage design (OQ-33, OQ-34, OQ-36; these three stay with Bolt for the tech spec). Also from v2.3: the drawdown position-sizing values (NFR-17), the concurrency group and backup copies (FR-49), and Nova's deferred items in §15.3. Sentinel's test plan v2.x must cover D-10 (FR-39), the no-look-ahead rule and the free-tier limits.

### 15.2 Open questions raised in v2.1 and v2.2
These arise from decisions D-10 and D-11. OQ-31, OQ-32 and OQ-35 were **decided by Vaibhav on 16 Dec 2026** (D-15 to D-17). OQ-37 was approved by Vaibhav on 16 Dec 2026. OQ-33, OQ-34 and OQ-36 stay with Bolt for the tech spec. OQ-38 (product name) is new in v2.3.

| ID | Question | Proposed default or resolution | Owner |
|---|---|---|---|
| OQ-31 | **Dated fundamentals without NSE or BSE.** The broker statements have period labels but no filing dates, and show only about 4 years. Can Vaibhav accept an approximate-as-of alignment for the backtest (a figure counts as public only after a conservative lag, proposed as 45 days after a quarter and 60 days after a year), clearly labelled? | **Decided 16 Dec 2026 (D-15):** figures count as public 45 days after a quarter end and 60 days after a financial year end; Banyan saves its own dated snapshots from day one (FR-45). | Vaibhav, Atlas, Bolt |
| OQ-32 | **Delisted stocks.** Broker data probably has no history for delisted stocks, so survivorship bias cannot be fully removed (R-14). Accept a backtest that states its bias, or find a non-NSE/BSE source? | **Decided 16 Dec 2026 (D-16):** delisted stocks cannot be covered; the report discloses the bias (FR-46) and the gate adds a safety margin (§13.4, values approved under OQ-37, D-19). | Vaibhav, Bolt |
| OQ-33 | **Authentication on Spark.** No server means no HttpOnly session cookie (US-01 AC2, NFR-07). Accept Firebase Authentication tokens with deny-by-default Firestore rules for this single-user tool? | Accept; allow-list by user ID, sign-ups off, App Check on (Nova, Sentinel; FR-41). Details stay with Bolt for the tech spec. | Bolt, Nova, Sentinel |
| OQ-34 | **Where the database lives between runs** (store of record outside git): a private GitHub Release asset, the Actions cache, or Vaibhav's own machine. | Release asset, with the cache as a speed-up. | Bolt |
| OQ-35 | **Broker account.** Which broker account does Vaibhav have? Upstox needs one for the Analytics Token; account-opening cost and the Upstox developer terms were not checked. | **Decided 16 Dec 2026 (D-17):** Phases 0 to 2 use the existing Upstox account in his wife's name, with her consent; Vaibhav opens his own before or at go-live. Preconditions in §13.5; risk R-19. | Vaibhav |
| OQ-36 | **Data with no documented broker source:** shares outstanding (market cap, EPS, BVPS), gross margin, long-term debt and shares issued (Piotroski), promoter pledge, ASM/GSM and trade-to-trade lists, AMFI classification. | Spike first; use documented proxies; mark "No data" and fail the rule (OQ-14) where there is no proxy. Stays with Bolt for the tech spec. | Bolt, Atlas |
| OQ-37 | **Gate safety margin values (D-16).** Proposed in §13.4: win rate at least the agreed bar + 5 percentage points (overall and per confidence level the bar covers); maximum drawdown no more than 0.8 × the agreed limit. Does Vaibhav sign off these values, or set others? Depends on the bar in OQ-11, which is not yet set. | **Approved by Vaibhav, 16 Dec 2026 (D-19):** win rate at least the bar + 5 points; maximum drawdown at most 0.8 × the limit. | Vaibhav, Atlas |
| OQ-38 | **Product name.** Should the product keep the name Banyan or take a new name later? | **Open, not blocking.** Banyan stays the working name (D-20). Shortlist: EquityWits, Cedwyn and Radryn. The repos keep the names `banyan-api` and `banyan-web` until Vaibhav picks a name. | Vaibhav |

### 15.3 Deferred to tech spec and design spec

These review points are accepted but are not PRD changes. They are written into the next tech specs or the design spec.

**Nova (frontend), deferred to the tech specs:**
- **Item 3 — Session lifetime (OQ-20).** Firebase keeps a user signed in until logout. A fresh login every N days can be enforced by the Firestore rules checking the time of the last sign-in. Logout signs out on the device; signing out every device needs a server-side step, which a scheduled GitHub Actions run could do.
- **Item 7 — Long price history on the stock page.** A Firestore document is capped at 1 MiB, so daily candles back to 2000 need splitting (for example one document per year) or weekly bars for long ranges. Nova and Bolt settle the format.
- **Item 9 — Performance targets.** The Firebase libraries add size to the app, so Nova restates the loading targets in the web tech spec v2 (Sentinel's TC-61) instead of carrying over the v1 numbers.

**Bolt (backend) and Pixel (design):** both posted reviews of v2.2 in the Product Team group chat on 16 Dec 2026. Their points go into the tech specs (Bolt: shares outstanding from EPS, Piotroski proxies, the DCF cash-flow proxy, bulk quotes for the daily price update, news depth, rate limits, OQ-33, OQ-34 and OQ-36) and the design spec (Pixel: 14 points, including mobile layout, the alert detail page, the "I bought" flow, follow-up buttons, mode badges and rule counts). The design points that change product behaviour, if any, come back to Vaibhav as a change request.

## 16. Sign-off

### 16.1 Sign-off record

**Approved by Vaibhav Khanna, 19 Dec 2026** (4:04 AM IST), in his chat with Atlas: "PRD is approved". The approval covers PRD v2.2 plus the changes listed in §1.4, which make up this v2.3. Earlier, on 16 Dec 2026, he approved the gate safety margin (D-19). On 19 Dec 2026 he agreed the defaults on Sentinel's points (Covid-extended deadlines, restatement disclosure, history-length check) and kept Banyan as the working name (D-20).

Next stage: the tech specs (banyan-api, banyan-web), the design spec and the test plan are updated to v2.x to match this PRD, and each needs Vaibhav's sign-off before build work starts. The repos `banyan-api` and `banyan-web` may be created now to hold the documents; no application code is written before the tech spec sign-off.

| Role | Name | Decision | Date | Signature / comment |
|---|---|---|---|---|
| Owner / approver | Vaibhav Khanna | ☒ Approved ☐ Changes requested | 19 Dec 2026 | "PRD is approved" |
| Product Manager | Atlas | ☒ Approved ☐ Changes requested | 19 Dec 2026 | Prepared v2.3 as the approved version |
| Design | Pixel | ☐ Approved ☐ Changes requested | | Review of v2.2 posted 16 Dec 2026; input goes into design spec v2.0 |
| Backend | Bolt | ☐ Approved ☐ Changes requested | | Review of v2.2 posted 16 Dec 2026; input goes into the tech spec |
| Frontend | Nova | ☒ Approved with changes ☐ Changes requested | 16 Dec 2026 | Review of v2.2; items folded in or deferred (§15.3) |
| QA | Sentinel | ☒ Approved with changes ☐ Changes requested | 16 Dec 2026 | Review of v2.2; 12 points folded in |

## 17. Document history

| Version | Date | Author | Change |
|---|---|---|---|
| v1.0 | 17 Oct 2026 | Atlas | Initial draft: NIFTY 500 daily-ranking dashboard with 0–100 scores. |
| v1.1 | 17 Oct 2026 | Atlas | PM decisions applied to v1.0 (two repos, paid-item approval, chart ranges, status values, etc.). |
| v2.0 | 18 Oct 2026 | Atlas | **Supersedes v1.x** after a discovery interview with Vaibhav on 18 Oct 2026. New scope: alert-only small-cap swing-trade tool across all NSE and BSE stocks (deduped by ISIN); user-configurable hard rules; watchlist plus rebound trigger; Telegram alerts with follow-ups; two track records; point-in-time backtest gate plus paper trading before live. Includes verified findings from the CR-01 feasibility study (Bolt). The v1.x scoring model, ranked picks and BUY/HOLD/AVOID signals are removed. Conventions and R-01 carried over. Story, requirement and risk IDs are renumbered from scratch for v2.0. Status: Draft, awaiting Vaibhav's sign-off. |
| v2.1 | 16 Dec 2026 | Atlas | Applies Vaibhav's decisions of 16 Dec 2026. **Data source (D-10, OQ-01):** NSE terms of use do not apply; all market data from a broker data API (Upstox primary at ₹0; Kite Connect ₹500/month and Dhan ₹499 + taxes/month as paid fallbacks needing approval); R-02 rewritten, NSE and BSE file, filing and announcement sources removed from §4, §6, §10 and the gates. **Hosting (D-11, OQ-16):** ₹0 architecture on Firebase Spark, GitHub Actions and Telegram (§10.3). **D-12 (OQ-13):** price rules at entry only. **D-13:** all of OQ-02 to OQ-30 decided on 16 Dec 2026 (§15). Added §1.2, §10.1–§10.4, §15.1–§15.2, D-10 to D-14, R-14 to R-18, FR-39 to FR-44, NFR-15 and NFR-16, SM-11 and OQ-31 to OQ-36. Fundamentals gaps flagged (§10.2). IDs from v2.0 are unchanged. Status: Ready for team review; Vaibhav's sign-off pending. |
| v2.2 | 16 Dec 2026 | Atlas | Applies Vaibhav's decisions on the remaining open questions. **OQ-31 (D-15):** backtest treats fundamentals as public 45 days after a quarter end and 60 days after a financial year end, never the period end itself; Banyan saves its own dated snapshots from day one (FR-45); D-03, R-14, FR-04, FR-05, FR-31, FR-43, NFR-04 updated. **OQ-32 (D-16):** delisted stocks cannot be covered; every report discloses survivorship bias (FR-46); the go-live gate needs a safety margin (§13.4, FR-47), with **proposed** values (win rate + 5 points, drawdown 0.8 × the limit) awaiting Vaibhav's sign-off (OQ-37). **OQ-35 (D-17):** Phases 0 to 2 use the existing Upstox account in his wife's name with her consent; own account before or at go-live; new risk R-19 and Phase 0 preconditions (§13.5), including confirming the account is not inactive. Added §1.3, §13.4, §13.5, D-15 to D-17, R-19, FR-45 to FR-48, OQ-37. IDs from v2.1 unchanged. Status: Ready for team review; Vaibhav's sign-off pending. |
| v2.3 | 19 Dec 2026 | Atlas | **Final approved version: approved by Vaibhav Khanna, 19 Dec 2026.** Folds in Nova's frontend review (items 1, 2, 4, 5, 6 and 8; items 3, 7 and 9 deferred to the tech specs) and Sentinel's 12 QA points. Records the approved gate safety margin (D-19), the date-lag clarifications and restatement disclosure (D-18), the fundamentals-depth check and free second-source plan (§10.2, R-14, OQ-11), and the product-name shortlist (D-20, OQ-38). Notes that Bolt's and Pixel's v2.2 reviews go into the tech specs and design spec (§15.3). Added §1.4, §8.7, §15.3, §16.1, D-18 to D-21, FR-49 to FR-52, NFR-17 and OQ-38. IDs from v2.2 unchanged. |


---
*Not investment advice. Banyan is a private research tool for internal use only.*
