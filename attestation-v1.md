# Attestation v1 Specification

## Overview

The attestation layer anchors a hash of processed image metadata to Solana. This creates verifiable proof that an image was processed by Sharpcurb at a specific time.

## Network

- **Target:** Solana devnet
- **RPC Endpoint:** `https://api.devnet.solana.com`
- **Explorer:** `https://explorer.solana.com/tx/{signature}?cluster=devnet`

## Wallet Support

- **v1:** Phantom only
- **Planned:** Solflare, additional adapters

## Attestation Payload

The following data is assembled into a structured payload:

```json
{
  "output_image_hash": "sha256 hash of normalized image data",
  "timestamp": "ISO 8601 timestamp",
  "pipeline_version": "sharpcurb-v1.0.0",
  "verified_by_ai": true,
  "geo": { "lat": 0.0, "lng": 0.0 }  // optional, only if available
}
```

### Field Definitions

| Field | Type | Description |
|-------|------|-------------|
| `output_image_hash` | string | SHA-256 hash of the processed image |
| `timestamp` | string | ISO 8601 timestamp of attestation |
| `pipeline_version` | string | Version identifier for the processing pipeline |
| `verified_by_ai` | boolean | Always `true` for AI-processed images |
| `geo` | object | Optional geographic coordinates (lat/lng) |

## Hashing Process

1. Payload is serialized to JSON with sorted keys
2. Serialized payload is hashed with SHA-256
3. Resulting hash is prefixed with `sharpcurb:` for namespacing

## On-Chain Data

The hash is written to Solana using the Memo program:

- **Program ID:** `MemoSq4gqABAXKb96qnH8TysNcWxMyWCqXgDLGmfcHr`
- **Memo content:** `sharpcurb:{payload_hash}`

No tokens are transferred. The transaction contains only the memo instruction.

## What the Attestation Proves

1. A specific hash was anchored to Solana at a specific time
2. The wallet holder authorized the transaction
3. The memo contains a deterministic identifier tied to an image

## What the Attestation Does Not Prove

1. Ownership of the image
2. Copyright or intellectual property rights
3. That the image is unaltered since attestation
4. That the image was created by the attesting party
5. Any legal claims about the image content

## Transaction Output

After successful attestation:

```typescript
{
  signature: string,        // Solana transaction signature
  payload: AttestationPayload,
  payloadHash: string,      // SHA-256 of serialized payload
  explorerUrl: string       // Link to Solana Explorer (devnet)
}
```

## Cost

- Transaction fee: ~0.000005 SOL (standard Solana devnet fee)
- No additional charges in v1

## Future Considerations (v1.5+)

- USDC payment for attestation
- Mainnet deployment
- Batch attestation for multiple images
- Geolocation verification integration
