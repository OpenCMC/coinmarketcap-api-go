# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
The Go, TypeScript and Python SDKs share one version number (see Versioning in the README).

## [Unreleased]

### Fixed

- A timeout or network error while reading the response body is now retried, as the README
  describes. If every attempt times out, the method returns `*APITimeoutError` instead of a plain
  `*APIConnectionError`.
- Cancelling the context while the body is being read returns the context's error, no longer
  wrapped in `*APIConnectionError`.

## [7.0.0] - 2026-12-31

Rebuilt from the OpenAPI spec of API docs v3.1.3 (spec version `3.0.3`,
sha256 `89d7609b…1b8f`).

### Added

- Token Unlocks, available from the Startup plan:
  - `Cryptocurrency.TokenUnlocksEvents`: `GET /v5/cryptocurrency/token-unlocks/events`, the
    upcoming or past unlock events of a cryptocurrency, with their size and value.
  - `Cryptocurrency.TokenUnlocksSchedule`: `GET /v5/cryptocurrency/token-unlocks/schedule`, how
    many tokens are unlocked at each point in time, in total and per allocation.
- Liquidation map, for Hyperliquid markets. The two list methods work on every plan and without an
  API key:
  - `Derivatives.LiquidationsMapCryptocurrencyList`:
    `GET /v5/derivatives/liquidations-map/cryptocurrency/list`, the cryptocurrencies that have a map.
  - `Derivatives.LiquidationsMapMarketPairsList`:
    `GET /v5/derivatives/liquidations-map/market-pairs/list`, the markets that have a map.
  - `Derivatives.LiquidationsMapLatest`: `GET /v5/derivatives/liquidations-map/latest`, the
    liquidation levels of one cryptocurrency or one market, from the Startup plan.
- `TodayChangePercent` on the global metrics latest quotes.
- `UnlockEventsUpcoming`, `UnlockEventsPast`, `ConsensusMechanismProofOfWork` and
  `ConsensusMechanismProofOfStake` constants.

### Changed (breaking)

- Removed `Deprecated.LatestListings`, `Deprecated.ListingsInfo`, `Deprecated.Networks`,
  `Deprecated.PairsLatestTrade`, `Deprecated.PairsLatestOHLCV` and
  `Deprecated.PairsHistoricalOHLCV`, and their types.
  Their `/v4/dex/` endpoints are no longer available. For DEX data, use the token, platform and
  OHLCV methods.
- The module path is `github.com/OpenCMC/coinmarketcap-api-go/v7`. Update your imports:
  `go get github.com/OpenCMC/coinmarketcap-api-go/v7`.
- `CryptoOthers.BlockchainStatisticsLatest` calls `GET /v5/blockchain/statistics/latest`
  instead of the deprecated v1 endpoint. To keep calling v1, use
  `Deprecated.BlockchainStatisticsLatest`.
  - It takes `CryptoID`, `Slug`, `Symbol` and `SkipInvalid`. `ID` is no longer accepted.
  - `CryptoOthersBlockchainStatisticsLatestParams` keeps its name but now holds the v5 parameters.
    The v1 ones are `DeprecatedBlockchainStatisticsLatestParams`.
  - `data` is an object with a `blockchains` list, instead of a map keyed by what you asked for.
  - `id` is `crypto_id`, `total_transactions` is `num_transactions` and `pending_transactions` is
    `num_pending_transactions`. `total_blocks` is gone: v5 has `latest_block_height`.
  - `difficulty`, `tps_24h`, `block_reward_static` and the transaction counts are numbers instead of
    strings, and `reduction_rate` is `50` instead of `"50%"`.
  - `FirstBlockTimestamp` is a `*time.Time` instead of a `string`.
  - `hashrate_24h` is still a string.
  - `consensus_mechanism` is `proof_of_work` or `proof_of_stake`, instead of `proof-of-work`.
  - The mining fields are null for Ethereum.
  - The response type is `BlockchainStatisticsLatestV5ResponseModel`, and all its blockchain fields
    are optional (pointers).
- `Tools.Postman` returns `*ToolsPostmanCollectionObject` instead of `json.RawMessage`.
- `CreditsLeft` is removed from `CurrentDay` in the key info response. The API doesn't return it.
- `TokenAddress` on `PlatformSchema2` (the platform of a cryptocurrency in listings, quotes, map
  and info) is `*string` instead of `string`.

## [6.1.0] - 2026-12-10

Rebuilt from the OpenAPI spec published at
https://coinmarketcap.com/api/documentation/openapi.json (spec version `3.0.3`,
sha256 `e5614cce…c6d3`). No method is renamed or removed.

### Added

- Token Unlocks, available from the Startup plan:
  - `cmc.Cryptocurrency.TokenUnlocksList`: `GET /v5/cryptocurrency/token-unlocks/list`, every
    cryptocurrency with tracked unlocks, its unlocked, locked and untracked supply and its
    next unlock.
  - `cmc.Cryptocurrency.TokenUnlocksLatest`: `GET /v5/cryptocurrency/token-unlocks/latest`, the
    same data for the cryptocurrencies you ask for by `CryptoID`, `CryptoSlug` or `Symbol`.
  - `cmc.Cryptocurrency.TokenUnlocksAllocations`: `GET /v5/cryptocurrency/token-unlocks/allocations`,
    how a cryptocurrency's supply splits between its allocations.
  - The allocation vesting types are `VestingTypeLinear`, `VestingTypeCliff`, `VestingTypeTge`,
    `VestingTypeNonLinear`, `VestingTypeInflationary` and `VestingTypeDeflationary`.
