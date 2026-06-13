# MachinePay Grid

> Machine-to-machine USDC nanopayment demo on the Arc network, with a real x402-gated paid endpoint settled through Circle Gateway.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Language: TypeScript](https://img.shields.io/badge/Language-TypeScript-3178c6.svg)

## Overview

MachinePay Grid demonstrates an autonomous machine-commerce loop: a seller node sells metered electricity windows and a buyer settles for them automatically using USDC nanopayments on Arc Testnet. Payment access is gated with the x402 protocol — a paid resource responds with `402 Payment Required` until a valid payment authorization is presented, then settles the charge over Circle Gateway.

The repository contains two layers: a static browser dashboard that animates the machine-commerce loop, and a real seller/buyer code path that performs x402 negotiation and Circle Gateway settlement against Arc Testnet.

## Features

- x402-gated paid endpoint (`/power`) that returns `402 Payment Required` with a base64 `PAYMENT-REQUIRED` header for Arc Testnet.
- Express seller API exposing the paid resource plus free `/health`, `/telemetry`, `/api/arc-health`, and `/api/x402-proof` routes.
- Buyer client that performs an x402 dry check and, with `--pay`, signs an authorization and settles via Circle Gateway, writing a receipt to `artifacts/latest-payment.json`.
- Arc Testnet health check that reads chain id, latest block, USDC token metadata, and Gateway wallet code via viem.
- Browser dashboard (`index.html` / `app.js` / `styles.css`) that simulates the buyer/seller loop and can refresh the live x402 proof.

## Tech stack

- TypeScript on Node.js (ESM), executed with `tsx`.
- Express 5 for the seller HTTP API.
- viem for Arc Testnet RPC access (`arcTestnet` chain).
- `@circle-fin/x402-batching` for the x402 server middleware and Gateway client, alongside `@x402/core` and `@x402/evm`.
- Static HTML/CSS/JS dashboard served by Python's `http.server` for local preview.

## Architecture

- `src/config.ts` — Arc Testnet constants (chain id, RPC, USDC and Gateway wallet addresses, facilitator URL) and env validation for `SELLER_ADDRESS` / `PRIVATE_KEY`.
- `src/seller.ts` — Express server; `createGatewayMiddleware` gates `/power` and emits the x402 payment requirement.
- `src/buyer.ts` — `GatewayClient`-based buyer that checks support, optionally deposits, and pays the protected resource.
- `src/arc-health.ts` — standalone Arc Testnet connectivity and token check.
- `index.html`, `app.js`, `styles.css` — the browser dashboard.
- `scripts/check.mjs` — repository integrity check used by `npm run check`.

## Getting started

### Prerequisites

- Node.js 18+ (ESM, `--env-file-if-exists` support).
- Python 3 (for the static dashboard server via `npm run dev`).
- An Arc Testnet wallet funded with USDC from the Circle faucet for the real payment path.

### Installation

```bash
npm install
```

### Configuration

Copy `.env.example` to `.env` and fill in your own values. Never commit `.env`.

| Variable | Purpose |
| --- | --- |
| `SELLER_ADDRESS` | Seller wallet that receives nanopayments (required by the server). |
| `PRIVATE_KEY` | Buyer EOA private key used to sign Gateway transactions and x402 authorizations (required by the buyer). |
| `RESOURCE_PRICE_USD` | Optional price for the paid resource (default `0.0001`). |
| `BUYER_RESOURCE_URL` | Optional paid resource URL the buyer targets (default `http://localhost:3337/power`). |
| `DEPOSIT_USDC` | Optional USDC amount to deposit into Gateway before paying (default `0`). |
| `PORT` | Optional seller API port (default `3337`). |
| `ARC_RPC_URL` | Optional Arc Testnet RPC override. |
| `GATEWAY_FACILITATOR_URL` | Optional Circle Gateway facilitator URL override. |

### Running

Run the static browser dashboard:

```bash
npm run dev
```

Then open `http://127.0.0.1:4173/`.

Verify Arc Testnet connectivity:

```bash
npm run arc:check
```

Start the paid seller API (requires `SELLER_ADDRESS` in `.env`):

```bash
npm run server
```

## Usage

With the seller running, the paid route returns `402 Payment Required` until payment is presented:

```bash
curl -i http://localhost:3337/power
```

Run the buyer as a dry x402 support check:

```bash
npm run buyer
```

Execute a real Circle Gateway nanopayment (requires a funded `PRIVATE_KEY`):

```bash
npm run pay:real
```

`pay:real` signs an x402 payment authorization, settles it through Circle Gateway, and writes the latest receipt to `artifacts/latest-payment.json`.

![MachinePay Grid x402 proof](docs/assets/machinepay-grid-real-x402.png)

## Testing

There is no unit test suite. Run the repository integrity and type checks:

```bash
npm run check
```

This runs `node --check app.js`, `tsc --noEmit`, and `scripts/check.mjs` (which verifies required files, scripts, and source snippets are present).

## Status

Working demo / testnet preview. The seller API, buyer client, and Arc health check are real and run against Arc Testnet using Circle Gateway. The browser dashboard is a simulated visualization of the commerce loop (it animates a sample buyer/seller ledger and can refresh the live x402 proof from the seller API), not a production wallet. The real payment path requires an Arc Testnet wallet funded with USDC.

Reference links:

- Live demo: https://gnanam1990.github.io/machinepay-grid/
- Demo video: https://gnanam1990.github.io/machinepay-grid/docs/assets/video/machinepay-grid-demo.mp4
- [Proposal](docs/proposal.md)
- [Arc/Circle testnet guide](docs/real-testnet.md)

## License

MIT (declared in `package.json`). No `LICENSE` file is present in the repository.
