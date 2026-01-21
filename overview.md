# Sharpcurb Overview

## What It Is

Sharpcurb is an AI-powered photo standardization tool for real estate listings. It processes listing photos to correct common issues (lighting, perspective, distractions) and optionally anchors the output to Solana for verifiable provenance.

## Core Components

### 1. Photo Standardization
- AI-driven image enhancement pipeline
- Processes JPEG/PNG images
- Outputs MLS-ready listing photos

### 2. Solana Attestation (v1)
- Optional blockchain verification layer
- Anchors image hash + metadata to Solana devnet
- Provides verifiable timestamp of processing

## Scope

**What Sharpcurb does:**
- Standardize listing photos for real estate use
- Provide deterministic, repeatable image processing
- Optionally attest that an image was processed at a specific time

**What Sharpcurb does not do:**
- Claim ownership of images
- Make legal assertions about image authenticity
- Provide a decentralized network or protocol
- Create NFTs or tokens
- Operate a marketplace

## Non-Goals

The following are explicitly out of scope:
- Tokenomics or cryptocurrency features
- DePIN node network
- Ownership claims or legal provenance
- USDC payments (planned for v1.5)
- Multi-wallet support beyond Phantom (planned for v1.1)

## Technical Stack

- Frontend: React, TypeScript, Vite, Tailwind CSS
- Wallet: Solana Wallet Adapter (Phantom)
- Blockchain: Solana devnet (attestation only)
