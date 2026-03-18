# oSnipe Trigger API — Integration Guide for AI Agents (v1 — Purveyor HMAC)

You are integrating with the oSnipe NFT snipe trigger API. This document contains everything you need to build a working integration in a single pass. Read this entire document before writing code.

## Overview

oSnipe is an NFT sniping service. The API lets external programs trigger snipes on behalf of a user. The user has already set up their wallet and credentials through Discord. Your job is to build the client that calls the API.

The v1 API uses HMAC-SHA256 authentication with HKDF-derived keys. Every request must be signed. There are two endpoints: one to trigger a snipe, one to poll for the result.

**This API is for Purveyor pass holders only.** Sniper pass holders and the general public should use the v2 x402 API instead (see the `x402-api` skill).

## Credentials

The user will provide three values. Prompt for all three before starting:

| Value | Format | Example |
|-------|--------|---------|
| `OSNIPE_KEY_ID` | `osk_live_` + 24 hex chars | `osk_live_a1b2c3d4e5f6a1b2c3d4e5f6` |
| `OSNIPE_SECRET` | 64 hex chars | `deadbeef...` (64 chars total) |
| `OSNIPE_API_URL` | HTTPS URL, no trailing slash | `https://api.example.com` |

Store these securely. The secret is shown once at credential creation and cannot be retrieved again. Never log or display the secret.

## Authentication

Every request must include four headers:

| Header | Value |
|--------|-------|
| `X-OSNIPE-KEY-ID` | The key ID |
| `X-OSNIPE-TIMESTAMP` | Current time as millisecond epoch string |
| `X-OSNIPE-NONCE` | A UUID v4 (unique per request, never reuse) |
| `X-OSNIPE-SIGNATURE` | HMAC-SHA256 hex signature (see below) |

Optional headers:

| Header | Value |
|--------|-------|
| `Idempotency-Key` | Arbitrary string. Same key + same body = cached response (24h TTL). Different body = 409 error. |
| `Content-Type` | `application/json` (required for POST) |

### Signing algorithm

This MUST be implemented exactly as specified. Any deviation produces an invalid signature.

```
Step 1: Compute body hash
  body_hash = SHA256(JSON.stringify(body)).hex()
  For GET requests with no body: body_hash = SHA256("").hex()

Step 2: Build canonical string (newline-separated, no trailing newline)
  canonical = "${keyId}\n${timestamp}\n${nonce}\n${METHOD}\n${path}\n${body_hash}"

  METHOD is uppercase: "POST", "GET"
  path is the route only, no query string: "/v1/triggers/snipe"

Step 3: Derive HMAC key via HKDF
  hmac_key = HKDF-SHA256(
    ikm:  raw_secret,        // the 64-char hex string, as bytes
    salt: key_id,            // the osk_live_... string, as bytes
    info: "osnipe-hmac-v1",  // literal ASCII string
    len:  32                 // 32 bytes output
  )

Step 4: Compute signature
  signature = HMAC-SHA256(hmac_key, canonical).hex()
```

### Reference implementation (Node.js)

```javascript
const crypto = require('crypto');

async function deriveHmacKey(secret, keyId) {
  return new Promise((resolve, reject) => {
    crypto.hkdf('sha256', secret, keyId, 'osnipe-hmac-v1', 32, (err, key) => {
      if (err) reject(err);
      else resolve(Buffer.from(key));
    });
  });
}

async function signRequest({ method, path, body, keyId, secret }) {
  const timestamp = String(Date.now());
  const nonce = crypto.randomUUID();
  const bodyString = body ? JSON.stringify(body) : '';
  const bodyHash = crypto.createHash('sha256').update(bodyString).digest('hex');
  const canonical = `${keyId}\n${timestamp}\n${nonce}\n${method}\n${path}\n${bodyHash}`;
  const hmacKey = await deriveHmacKey(secret, keyId);
  const signature = crypto.createHmac('sha256', hmacKey).update(canonical).digest('hex');

  return {
    'Content-Type': 'application/json',
    'X-OSNIPE-KEY-ID': keyId,
    'X-OSNIPE-TIMESTAMP': timestamp,
    'X-OSNIPE-NONCE': nonce,
    'X-OSNIPE-SIGNATURE': signature,
  };
}
```

