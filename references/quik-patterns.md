# Portable QUIK programming patterns

Skeletons and semantics that transfer to any QUIK bot written in C# (or Lua).

## Event-driven C# engine

1. `InitAsync`: validate config; resolve instrument (`class + sec`), account
   (`GetTradeAccount`), `SEC_PRICE_STEP`; subscribe the book.
2. Register callbacks before subscriptions. Seed each required book and field,
   retaining callbacks received during startup. Use a per-instrument generation
   counter so a slow snapshot cannot overwrite a newer event.
3. Use a single decision worker. Drain pending updates, compute from a coherent
   snapshot, then check for work that arrived while busy before sleeping.
   Never discard a wake-up just because a step is running. Recheck freshness,
   session, risk and quote version immediately before sending.
4. `StepUnlockedAsync` order: day-counter rollover → count-done → expiry →
   session window (flatten pending orders a few seconds before `TimeEnd`, quote
   again at `TimeStart`) → manage working ticket (fills → notify) → alarm/dry-run
   → read book → compute desired price/qty → place or cancel+replace.
5. Error policy:
   - **Read failures** (`GetQuoteLevel2`, `GetParamEx2`, …): log
     `tick error (will retry)`, keep the process.
   - **Send/Kill/GetOrder failures** on the working ticket: fail-stop — log,
     reconcile, attempt cancellation of verified owned orders, notify and exit.
   - Chase/fade reprice replaces are log-only (do not spam notifications).

## Order lifecycle

- One working ticket per side. Re-read it (`GetOrder_by_Number`) before acting.
- Filled lots = `Quantity − Balance`. When a cancel races a fill, count the extra
  fill before clearing the ticket.
- Replace = `KillOrder` + new `SendLimitOrder` (no modify). Keep a per-local-day
  counter of limit **sends** (first rest + every replace) with a cap
  (`MaxDayLimitOrderNo`); over the cap → fail-stop.
- QUIK may fill a clip **partially**; a "completed" order after `Quantity`
  filled. No FOK in this stack.
- **Rate-limit kills per ticket** (`TryClaimKill`, ~1.2 s re-arm). QUIK keeps a
  just-killed order `Active` for a few hundred ms; killing it again too soon
  desynchronizes request/response correlation and the next send can hang.
- **Poll the active count for ~3 s after a sweep** before declaring a kill
  failed. Counting immediately returns the stale `Active` state and looks like
  "could not be killed".
- **A send that timed out may still have landed.** Persist intent before sending,
  correlate transaction replies and tickets, then reconcile against the terminal.
  Never blindly retry or claim a clean shutdown from one empty scan.
- `KillOrder` takes a `QuikSharp.DataStructures.Transaction.Order` and returns a
  value, not `bool` — do not pattern-match it as a boolean.

## Level II flows

- Subscribe once, then **wait ~700 ms** before the first snapshot.
- Best levels: `offer[0]` (ask), `bid[^1]` (bid).
- Empty book = no levels. Prices can be negative (calendar spreads).
- **DOM / volume-weighted walk**: when a clip must fill `N` lots, walk the glass
  from the inside, require ~**3× N** volume in the book, and average the walk:
  `vwap = Σ(levelPrice × levelQty) / Σ(levelQty)` up to `N` lots. If the book
  cannot provide `N`, skip. Otherwise `Dom: false` = plain top-of-book.
- Same-side inventory check before quoting: net position (futures) or
  `depo_limits` current balance (stocks).

## Param subscription vs polling

- `ParamRequest(cls, sec, name)` **subscribes**; QUIK then pushes changes via
  `OnParam` for that paper. Subscribe once at startup for everything you need
  (`theorprice`, `BID`, `OFFER`, `BIDDEPTH`, `OFFERDEPTH`, `last`, …).
- The engine loop's `TimerSeconds` is only a **silent-market safety net**. It
  does not define the update rate, does not slow reaction to a price move, and
  raising it will not quiet a debug log that prints on every `OnParam`.
- Check `qscallbacks.lua`. With the standard identifier-only `OnParam`, mark
  the instrument dirty; fetch its required fields with `GetParamEx2` on the
  worker. Clear the dirty flag before the read so a concurrent change schedules
  another pass. Subscribe once per connection, including after reconnect.
- When `OnQuote` carries Level II, replace the cached book directly, clearing
  any side that disappeared. Keep only the latest pending book per instrument
  for snapshot-based strategies. Strategies needing every transition must
  preserve their event stream and detect gaps.
- QUIK frequently returns an **empty table on the first read** right after a
  subscription — retry once or twice with a short delay.
- Cache static metadata. A single option update ordinarily affects that option;
  a forward, central IV or portfolio change can invalidate many dependent quotes.
  Recompute those locally. Bound reconciliation work and yield between requests
  so cancellations can run. Avoid a task, full-chain allocation or log per tick.
- Track callback age with a monotonic clock. Track connection health separately
  from book and parameter validity. A successful cached read cannot prove a
  healthy callback stream. Define freshness rules for each required input,
  allowing for quiet instruments. On disconnect or stale required data, block
  sends, attempt owned cancellations when possible and alert if unverified.
  Before resuming, restore subscriptions, get fresh data and reconcile account,
  positions, orders and fills. Discard events from the previous connection.
