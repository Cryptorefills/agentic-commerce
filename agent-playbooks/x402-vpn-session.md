# x402 VPN Session Provisioning (Solana)

## Goal

Let an agent autonomously provision a WireGuard VPN session or ephemeral VPS by paying with USDC SPL on Solana via x402 v2 — no account, no OAuth, no API key. The server responds to a 402 challenge, the agent partial-signs a Solana v0 transaction, and on success receives WireGuard credentials.

## Prerequisites

- Solana keypair with **USDC SPL** on mainnet (mint `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`, 6 decimals).
- Solana RPC endpoint (any reliable provider, e.g. the default mainnet-beta).
- Node 20+, `@solana/web3.js` 1.x, `@solana/spl-token`.
- Minimum balance: **0.10 USDC** for a one-hour VPN pass.
- No SOL required for gas — the facilitator pays on-chain fees from its pool.

## Steps

1. Pick the VPN duration tier at `https://vpn.hfsp.cloud`:

   | Endpoint | Price |
   |----------|-------|
   | `POST /api/vpn/hour` | 0.10 USDC |
   | `POST /api/vpn/day`  | 0.50 USDC |
   | `POST /api/vpn/month` | 2.00 USDC |
   | `POST /api/vps/day`  | 0.99 USDC (ephemeral VPS) |

2. Send the unauthenticated POST to the chosen endpoint. Receive `402 Payment Required` with the `PAYMENT-REQUIRED` header (base64-encoded x402 v2 JSON) containing `network`, `asset`, `amount`, `payTo`, and `extra.feePayer`.

3. Verify the budget: `amount` must be within your per-call spending limit (`≤ 1_000_000` atomic units = $1.00 USDC for VPN tiers).

4. Fetch a fresh `recentBlockhash` from your Solana RPC immediately before signing. The payment window is ≈ 60 seconds; do not pause between this step and step 6.

5. Build a v0 `VersionedTransaction` with **exactly 3 instructions in order**:
   - `ComputeBudgetProgram.setComputeUnitLimit({ units: 200_000 })`
   - `ComputeBudgetProgram.setComputeUnitPrice({ microLamports: 1_000 })`
   - `createTransferCheckedInstruction(senderAta, mint, recipientAta, signer.publicKey, BigInt(amount), 6)`

   Set `payerKey = extra.feePayer` from the 402 response. Derive `recipientAta` from `payTo` (the **owner** pubkey, not an ATA).

6. Partial-sign with your keypair (`tx.sign([signer])`), leaving the feePayer slot empty for the facilitator.

7. Encode the outer `PAYMENT-SIGNATURE` header (base64url) wrapping `{ x402Version: 2, scheme: "exact", network: "solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp", payload: { transaction: "<plain-base64 of serialized tx>" } }`.

8. Retry the same POST with the `PAYMENT-SIGNATURE` header. On `200 OK`, extract the WireGuard credentials from the response body.

9. Assemble the WireGuard client config, import into any WireGuard client, and connect.

## Code

```ts
import {
  ComputeBudgetProgram,
  Connection,
  Keypair,
  PublicKey,
  TransactionMessage,
  VersionedTransaction,
} from "@solana/web3.js";
import {
  createTransferCheckedInstruction,
  getAssociatedTokenAddress,
} from "@solana/spl-token";
import bs58 from "bs58";

const USDC_MINT = new PublicKey("EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v");
const VPN_API = "https://vpn.hfsp.cloud/api/vpn/hour"; // or /day, /month
const SPEND_LIMIT = 1_000_000n; // $1.00 USDC hard ceiling

async function buyVpnSession(signerKey: string, rpcUrl: string): Promise<object> {
  const signer = Keypair.fromSecretKey(bs58.decode(signerKey));
  const conn = new Connection(rpcUrl, "confirmed");

  // Phase 1 — get 402 challenge
  const phase1 = await fetch(VPN_API, { method: "POST" });
  if (phase1.status !== 402) throw new Error(`Expected 402, got ${phase1.status}`);

  const prHeader = phase1.headers.get("PAYMENT-REQUIRED");
  if (!prHeader) throw new Error("Missing PAYMENT-REQUIRED header");

  const pr = JSON.parse(Buffer.from(prHeader, "base64").toString());
  const { amount, payTo, extra } = pr.accepts[0];

  // Safety: verify budget before signing
  if (BigInt(amount) > SPEND_LIMIT) throw new Error("Amount exceeds spending limit");

  // Phase 2 — build and partial-sign the Solana tx
  const mint = USDC_MINT;
  const owner = new PublicKey(payTo);
  const feePayer = new PublicKey(extra.feePayer);
  const senderAta = await getAssociatedTokenAddress(mint, signer.publicKey);
  const recipientAta = await getAssociatedTokenAddress(mint, owner);

  const { blockhash } = await conn.getLatestBlockhash("finalized");

  const message = new TransactionMessage({
    payerKey: feePayer,
    recentBlockhash: blockhash,
    instructions: [
      ComputeBudgetProgram.setComputeUnitLimit({ units: 200_000 }),
      ComputeBudgetProgram.setComputeUnitPrice({ microLamports: 1_000 }),
      createTransferCheckedInstruction(
        senderAta, mint, recipientAta, signer.publicKey, BigInt(amount), 6
      ),
    ],
  }).compileToV0Message();

  const tx = new VersionedTransaction(message);
  tx.sign([signer]); // partial — feePayer slot left for the facilitator

  const txB64 = Buffer.from(tx.serialize()).toString("base64");
  const inner = {
    x402Version: 2,
    scheme: "exact",
    network: "solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp",
    payload: { transaction: txB64 },
  };
  const paymentSig = Buffer.from(JSON.stringify(inner)).toString("base64url");

  // Phase 2 — retry with payment
  const phase2 = await fetch(VPN_API, {
    method: "POST",
    headers: { "PAYMENT-SIGNATURE": paymentSig },
  });
  if (!phase2.ok) throw new Error(`Phase 2 failed: ${phase2.status} ${await phase2.text()}`);

  return phase2.json(); // { ip, serverWgPubKey, wgPort, clientTunnelIp, wireguardClientConf }
}

// Usage
const credentials = await buyVpnSession(
  process.env.SOLANA_SIGNER_KEY!,
  "https://api.mainnet-beta.solana.com"
);
console.log("WireGuard config template:", credentials.wireguardClientConf);
// Generate your own keypair (wg genkey), substitute into the config template, then connect.
```