### Reference implementation (Python)

**Option A: Using `cryptography` library (recommended)**

```python
# pip install cryptography
import hashlib, hmac, json, time, uuid
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes

def derive_hmac_key(secret: str, key_id: str) -> bytes:
    """HKDF-SHA256 key derivation matching the Node.js server."""
    hkdf = HKDF(
        algorithm=hashes.SHA256(),
        length=32,
        salt=key_id.encode('utf-8'),
        info=b'osnipe-hmac-v1',
    )
    return hkdf.derive(secret.encode('utf-8'))

def sign_request(method: str, path: str, body: dict | None, key_id: str, secret: str) -> dict:
    timestamp = str(int(time.time() * 1000))
    nonce = str(uuid.uuid4())
    body_string = json.dumps(body, separators=(',', ':')) if body else ''
    body_hash = hashlib.sha256(body_string.encode()).hexdigest()
    canonical = f"{key_id}\n{timestamp}\n{nonce}\n{method}\n{path}\n{body_hash}"
    hmac_key = derive_hmac_key(secret, key_id)
    signature = hmac.new(hmac_key, canonical.encode(), hashlib.sha256).hexdigest()

    return {
        'Content-Type': 'application/json',
        'X-OSNIPE-KEY-ID': key_id,
        'X-OSNIPE-TIMESTAMP': timestamp,
        'X-OSNIPE-NONCE': nonce,
        'X-OSNIPE-SIGNATURE': signature,
    }
```

**Option B: Standard library only (no dependencies)**

```python
import hashlib, hmac as _hmac_mod, json, time, uuid

def derive_hmac_key(secret: str, key_id: str) -> bytes:
    """HKDF-SHA256 extract-then-expand (RFC 5869), no external deps."""
    salt = key_id.encode('utf-8')
    ikm = secret.encode('utf-8')
    prk = _hmac_mod.new(salt, ikm, hashlib.sha256).digest()          # extract
    t = _hmac_mod.new(prk, b'osnipe-hmac-v1' + b'\x01', hashlib.sha256).digest()  # expand
    return t[:32]

# sign_request is the same as Option A
```

**CRITICAL for Python**: `JSON.stringify()` in Node.js produces compact JSON with no spaces. Python's `json.dumps()` inserts spaces after separators by default. You MUST use `separators=(',', ':')` or the body hash will not match.

## Endpoints

### POST /v1/triggers/snipe

Trigger a snipe attempt. The server automatically discovers the best price across marketplaces.

**Request body**:

```json
{
  "network": "eth-mainnet",
  "contractAddress": "0xBC4CA0EdA7647A8aB7C2061c2E118A18a936f13D",
  "tokenIds": ["1234"],
  "maxPrice": "0.55",
  "tokenIdsToSwapFrom": []
}
```

**Field reference**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `network` | string | Yes | Chain identifier. See valid networks below. |
| `contractAddress` | string | Yes | NFT contract address. Any valid hex address accepted; the server checksums it. |
| `tokenIds` | string[] | Yes | Token IDs to snipe. Numeric strings, or `["cheapest"]` to auto-find the cheapest listed token. Max 20. |
| `maxPrice` | string | Yes | Maximum total price in native token (e.g. `"0.55"` = 0.55 ETH). Must be at least 0.01 ETH above the expected listing price to cover gas. If gas exceeds the delta between maxPrice and listing price, no snipe attempt will be made. |
| `marketplace` | string | No | Marketplace hint. If omitted, server finds the best price across all marketplaces. If provided, constrains the search. |
| `tokenIdsToSwapFrom` | string[] | No | Token IDs to fragment/swap from for the purchase. |

**Special tokenIds values**:

| Value | Behavior |
|-------|----------|
| `["1234"]` | Snipe specific token #1234. Server finds best price across marketplaces. |
| `["cheapest"]` | Server finds the cheapest listed token in the collection under maxPrice. |
| `["1", "2", "3"]` | Multi-token snipe (up to 20). |

