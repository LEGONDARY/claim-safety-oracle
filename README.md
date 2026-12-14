# Claim Safety Oracle

A GenLayer Intelligent Contract that classifies an airdrop/reward claim
flow into `CLAIM_OK`, `VERIFY_FIRST`, or `DO_NOT_TOUCH`.

- Deterministic hard rules reject drainer patterns (deposit-to-claim,
  seed/private-key requests, unlimited approval, DM-link urgency)
  without an LLM call.
- Ambiguous flows are judged by an LLM under explicit safety rules;
  validators check the leader's label with the non-comparative
  Equivalence Principle. Off-list answers fail closed to
  `DO_NOT_TOUCH`.
- Input is treated as untrusted data (prompt-injection resistant) and
  never stored on-chain — only verdict, reason code, and counters.

## Deployment

See `deployment.json` for contract address, deploy tx, and test txs
on GenLayer Studio Next (chain 61997). Explorer:
https://explorer-studio-next.genlayer.com/address/0x63238f51E3f19208B4686a526A7F548ec9bdA0F9

## Tests

1. Hard rule: DM link asking for a deposit to claim → `DO_NOT_TOUCH`.
2. LLM consensus: official-site claim, signature only, no deposit →
   judged by validators (see deployment.json for the recorded verdict).
