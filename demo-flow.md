# Demo Flow

## Overview

The demo allows visitors to upload listing photos, observe simulated processing, and view enhanced results. It is designed to demonstrate the product experience without requiring backend AI processing.

## Routes

| Route | Purpose |
|-------|---------|
| `/demo` | Image upload |
| `/demo/processing` | Simulated processing animation |
| `/demo/results` | Before/after comparison + verification |

## User Flow

### 1. Upload (`/demo`)

**User actions:**
- Select 1-3 JPEG/PNG images via file picker or drag-and-drop
- View thumbnail previews of selected images
- Click "Enhance Photos" to proceed

**Technical notes:**
- Images are stored in browser memory only
- Image count is persisted to session storage for context

### 2. Processing (`/demo/processing`)

**User observes:**
- Progress bar (0-100%)
- Rotating status messages:
  - "Balancing lighting"
  - "Correcting perspective"
  - "Removing distractions"
  - "Finalizing listing-ready photos"

**Technical notes:**
- Duration is fixed at 4 seconds
- No actual image processing occurs
- Auto-redirects to results on completion

### 3. Results (`/demo/results`)

**User sees:**
- Before/after comparison sliders (3 demo images)
- Verification section with wallet connect
- "Get Early Access" CTA

**User actions:**
- Drag sliders to compare before/after
- Connect Phantom wallet (optional)
- Verify on Solana (optional)
- Click CTA to proceed to signup

## What Is Simulated

| Feature | Status |
|---------|--------|
| Image upload UI | Real |
| Processing animation | Simulated (fixed timing) |
| Before/after images | Pre-rendered demo assets |
| Wallet connection | Real (Phantom on devnet) |
| Solana attestation | Real (devnet transaction) |

## Demo Assets

Before/after images are sourced from `/src/assets/styles/`:
- `modern-before.jpg` / `modern-after.jpg`
- `warm-before.jpg` / `warm-after.jpg`
- `twilight-before.jpg` / `twilight-after.jpg`

These are pre-processed example images, not dynamically generated from user uploads.