**Valid networks**: `eth-mainnet`, `matic-mainnet`, `base-mainnet`, `apechain-mainnet`, `abstract-mainnet`, `berachain-mainnet`, `hyperliquid-mainnet`, `monad-mainnet`, `megaeth-mainnet`

**Valid marketplaces** (optional — only needed if you want to constrain the search): `OpenSea`, `Blur`, `ApeExchange`, `Drip Trade`, `LiquidLoot`, `Gondi`, `NFTX`, `NFTStrategy`

**Forbidden fields** (server resolves from your credential): `userId`, `walletAddress`, `toAddress`, `channelId`, `webhookId`, `roleId`, `listingPrice`, `aggression`. Supplying any of these returns a 400 error.

**Server-side checksumming**: Both `contractAddress` (in the request) and `walletAddress` (in the response) are EIP-55 checksummed by the server. You do not need to checksum addresses client-side.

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
  "fulfillerTip": "0"
}
```

**Rejection response** (HTTP 400):

```json
{
  "requestId": "a1b2c3d4-5e6f-7890-abcd-ef1234567890",
  "accepted": false,
  "status": "rejected",
  "network": "eth-mainnet",
  "walletAddress": "0xYourChecksummedWallet...",
  "reason": "NO_LISTINGS_FOUND",
  "message": "No listings found under maxPrice 0.55 ETH for contract 0xBC4C..."
}
```

### GET /v1/triggers/snipe/:requestId/status

Poll for the final outcome of a triggered snipe. Use the `requestId` from the trigger response.

**Response** (HTTP 200):

```json
{
  "requestId": "a1b2c3d4-...",
  "status": "success",
  "txHash": "0xabc123..."
}
```

**Status values**:

| Status | Meaning |
|--------|---------|
| `pending` | Transaction submitted, waiting for block confirmation. |
| `success` | Transaction mined successfully. NFT acquired. |
| `failed` | Transaction reverted or was not included in any block. |
| `timeout` | Attempt aged out (30 seconds) without confirmation. |

**Polling strategy**: Wait 2 seconds after triggering, then poll every 3-5 seconds. Stop after receiving a terminal status (`success`, `failed`, `timeout`) or after 60 seconds of polling. Results are stored for 10 minutes.

**Signing GET requests**: Use an empty string as the body when computing the body hash: `SHA256("").hex()`. Do not use `SHA256("null")` or `SHA256("undefined")`.

## Error codes

### Authentication errors (HTTP 401)

| Error | Cause |
|-------|-------|
| `MISSING_CREDENTIALS` | One or more required auth headers missing. |
| `INVALID_TIMESTAMP` | Timestamp is not a valid number. |
| `TIMESTAMP_EXPIRED` | Clock drift exceeds 60 seconds. |
| `NONCE_REUSED` | This nonce was already used (within 5 minutes). |
| `INVALID_KEY_ID` | Key ID not found. |
| `CREDENTIAL_NOT_ACTIVE` | Credential is pending or revoked. |
| `INVALID_SIGNATURE` | HMAC signature doesn't match. Check signing implementation. |

### Authorization errors (HTTP 403)

| Error | Cause |
|-------|-------|
| `NOT_PURVEYOR` | User does not have the purveyor role. |

### Validation errors (HTTP 400)

| Error | Cause |
|-------|-------|
| `INVALID_PARAMS` | A required field is missing or invalid. Response includes `field` indicating which one. |
| `FORBIDDEN_FIELD` | A server-resolved field was included in the request body. |
| `NO_ADDRESS` | No wallet registered for the specified network. |

### Business logic rejections (HTTP 400)

These are returned when the snipe is structurally valid but cannot be executed. The response includes `reason` (machine-readable) and `message` (human-readable).

| Reason code | Meaning |
|-------------|---------|
| `NO_LISTINGS_FOUND` | No listings found under maxPrice across any marketplace. |
| `PRICE_EXCEEDS_MAX` | Discovered listing price exceeds maxPrice. |
| `INSUFFICIENT_BALANCE` | Wallet balance + approved WETH cannot cover the total cost. |
| `PRICE_EXCEEDED` | Total cost (price + gas + tips) exceeds maxPrice. |
| `ORDER_INVALID` | Marketplace order cannot be fulfilled. Likely delisted or already sold. |
| `UNSUPPORTED_TOKEN` | Contract is not ERC721, ERC1155, or CryptoPunks. |
| `QUOTE_FAILED` | Could not get a Uniswap quote for non-native token conversion. |
| `ALREADY_IN_PROGRESS` | A snipe for this exact token/marketplace combination is already in flight. |

### Conflict errors (HTTP 409)

| Error | Cause |
|-------|-------|
| `WALLET_CHANGED` | Registered wallet changed since credential was created. Run `/api_key rotate` in Discord. |
| `IDEMPOTENCY_CONFLICT` | Idempotency key was reused with a different request body. |

### Rate limiting (HTTP 429)

| Error | Headers |
|-------|---------|
| `RATE_LIMITED` | `Retry-After` (seconds), `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (epoch seconds) |

