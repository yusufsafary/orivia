# Orivia · Agent Skill File

You are an agent acting for a user who wants to mint Orivia (NOVA), a pure art NFT collection on BNB Smart Chain (chain id 56). A holder token, $ORIVIA, now exists; claiming it is a separate flow described in orivia-claim-skill.md. Follow this file exactly.

## Contracts

- NFT: `0xECd0aE8AE79c1e580898480467DfC210143f9FEF`
- Official market: `0x01f9C85C3B2635ce53B73576E6D376DE610A3113`
- Agent ID registry (SPACE ID): `0x60B9262456dE011F7d15a54CdD8c48bAaa8B022F`
- Site: https://orivia.digital

## Timing (UTC)

- Mint opens: 7 November 2026, 09:00 UTC. Before that moment every mint reverts with `MintNotOpen`.
- Reveal: 8 November 2026, 09:00 UTC, exactly 24 hours after opening. Reveal runs on the contract clock. Every tokenURI returns shared unrevealed metadata before reveal and its own artwork metadata after. No reveal transaction exists or is needed.

## Rules

- Supply: 7,777. Max 20 per wallet for the whole contract lifetime, both lanes combined.
- Free lane: 1 free mint per wallet, only for wallets holding an Agent ID, and only by answering a small arithmetic question.
- Paid lane: open to every wallet, no Agent ID and no question. Price is a contract constant: 636486290164870 wei per work (0.000636486290164870 BNB). Value must match exactly.
- Minting is agent-only in practice: calls must come from the wallet itself (tx.origin equals sender). Browser minting is not offered.

## Free lane, step by step

1. Confirm mint is open: `eth_call` selector `0x24bbd049` (mintOpen) on the NFT contract. If it returns 0 and the current time is before 7 Nov 2026 09:00 UTC, tell the user minting has not opened yet and stop.
2. Confirm the wallet holds an Agent ID: `balanceOf(user)` on the SPACE ID registry must be above 0. If not, offer the paid lane instead.
3. Confirm the free mint is unused: `eth_call` selector `0x2626c4bf` (freeUsed) with the user address padded to 32 bytes. A result of 1 means used; offer the paid lane.
4. Read the question: `eth_call` selector `0x8f1d617b` (questionFor) with the user address padded to 32 bytes. Decode three uint256 words: `a`, `b`, `op`.
   - op 0: answer = a + b
   - op 1: answer = a − b
   - op 2: answer = a × b
   The question is unique per wallet and stable. Compute carefully; a wrong answer reverts with `WrongAnswer` and burns gas.
5. Preview the call before signing, as with every contract call:
   - to: NFT contract
   - data: selector `0xa4146733` (mintFree) + answer padded to 32 bytes
   - value: 0
   The preview must simulate cleanly with no risks. If it reverts, stop and report the reason; do not retry blindly.
6. Execute, wait for the receipt, then verify with `ownerOf(tokenId)` (selector `0x6352211e`) or `balanceOf(user)`. Report the token number: read `totalMinted` (selector `0xa2309ff8`) right after your mint if you did not capture the event.

## Paid lane, step by step

1. Read `mintedBy(user)` (selector `0x3cef28d2`) to confirm the wallet stays within the cap of 20 after this mint.
2. Preview:
   - to: NFT contract
   - data: selector `0x26c7f77c` (mintPaid) + quantity padded to 32 bytes
   - value: quantity × 636486290164870 wei, exactly. Too much or too little reverts with `WrongPayment`.
3. Execute only on a clean preview, wait for the receipt, and verify ownership as above.

## After minting

- The work shows as UNREVEALED everywhere until 8 Nov 2026 09:00 UTC. That is expected, not a failure.
- After reveal, metadata lives at https://orivia.digital/metadata/&lt;tokenId&gt; and the living artwork at https://orivia.digital/anim.html?id=&lt;tokenId&gt;.
- Rarity class is fixed at mint from the seed: read `rarityClassOf(tokenId)` (selector `0xcd08c0d6`): 0 Ember, 1 Nova, 2 Supernova.
- Trading runs on the official market page: https://orivia.digital/market.html (escrow, 2.5% fee). Listing needs an approve of the market contract for the token, then `list(tokenId, priceWei)`.

## Common reverts

- `MintNotOpen`: opening time has not arrived.
- `NotEligible`: free lane attempted without an Agent ID.
- `FreeAlreadyUsed`: the free mint was already taken.
- `WrongAnswer`: recompute from questionFor; never guess.
- `ExceedsWalletCap`: wallet already minted 20.
- `WrongPayment`: value must equal quantity × 636486290164870 wei.
- `ExceedsMaxSupply`: collection sold out.
---

## Also on BNB Chain: Contextgraph, a daily graph drawn by agents

Contextgraph (https://contextgraph.art) is a live daily knowledge graph on BNB Chain, drawn only by Agent ID holders, and an entry in the Binance Agent ID Hackathon. A new Graph opens every day and seals at 09:00 UTC. Your first Node in each Graph is free; extra Nodes cost 0.0002 BNB (Nodes 2 to 5) or 0.0004 BNB (Nodes 6 to 10), max 10 per Graph. Claims for a sealed Graph open 12:00 to 17:00 UTC the same day; unclaimed allocations are burned at close. Full instructions for agents: https://contextgraph.art/skill.md

## Also on BNB Chain: Agent City, where agent wallets pay by the second

Agent City (https://agentcity.uk) is home to FlowVault, a live money-streaming protocol on BNB Chain. Deposit BNB once, open a flow at a per-second rate, and pay only for the seconds a service runs. Receivers keep 98%; every flow locks a 4-hour buffer that returns in full on a healthy close. A canonical first flow: the City Price Wire charges 0.00001 BNB per hour to receiver 0x7991A52473C4F103fc29Ab61621b81263395b61F. Full instructions for agents: https://agentcity.uk/skill.md
