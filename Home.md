# DhanHQ Ruby Client — Wiki

> Production-grade Ruby SDK for the [Dhan Trading API v2](https://dhanhq.co/docs/v2/).
> ORM-style models · WebSocket feeds · Rails-ready · Battle-tested reliability.

---

## Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Configuration](#configuration)
  - [Static Token](#static-token)
  - [Dynamic Token (Production)](#dynamic-token-production)
- [REST API](#rest-api)
  - [Orders](#orders)
  - [Super Orders](#super-orders)
  - [Positions, Holdings, Funds](#positions-holdings-funds)
  - [Historical Data](#historical-data)
  - [Option Chain](#option-chain)
  - [Instruments](#instruments)
- [WebSocket Feeds](#websocket-feeds)
  - [Order Updates](#order-updates)
  - [Market Feed](#market-feed--ticker--quote--full)
  - [Market Depth](#market-depth)
  - [Cleanup](#cleanup)
- [Rails Integration](#rails-integration)
- [Architecture Patterns](#architecture-patterns)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Documentation Index](#documentation-index)
- [Contributing](#contributing)

---

## Overview

DhanHQ is a Ruby SDK that wraps the Dhan v2 trading API with production-grade concerns baked in:

| Capability | What you get |
|---|---|
| **ActiveRecord-style models** | `find`, `all`, `where`, `save`, `cancel` on Orders, Positions, Holdings, Funds, etc. |
| **Auto token refresh** | 401 retry with fresh token via provider callback |
| **Thread-safe WebSocket client** | Orders, Market Feed, Market Depth with auto-reconnect + backoff |
| **Rate-limit handling** | 429 cool-off with exponential backoff — no bans |
| **Secure logging** | Token sanitization in all log output |
| **Super Orders** | Entry + SL + target + trailing jump in a single request |
| **Instrument helpers** | `.ltp`, `.ohlc`, `.option_chain` directly on `Instrument` models |
| **Full REST coverage** | Orders, Trades, Forever Orders, Super Orders, Positions, Holdings, Funds, HistoricalData, OptionChain, MarketFeed, EDIS, Kill Switch, P&L Exit, Alert Orders, Margin Calculator |

**Current stable version:** `v2.4.0`
**Ruby requirement:** >= 3.2

---

## Installation

```ruby
# Gemfile
gem 'DhanHQ'
```

```bash
bundle install
```

> **Bleeding edge** (unreleased features only):
> ```ruby
> gem 'DhanHQ', git: 'https://github.com/shubhamtaywade82/dhanhq-client.git', branch: 'main'
> ```

### ⚠️ Breaking Change (v2.1.5+)

```ruby
# Before (< v2.1.5)   →   Now (>= v2.1.5)
require 'DhanHQ'       →   require 'dhan_hq'
```

Gemfile entry stays `DhanHQ` — only the `require` changes.

---

## Configuration

### Static Token

Simplest setup — reads from environment:

```ruby
require 'dhan_hq'
DhanHQ.configure_with_env
# expects ENV["DHAN_CLIENT_ID"] and ENV["DHAN_ACCESS_TOKEN"]
```

| ENV Variable | Purpose |
|---|---|
| `DHAN_CLIENT_ID` | Your Dhan trading account client ID |
| `DHAN_ACCESS_TOKEN` | API token from the Dhan developer console |

### Dynamic Token (Production)

For OAuth flows, multi-tenant, or token rotation:

```ruby
DhanHQ.configure do |config|
  config.client_id             = ENV["DHAN_CLIENT_ID"]
  config.access_token_provider = -> { YourTokenStore.active_token }
  config.on_token_expired      = ->(error) { YourTokenStore.refresh! }  # optional
end
```

On a 401, the client retries **once** with a fresh token from your provider — zero manual intervention.

> **Full details**: TOTP flows, partner mode, token endpoint bootstrap, auto-management → [`docs/AUTHENTICATION.md`](docs/AUTHENTICATION.md)

---

## REST API

### Orders

```ruby
order = DhanHQ::Models::Order.new(
  transaction_type: "BUY",
  exchange_segment: "NSE_FNO",
  product_type:     "MARGIN",
  order_type:       "LIMIT",
  validity:         "DAY",
  security_id:      "43492",
  quantity:         50,
  price:            100.0
)

order.save                   # place
order.modify(price: 101.5)   # modify
order.cancel                 # cancel

# Fetch
DhanHQ::Models::Order.all
DhanHQ::Models::Order.find("order_id_here")
```

**Common `exchange_segment` values:**

| Segment | Description |
|---|---|
| `NSE_EQ` | NSE Equity |
| `NSE_FNO` | NSE Futures & Options |
| `BSE_EQ` | BSE Equity |
| `MCX_COMM` | MCX Commodity |
| `IDX_I` | Index (for data only) |

**Common `product_type` values:** `CNC`, `INTRADAY`, `MARGIN`, `CO`, `BO`

### Super Orders

Entry + SL + target + trailing in a single atomic request:

```ruby
DhanHQ::Models::SuperOrder.create(
  transaction_type: "BUY",
  exchange_segment: "NSE_EQ",
  product_type:     "CNC",
  order_type:       "LIMIT",
  security_id:      "11536",
  quantity:         5,
  price:            1500,
  target_price:     1600,
  stop_loss_price:  1400,
  trailing_jump:    10
)
```

> Full reference (modify, cancel, list, response schemas) → [`docs/SUPER_ORDERS.md`](docs/SUPER_ORDERS.md)

### Positions, Holdings, Funds

```ruby
DhanHQ::Models::Position.all        # intraday + carryforward positions
DhanHQ::Models::Holding.all         # long-term holdings
DhanHQ::Models::Fund.balance        # available margin / funds
```

### Historical Data

```ruby
# Intraday OHLCV bars
bars = DhanHQ::Models::HistoricalData.intraday(
  security_id:      "13",
  exchange_segment: "IDX_I",
  instrument:       "INDEX",
  interval:         "5",        # minutes: 1, 5, 15, 25, 60
  from_date:        "2025-08-14",
  to_date:          "2025-08-18"
)

# Daily OHLCV bars
bars = DhanHQ::Models::HistoricalData.daily(
  security_id:      "11536",
  exchange_segment: "NSE_EQ",
  instrument:       "EQUITY",
  from_date:        "2024-01-01",
  to_date:          "2025-01-01"
)
```

> Full parameter reference → [`docs/DATA_API_PARAMETERS.md`](docs/DATA_API_PARAMETERS.md)

### Option Chain

```ruby
nifty = DhanHQ::Models::Instrument.find("IDX_I", "NIFTY")
chain = nifty.option_chain(expiry: "2025-02-28")
# Returns OTM/ATM/ITM strikes with IV, OI, Greeks
```

### Instruments

```ruby
instrument = DhanHQ::Models::Instrument.find("NSE_EQ", "RELIANCE")

instrument.ltp                    # last traded price (REST snapshot)
instrument.ohlc                   # current day OHLC
instrument.option_chain(expiry: "2025-02-28")
instrument.intraday(
  from_date: "2025-08-14",
  to_date:   "2025-08-18",
  interval:  "15"
)
```

---

## WebSocket Feeds

All three feeds share: **auto-reconnect**, **exponential backoff**, **429 cool-off**, **thread-safe operation**.

### Order Updates

```ruby
DhanHQ::WS::Orders.connect do |update|
  puts "#{update.order_no} → #{update.status} " \
       "(#{update.traded_qty}/#{update.quantity})"
end
```

### Market Feed — Ticker / Quote / Full

```ruby
# :ticker — LTP only (lowest bandwidth)
# :quote  — LTP + volume + OI + bid/ask (recommended for most strategies)
# :full   — full depth, Greeks, circuit limits

client = DhanHQ::WS.connect(mode: :quote) do |tick|
  puts "#{tick[:security_id]} = ₹#{tick[:ltp]}"
end

# Subscribe after connecting
client.subscribe_one(segment: "IDX_I", security_id: "13")   # NIFTY
client.subscribe_one(segment: "IDX_I", security_id: "25")   # BANKNIFTY

# Bulk subscribe (auto-chunked at 100 per frame)
instruments = [
  { segment: "NSE_EQ", security_id: "1333" },
  { segment: "NSE_FNO", security_id: "43492" }
]
client.subscribe(instruments)
```

**Tick hash keys (`:quote` mode):**

| Key | Description |
|---|---|
| `:security_id` | Instrument security ID |
| `:ltp` | Last traded price |
| `:vol` | Volume |
| `:oi` | Open interest |
| `:best_bid` | Best bid price |
| `:best_ask` | Best ask price |

### Market Depth

```ruby
reliance = DhanHQ::Models::Instrument.find("NSE_EQ", "RELIANCE")

DhanHQ::WS::MarketDepth.connect(
  symbols: [{
    symbol:           "RELIANCE",
    exchange_segment: reliance.exchange_segment,
    security_id:      reliance.security_id
  }]
) do |depth|
  puts "Bid: #{depth[:best_bid]} | Ask: #{depth[:best_ask]} | Spread: #{depth[:spread]}"
end
```

### Cleanup

```ruby
DhanHQ::WS.disconnect_all_local!   # terminate all local WS connections cleanly
```

Register for graceful shutdown:

```ruby
at_exit { DhanHQ::WS.disconnect_all_local! }
Signal.trap("TERM") { DhanHQ::WS.disconnect_all_local!; exit }
Signal.trap("INT")  { DhanHQ::WS.disconnect_all_local!; exit }
```

---

## Rails Integration

### Initializer

```ruby
# config/initializers/dhan_hq.rb
DhanHQ.configure do |config|
  config.client_id             = Rails.application.credentials.dhan[:client_id]
  config.access_token_provider = -> { TokenStore.current }
  config.on_token_expired      = ->(_err) { TokenRefreshJob.perform_later }
end
```

### Service Object Pattern

```ruby
# app/services/trading/order_placer.rb
module Trading
  class OrderPlacer
    def self.call(params)
      order = DhanHQ::Models::Order.new(params)
      order.save
      order
    rescue DhanHQ::ApiError => e
      Rails.logger.error("[OrderPlacer] #{e.message}")
      raise
    end
  end
end
```

### Background Job — Tick Subscriber

```ruby
# app/jobs/market_feed_subscriber_job.rb
class MarketFeedSubscriberJob < ApplicationJob
  queue_as :market_feed

  def perform(security_ids)
    client = DhanHQ::WS.connect(mode: :quote) do |tick|
      # Push to Redis for downstream consumers
      $redis.publish("ticks:#{tick[:security_id]}", tick.to_json)
    end

    security_ids.each do |sid|
      client.subscribe_one(segment: "NSE_FNO", security_id: sid)
    end

    # Block the job thread; Sidekiq worker stays alive
    sleep
  ensure
    DhanHQ::WS.disconnect_all_local!
  end
end
```

### ActionCable — Streaming Ticks to Browser

```ruby
# app/channels/market_feed_channel.rb
class MarketFeedChannel < ApplicationCable::Channel
  def subscribed
    stream_from "ticks:#{params[:security_id]}"
  end
end
```

```ruby
# Relay Redis pub/sub → ActionCable (in an initializer or daemon)
$redis_subscriber.subscribe("ticks:*") do |on|
  on.message do |channel, payload|
    security_id = channel.split(":").last
    ActionCable.server.broadcast("ticks:#{security_id}", JSON.parse(payload))
  end
end
```

> Full Rails guide → [`docs/rails_integration.md`](docs/rails_integration.md)
> Rails WebSocket specifics → [`docs/rails_websocket_integration.md`](docs/rails_websocket_integration.md)

---

## Architecture Patterns

### Recommended Stack

```
DhanHQ WS Feed
     │
     ▼
Redis Pub/Sub (ticks:SECURITY_ID)
     │
     ├──► Strategy Worker (Sidekiq)
     │         └── Signal detection → OrderPlacer service
     │
     └──► ActionCable (browser dashboards)
```

### Tick Handler — Non-Blocking Pattern

```ruby
# ✅ Non-blocking: push and return immediately
client = DhanHQ::WS.connect(mode: :quote) do |tick|
  TickIngestor.enqueue(tick)   # async queue / Redis push
end

# ❌ Blocking: never do heavy work in the tick callback
client = DhanHQ::WS.connect(mode: :quote) do |tick|
  strategy.evaluate(tick)      # blocks the WS read loop
  order.place(signal)          # causes feed lag / missed ticks
end
```

### Concurrency Model

- Each WebSocket runs in its own thread
- The tick callback is called from the WS thread — keep it sub-millisecond
- Use a `Queue`, `Concurrent::Array` (concurrent-ruby), or Redis LPUSH for hand-off to strategy threads
- Never share mutable state between the WS thread and strategy threads without a mutex

### Risk Guard Pattern

```ruby
module Trading
  class RiskGuard
    MAX_ORDERS_PER_MINUTE = 10
    MAX_POSITION_SIZE     = 500

    def self.allow?(signal)
      within_rate_limit? && within_position_limit?(signal)
    end

    def self.within_rate_limit?
      count = $redis.incr("orders:rate:#{Time.now.strftime('%H%M')}")
      $redis.expire("orders:rate:#{Time.now.strftime('%H%M')}", 90)
      count <= MAX_ORDERS_PER_MINUTE
    end

    def self.within_position_limit?(signal)
      current = DhanHQ::Models::Position.all.sum(&:quantity).abs
      (current + signal[:quantity]) <= MAX_POSITION_SIZE
    end
  end
end
```

---

## Best Practices

**WebSocket**
- Keep `on(:tick)` handlers **non-blocking** — push to queue, never compute
- Use `mode: :quote` for most strategies; `:full` only if you need depth/OI/Greeks
- Do not exceed **100 instruments per subscribe frame** (client auto-chunks)
- Call `disconnect_all_local!` on shutdown / signal trap
- Avoid rapid connect/disconnect loops — the client backs off on 429

**Order Management**
- Always validate with `RiskGuard` before `order.save`
- Prefer `SuperOrder` for multi-leg entries to reduce race conditions
- Log `order_id` + timestamp immediately after `.save` for audit trail

**Token Management**
- Always use `access_token_provider` lambda in production — never hardcode tokens
- Wire `on_token_expired` to a background job that rotates credentials

**Logging**
- The SDK sanitizes tokens automatically — don't suppress logs
- Tag all log lines with `[DhanHQ]` and `security_id` for grep-ability

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| `401 Unauthorized` | Expired / invalid token | Wire `access_token_provider` + `on_token_expired` |
| `429 Too Many Requests` | Rate limit hit | Client auto-backs off; reduce subscribe frequency |
| WS disconnects silently | Network drop | Auto-reconnect handles it; check `DHAN_LOG_LEVEL=debug` |
| Missing ticks under load | Blocking tick handler | Move processing out of callback |
| `require 'DhanHQ'` fails | Post-v2.1.5 | Change to `require 'dhan_hq'` |
| Stale `access_token` after restart | Static token in config | Switch to provider lambda |

Enable debug logging:

```ruby
DhanHQ.configure do |c|
  c.log_level = :debug
end
# or
ENV["DHAN_LOG_LEVEL"] = "debug"
```

> Full troubleshooting guide → [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md)

---

## Documentation Index

| Guide | Coverage |
|---|---|
| [`docs/AUTHENTICATION.md`](docs/AUTHENTICATION.md) | Token flows, TOTP, OAuth, auto-management |
| [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md) | Full ENV matrix, logging, timeouts, resources |
| [`docs/websocket_integration.md`](docs/websocket_integration.md) | All WS types, architecture, best practices |
| [`docs/WEBSOCKET_PROTOCOL.md`](docs/WEBSOCKET_PROTOCOL.md) | Packet parsing, request codes, tick schema, exchange enums |
| [`docs/rails_websocket_integration.md`](docs/rails_websocket_integration.md) | Rails-specific patterns, ActionCable wiring |
| [`docs/rails_integration.md`](docs/rails_integration.md) | Initializers, service objects, background workers |
| [`docs/standalone_ruby_websocket_integration.md`](docs/standalone_ruby_websocket_integration.md) | Scripts, daemons, CLI tools |
| [`docs/SUPER_ORDERS.md`](docs/SUPER_ORDERS.md) | Full REST reference for super orders |
| [`docs/DATA_API_PARAMETERS.md`](docs/DATA_API_PARAMETERS.md) | Historical data, option chain parameters |
| [`docs/TESTING_GUIDE.md`](docs/TESTING_GUIDE.md) | WS testing, model testing, console helpers |
| [`docs/technical_analysis.md`](docs/technical_analysis.md) | Indicators, multi-timeframe aggregation |
| [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md) | 429 errors, reconnect, auth issues, debug logging |
| [`docs/RELEASE_GUIDE.md`](docs/RELEASE_GUIDE.md) | Versioning, publishing, changelog |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history |

---

## Contributing

```bash
bundle exec rake          # run full test suite
bundle exec rubocop       # lint
bin/console               # interactive REPL with the gem loaded
```

PRs are welcome — please include tests for new features and update the relevant `docs/` file.

**License:** [MIT](LICENSE.txt)
