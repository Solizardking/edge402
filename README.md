# Edge402

Public research data for Solana EdgeNet and experimental x402 previews.

| Record | What it shows | What it does not show |
| --- | --- | --- |
| [Bunkr native transfer](https://explorer.solana.com/tx/30407e3bbebbdb28bffca75dd2f18b81b6d7222f14edc4463e3c61fc0957498d?cluster=custom&customUrl=https%3A%2F%2Fedgenet.solana.com) | Historical finalized ML-DSA-44 v2 transfer: 3,906 bytes, 0.001 test SOL, slot 405,941. | No x402 payment or facilitator settlement. |
| Kit v2 size boundary | Offline unsigned SDK check: 8,191 and 8,192 bytes accepted; 8,193 rejected. | No 8 KiB on-chain acceptance or execution claim. |

The [JSON dataset](data/edgenet-research.v1.json) keeps chain receipts and offline experiments in separate arrays. EdgeNet is experimental and can reset; a receipt's commitment is recorded at observation, not guaranteed to remain retrievable. The receipt ID is a hex v2 message hash, not a legacy base58 signature. To check a receipt again, use the pinned EdgeNet genesis in the dataset before interpreting its result.

The [Edge402 preview](https://x402.wtf/edge402/) and [Bunkr signing demo](https://bunkr.lean.trading/edgenet/sign/) are separate from this data repository. No wallet keys, signed payloads, or secrets are bundled, and consuming this data does not sign or send anything.
