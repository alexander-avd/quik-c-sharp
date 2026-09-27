# Portable QUIK programming patterns

Skeletons and semantics that transfer to any QUIK bot written in C# (or Lua).

## Engine loop (busy-locked, fail-stop)

1. `InitAsync`: validate config; resolve instrument (`class + sec`), account
   (`GetTradeAccount`), `SEC_PRICE_STEP`; subscribe the book.
2. `RunAsync`: subscribe `OnQuote` / `OnOrder`; loop `StepAsync()` gated by a
   timer (outside session → sleep until next `TimeStart`; in session → poll
   every `TimerSeconds`, poll ~1 s near `TimeEnd`).
3. Callbacks also trigger `StepAsync`, but a **busy lock** (`lock` + `_busy`
   flag) guarantees steps never overlap.
4. `StepUnlockedAsync` order: day-counter rollover → count-done → expiry →
   session window (flatten pending orders a few seconds before `TimeEnd`, quote
   again at `TimeStart`) → manage working ticket (fills → notify) → alarm/dry-run
   → read book → compute desired price/qty → place or cancel+replace.
5. Error policy:
   - **Read failures** (`GetQuoteLevel2`, `GetParamEx2`, …): log
     `tick error (will retry)`, keep the process.
   - **Send/Kill/GetOrder failures** on the working ticket: fail-stop — log,
     cancel working, notify (Telegram etc.), exit.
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

## Sessions and clocks

- Windows are PC-local `HH:mm`; `end <= start` = disabled slot (no overnight wrap).
- Weekdays vs weekends have separate window sets; weekend trading only when
  enabled. Expiry timestamps compare in **UTC**.
- Flatten (cancel all pending same-side orders) a set guard (e.g. 15 s) before
  each `TimeEnd`; re-quote immediately at the next `TimeStart`.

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

## Multiple clients / single machine

- One C# client per Lua bridge pair. To run several bots, start several bridge
  scripts on distinct ports (response even, callback = response + 1).
- To verify a slot is free: send a `Ping`; a hang on connect means the pair is
  already taken by another client.
- Find the offending process with the OS TCP table: the `LISTENING` pid belongs
  to the terminal, the `ESTABLISHED` pid is your client — kill the client, not
  the terminal.