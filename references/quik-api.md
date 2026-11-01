# QUIK / QUIKSharp API reference

The Lua bridge speaks a JSON-line protocol over TCP: each request is a JSON
object with `cmd`, `data`, `id`; the Lua dispatcher
(`qsfunctions.dispatch_and_process`) runs `qsfunctions[msg.cmd]` and answers on
the same socket. QUIK pushes events (`OnQuote`, `OnOrder`, …) on the callback
socket (`response + 1`).

## Command map (C# QuikSharp → Lua `msg.cmd`)

The C# client (QuikSharp NuGet) wraps these. In Lua the `data` uses
`class|sec|…` separators; the C# methods take them as arguments.

| Area | C# (QuikSharp) | Purpose |
| --- | --- | --- |
| Class | `Class.GetClassesList()` | All class codes (`SPBFUT`, `FUTSPREAD`, `TQBR`, `TQTF`, …) |
| Class | `Class.GetSecurityClass(classes, sec)` | Find which class a sec lives in |
| Class | `Class.GetSecurityInfo(cls, sec)` | Paper info (`ShortName`, `Name`, `SecCode`, …) |
| Class | `Class.GetTradeAccount(cls)` | `trdaccid` for a class; empty if not logged in to the board |
| OrderBook | `OrderBook.Subscribe(cls, sec)` | `Subscribe_Level_II_Quotes`; empty snapshot right after → wait ~700 ms |
| OrderBook | `OrderBook.IsSubscribed(cls, sec)` | Whether the glass is ordered |
| OrderBook | `OrderBook.GetQuoteLevel2(cls, sec)` | Current book. `offer[0]` best ask, `bid[^1]` best bid |
| Trading | `Trading.ParamRequest(cls, sec, ParamNames)` | Order a current-trades param (`SEC_PRICE_STEP`, `BUYDEPO`, `SELLDEPO`, …) |
| Trading | `Trading.GetParamEx2` / `GetParamEx` | Read a param; parse **`ParamValue`**, fall back to `ParamImage` |
| Trading | `Trading.GetFuturesClientLimits()` | All futures limits; `LimitType == 0` is cash: free = `CbpLimit − CbpLUsed` |
| Trading | `Trading.GetFuturesLimit(firm, acc, type, curr)` | Single futures limit (fallback path) |
| Trading | `Trading.GetFuturesHolding(firm, acc, sec, type)` | Net lots: `totalNet` (negative = short) |
| Trading | `Trading.GetDepoLimits(sec)` | Stock lots; `LimitKindInt == 2` is T2, `CurrentBalance` |
| Trading | `Trading.SendMarketOrder(cls, sec, acc, op, qty)` | Market order |
| Trading | `Trading.SendLimitOrder(cls, sec, acc, op, price, qty)` | Limit order (no modify → kill + resend) |
| Trading | `Trading.KillOrder(order)` | Cancel an active order |
| Trading | `Trading.GetOrders(cls, sec)` | Order table for a paper |
| Trading | `Trading.GetOrder_by_Number(num)` | One order by `OrderNum` |
| Trading | `Trading.GetOptionBoard(optionClass, underlyingTicker)` | Option strike ladder for one underlying (e.g. `SPBOPT`, `BRX6`); can be empty |
| Trading | `Trading.ParamRequest(cls, sec, "theorprice" / "volatility" / "last" / …)` | String-named params: option theo, implied vol, futures last |
| Service | `Service.Ping()` / `Debug.Ping()` | `Ping` → `Pong` |
| Service | `Service.IsConnected()`, `GetWorkingFolder()`, `GetScriptPath()`, `GetInfoParam(...)` | Terminal checks, `SERVERTIME`, `VERSION` |
| Events | `quik.Events.OnQuote`, `OnOrder`, `OnTrade`, `OnParam`, `OnTransReply`, … | Callback-pushed events |

## Data structures

**OrderBook (Level II)**
- `bid[]` sorted worst→best: **best bid = `bid[^1]`**.
- `offer[]` sorted best→worst: **best ask = `offer[0]`**.
- Each row: `price` (double), `quantity`. Prices may be **negative** (FUTSPREAD).
- Empty book = `bid`/`offer` empty (`bid_count`/`offer_count` 0) — not a price
  sign test.

**Order**
- `OrderNum` (ticket), `Quantity`, `Balance`, `State`
  (`Active`, `Completed`, `Canceled`), `Operation`.
- **Filled lots = `Quantity − Balance`** (also counts a fill that races a kill).

**ParamTable / ParamEx2**
- `ParamValue`, `ParamImage` are strings. Parse both; QUIK prints may contain
  spaces / non-breaking spaces / comma decimals — strip before `Parse`.
- An **unsupported param** returns `value=[0.000000] image=[] type=0` — the same
  shape as a real param whose value is zero. `type=0` (and an empty image) is the
  tell. Never report that `0` as a real number.

