# oSnipe API Skills

Claude Code skills for integrating with the [oSnipe](https://osnipe.app) NFT sniping API.

## Skills

### `osnipe/api` — v1 HMAC API

For Purveyor pass holders. Uses HMAC-SHA256 authentication with HKDF-derived keys.

### `osnipe/x402-api` — v2 x402 Payment API

For anyone. Pay-per-request in USDC on Base via the x402 payment protocol. No accounts or API keys needed.

## Usage

Add this repository to your Claude Code project's `.claude/settings.json`:

```json
{
  "skills": ["https://github.com/QuitCrypto/osnipe-skills"]
}
```

Or reference the skills directly in your prompt:

```
Use the osnipe/x402-api skill to integrate with oSnipe.
```