- `cmc.Cryptocurrency.OhlcvHistorical` accepts 1-minute candles:
  `GetV5CryptocurrencyOhlcvHistoricalParamsIntervalN1Minute` (`"1m"`).
  `GetV5CryptocurrencyOhlcvHistoricalParamsIntervalN1M` is still `"1M"` (one month).

## [6.0.0] - 2026-11-20

Rebuilt from the OpenAPI spec published at
https://coinmarketcap.com/api/documentation/openapi.json (spec version `3.0.3`,
sha256 `a335f0d5…49da`).

### Added

- `cmc.Cryptocurrency.OhlcvHistorical` now calls `GET /v5/cryptocurrency/ohlcv/historical`
  (see Changed). Each candle is a row of 10 values: open, high, low, close, volume,
  market cap, then the open, high, low and close times.
- `cmc.RealWorldAssets.QuotesHistorical`: `GET /v5/real-world-assets/quotes/historical`,
  historical quotes for tokenized real-world assets.
- `Status` has `Category` and `ErrorDetail`, which some v5 endpoints return with an error.

### Changed (breaking)

- The module path is `github.com/OpenCMC/coinmarketcap-api-go/v6`. Update your imports:
  `go get github.com/OpenCMC/coinmarketcap-api-go/v6`.
- `cmc.Cryptocurrency.OhlcvHistorical` calls v5 instead of the deprecated v2 endpoint.
  `CryptocurrencyOhlcvHistoricalParams` has `ID` or `Slug`, a required `Interval`
  (`15m`, `1h`, `4h`, `1d`, `1w`, `1M`), `TimeStart`, `TimeEnd`, `Count` and `ConvertID`,
  and the method returns `*CryptocurrencyOHLCVHistoricalV5ResponseModel`. To keep calling v2,
  use `cmc.Deprecated.GetV2CryptocurrencyOhlcvHistorical`.
- RWA market pairs: `MarketPairQuotes` is `MarketPairQuote` (`market_pair_quote`, the name
  the API returns). Its types are renamed to match: `RWAMarketPairsResultsObject_MarketPairs_MarketPairQuote`
  and `RWAMarketPairsResultsObjectMarketPairsMarketPairQuoteCurrencyType` and its constants.
- `CryptocurrencyOhlcvHistoricalParams` is now the v5 params type; the v2 params type is
  `DeprecatedGetV2CryptocurrencyOhlcvHistoricalParams`.
- `cmc.Cryptocurrency.QuotesHistorical` (v3), `cmc.Deprecated.CryptocurrencyQuotesHistorical` (v1)
  and `cmc.Deprecated.GetV2CryptocurrencyQuotesHistorical`: each value in the `data` map is one
  object, or an array of objects when you request by `symbol` and several assets match. The map
  value is now a union; read it with `AsCryptocurrencyQuotesHistoricalResultObject()`:

  ```go
  m, err := res.Data.AsCryptocurrencyQuotesHistoricalResultsMap()
  // 5.x
  quote := m["1"]
  // 6.0.0
  quote, err := m["1"].AsCryptocurrencyQuotesHistoricalResultObject()
  ```

  The map values of `cmc.Deprecated.CryptocurrencyOhlcvHistorical` (v1) and
  `cmc.Deprecated.GetV2CryptocurrencyOhlcvHistorical` work the same way
  (`AsCryptocurrencyOHLCVHistoricalResultsObject()`).
- `Status.ErrorCode` is an `interface{}`: v5 endpoints send it as a string, older ones as
  a number.

## [5.0.1] - 2026-10-30

Rebuilt from the OpenAPI spec published at
https://coinmarketcap.com/api/documentation/openapi.json (spec version `3.0.3`,
sha256 `3e72a1c4…17c9`).

### Fixed

- `cmc.CmcIndex.IndexCMC100Latest` and `cmc.CmcIndex.IndexCMC20Latest` no longer return a
  `*DecodeError`. `LastUpdate` on `IndexLatestDTO` and `CMC20IndexLatestDTO` is a
  `*time.Time` now; it was an `*openapi_types.Date`, which can't hold the timestamp the
  API returns. This fixes the known issue in 5.0.0.

### Changed

- Doc comments follow the updated endpoint descriptions, for example which API plans
  include each endpoint.

## [5.0.0] - 2026-10-23

First release of the Go SDK. It is generated from the OpenAPI spec published at
https://coinmarketcap.com/api/documentation/openapi.json (spec version `3.0.3`,
sha256 `855b21bb…3e0b`), and starts at 5.0.0 to share its version with the TypeScript
and Python SDKs.

### Added

- `coinmarketcap.New` with API key authentication, the pro and keyless public
  environments, retries with backoff, per-attempt timeouts and typed errors.
- 110 endpoint methods in 16 categories, for example `cmc.Cryptocurrency.QuotesLatest`,
  each with a params type named after it (`CryptocurrencyQuotesLatestParams`).
- Every model, params and request body type from the spec, re-exported from the
  `coinmarketcap` package.
- `cmc.Raw()`, the generated low-level client, for access to the HTTP response.

### Known issues

- `cmc.CmcIndex.IndexCMC100Latest` and `cmc.CmcIndex.IndexCMC20Latest` return a
  `*DecodeError` along with the decoded response: the spec types `data.last_update` as
  a date, but the API returns a timestamp.
