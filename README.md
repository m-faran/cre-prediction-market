# 🔮 AI-Powered Prediction Market via Chainlink CRE

An end-to-end decentralized prediction market where users can create markets and an AI automatically resolves the outcomes using verifiable real-world data. Built with Solidity, TypeScript, Google Gemini, and the Chainlink Runtime Environment (CRE).

## Overview

This project bridges the gap between on-chain prediction markets and off-chain factual verification. Instead of relying on centralized oracles or manual multi-sig resolution, this system uses a Chainlink CRE workflow to securely query the Gemini API. The AI evaluates the market question, determines the outcome (YES/NO) with a confidence score, and the CRE Decentralized Oracle Network (DON) mathematically verifies the result before executing the state change on-chain.

## Features

* **Decentralized Execution:** Built on the Chainlink Runtime Environment for Byzantine Fault Tolerant consensus.
* **AI Market Settlement:** Uses Google Gemini API with JSON-mode generation to programmatically determine factual outcomes.
* **Event-Driven & HTTP Triggers:** Supports both REST-like HTTP triggers for market creation and asynchronous EVM log triggers for market settlement.

---

## Architecture Flow

The system operates in two distinct phases:

### Phase 1: Market Creation (HTTP Trigger)

1. An external client (frontend/backend) sends an HTTP POST request containing the market `question`.
2. The CRE `onHttpTrigger` workflow wakes up, decodes the JSON payload, and ABI-encodes the question.
3. The DON reaches consensus and submits the transaction to the EVM contract to open the market.

### Phase 2: Market Settlement (Event Trigger)

1. A user calls `requestSettlement(marketId)` on the `PredictionMarket.sol` contract, emitting a `SettlementRequested` event.
2. The CRE workflow detects the event log and extracts the market question.
3. The workflow builds a strict JSON payload and sends it to the Gemini API (`generateContent`).
4. Gemini returns a structured JSON response (`{"result": "YES", "confidence": 9500}`).
5. The CRE workflow parses the JSON, maps the string result to the Solidity `Prediction` enum, and ABI-encodes the payload.
6. The Chainlink Forwarder contract receives the payload, verifies the workflow metadata (Author/Workflow ID), and calls `onReport` to officially settle the market.

---

## Project Structure

```text
├── contracts/
│   ├── PredictionMarket.sol  # Main market logic and state
│   └── ReceiverTemplate.sol  # Security checks and Chainlink Forwarder routing
├── workflow/
│   ├── index.ts              # Main CRE entry points (onHttpTrigger, onLogTrigger)
│   ├── gemini.ts             # API request builder and JSON parsing logic
│   └── workflow.yaml         # CRE configuration, network selection, and secrets routing
└── README.md

```

## Prerequisites

* **CRE CLI:** Installed and authenticated (`cre login`).
* **Bun / Node.js:** For building the TypeScript workflow.
* **Google Gemini API Key:** With an active billing account linked in Google Cloud Studio.
* **Funded EVM Wallet:** Testnet ETH to deploy the smart contracts.

## Workflow Configuration & Secrets

Before deploying the workflow, ensure you have securely stored your Gemini API key in the CRE secrets manager:

```bash
cre secrets set GEMINI_API_KEY "your_api_key_here"

```

Update your `workflow.yaml` to include the deployed address of your `PredictionMarket` contract and the targeted EVM chain selector (e.g., Ethereum Sepolia).

---