- Process `OnOrder`, `OnTrade` and transaction replies independently of market
  data. Deduplicate executions and reconcile cumulative fills so the same fill
  seen through two callbacks counts once. On queue overflow or an event gap,
  halt new orders and reconcile. Never silently drop execution events.

## Options: pricing and Greeks

- Resolve one option per leg by exact `Strike` + `OptionType` + `Expiration`.
  Fail closed on 0 or >1 matches; never auto-detect the expiry for a trading bot.
- **Forward from put-call parity** on the same strike/expiry:
  `F = theoCall − theoPut + K`. Prefer it over the futures `last` because it is
  self-consistent with the theos being reported against.
- **Black-76** (zero rates, zero dividends, European) is MOEX's model for
  `SPBOPT`. Inputs: `theorprice`, `volatility` (percent), strike, `T`.
- **Solve `T`** by bisection so the model reproduces the quoted `theorprice`;
  do not assume `DAYSTOMATDATE / 365` (undocumented day-count; it was ~0.5 day
  off in practice).
- If the board has no `volatility`, back-solve it from the leg's own theo, so
  the Greeks correspond to the price actually traded.
- **Stale-forward diagnostic (`theoCalc`)**: price with the same vol and `T`,
  but forward = live futures `last`. The gap isolates forward staleness and is
  the earliest warning that your theo anchor is old. Compare it as a **fraction
  of theo** with a one-price-step floor, not a fixed price.
- Report every Greek from the model, and report `n/a` when an input is missing —
  never `0` (a zero delta reads as "no exposure").
- MOEX convention: theta **per calendar day**, vega **per 1 volatility point**.

## Sessions and clocks

- Windows are PC-local `HH:mm`; `end <= start` = disabled slot (no overnight wrap).
- Weekdays vs weekends have separate window sets; weekend trading only when
  enabled. Expiry timestamps compare in **UTC**.
- Cancel verified bot-owned working orders before each `TimeEnd` (e.g. 15 s).
  Verify final states and late fills. Resume only after normal startup checks.

## Money and positions

- **FORTS free cash**: `GetFuturesClientLimits`, rows `LimitType == 0`
  (firm/account filter), `free = CbpLimit − CbpLUsed`. `GetFuturesLimit` is a
  fallback that may fail with an empty client code.
- **Futures GO per 1 contract**: `BUYDEPO` / `SELLDEPO` from current-trades
  params. On `FUTSPREAD` the non-zero side is the meaningful one
  (short → prefer `SELLDEPO`). Required reserve ≈ `GO × lots × safety
  multiplicator`.
- **Futures net position**: `GetFuturesHolding(...).totalNet`, negative = short.
  Treat a failed call as unknown (skip/quit), not as flat.
- **Stock lots**: `GetDepoLimits(sec)`, prefer `LimitKindInt == 2` (T2) rows,
  take max `CurrentBalance`. Failed call → unknown, not zero.
- Order of a two-leg market: short/futures leg first, then long/stock leg; if
  the second leg fails, notify so the first can be unwound by hand.

## Price rounding

- Normalize every price to `SEC_PRICE_STEP`:
  `round(price / step, AwayFromZero) * step`. Compare "same level" with a tiny
  tolerance (`step × 0.01`).
- Spread legs: convert both legs to the same ruble unit before comparing
  (futures point value / lot size multiplier). Zero `SpreadTarget` scale check:
  if the computed spread deviates wildly from the quotes, the multipliers are
  likely misconfigured → quit.

## Multiple clients / multiple legs / single machine

- One C# client per Lua bridge pair. To run several bots, start several bridge
  scripts on distinct ports (response even, callback = response + 1).
- Reserve both ports and the bot ID before connecting. Check for overlap with
  other profiles and active clients. Use bounded connection timeouts and report
  conflicts. Never terminate another bot automatically.
- Serialize bridge work per connection, with urgent cancels ahead of queued
  reads. An in-flight request can still delay cancellation. Keep reports, file
  access and notifications outside the request queue.
- Persist order ownership across restarts. Verify account, class, instrument,
  side and broker ticket against the bot's records. An account, ticker prefix or
  port alone never proves ownership. Leave ambiguous and manual orders untouched.
- Allow intentional two-sided quoting; reject duplicate owners per side. Block
  overlapping live instruments across bots unless coordinated. Check all account
  orders for self-crossing and include pending exposure in limits. Separate
  processes can race; use exclusive instrument reservations or shared controls.
  Assign one hedge owner per exposure to prevent duplicate hedges.

## Verification before live use

- Build and run the C# bot with Python unavailable. For migrations compare
  fixed-time pricing, Greeks, tick rounding and quote decisions with reference
  fixtures. Report unsupported settings and fail closed on unsupported live rules.
- Replay a simulated bridge with request counters. Outside startup and scheduled
  reconciliation, a book event should cause zero book reads; a parameter burst
  should read only dirty instruments. Verify a final update arriving mid-read
  reaches the strategy. Check an empty book side clears the previous level.
- Test stale feeds, disconnect/reconnect, duplicate and reordered fills, partial
  fills during cancellation, late acceptance, restart with manual orders and
  session shutdown. Assert zero trading mutations in every read-only path.
- Under representative bursts record request counts, queue depth, oldest pending
  work, callback-to-decision latency and cancel queue delay (p50/p95/p99 and
  maximum). Separate local queue delay from broker confirmation time. Aggregate
  metrics periodically. Use a real terminal read-only first; live transaction
  tests require explicit authorization.
