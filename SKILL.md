---
name: omnesight-ts
description: Integrate and verify the Omnesight TypeScript/JavaScript SDK (`@omnesight/sdk`) in Node.js 18+, Bun, Deno, or Cloudflare Workers for Sandalfon ODE discovery, Hackmalim continuous control, SCADA/IoT telemetry ingestion, cross-ledger reconciliation, and Supervised Action Protocol (SAP) checks. Use when writing TS/JS code or offline sandbox tests (`sandbox: true`).
---

# Omnesight TypeScript SDK (`@omnesight/sdk`) Integration Guide

Use this skill whenever integrating `@omnesight/sdk` into a TypeScript or JavaScript repository.

## 1. Installation & Runtime Support

```bash
npm install @omnesight/sdk
# or: pnpm add @omnesight/sdk / yarn add @omnesight/sdk / bun add @omnesight/sdk
```

- Zero runtime dependencies (uses standard Web `fetch` + `AbortController`).
- Supports Node.js 18+, Bun, Deno, Cloudflare Workers, and both ESM (`import { Omnesight }`) and CommonJS (`require("@omnesight/sdk")`).
- Environment variables automatically read in Node/server runtimes when omitted from `new Omnesight()`:
  - `OMNESIGHT_API_KEY`
  - `OMNESIGHT_BASE_URL` (default: `https://mlops-api.omnesight.com`)
  - `OMNESIGHT_SANDBOX`

## 2. Offline Deterministic Sandbox First (`sandbox: true`)

```typescript
import { Omnesight } from "@omnesight/sdk";

const client = new Omnesight({ sandbox: true });

// 1. Sandalfon v1.0 (SINDy + FFT precursors + Popperian falsification)
const discovery = await client.sandalfon.discover({
  preset: "thermal_runaway",
  hypothesis_text: "Detect harmonic cable thermal runaway precursors",
});

// 2. Hackmalim v1.0 (3-layer Liquid ODE + PI-GNN + Causal SAT Verifier)
const control = await client.hackmalim.infer({
  shock_amplitude: 1.45,
  leak_node: 2,
});

// 3. Cross-ledger ERP reconciliation (note camelCase `erpSystem` in TS SDK)
const discrepancies = await client.reconciliation.scanDiscrepancies({
  erpSystem: "AMPLITUDE",
});
```

## 3. Production Gateway & Sovereign VPC

```typescript
import {
  Omnesight,
  AuthenticationError,
  PolicyViolationError,
  RateLimitError,
} from "@omnesight/sdk";

const client = new Omnesight({
  apiKey: process.env.OMNESIGHT_API_KEY,
  baseUrl: process.env.OMNESIGHT_BASE_URL ?? "https://mlops-api.omnesight.com",
});

try {
  await client.telemetry.ingest("power_substation_01", [
    {
      device_id: "sensor_alpha_09",
      metric: "core_temp_celsius",
      value: 78.4,
      metadata: { rack_id: "R-12" },
    },
  ]);

  const action = await client.actions.getStatus("ACT-2026-9901");
  console.log("SHA-256 Audit Hash:", action.sha256_audit_hash);
} catch (err) {
  if (err instanceof PolicyViolationError) {
    // HTTP 422: Schema drift or SAP guardrail rejection — do NOT blind-retry
  } else if (err instanceof AuthenticationError) {
    // HTTP 401/403: Check OMNESIGHT_API_KEY
  } else if (err instanceof RateLimitError) {
    // HTTP 429: Back off before retrying
  }
  throw err;
}
```

## 4. Common Pitfalls

- **Parameter casing:** `scanDiscrepancies` accepts camelCase `{ erpSystem }`, while snake_case fields like `shock_amplitude`, `leak_node`, `device_id`, and `sha256_audit_hash` are used on scientific/telemetry payloads — check `src/types/index.ts` if TypeScript flags a field.
- **Browser safety:** Never embed production `OMNESIGHT_API_KEY` values in client-side bundles; call live production endpoints only from backend workers or server routes.
- **422 Handling:** Treat `PolicyViolationError` (HTTP `422`) as a hard governance/schema stop requiring payload correction or supervisor escalation.