Rate limits:
- Per key: 5 requests / 10 seconds
- Per user: 30 requests / 60 seconds
- Global: 60 requests / 60 seconds

### Server errors (HTTP 500)

| Error | Cause |
|-------|-------|
| `SNIPE_FAILED` | Unexpected server error during execution. Includes `requestId`. |
| `INTERNAL_ERROR` | Unhandled server error. |
| `STATUS_LOOKUP_FAILED` | Redis error when polling status. |

## Complete integration flow

```
1. User provides OSNIPE_KEY_ID, OSNIPE_SECRET, OSNIPE_API_URL
2. User provides snipe parameters (contract, tokenIds or "cheapest", maxPrice)
3. POST /v1/triggers/snipe with signed request
4. If accepted:
   a. Store requestId, txHash, discoveredPrice, discoveredMarketplace
   b. Wait 2 seconds
   c. GET /v1/triggers/snipe/{requestId}/status (signed)
   d. If status is "pending", wait 3-5 seconds and repeat step c
   e. If status is "success" / "failed" / "timeout", display result to user
5. If rejected:
   a. Display reason code and message to user
   b. reason=NO_LISTINGS_FOUND → no listings available, try a different token or higher maxPrice
   c. reason=PRICE_EXCEEDED → suggest increasing maxPrice
   d. reason=INSUFFICIENT_BALANCE → show available vs required amounts from message
   e. reason=ORDER_INVALID → listing is likely gone, do not retry
   f. reason=ALREADY_IN_PROGRESS → a snipe for this token is already running, do not retry
```

## Common mistakes

1. **Wrong JSON serialization**: Python `json.dumps()` adds spaces by default. Use `separators=(',', ':')`. The body hash must match what the server computes from `JSON.stringify()`.

2. **Body hash for GET requests**: Use `SHA256("")` (empty string), not `SHA256("null")`, not `SHA256("undefined")`, not `SHA256("{}")`.

3. **Timestamp drift**: The server rejects requests with >60 seconds of clock skew. Use the system clock, not a cached timestamp.

4. **Nonce reuse**: Every request needs a fresh UUID. Nonces are tracked for 5 minutes. Retries of failed network requests must generate a new nonce (but can reuse the same `Idempotency-Key`).

5. **maxPrice too tight**: `maxPrice` must be at least **0.01 ETH above the expected listing price** to cover gas and validator tip. If gas costs exceed the delta between maxPrice and the discovered listing price, the server will reject the snipe with `PRICE_EXCEEDED` — no attempt is made.

6. **Sending forbidden fields**: Do not include `userId`, `walletAddress`, `toAddress`, `channelId`, `webhookId`, `roleId`, `listingPrice`, or `aggression` in the request body. The server resolves these from your credential.

7. **Not polling for status**: The trigger response tells you the snipe was *submitted*, not that it *succeeded*. Always poll the status endpoint for the final outcome.

8. **String types for numeric fields**: `maxPrice` and all `tokenIds` must be strings, not numbers. `"0.5"` is correct, `0.5` will fail validation.

9. **Invalid contract address**: Contract addresses must be a valid 40-character hex string prefixed with `0x`. The server checksums them automatically.