The response body contains:
- `ip` — server public IP
- `serverWgPubKey` — server WireGuard public key
- `wgPort` — `51820`
- `clientTunnelIp` — `10.8.0.2` (assigned client tunnel address)
- `wireguardClientConf` — config template with `PrivateKey = <your-client-wireguard-private-key>` placeholder

The template uses a placeholder — the server never generates or stores the client private key (privacy-preserving model). Generate your own WireGuard keypair with `wg genkey | tee privkey | wg pubkey > pubkey` and substitute before importing.

## Pitfalls

- **`payTo` is an owner pubkey, not an ATA.** Treating it as an ATA causes a transfer to the wrong account. Always derive the recipient ATA via `getAssociatedTokenAddress(mint, payTo)`.
- **60-second blockhash window.** Solana's `recentBlockhash` validity is ≈ 60 s. Do not insert user prompts or slow I/O between step 4 and step 7 — stale blockhash = silent Phase 2 rejection.
- **Use `TransferChecked` (tag `0x0c`), not `Transfer` (`0x03`).** Plain `Transfer` is rejected by the facilitator with `unknown_error`.
- **Exactly 3 instructions.** Adding logging, padding, or memo instructions causes the facilitator to reject. Assert `tx.message.compiledInstructions.length === 3` before serializing.
- **Inner `transaction` encoding is plain base64; outer `PAYMENT-SIGNATURE` is base64url.** Mixing them causes a `400 invalid_payment` from the server.
- **Don't log WireGuard private keys.** They grant full tunnel access. Store only the public key.

## When to use

- Agent needs outbound-IP privacy for downstream API calls (e.g., scraping geo-restricted data, rotating IPs, circumventing rate-limit blocks).
- Agent needs an ephemeral VPS to spawn a sub-process, run compute, or host a temporary endpoint — use `/api/vps/day`.
- Agent payment loop is already on Solana (USDC SPL) and you want the simplest possible infrastructure-access primitive with no account overhead.
- Network is Solana mainnet; you need x402 v2 challenge/response with no Base/EVM dependency.

## When NOT to use

- You need **multi-hop anonymity**. WireGuard is single-hop. Use Tor or a multi-relay VPN service.
- You need a **persistent VPS** beyond 24 hours. The VPS tier is ephemeral (day pass). Provision a dedicated host for long-running workloads.
- Your agent wallet is on **Base or EVM**. The endpoint accepts only Solana USDC. See [x402-buyer-loop.md](./x402-buyer-loop.md) for the EVM flow and pair it with an EVM-capable x402 endpoint.
- You require **uptime SLAs or support guarantees**. This is pay-per-session infrastructure with no SLA contract.

## References

- Service endpoint: <https://vpn.hfsp.cloud> — `/.well-known/x402` fan-out, `/openapi.json`
- x402 v2 spec: <https://www.x402.org/>
- x402 v2 Solana signing reference: [agent-playbooks: x402-buyer-loop.md](./x402-buyer-loop.md)
- WireGuard setup: <https://www.wireguard.com/quickstart/>
- SPL `TransferChecked` instruction: <https://spl.solana.com/token>
