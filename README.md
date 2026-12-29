# PDex TypeScript SDK

Browser-first TypeScript tools for building trading, liquidity, analytics, and
wallet experiences on PDex V2.

**Bring your own backend and node.** This is a frontend SDK, not a standalone
backend. Builders provide the compatible data API and chain infrastructure;
PEX provides the published R2 oracle/price feed and protocol definitions, plus an
optional daily aggregate pool-statistics feed where enabled. Do not use or proxy a
PEX-operated backend API. See [backend integration](./BACKEND_INTEGRATION.md)
for the required services and current limitations.

**License:** [PEX Builder License 1.0](./LICENSE), a source-available license.
Commercial, independently branded products and self-hosted infrastructure on
official PEX deployments are permitted. Using this code or its derivatives
for a separate competing protocol is not. Your separate application code can
remain proprietary. See the license for the complete conditions.

The SDK provides:

- typed access to PDex protocol, deployment, market, pool, account, price,
  performance, order, CVA, and yield data;
- typed OracleMessageV3 decoding and signature validation;
- deterministic local quotes, health calculations, and position-cost
  resolution;
- box-key helpers, state parsers, and receipt codecs;
- wallet-safe asset opt-in and test-network ALGO return helpers;
- wallet-ready Algorand transaction groups for public PDex actions.

See [PUBLIC_API.md](./PUBLIC_API.md) for the supported module and capability
contract and [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md) for the complete
browser workflow. [QUICKSTART.md](./QUICKSTART.md) is the shortest end-to-end
path from configuration to a confirmed wallet transaction.

## Install from source

Clone the repository and check out a reviewed commit or release tag so the SDK
source is pinned. The current release is version 0.6.12.
This version requires the position-identity contracts:

```bash
git clone https://github.com/ultrade-org/pex-ts-pubsdk.git
cd pex-ts-pubsdk
git checkout v0.6.12
npm ci --ignore-scripts
npm run build
npm pack --ignore-scripts
```

The final command creates `pdex-sdk-0.6.12.tgz`. Install that exact tarball in
your application while continuing to suppress dependency lifecycle scripts:

```bash
npm install --save-exact /path/to/pdex-sdk-0.6.12.tgz --ignore-scripts
```

## Updating from 0.6.11 to 0.6.12

Use this release with the 5/15 bps SwapOps upgrade. Refresh outstanding swap
quotes. Each standalone hop charges 5 bps for positive pre-fee impact and
15 bps otherwise. Quotes use the midpoint of the signed price bounds for
impact and ignore legacy per-market fee overrides on this path. LP withdrawal
and position close conversions retain their 4/6 bps defaults. Transaction
arguments and receipt layouts are unchanged.

## Updating from 0.6.10 to 0.6.11