**OptionBoard row**
- `Code` (option sec_code), `Shortname`, `Strike` (double), `OPTIONTYPE`
  (`Call`/`Put`, sometimes `C`/`P`), `DAYSTOMATDATE` (whole days).
- The board may be empty or partial; `GetClassSecurities(optionClass)` +
  `optionbase` / `optiontype` / `strike` params is the fallback.
- There are **no Greek fields** on the board or in `ParamTable` (see Gotchas).

**Transactions**
- `SendMarketOrder` / `SendLimitOrder` succeed when QUIK returns a valid
  `OrderNum`; rejects surface as null + `RejectReason`. A clip may fill partially
  (no FOK anywhere in this stack).

## QLUA functions behind the bridge (`qsfunctions.lua`)

Each row is one `qsfunctions.<cmd>` and its underlying QLUA call:

| cmd | QLUA / notes |
| --- | --- |
| `ping`, `echo`, `is_quik` | Bridge self-checks |
| `isConnected`, `getInfoParam` | Connection state, terminal info window params |
| `getWorkingFolder`, `getScriptPath` | Paths (info.exe, scripts) |
| `message` / `warning_message` / `error_message` | `log(..., 1/2/3)` → terminal message window |
| `getClassesList`, `getClassInfo`, `getClassSecurities` | Class discovery |
| `getSecurityInfo` / `getSecurityInfoBulk` / `getSecurityClass` | Paper discovery (`class_code\|sec_code`) |
| `getClientCode` / `getClientCodes` / `getTradeAccount` / `getTradeAccounts` | Table scans (`MONEY_LIMITS`, `trade_accounts`) |
| `Subscribe_Level_II_Quotes`, `Unsubscribe_Level_II_Quotes`, `IsSubscribed_Level_II_Quotes` | Glass subscription |
| `GetQuoteLevel2` | `getQuoteLevel2` + injects `class_code`, `sec_code`, `server_time` |
| `sendTransaction` | async result via `OnTransReply` |
| `paramRequest` / `paramRequestBulk`, `cancelParamRequest(Bulk)` | Order/cancel current-trades params |
| `getParamEx`, `getParamEx2`, `getParamEx2Bulk` | Read current-trades param tables |
| `getDepo`, `getDepoEx`, `getMoney`, `getMoneyEx`, `getMoneyLimits` | `getDepo`/`getMoney` tables |
| `getFuturesLimit`, `getFuturesClientLimits`, `getFuturesHolding`, `getFuturesClientHoldings` | FORTS limits/holdings tables |
| `get_orders`, `getOrder_by_ID`, `getOrder_by_Number`, `get_order_by_number` | `orders` table lookups |
| `get_depo_limits` | `depo_limits` table (securities limits) |
| `get_trades`, `get_Trades_by_OrderNumber`, `get_all_trades` | Trades tables |
| `getPortfolioInfo(Ex)` | Client portfolio params per firm/client |
| `getBuySellInfo(Ex)` | Buy/Sell table |
| `getOptionBoard`, `get_stop_orders`, candles (`get_candles*`, `subscribe_to_candles`), `GetTrdAccByClientCode`, `IsUcpClient`, `calc_buy_sell`, `getTradeDate` | Options, stops, candles, UCP, sizing |

## Callbacks

QIQU pushes these on the callback port: `OnConnected`/`OnDisconnected`,
`OnQuote` (with a freshly fetched Level II), `OnOrder`, `OnTrade`, `OnTransReply`,
`OnStopOrder`, `OnParam`, `OnAccountBalance`, `OnAccountPosition`, `OnDepoLimit…`,
`OnFirm`, `OnFuturesClientHolding`, `OnFuturesLimitChange/Delete`, `OnMoneyLimit…`,
`OnAllTrade`, `OnError` (→ `lua_error`), `OnInit`, `OnClose`, `OnStop`,
`OnQuikSharpDisconnected`.

## Gotchas

- **No order modify in QUIK** — every reprice is `KillOrder` + `SendLimitOrder`
  (count it against `Max...OrderNo` caps).
- On FORTS, GO per 1 contract is `BUYDEPO`/`SELLDEPO`; on `FUTSPREAD` usually
  only one side is non-zero — prefer `SELLDEPO` for shorts, `BUYDEPO` for longs,
  else the other one.
- `GetFuturesLimit(...)` often fails with an empty client code — prefer
  `GetFuturesClientLimits` and filter cash rows by `LimitType == 0`.
- **No option Greeks from QUIK.** On `SPBOPT`, `delta` / `gamma` / `theta` /
  `vega` / `rho` all return an empty `type=0` row, case-insensitively; the MOEX
  ISS option-board schema has no Greek column either. Compute them (Black-76)
  from `theorprice`, `volatility`, `DAYSTOMATDATE` and a parity forward.
- `optionbase` returns the underlying **ticker string**, not a price — it cannot
  serve as the forward.
- `GetOptionBoard` rows can be empty or missing an expiry; match `Expiration`
  explicitly and fail closed if 0 or >1 options match a requested strike/type.