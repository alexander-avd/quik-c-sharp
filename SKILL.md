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
- Any QUIK programming task touching order books, futures or calendar spreads,
  FORTS money/GO, positions, trade sessions.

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

## Rules of thumb

- Never assume a non-empty book by sign of price; check for levels.
- Keep order lifecycle centralized: one working ticket per side, re-read before
  kill, count fills from `Quantity − Balance`, and count a fill that races a kill.
- Cash and positions come from futures/stock limit tables; do not treat a failed
  read as "flat / no money" — skip or quit, but never assume zero.