Upgrade if you quote standalone swaps. Earlier versions can approve a preview
that SwapOps will reject. Supply current open interest, pool balances, risk
and price bands for every hop and check `ok` before signing. See
[standalone swaps](./INTEGRATION_GUIDE.md#standalone-swaps) for the new
failure reasons. Transaction arguments, fees and oracle validity are unchanged.

## Updating from 0.6.9 to 0.6.10

Adds `loadPoolPerformanceBundleFromR2` and typed daily performance/income results.
This optional, unsigned HTTPS feed requires a configured public artifact root;
it does not use a PEX backend, wallet, or node. Existing APIs and transaction
builders are unchanged. No integration changes are required unless adopting it.
See [daily pool statistics](./INTEGRATION_GUIDE.md#daily-pool-statistics-from-r2).

## Updating from 0.6.8 to 0.6.9

Documents [pool returns and income APR](./INTEGRATION_GUIDE.md#pool-returns-and-income-apr):
field meanings, units, benchmark formulas, history coverage, and display labels.
Period returns are not annualized; fee/yield APR is income-only and does not
compound. No runtime, API, dependency, or contract changes; existing integrations
do not need to change their calls.

## Updating from 0.6.7 to 0.6.8

Adds `buildV2WithdrawStorageCreditTransactions` and
`buildV2CloseStorageAccountTransactions` (and matching call descriptors).
Select the Trading app that owns the credit; the builders supply the owner box,
program read budget and inner-payment fee. Existing integrations are unchanged.
See [storage refunds](./INTEGRATION_GUIDE.md#withdrawing-unused-storage-credit).

## Updating from 0.6.6 to 0.6.7

Adds signer-aware final group preparation, signed-wallet-result
validation and PQ quote simulation with `algosdk` 3.7.0. Existing builders still
produce ordinary-fee groups: PQ integrations must apply the final preparation
step before review/signing. Existing ordinary-account builder APIs and signing
flows remain supported, with ordinary fees. See
[the integration sequence](./INTEGRATION_GUIDE.md#signer-aware-preparation),
including Pera's wallet-specific fee handling. Updating the package alone does
not enable PQ in an application. No contract upgrade is required.

## Updating from 0.6.5 to 0.6.6

Fixes voluntary decrease/close previews when accrued net funding and borrowing
exceed position collateral (`cost_deficit: true`). These quotes now deduct the
closed slice's accrued costs from its realized close value, matching execution.
Previously they could overstate the payout or accept an unfunded close. Pair,
single-token and output-swap previews inherit the correction. Rebuild clients;
there are no API, ABI or contract changes. Normal settlement, liquidation and
ADL calculations are unchanged.

See [close previews and settlement](./INTEGRATION_GUIDE.md#close-previews-and-settlement)
for partial-close cost attribution and the wallet-output fields, and
[storage refunds](./INTEGRATION_GUIDE.md#withdrawing-unused-storage-credit)
for reclaiming available ALGO escrow.

## Updating from 0.6.4 to 0.6.5

Adds `loadManifestFromR2({ publicArtifactBaseUrl, network })` for direct,
hash-verified protocol loading in browsers or Node.js. No API client is required.

When both artifact settings are configured, `PdexApiClient.loadProtocol()`
(and `loadPdexContext()`) now tries R2 first. Network/HTTP failures fall back
only to your configured `baseUrl`; invalid JSON, format, network, path or hash
fails without fallback. Without both settings, API loading is unchanged.
If you deliberately pin definitions, continue using `setProtocolManifest()`
or the API-only `loadManifestFromUrl()` instead of loading R2's current version.
No contract or backend deployment is required. See
[protocol loading](./BACKEND_INTEGRATION.md#protocol-definitions-from-r2).

## Updating from 0.6.3 to 0.6.4

Order builders now reject invalid `timeInForce` before signing: GTC is **1**,
GTD is **2**, IOC is **3**; zero is invalid. Linked/bracket orders accept only
GTC/GTD. Replace any zero or IOC child settings with the intended supported
policy. Omitted child settings still default to GTC; valid inputs are unchanged.
No contract upgrade is required.

See the [TP/SL construction guide](./INTEGRATION_GUIDE.md#building-tpsl-orders)
for all three attachment flows, app-specific oracle payloads and position binding.
The guide also includes the canonical
[`doi:` manifest entry](./INTEGRATION_GUIDE.md#dynamic-oi-margin-configuration-doi)
for backends with older manifests. The existing SDK decoder is unchanged.

## Updating from 0.6.2 to 0.6.3

Adds `V2_ORDER_STATUS` and `V2_ORDER_BRACKET_CLEANUP_REASON` constants, with
[receipt-code meanings](./INTEGRATION_GUIDE.md#order-receipt-codes), cleanup
handling and historical values documented. This is additive: no call-site,
receipt-format or contract changes. Decoded codes remain `bigint`; compare them
with `BigInt(...)` of the corresponding constant. The constants also work with
existing manifests that lack enum metadata.

## Updating from 0.6.1 to 0.6.2

Fixes duplicate transaction IDs when `planV2CancelRelatedReduceOrders` or
`planV2CloseWithOrderCleanup` combines repeated budget helpers. Groups retain
resource budgets and primary-transaction metadata; the returned `closeGroup`
also remains independently valid. Clients using either planner should upgrade
and rebuild. No call-site changes or contract upgrade are required.

## Updating from 0.6.0 to 0.6.1

Fixes transaction resource budgeting when attaching only a TP or only an SL
after an entry. Rebuild clients using the updated SDK; no API changes.

## Updating from 0.5.0 to 0.6.0

- **Required:** pass the selected position's `position_id` as `expectedPositionId`
  to direct decrease/close and margin-withdrawal builders, including the prepare,
  transaction and output-swap variants. Verified ID zero is valid; missing data
  must not become zero. If you already pass the ID, no call-site change is needed.
  Omission now fails instead of silently disabling the on-chain lifetime check.
- **Legacy orders:** V3 TP/SL and pending brackets keep working. Match them by
  owner/market/collateral/side; apply position-ID and activation checks to V4.
  Remove any custom V3-retirement handling. Updated SDK lifecycle helpers handle
  this distinction. A legacy trigger can affect a reopened position at the same
  coordinates; voluntarily recreate protection to gain V4 lifetime binding.
- If you execute/clean up orders yourself, stop using `cleanup: "legacy"`
  (now rejected). Use `cleanup: "orphan"` only for genuine orphans and pass the
  stored `schemaVersion: 3` for a legacy bracket child. Updated helpers prepare
  the required position/parent references; the contract verifies eligibility.
- Rebuild with the updated SDK and matching protocol definitions. There are no
  further ABI/layout changes from 0.5.0, and no new LP, swap or entry inputs.

A caller deliberately choosing coordinate-only direct execution can explicitly
pass `UNCHECKED_CLOSE_POSITION_ID`, exported from `@pdex/sdk/transactions` and
`@pdex/sdk/constants`. This allows execution against a replacement position;
do not use it for TP/SL or as a fallback for a failed position read.

## Earlier 0.5.0 breaking changes

Coordinate activation with the position-identity contract upgrade. Prepare and
test beforehand; new transaction builders are not compatible with the older
contracts. Rebuild cached unsigned transactions and reload clients at cutover.

- Update position/order parsers and protocol definitions, including your own
  backend or indexer. Use `position_id` to distinguish position lifetimes;
  verified existing positions have ID zero. Never substitute zero for missing data.
- Direct decrease/close and order-submission ABIs changed. Use the updated
  builders even for manual closes and standalone limit entries.
- Existing-position TP/SL requires `expectedPositionId`. Use the attachment
  helpers for same-group entries and pending brackets. See the
  [order integration notes](./INTEGRATION_GUIDE.md#position-bound-orders-050).
- Refresh order storage funding and resource preparation through SDK helpers.
  Entry/increase order builders need the market's current yield registry.
- Existing V3 TP/SL and brackets keep their original matching and execution.
  New V4 protection binds the specific position; proven orphans receive paid cleanup.
  Users do not need to recreate existing protection.
  Treat orphan cancellation receipts as cancellations, not trading volume.

Existing position balances need no migration. LP and swap ABIs are unchanged.

## Oracle consumption (since 0.4.0)

Oracle support consumes published signed payloads: fetch, decode, verify, and
pass the received bytes to transaction builders. Oracle requests select the
application and market or asset; they do not accept custom prices or timestamps.
Fetch with `v2OracleArgs()` and use its returned message and signature unchanged.

## Corrections included from 0.3.2

Builders using an earlier version should upgrade and rebuild their application.
Version 0.3.2 adds single-token funding and native-ALGO backing corrections.
It includes the 0.3.1 corrections to position health, admission, funding and borrowing
breakdowns, unsigned previews for rekeyed accounts, and composition of groups
containing repeated Math helper calls. It also exports `quoteV2LiquidationPrice`.

The minimum collateral setting remains an admission requirement. Falling below
it alone does not make an existing position liquidatable; maintenance equity
includes accrued costs, close fees, and capped negative liquidation impact.
Use `post_action_liquidatable` to assess an ADL survivor separately from
`adl_survivor_contract_admissible`, which describes emergency admissibility.

The 0.3.2 corrections introduced no new required inputs relative to 0.3.0;
0.5.0 and 0.6.0 have the breaking changes above. From 0.2.x, also apply the
[recall preparation migration](./INTEGRATION_GUIDE.md#recall-preparation).
Rebuild and regroup unsigned transactions with the updated SDK before signing.

## Initialize

For browser applications, the integration helper loads and normalizes the
public context in one call:

```ts
import { loadPdexContext } from "@pdex/sdk/integration";

const pdex = await loadPdexContext({
  baseUrl: import.meta.env.VITE_BUILDER_API_URL, // Your compatible backend.
  publicArtifactBaseUrl: "https://pub-1e72beea87f04ebfafce248132310425.r2.dev/mainnet",
  network: "mainnet",
});

const market = pdex.markets[0];
const pool = pdex.pools.find((item) => item.marketId === market.marketId);
```

The returned context includes the configured API client, protocol and
deployment data, normalized markets and pools, resolved app and asset IDs, and
canonical transaction-builder references.

The lower-level initialization sequence remains available when an application
needs to control each request:

Load the protocol manifest before using decoders or transaction builders. Load
deployment and resource metadata from the same backend generation:

```ts
import {
  createPdexApiClient,
  deploymentAppIds,
  deploymentAssets,
} from "@pdex/sdk";

const pdex = createPdexApiClient({
  baseUrl: import.meta.env.VITE_BUILDER_API_URL,
  publicArtifactBaseUrl: "https://pub-1e72beea87f04ebfafce248132310425.r2.dev/mainnet",
  network: "mainnet",
});

await pdex.loadProtocol();

const [deployment, bootstrap, resources] = await Promise.all([
  pdex.deployment("mainnet"),
  pdex.v2SdkBootstrap(),
  pdex.v2SdkResources(),
]);

const appIds = deploymentAppIds(deployment);
const assets = deploymentAssets(deployment);
```

## Read market data

Use the scoped data methods for application state and analytics:

```ts
const [summary, markets, pools, price, candles] = await Promise.all([
  pdex.v2MarketSummary(),
  pdex.v2Markets(),
  pdex.v2Pools(),
  pdex.v2LatestPrice(marketId),
  pdex.v2PriceCandles({ marketId, period: "1h", limit: 200 }),
]);

const performance = await pdex.v2PoolPerformance(poolId, "30d");
```

See [pool returns and income APR](./INTEGRATION_GUIDE.md#pool-returns-and-income-apr)
before displaying these values: historical pool returns and the separate
seven-day income APR fields are different metrics, and neither is APY.

Account positions, orders, LP balances, trades, activity, margin, and CVA
shares use wallet-authenticated read sessions. Supply the returned session
token directly or through an async token provider when creating the client.
`authorizePdexAccount()` handles canonical message creation, signature
encoding, session creation, and client token configuration through a
wallet-provided signing callback.

## Quote an action

Local quote functions consume explicit state and price inputs, which makes the
preview reproducible:

```ts
import { quoteV2OpenPosition } from "@pdex/sdk";

const quote = quoteV2OpenPosition({
  market,
  pool,
  position,
  owner: address,
  side: 1,
  collateralAssetId,
  collateralAmount,
  sizeUsdDelta,
  acceptablePrice,
  prices,
});

if (!quote.ok) throw new Error(String(quote.failure_reasons));
```

Backend quote methods call your compatible server for trading,
margin, liquidity, swaps, orders, CVA, and liquidation workflows.

## Build a transaction group

Fetch a target-specific signed oracle payload immediately before building the
group:

```ts
import { buildV2OpenOrIncreaseTransactions } from "@pdex/sdk/transactions";

const oracle = await pdex.v2OracleArgs({
  marketId,
  appId: appIds.PDexV2Trading,
  target: "trading",
});

const transactions = buildV2OpenOrIncreaseTransactions(
  {
    ...appRefs,
    sender: address,
    marketId,
    collateralAssetId,
    side,
    collateralAmount,
    sizeUsdDelta,
    acceptablePrice,
    oracleMessage: oracle.message,
    oracleSignature: oracle.signature,
  },
  suggestedParams,
);
```

Pass the complete ordered group to the wallet. The returned group already
contains its resource carriers, storage payments, app and asset references,
accounts, boxes, prerequisites, and fee shape.

Pair position actions, pair stored orders, and direct swaps accept an optional
`builderFee` containing a builder address and basis-point rate. Position and
order fees are capped at 10 bps; swap fees are capped at 100 bps. The SDK adds
the authorized builder transfer to the group and includes it in quote totals,
so applications can show the complete wallet debit before signing.

`submitPdexTransactionGroup()` validates a complete wallet signature result,
submits the signed group, waits for confirmation, and decodes the receipt.

## Closing positions and preparing payouts

Version 0.3.0 requires explicit recall preparation for payout builders. Existing
calls that omitted `yieldRecallMode` now fail before a wallet request. Use
`prepareV2DecreaseOrCloseTransactions(client, input, suggestedParams)` for pair
closes: it loads recall policy and resources, authorizes bounded recall for both
possible output assets, and builds the complete group. The contract withdraws
from yield only when the market needs it at execution time.

See the [recall preparation workflow](./INTEGRATION_GUIDE.md#recall-preparation)
for the close example and other payout families. A normal price quote alone is
not recall preparation.

## Public action families

- Pair and single-token liquidity deposits and withdrawals.
- Exact-input swaps and one- or two-hop swap routes.
- Position storage, open/increase, decrease/close, output selection, and margin
  adjustment.
- Open Limit, Take Profit, Stop Loss, linked and active attached orders,
  execution, cancellation, and expiry cleanup.
- CVA deposits and routed withdrawals.
- Liquidation and public market-yield freshness calls.

Native ALGO uses asset ID `0`. Custody and collateral amounts use six decimal
places, oracle values use Price12, and position quantity precision comes from
the selected market manifest.

## Development

```bash
npm ci --ignore-scripts
npm run check:package
npm test
npm pack --dry-run --ignore-scripts --json
```
