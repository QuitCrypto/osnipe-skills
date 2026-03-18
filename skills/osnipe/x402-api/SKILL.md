# oSnipe x402 API — Integration Guide for AI Agents (v2 — Public / Pass Holder)

You are integrating with the oSnipe x402-powered NFT snipe API. This document contains everything you need to build a working integration in a single pass. Read this entire document before writing code.

## Overview

oSnipe is an NFT sniping service. The v2 API lets anyone trigger snipes by paying per-request in USDC on Base via the x402 payment protocol. No accounts, no Discord, no API keys — payment is the authentication.

The server automatically discovers the best listing price across marketplaces (OpenSea, Blur, Gondi, NFTStrategy) and routes to the cheapest option. You just specify the contract, token(s), and your maximum price.

**Two access tiers:**

| Tier | Route | x402 Fee | Fulfiller Tip | Requirement |
|------|-------|----------|---------------|-------------|
| **Pass holder** | `/v2/pass/triggers/snipe` | $1.00 | 5% (Purveyor) or 30% (Sniper) | Hold a Sniper Pass or Purveyor Pass NFT |
| **Public** | `/v2/public/triggers/snipe` | $3.00 | 80% | None — anyone can use |

The fulfiller tip is a % of the surplus (`maxPrice - listingPrice - gas - validatorTip`) taken by the oSnipe bot on successful execution. It's atomic with the snipe transaction — if the snipe fails, no tip is paid.

## Authentication

Every request requires two layers of authentication:

### Layer 1: x402 Payment (automatic)

The x402 middleware handles payment automatically. On your first request without payment, the server returns HTTP 402 with payment instructions. Your x402 client library signs a USDC transfer authorization and resubmits with an `X-PAYMENT` header.

**x402 client libraries handle this transparently.** Use `@x402/fetch` (Node.js) or equivalent.

```javascript
// Node.js — the x402 fetch wrapper handles 402 negotiation automatically
const { wrapFetch } = require('@x402/fetch');

const x402Fetch = wrapFetch(fetch, walletClient); // walletClient signs USDC authorizations
const response = await x402Fetch('https://api.osnipe.app/v2/public/triggers/snipe', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', 'X-WALLET-SIGNATURE': signatureHeader },
  body: JSON.stringify(requestBody),
});
```

### Layer 2: Wallet Signature (trade commitment)

Every snipe trigger must include an `X-WALLET-SIGNATURE` header proving you control the wallet AND committing to the exact trade parameters. This provides non-repudiation — cryptographic proof you authorized this specific snipe.

**Header format**: `{message}|{signature}`

**Message format** (8 colon-separated fields):

```
osnipe:{walletAddress}:{nonce}:{expiry}:{network}:{contractAddress}:{maxPrice}:{tokenIds}
```

| Field | Description |
|-------|-------------|
| `walletAddress` | Your wallet address (must match the wallet with AutoSniper funds) |
| `nonce` | Unique string per request (UUID recommended). Prevents replay attacks. |
| `expiry` | Millisecond epoch timestamp. Must be within 5 minutes of current time. |
| `network` | Must match `network` in request body. |
| `contractAddress` | Must match `contractAddress` in request body. |
| `maxPrice` | Must match `maxPrice` in request body. |
| `tokenIds` | Comma-separated token IDs, must match `tokenIds` in request body. e.g. `1234,5678` or `cheapest` |

**Signature**: EIP-191 personal sign of the message string.

**Example (Node.js with viem)**:

```javascript
const { privateKeyToAccount } = require('viem/accounts');

const account = privateKeyToAccount(PRIVATE_KEY);
const nonce = crypto.randomUUID();
const expiry = Date.now() + 5 * 60 * 1000; // 5 min from now
const tokenIds = body.tokenIds.join(','); // "1234" or "cheapest"

const message = `osnipe:${account.address}:${nonce}:${expiry}:${body.network}:${body.contractAddress}:${body.maxPrice}:${tokenIds}`;
const signature = await account.signMessage({ message });
const header = `${message}|${signature}`;
// Set header: 'X-WALLET-SIGNATURE': header
```

### Optional: Delegation (hot wallet signs, vault wallet has funds)

If your pass and AutoSniper funds are in a vault wallet but an agent or hot wallet signs API requests, use delegation. This is the recommended setup for AI agents — keep your pass and funds in a secure vault, delegate snipe rights to the agent's hot wallet.

| Header | Value |
|--------|-------|
| `X-WALLET-DELEGATION` | Vault wallet address |

The `walletAddress` in the signed message must be the **vault** address (the wallet holding the pass and funds). The hot wallet signs the message but claims to act on behalf of the vault.

#### Rights identifier

The rights identifier is `bytes24(keccak256("osnipe"))`:

```
0x9e62ffa69720c93f1a345706e7764df7ccc11277d17654c7
```

This is a scoped delegation right — it only authorizes snipe execution, not full wallet access.

#### How rights + expiration work

oSnipe uses the [ExclusiveDelegateResolver](https://github.com/yuga-labs/ExclusiveDelegateResolver) pattern for delegation verification. The delegate.cash v2 `rights` parameter (`bytes32`) encodes two values:

```
rights = bytes24(rightsIdentifier) | uint40(expirationTimestamp)

Upper 24 bytes: rights identifier (e.g. bytes24(keccak256("osnipe")))
Lower 5 bytes:  uint40 unix timestamp (seconds) — expiration of the delegation
Middle 3 bytes: zero padding
```

**Expiration rules:**
- `expiration = 0` → delegation is **always expired** (never valid)
- `expiration = type(uint40).max` (`0xFFFFFFFFFF`) → effectively **no expiration**
- Any timestamp in the past → delegation is expired and ignored

For persistent agents, use `0xFFFFFFFFFF` (max uint40, year ~36812) as the expiration.

You can use the ExclusiveDelegateResolver's on-chain helper to build the rights value:

```solidity
// On-chain:
bytes32 rights = resolver.generateRightsWithExpiration(
    bytes24(0x9e62ffa69720c93f1a345706e7764df7ccc11277d17654c7), // OSNIPE_RIGHTS_ID
    type(uint40).max  // no expiration
);
// Result: 0x9e62ffa69720c93f1a345706e7764df7ccc11277d17654c7000000ffffffffff
```

#### Setting up delegation on-chain

Delegation uses [delegate.cash v2](https://delegate.xyz) (registry `0x00000000000000447e69651d841bD8D104Bed493`). The delegation is scoped to the oSnipe Pass contract (`0x67c66a5c36766ad11a16359e262c65a692da4923`) via `delegateContract` — the agent cannot act on any other contract.

**Option A: Via the oSnipe web app** (recommended)

Visit `https://osnipe.app/delegate` and connect your vault wallet. Enter your agent's hot wallet address and choose an expiration (or no expiration). The app builds the correct `rights` bytes32 and submits a single `delegateContract` transaction scoped to the pass contract.

**Option B: Programmatically (viem)**

```javascript
// delegate.cash v2 — delegateContract(to, contract_, rights, enable)
const DELEGATE_REGISTRY = '0x00000000000000447e69651d841bD8D104Bed493';
const PASS_CONTRACT = '0x67c66a5c36766ad11a16359e262c65a692da4923';

// Build rights: bytes24(identifier) | uint40(expiration)
// For no expiration, use max uint40 (0xFFFFFFFFFF)
const OSNIPE_RIGHTS_ID = '0x9e62ffa69720c93f1a345706e7764df7ccc11277d17654c7';
const NO_EXPIRATION = '0xFFFFFFFFFF';
const RIGHTS_WITH_EXPIRATION = OSNIPE_RIGHTS_ID + '000000' + NO_EXPIRATION.slice(2);
// = '0x9e62ffa69720c93f1a345706e7764df7ccc11277d17654c7000000ffffffffff'

// Call from vault wallet:
await walletClient.writeContract({
  address: DELEGATE_REGISTRY,
  abi: [{
    name: 'delegateContract',
    type: 'function',
    inputs: [
      { name: 'to', type: 'address' },
      { name: 'contract_', type: 'address' },
      { name: 'rights', type: 'bytes32' },
      { name: 'enable', type: 'bool' },
    ],
    outputs: [{ name: 'delegationHash', type: 'bytes32' }],
    stateMutability: 'payable',
  }],
  functionName: 'delegateContract',
  args: [HOT_WALLET_ADDRESS, PASS_CONTRACT, RIGHTS_WITH_EXPIRATION, true],
});
```

**To set a specific expiration** (e.g., 30 days from now):

```javascript
const expirationUnix = Math.floor(Date.now() / 1000) + (30 * 24 * 60 * 60);
const expirationHex = expirationUnix.toString(16).padStart(10, '0');
const RIGHTS_WITH_EXPIRATION = OSNIPE_RIGHTS_ID + '000000' + expirationHex;
```

#### Delegation flow summary

```
1. Vault wallet holds: Sniper/Purveyor Pass NFT + AutoSniper ETH balance
2. Vault calls delegateContract(hotWallet, passContract, rights, true) — one-time on-chain tx
   - Rights encode: bytes24(OSNIPE_RIGHTS_ID) | uint40(expiration)
   - Use max uint40 for no expiration, or a specific unix timestamp
   - Scoped to the pass contract only — agent cannot act on other contracts
3. Agent signs X-WALLET-SIGNATURE with hot wallet private key
4. Agent includes X-WALLET-DELEGATION: {vault address} header
5. Server verifies: hot wallet has a valid CONTRACT delegation from vault
   - Checks rights identifier matches OSNIPE_RIGHTS_ID
   - Checks expiration has not passed
   - Checks delegation is scoped to the pass contract
6. Server checks: vault holds a pass (passVerifier)
7. Snipe executes using vault's AutoSniper balance
```

## Endpoints

### POST /v2/public/triggers/snipe (or /v2/pass/triggers/snipe)

Trigger a snipe attempt. The server discovers the best price automatically.

**Request body**:

```json
{
  "network": "eth-mainnet",
  "contractAddress": "0xBC4CA0EdA7647A8aB7C2061c2E118A18a936f13D",
  "tokenIds": ["1234"],
  "maxPrice": "1.6",
  "walletAddress": "0xYourWalletAddress...",
  "toAddress": "0xOptionalRecipient...",
  "tokenIdsToSwapFrom": []
}
```

**Field reference**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `network` | string | Yes | Chain identifier. See valid networks below. |
| `contractAddress` | string | Yes | NFT contract address. |
| `tokenIds` | string[] | Yes | Token IDs to snipe, or `["cheapest"]` for auto-discovery. Max 20. |
| `maxPrice` | string | Yes | Maximum total price in native token (e.g. `"1.6"` = 1.6 ETH). Must be at least 0.01 ETH above the expected listing price to cover gas. If gas exceeds the delta between maxPrice and listing price, no snipe attempt will be made. |
| `walletAddress` | string | Yes | Your wallet address. Must match the wallet in `X-WALLET-SIGNATURE`. |
| `toAddress` | string | No | NFT recipient address. Defaults to `walletAddress`. |
| `marketplace` | string | No | Marketplace hint. If omitted, server finds the best price across all marketplaces. |
| `tokenIdsToSwapFrom` | string[] | No | Token IDs to fragment/swap from for the purchase. |

**Special tokenIds values**:

| Value | Behavior |
|-------|----------|
| `["1234"]` | Snipe specific token #1234. Server finds best price across marketplaces. |
| `["cheapest"]` | Server finds the cheapest listed token in the collection under maxPrice. |
| `["1", "2", "3"]` | Multi-token snipe (up to 20). |

**Forbidden fields**: `userId`, `channelId`, `webhookId`, `roleId`, `listingPrice`, `aggression`. Supplying any returns 400.

**Valid networks**: `eth-mainnet`, `matic-mainnet`, `base-mainnet`, `apechain-mainnet`, `abstract-mainnet`, `berachain-mainnet`, `hyperliquid-mainnet`, `monad-mainnet`, `megaeth-mainnet`

**Valid marketplaces** (optional): `OpenSea`, `Blur`, `ApeExchange`, `Drip Trade`, `LiquidLoot`, `Gondi`, `NFTX`, `NFTStrategy`

**Success response** (HTTP 200):

```json
{
  "requestId": "a1b2c3d4-5e6f-7890-abcd-ef1234567890",
  "accepted": true,
  "status": "triggered",
  "network": "eth-mainnet",
  "walletAddress": "0xYourChecksummedWallet...",
  "message": "Snipe attempt submitted for token(s) #1234 on 0xBC4C...f13D via OpenSea",
  "txHash": "0xabc123...",
  "discoveredPrice": "0.5",
  "discoveredMarketplace": "OpenSea",
  "validatorTip": "1000000000000000",
  "fulfillerTip": "320000000000000000"
}
```

**Rejection response** (HTTP 200 — x402 settles on 2xx, so rejections are still 200):

```json
{
  "requestId": "a1b2c3d4-5e6f-7890-abcd-ef1234567890",
  "accepted": false,
  "status": "rejected",
  "network": "eth-mainnet",
  "walletAddress": "0xYourChecksummedWallet...",
  "reason": "NO_LISTINGS_FOUND",
  "message": "No listings found under maxPrice 1.6 ETH for contract 0xBC4C..."
}
```

**IMPORTANT**: Both accepted and rejected snipes return HTTP 200. The x402 payment is for the API call (compute, marketplace lookups), not the outcome. Check the `accepted` field to determine the result.

### GET /v2/public/triggers/snipe/:requestId/status (or /v2/pass/...)

Poll for the final outcome. Uses a basic (4-part) wallet signature — no trade commitment needed.

**Basic wallet signature**: `osnipe:{walletAddress}:{nonce}:{expiry}`

**Response**: Same as v1 status endpoint.

| Status | Meaning |
|--------|---------|
| `pending` | Transaction submitted, waiting for confirmation. |
| `success` | NFT acquired. |
| `failed` | Transaction reverted. |
| `timeout` | 30 seconds elapsed without confirmation. |

## Error codes

### Payment errors (HTTP 402)

Returned when no x402 payment is included. The response body contains payment instructions for your x402 client library.

### Wallet signature errors (HTTP 401 / 400)

| Error | Cause |
|-------|-------|
| `MISSING_WALLET_SIGNATURE` | `X-WALLET-SIGNATURE` header not provided. |
| `INVALID_WALLET_SIGNATURE` | Malformed header or message format. |
| `SIGNATURE_EXPIRED` | Expiry timestamp is in the past. |
| `INVALID_EXPIRY` | Expiry is more than 5 minutes in the future. |
| `NONCE_REUSED` | Nonce already used within 5 minutes. |
| `SIGNER_MISMATCH` | Recovered signer doesn't match claimed wallet. |

### Trade commitment errors (HTTP 400)

| Error | Cause |
|-------|-------|
| `MISSING_TRADE_COMMITMENT` | Wallet signature uses basic (4-part) format instead of extended (8-part). |
| `TRADE_COMMITMENT_MISMATCH` | A signed trade parameter doesn't match the request body. Response includes `field`. |
| `WALLET_MISMATCH` | `walletAddress` in body doesn't match the authenticated wallet. |

### Pass verification errors (HTTP 403, `/v2/pass/` routes only)

| Error | Cause |
|-------|-------|
| `NO_PASS` | Wallet does not hold a Sniper Pass or Purveyor Pass. Use `/v2/public/` routes instead. |

### Validation errors (HTTP 400)

| Error | Cause |
|-------|-------|
| `INVALID_PARAMS` | A required field is missing or invalid. Response includes `field`. |
| `FORBIDDEN_FIELD` | A server-resolved field was included in the request body. |

### Business logic rejections (in 200 response body)

| Reason code | Meaning |
|-------------|---------|
| `NO_LISTINGS_FOUND` | No listings found under maxPrice across any marketplace. |
| `PRICE_EXCEEDS_MAX` | Discovered listing price exceeds maxPrice. |
| `INSUFFICIENT_BALANCE` | Wallet balance cannot cover the total cost. |
| `PRICE_EXCEEDED` | Total cost (price + gas + tips) exceeds maxPrice. |
| `ORDER_INVALID` | Marketplace order cannot be fulfilled. |
| `ALREADY_IN_PROGRESS` | A snipe for this token is already in flight. |

## Complete integration flow

```
1. Set up wallet client for x402 USDC payments on Base
2. Build request body: { network, contractAddress, tokenIds, maxPrice, walletAddress }
3. Sign extended wallet signature: osnipe:{wallet}:{nonce}:{expiry}:{network}:{contract}:{maxPrice}:{tokenIds}
4. POST /v2/public/triggers/snipe (or /v2/pass/) with x402 fetch wrapper
   - x402 library handles 402 payment negotiation automatically
   - Include X-WALLET-SIGNATURE header
5. Check response.accepted:
   - true: store requestId, txHash, discoveredPrice
   - false: display reason and message
6. If accepted, poll status:
   a. Wait 2 seconds
   b. GET /v2/.../triggers/snipe/{requestId}/status (basic wallet signature)
   c. If "pending", wait 3-5 seconds and repeat
   d. If "success" / "failed" / "timeout", done
```

## Common mistakes

1. **Using basic wallet signature for snipe triggers**: POST snipe routes require the extended 8-part signature with trade parameters. The 4-part format is only for GET/status routes.

2. **Mismatch between signature and body**: The signed `network`, `contractAddress`, `maxPrice`, and `tokenIds` must exactly match the request body. Case-insensitive for addresses, but `maxPrice` must be the exact same string.

3. **Sending `aggression` or `listingPrice`**: These are forbidden. The server defaults to on-demand aggression and discovers the listing price automatically.

4. **Expecting 400 for rejected snipes**: Both accepted and rejected snipes return HTTP 200. The x402 payment covers the API call, not the outcome. Check `response.accepted`.

5. **maxPrice too tight**: `maxPrice` must be at least **0.01 ETH above the listing price** to cover gas, validator tip, and fulfiller tip. If gas costs exceed the delta between maxPrice and the discovered listing price, the server will reject the snipe with `PRICE_EXCEEDED` — no attempt is made. For pass holder routes (5-30% fulfiller tip), 0.01-0.02 ETH headroom is usually sufficient. For public routes (80% fulfiller tip), use more headroom since the tip eats into the delta.

6. **Not using x402 client library**: Don't try to implement x402 payment manually. Use `@x402/fetch` (Node.js) which handles 402 negotiation, EIP-3009 signing, and payment header construction.

7. **String types**: `maxPrice` and all `tokenIds` must be strings. `"1.6"` is correct, `1.6` will fail.

8. **Nonce reuse**: Every request needs a fresh nonce in the wallet signature. Tracked for 5 minutes.
