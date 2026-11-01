---
name: QUIK C Sharp
description: Portable knowledge for programming QUIK from C#/.NET (QuikSharp client) or for QLUA Lua bridge scripts inside QUIK. Use when working with the QUIKSharp JSON-over-TCP protocol, QLUA functions, order books (Level II), FORTS futures/spreads, money/position limits, sessions, or send/kill order logic in any QUIK project.
---

# QUIK C Sharp (portable skill)

A C#/.NET program does **not** talk to MOEX directly. QUIK is already connected;
a Lua script inside QUIK (a "bridge") opens two TCP ports and exposes QUIK
functions (`QLUA`) as JSON commands; the C# client (QuikSharp-style) sends
commands and receives events.

```text
your C# app → Lua bridge (2 TCP ports) → QUIK → MOEX
               JSON cmd/response       QLUA API
```

## When to use

- Writing or debugging a C# client against QUIK (QuikSharp `Quik` object).
- Writing or extending the Lua bridge (`qsfunctions.lua`-style dispatch,
  `qscallbacks.lua`-style event push).
- Any QUIK programming task touching order books, futures, calendar spreads or
  **futures options** (`SPBOPT`: strike ladders, theoretical price, volatility,
  Greeks), FORTS money/GO, positions, trade sessions.

**Before using a QUIKSharp/QLUA function**, read `references/quik-api.md`
(command map, data structures, callbacks). **Before writing bot loops / order
lifecycle logic**, read `references/quik-patterns.md`.

## Non-negotiable facts (learn these first)

1. **One TCP client per bridge script.** A bridge listens on a response port
   and a callback port (`response + 1`). A second client on the same pair hangs
   at "Connecting to QUIKSharp…". The extra process on the exchange side is only
   for onboarding data, not market access.
2. **A ticker is `sec_code` + `class_code`**, not unique by its letters. Typical
   classes: `SPBFUT` (outright futures, quotes usually positive), `FUTSPREAD`
   (calendar spread — one instrument, quotes are the near/far *difference* and
   are usually **negative**), `TQBR` (equities T+), `TQTF`.
3. **FUTSPREAD prices are usually negative and that is valid.** **Empty book =
   missing levels** — never a `price <= 0` / `price < 1e-6` test.
4. **In the Level II structure `offer[0]` is the best ask and `bid[^1]` is the
   best bid** (`bid` sorted worst→best, `offer` best→worst).
5. **Right after subscribing, QUIK often returns an empty snapshot.** Wait
   ~700 ms before the first `GetQuoteLevel2`.
6. **Price step `SEC_PRICE_STEP`** comes from a `ParamRequest` +
   `GetParamEx2`/`GetParamEx` read. Parse `ParamValue`, fall back to
   `ParamImage` (QUIK may print commas, spaces, non-breaking spaces).
7. **QUIK has no order-modify.** A "replace" is `KillOrder` + a new
   `SendLimitOrder`, and every send counts against a day/trade cap.
8. **One-sided timeout discipline**: reads may throw transiently (retry once,
   keep the process), but a failed send/kill/GetOrder of your working ticket is
   a fail-stop: log, cancel working, notify, exit.
9. **Sessions are PC-local `HH:mm`.** `end <= start` (e.g. `00:01`–`00:00`) is a
   disabled slot, not overnight. Flatten pending orders a few seconds before
   `TimeEnd`; quote again at `TimeStart`. Expiry timestamps compare in UTC.
10. **`TotalTradeNumber: 0` semantics**: alarm/dry-run mode — compute and log
    the intended order, send nothing.
11. **VPN adapter pitfall**: TCP bind (`getaddrinfo` via LuaSocket) can land on
    a VPN/LAN adapter instead of `127.0.0.1`. Bind the configured host string
    and/or discover the actual listener by scanning the local TCP listeners.
12. **Build/run lock**: replacing the app's DLL while a bot runs fails (file
    locked). Stop bots before rebuild.
13. **QUIK/MOEX does not publish option Greeks.** On `SPBOPT`, `delta`,
    `gamma`, `theta`, `vega` and `rho` all return an **empty `type=0` row**
    (`value=0.000000`, empty image) — byte-for-byte identical to a param name
    that does not exist. A `0` there means "no such field", not "zero
    exposure". Compute Greeks yourself and report a missing one as `n/a`,
    never `0`.
14. **`ParamRequest` subscribes; `OnParam` is the update.** After subscription
    QUIK pushes every change as it happens. A polling `TimerSeconds` is only a
    safety net for a quiet board — it does **not** throttle or define the update
    rate, and lowering it does not make the bot react faster to theo. A debug
    line written on every `OnParam` is far busier than the poll interval
    suggests.
15. **Kill/re-arm race.** QUIK keeps reporting a just-killed order as `Active`
    for a few hundred ms. Killing the same ticket again too soon desynchronizes
    request/response correlation and the following `SendLimitOrder` can hang.
    Rate-limit kills per ticket (~1.2 s re-arm) and poll the active count for
    ~3 s after a sweep before declaring it failed.
16. **A send that times out may still land.** Never treat a timeout as "not
    sent": re-read the order table before retrying, and sweep again on exit.

## Rules of thumb

- Never assume a non-empty book by sign of price; check for levels.
- Keep order lifecycle centralized: one working ticket per side, re-read before
  kill, count fills from `Quantity − Balance`, and count a fill that races a kill.
- Cash and positions come from futures/stock limit tables; do not treat a failed
  read as "flat / no money" — skip or quit, but never assume zero.

## Options (`SPBOPT`)

`Trading.GetOptionBoard(optionClass, underlyingTicker)` returns the strike
ladder. Each row carries `Code` (the option sec), `Strike`, `OPTIONTYPE` and
`DAYSTOMATDATE`; the board can come back empty, so fall back to
`GetClassSecurities` + `optionbase`/`optiontype` params.

Per-option params that matter: `theorprice`, `volatility` (percent),
`optionbase` (underlying **ticker only** — not a forward), `optiontype`,
`expiration`, `strike`, `BID`/`OFFER` and their depths. There is no Greek
column — see fact 13.

Pricing rules that are easy to get wrong:

- **Forward from put-call parity on the same strike and expiry**
  (`F = theoCall − theoPut + K`), not from the futures `last`. Parity is
  self-consistent with the theos the Greeks are reported against.
- **Black-76** (zero rates, zero dividends, European) is MOEX's own model for
  this board.
- **Solve `T`, do not assume `days/365`.** MOEX's day-count is undocumented and
  `DAYSTOMATDATE` is whole days; bisect `T` so the model reproduces the quoted
  `theorprice` (it landed ~26.5 d against a reported 26).
- **Stale-forward diagnostic**: price again with the same vol and `T` but
  forward = live futures `last` (`theoCalc`). The gap isolates forward
  staleness. Judge it as a **fraction of theo**, not a fixed price — 0.05 is
  1.1% of a 4.53 option but 17% of a 0.30 one.
- MOEX conventions: **theta per calendar day**, **vega per 1 vol point**.

See `references/quik-patterns.md` for the full option pattern, and
`references/quik-api.md` for the option-board fields.