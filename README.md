# gate io futures trading API guide: SBE decoding, decimal-size pushes, and keeping your order book in sync

Gate's futures WebSocket comes in three settlement families. BTC-settled contracts sit behind one endpoint, USDT-settled behind another, USD1-settled behind a third, and a single connection carries both market data and, once you authenticate, your own orders and positions. Official Python and Golang bindings ship alongside the protocol, so you are not reverse-engineering a private socket.

Two changes from 2026 matter more than any new feature if you maintain code. Contract sizes can now be fractional and pushed as strings, and the integer push you may still be relying on rounds 1.1, 1.5 and 1.7 down to 1 until you opt in with a request header. Separately, `futures.orders_v2` is restricted to UTA3.0 accounts on the USDT-settled socket, which means a subscription that works on your test account can fail on a colleague's.

This is a build guide for people wiring gate io futures trading into a bot, a charting backend or an execution layer. It covers endpoints, request shapes, SBE decoding, the decimal migration and the failure modes that quietly corrupt local state. It does not cover fees, VIP tiers, leverage limits or contract specifications. Gate publishes those on its own pages and they change independently of the API. 👉 [Check Gate's published fee schedule](https://www.gate.com/fee?ref=BVgVBl9c) before you size anything.

> **Quick version:** prices only? Connect to the USDT socket, subscribe to `futures.book_ticker` or `futures.order_book_update`, and never touch auth. Placing orders? Create the account, generate a key with futures read/write, and build against the testnet socket first. 👉 [Create a Gate account and generate an API key](https://bit.ly/GateVIP)

## Which socket do you actually connect to?

Three settlement types, three URLs, and only one of them currently exposes the order-management channel.

| Settlement | Documented live endpoint | SBE endpoint | Good for | Setup |
| --- | --- | --- | --- | --- |
| USDT | `wss://fx-ws.gateio.ws/v4/ws/usdt` | `wss://fx-ws.gateio.ws/v4/ws/usdt/sbe` | Most pairs, deepest book, the only family with `orders_v2` | [Open an account](https://bit.ly/GateVIP) |
| BTC | testnet example in the docs: `wss://fx-ws-testnet.gateio.ws/v4/ws/btc` | not documented on the pages I checked | BTC-settled contracts | [Create your first key](https://bit.ly/GateVIP) |
| USD1 | `wss://fx-ws.gateio.ws/v4/ws/usd1`, contract example `BTC_USD1` | not documented | USD1-settled exposure | [Register to test](https://bit.ly/GateVIP) |

Old base URLs without a settlement segment (`wss://fx-ws.gateio.ws/v4/ws` and its testnet twin) were removed from the docs, so anything still hardcoded to them is running on borrowed time. The SBE testnet endpoint uses a different host shape: `wss://ws-testnet.gate.com/v4/ws/futures/usdt/sbe`.

## What the public channels actually give you

You can build a usable market-data feed without ever signing a request. The differences between channels are mostly about bandwidth and how much state you have to maintain locally.

| Channel | What arrives | Watch for |
| --- | --- | --- |
| `futures.tickers` | `last`, `mark_price`, `index_price`, `funding_rate`, `funding_rate_indicative`, 24h high/low, `volume_24h_base` / `_quote` / `_settle` | `volume_24h_btc` and `volume_24h_usd` are deprecated, use the three newer volume fields |
| `futures.trades` | price, size, side, timestamp | `is_internal` flags insurance-fund and ADL takeovers; those prices can deviate from the book and are excluded from candles. The field is omitted entirely when false |
| `futures.book_ticker` | best bid and ask | the cheapest way to track top of book |
| `futures.order_book_update` | incremental depth at the level and frequency you ask for | the only channel the docs recommend for maintaining depth |
| `futures.order_book` | snapshot depth | the docs explicitly advise against using it to maintain a local book: slower and heavier than `order_book_update` |
| `futures.contract_info` | quanto multiplier, order price precision, mark price precision, risk-limit tier changes | parse precision at runtime instead of hardcoding tick sizes |
| `futures.adl_warning` | market-level auto-deleveraging risk state | added 2026-08-25; it describes the market, not your position |

`futures.adl_warning` is worth reading the docs for rather than inferring. It carries three market-level risk states, and the documentation separates what those states mean for the market from what they mean for a single position and from an actual ADL event. If you trade through liquidation cascades, that distinction is the whole point of the channel.

## The JSON envelope, and where the signature goes

Every request is a JSON object with five meaningful fields. `id` is optional and echoed back so you can match responses to requests. `time` is required and should be the current request time in seconds. `channel` names what you want, `event` is one of `subscribe`, `unsubscribe`, `update`, `all` or `api`, and `payload` is always an array. `auth` appears only on private channels.

json
{
  "id": 20011,
  "time": 1770601096,
  "channel": "futures.orders",
  "event": "subscribe",
  "payload": ["20011", "BTC_USDT"],
  "auth": "<genSign(channel, event, timestamp)>"
}


The signature is generated over the channel name, the event and the timestamp, which is why the same helper works for every private channel. One less obvious detail for anyone porting old code: since April 2020 a single API key can hold spot and futures read/write permissions at once, so you no longer need separate keys per market. Keys created before that split still work as they did, and you can reconfigure permissions after migrating.

👉 [Create the account and generate a key with futures read/write](https://bit.ly/GateVIP)

## SBE: turn it on, then read the header first

Gate recommends SBE (Simple Binary Encoding) for faster market data and lower bandwidth. The setup is small; the decoding rules are where people get stuck.

1. Append `/sbe` to the URL you already use. Production: `wss://fx-ws.gateio.ws/v4/ws/usdt/sbe`. Testnet: `wss://ws-testnet.gate.com/v4/ws/futures/usdt/sbe`.
2. Pull the matching schema XML from Gate's `gatews` GitHub repository, under `sbe/schemas/prod/gate_fex_ws_latest.xml` or the `testnet` equivalent.
3. Optionally pass `sbe_schema_id` as a query parameter. Supported values are `0` and `1`. Omitting it means "latest". An invalid id triggers a system notification after connection and gets adjusted to the latest version. An outdated id also triggers a notification, but the connection keeps using the old schema you asked for.
4. Expect both protocols on one connection. `opcode 1` is JSON, `opcode 2` is SBE. Requests and the first response travel as JSON; data pushes travel as SBE.
5. Decode in the right order. Every binary frame is a fixed-length MessageHeader followed by a message body. Read the header first to get `blockLength`, `templateId`, `schemaId` and `version`, then pick the decoder by `schemaId` (`0` = old, `1` = new), then determine the message type from `templateId` (PublicTrade, OrderBook, Bbo) and decode the body with that layout.
6. Check your channel list before you switch. Only some channels support SBE. Subscribing to one that doesn't returns a subscription failure, and Gate says more channels will be added later.

When the schema you pinned goes stale, the notice arrives on the system channel:

json
{
  "time": 1770601096,
  "channel": "futures.system",
  "event": "update",
  "result": {
    "type": "outdated_sbe_schema_id",
    "msg": "Your sbe_schema_id '0' is outdated, please upgrade to the latest version '1'."
  }
}


## The decimal-size migration that changes your field types

Contract counts can be fractional now, and the push format follows the connection header. Add `X-Gate-Size-Decimal: 1` when you open the socket and sizes, volumes and similar fields arrive as strings that may contain decimals. Skip the header and the fields keep their original integer type.

The consequence is not cosmetic. If a size is fractional and you are still on integer pushes, it gets rounded down: 1.1, 1.5 and 1.7 all arrive as `1`. Your fills reconciliation, position sizing and depth arithmetic will drift against the exchange with no error to catch it.

Gate's wording on the timeline: *"Please switch to string push support as soon as possible, and the subsequent shaping push will be offline (the offline time will be notified separately)."*

The header goes on the dial, not in the payload:

go
c, _, err := websocket.DefaultDialer.Dial(u.String(),
    http.Header{"X-Gate-Size-Decimal": []string{"1"}})


Nine of the affected channel/field pairs you are most likely to parse:

| Channel | Fields that become strings |
| --- | --- |
| `futures.trades` | `size` |
| `futures.tickers` | `total_size` |
| `futures.book_ticker` | `A`, `B` |
| `futures.order_book_update` | `a.s`, `b.s` |
| `futures.candlesticks` | `v` |
| `futures.orders` | `iceberg`, `left`, `size` |
| `futures.usertrades` | `size` |
| `futures.positions` | `size` |
| `futures.contract_stats` | `long_liq_size`, `short_liq_size`, `open_interest` |

`futures.public_liquidates`, `futures.liquidates`, `futures.obu`, `futures.auto_deleverages` and `futures.autoorders` are on the full list too. If your decoder uses a strict schema (protobuf, Pydantic models, Go structs with typed fields), treat this as a breaking change rather than an additive one.

## Keeping a local order book that doesn't drift

The documented procedure is six steps and every one of them exists to catch a specific failure.

1. Subscribe to `futures.order_book_update` with your level and frequency, for example `["BTC_USDT", "100ms", "100"]`.
2. Cache pushes. Each notification carries `U` (first update id) and `u` (last update id) for the range it covers.
3. Pull a REST baseline, for instance `GET /api/v4/futures/usdt/order_book?contract=BTC_USDT&limit=10&with_id=true`, and record its order book id as `baseID`.
4. Walk the cache until you find the first notification where `U <= baseID+1` and `u >= baseID+1`, then start consuming from there. Sizes in pushes are absolute values, so replace the price level rather than adding to it. A size of 0 deletes the level.
5. Discard anything with `u < baseID+1`. If `baseID+1` is smaller than the first notification's `U`, your baseline is already behind and you go back to step 3.
6. If a later notification has `U > baseID+1`, you missed an update. Rebuild from step 3. Do not patch over the gap.

Two practical notes. `futures.order_book_update` no longer supports the 10-level and 1000ms parameters; they were removed on 2024-11-18, so a subscription copied from an old tutorial may be rejected. And `futures.obu` on testnet now pushes its first snapshot immediately, before the subscription response rather than after, with mainnet to follow. If your code assumes "response first, then data", that assumption is on a clock.

## Heartbeats, upgrades and the disconnect you didn't request

The server sends pings. If the client doesn't answer, the connection is dropped, and some WebSocket libraries will silently swallow that ping handler and leave you staring at a feed that stopped updating. Gate's Python sample runs with `ping_interval=5`, and the docs describe sending `futures.ping` every 10 seconds. Either way, verify your client actually responds on the wire rather than trusting the default.

Planned maintenance arrives as a system message:

json
{
  "time": 1782378978,
  "channel": "futures.system",
  "event": "update",
  "result": {
    "type": "upgrade",
    "msg": "The connection will soon be closed for a service upgrade. Please reconnect."
  }
}


Reconnect immediately, re-subscribe everything, and rebuild depth from a REST baseline. A reconnect that reuses the old order book is worse than a gap, because the book looks valid.

## What shipped in 2026 that changes your plan

- **`futures.orders_v2`**: live and testnet, USDT-settled WebSocket only, UTA3.0 accounts only. JSON pushes for order creation, fill, amendment and cancellation with both OMS and matching-engine millisecond timestamps, and no clearing information. If you need to measure where latency sits between your order leaving and the engine touching it, this is the channel that lets you do it.
- **`market_order_slip_ratio`**: a field on `futures.orders` describing the preset slippage ratio of a market order, and `futures.order_place` / `futures.order_batch_place` accept a custom maximum slippage.
- **`futures.public_liquidates`** now aggregates. Multiple liquidations on the same contract inside one aggregation window arrive as a batch array instead of one order per push with the rest dropped.
- **Rate-limit response fields** on `futures.order_place`, `futures.order_batch_place`, `futures.order_cancel`, `futures.order_cancel_cp` and `futures.order_amend`: `x_gate_ratelimit_requests_remain`, `x_gate_ratelimit_limit` and `x_gat_ratelimit_reset_timestamp`. The last one is missing an "e" in the docs; parse the name as published, not as you'd expect it.
- **Futures Account Trade** added `x_in_time`, `x_out_time`, `conn_trace_id` and `trace_id`, which is what you want when reconciling a fill back to a specific connection.
- **REST fixes that break parsers**: the trail order endpoints (`GET /futures/{settle}/autoorder/v1/trail/list` and `POST /futures/{settle}/autoorder/v1/trail/stop_all`) now return `code`, `message` and `timestamp` at the top level with the order list under `data.orders`, and `timestamp` is in milliseconds. `GET /futures/{settle}/price_orders/{order_id}` returns HTTP 205 with `code`, `label` and `message` when the order doesn't exist, so a check for 404 will miss it.

## Which setup fits your job

**Market data only.** USDT socket, `futures.book_ticker` for top of book, `futures.order_book_update` plus the six-step sync for depth, no auth. Turn on SBE if you're pushing more than a few hundred messages a second and can commit to reading the MessageHeader correctly.

**Placing orders.** A key with futures read/write on the same account, private subscriptions to `futures.orders`, `futures.positions` and `futures.usertrades`, and a reconnect routine that re-authenticates rather than only re-subscribing.

**Testing before touching real money.** Use the testnet sockets, expect `futures.obu` ordering differences, and remember that testnet fills don't validate your position math against real funding or liquidation behaviour.

Two things to confirm before the first live order. First, that your dial sets `X-Gate-Size-Decimal: 1` and your decoder accepts string sizes, because the integer path is scheduled to go away. Second, that your account mode matches the channel you depend on, since `orders_v2` is not available to everyone. Gate also advertises a demo account with virtual funds against live market conditions; it's fine for clicking through the UI, but the testnet socket is what your code should be tested against.

👉 [Set up your Gate account and start on the testnet socket](https://bit.ly/GateVIP)
