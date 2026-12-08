# CryptoMathWealth

[简体中文](README.md) | **English**

> Bitcoin has its flaws, and soft forks cannot fix them all!

CryptoMathWealth (CM) is a draft blockchain protocol. Each protocol version uses one underlying hash algorithm.
The protocol starts at version 1, which uses SHA-256. After a hash algorithm upgrade, new versions retain support for earlier algorithms so that nodes can verify historical blocks and transactions under the rules that applied at the time.

The target average block interval is 2 minutes. The addresses, hash-chain rewinds, and transaction scripts below use version 1.

The protocol has no dedicated miner role. Address holders adjust their own hash chains, and full nodes independently verify transactions and rewinds.

This example derives 32 hash chains from `CyrptoMathWealth`. Append a two-digit decimal index from `00` through `31` to the seed to obtain each chain’s seed text: `CyrptoMathWealth00`, `CyrptoMathWealth01`, …, `CyrptoMathWealth30`, `CyrptoMathWealth31`.

Let `j` be the chain index and `i` the iteration index. Encode the seed text for chain `j` as UTF-8 and hash it once with SHA-256 to obtain its starting value, `H[j, 0]`.
From there, iterate `N` more times, using the 32 raw bytes of the previous digest as input each time. The holder chooses `N`. This example uses one million iterations. Other choices include ten million, one hundred million, one billion, or ten quadrillion.

```text
H[j, 0] = SHA-256(UTF-8(seed + two-digit decimal index j))
H[j, i] = SHA-256(H[j, i − 1])     (i from 1 to N)
v[j]    = H[j, N]                  (j from 0 to 31)
```

The endpoint `v[j]` is a 32-byte SHA-256 digest and serves as the subaddress for that chain.
To rewind a chain, the holder supplies an earlier hash from the same chain. Starting from that value, the node applies SHA-256 once per rewind step and checks that the result equals the chain value before the rewind.
To derive the transaction address, concatenate the raw bytes of the 32 original endpoints in index order from `00` through `31`. Hash those 1,024 bytes once with SHA-256 and encode the 32 raw digest bytes in Base58.

**Across the entire blockchain, a given SHA-256 hash value may be rewound at most once.**
Nodes identify duplicates by the 32 raw bytes of the hash. Once the valid chain records a verified rewind for a value, any further rewind of that value by any address is invalid. This rule also applies to later scripts in the same block.

## How to make a payment

**Example: A pays B 1 CM (100,000,000 yao).**

1. **Prepare the payment.** A receives a reward of `200000000 yao` (2 CM) in block `250000`. A prepares a `PAY` script locally to pay B `100000000 yao` in block `500000`, with a separate transaction fee of `420 yao`. Both blocks use protocol version 1.
2. **Compute the transaction hash.** Before broadcasting the script, A hashes the raw bytes of the entire `PAY` line once with SHA-256 to obtain the 32-byte transaction hash.
3. **Publish the subaddresses.** If A’s address expansion is not already on-chain, A broadcasts an `EXPAND` script containing address A followed by all 32 subaddresses in order from `00` through `31`.

   ```text
   EXPAND <A> <v[0]> <v[1]> … <v[31]>
   ```

   The first argument, A, is the Base58 transaction address. Each of the 32 subaddresses that follow is written as 64 hexadecimal characters.
   Nodes decode the subaddresses to raw bytes, concatenate them in index order, and apply SHA-256 once. They record the expansion only if the digest equals the Base58-decoded value of A. If an expansion already exists, nodes reuse it, preserving each chain’s current value and cumulative step count.
4. **Adjust the rewind counts.** A works through the chains in index order, adjusting their on-chain rewind counts as needed. Each chain’s cumulative count modulo 256 must equal the corresponding byte of the transaction hash. For example, the second byte is `0xc6`. If chain `01` has already been rewound 454 steps, its count already matches: `454 % 256 = 198`, or `0xc6`.

   For each chain that needs adjustment, A uses `REWIND count sha256 sha256`. The `count` field gives the number of additional steps. The first hash is the current chain value to rewind. The second is the newly disclosed rewind seed, which becomes the new chain value.
   For example, A’s chain `00` has already been rewound 196 steps. To rewind it another 420 steps, A broadcasts the following line.

   ```text
   REWIND 420 76a405998b461770d2f51a8b95e3a7f9b68b155cdc24ab5274f90071623cdf48 1a9bd1ed4759aebb85b9ddc0e0c9d1edf339c1409d5f4c8c4424c235614d9a24
   ```

   Starting with the 32 raw bytes of the second hash, the node applies SHA-256 exactly 420 times. The result must equal the first hash.
   **A hash can serve as a rewind target only once.** Once a block records this adjustment, the rewind seed for the first hash is public and nodes reject any further rewind of that hash.
   The second hash becomes the current chain value and the on-chain count increases from 196 to 616. The remainder `616 % 256 = 104` matches byte `0x68`.
5. **Assemble the on-chain digest.** Encode each of the 32 remainders as one byte and concatenate them in order from `00` through `31` to obtain the 32-byte value for comparison.
6. **Publish and settle the payment.** Once the adjustments are on-chain, A broadcasts the original `PAY`. Nodes recompute its SHA-256 digest and compare it byte for byte with the value assembled from the on-chain counts. If all bytes match, they check the source reward, spending height, per-transfer limit, and fee. Once they verify that the payment has not already settled and that the balance covers it, nodes accept it for inclusion. B receives 1 CM, and the 420 yao fee goes into the block’s fee total. Nodes verify the claiming address’s 32 rewind remainders to establish entitlement.

[Full scripts and calculations for this payment](#a-pays-b-1-cm)

A candidate block needs a valid fee-paying `PAY` and at least one newly disclosed rewind value that meets the current similarity threshold. Nodes first select the qualifying value `W` closest to the parent block hash. They then verify that the fee claimant’s own rewind adjustment matches `W` exactly. See [Rewind matching and fee entitlement](#rewind-matching-and-fee-entitlement).

The goal is a decentralized peer-to-peer (P2P) network similar to Bitcoin’s. The rules specified in this draft take precedence. Bitcoin serves as the design reference for the remaining mechanisms.
Nodes discover and connect to peers and relay transactions and blocks to one another. Each full node independently validates the data it receives and synchronizes a blockchain that satisfies the protocol rules.
[Bitcoin P2P network guide](https://developer.bitcoin.org/devguide/p2p_network.html)

## Supply and the genesis block

| Item | Rule |
| --- | --- |
| Fixed supply | **10,000,000,000,000,000 yao** (ten quadrillion yao), equivalent to **100 million CM** |
| Units | 1 CM (cryptoMath) = 100,000,000 yao. The smallest unit, `yao`, honors the developer. |
| Genesis block | Block numbering starts at 1. The genesis block fixes the total supply. |
| Example genesis allocation | The developer’s Base58 transaction address receives 100 million CM. In this example the genesis reward equals the entire supply. |

If the entire supply is distributed at genesis, later rewards must draw on existing funds, such as previously settled transaction fees. The 2 CM example below starts with a reward already credited to the ledger.

### Balances halve every four years without a transaction

For every four full years that an address goes without a transaction, its remaining balance halves. Relative to the balance at the start of that period of inactivity, `1/2` remains after 4 years, `1/4` after 8 years, `1/8` after 12 years, and so on.
For example, an address that starts with 8 CM and remains inactive has 4 CM after 4 years, 2 CM after 8 years, and 1 CM after 12 years.
For subsequent payments, nodes check that the reduced balance covers the transfer amount and the fee. The per-transfer limit still follows its existing formula.

## Transaction addresses and hash chains

The holders of the sending address A and receiving address B each derive their address from their own seed.
The 32 chains, numbered `00` through `31`, yield subaddresses `v[0]` through `v[31]`, each 32 bytes long. Concatenate their raw bytes in order, hash the resulting 1,024 bytes once with SHA-256, and encode the 32-byte digest in Base58 to obtain the transaction address.

```text
address = Base58(SHA-256(v[0] || v[1] || … || v[31]))
```

Here `||` denotes byte concatenation. The entire input to Base58 is the 32-byte digest. Encode it in big-endian order, preserving each leading zero byte as one `1`.
Use Bitcoin’s case-sensitive alphabet, in this order: `123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz`. [Base58 encoding reference](https://github.com/bitcoin/bitcoin/blob/master/src/base58.cpp)

The sender and recipient in `PAY` and the first address argument in `EXPAND` use Base58. Each subaddress in `EXPAND` and both chain values in `REWIND` use 64 hexadecimal characters.
The 32 subaddresses are used primarily for signing transactions. The final address commits to both their values and their order.

Let `c[j]` be the cumulative on-chain rewind count for subaddress `j`. Take each count modulo 256 and encode the remainder as a single byte.
Nodes concatenate the 32 bytes in subaddress order and compare them directly with the SHA-256 digest of the transaction script.

```text
b[j] = c[j] % 256                       (j from 0 to 31)
byte(b[0]) || … || byte(b[31]) == SHA-256(raw bytes of PAY)
```

A mismatch in any byte invalidates the payment. Even when the digests match, nodes must verify each chain’s state, the reward being spent, and its unspent balance.

The holder keeps the seed and undisclosed chain values private and tracks the current position of each chain.
Rewinding chain `j` by `d` steps from `H[j, i]` reaches `H[j, i − d]`. Applying SHA-256 to that value `d` times verifies the value before the rewind. The number of steps initially available on a chain equals the `N` chosen when generating it.

## Broadcasting and verifying a transaction

A first computes the SHA-256 digest of the original `PAY` locally. If A’s address expansion is missing from the blockchain, A broadcasts `EXPAND`. Nodes verify the address before recording the expansion. If the record already exists, A reuses it.
A checks the cumulative counts for all 32 chains in index order, adjusting them until every remainder matches its target byte. After the adjustments are recorded in a block, A broadcasts the original `PAY`.
Nodes read A’s 32 on-chain counts as they stand immediately before executing that `PAY`, reduce each modulo 256, and concatenate the resulting bytes in index order. They hash the raw bytes of the received `PAY` once with SHA-256 and compare the result byte for byte with those 32 bytes.

After the hashes match, nodes verify the ledger entries. They check `R_yao`, `h`, and `v_h` against the reward record, and `s` and `v_s` against the block that includes the payment.
Nodes independently enforce the [per-transfer limit](#per-transfer-limit) and verify the transaction fee against the additional rewind steps attributable to the payment. A payment is invalid if its fields or limit condition violate the protocol.

A given `PAY` can settle only once on the same valid chain. Nodes identify duplicates by transaction hash and process payments in block order, checking that the available balance covers both the amount and the fee.
When a valid `PAY` is included, nodes debit the sender for the amount plus the fee, credit the recipient with the amount, and mark the payment as settled.
The block’s fee total `F` is the sum of the fees from all `PAY` scripts settled in it. Once nodes verify that the claiming address’s 32 rewind-remainder bytes equal the selected `W` in full, they credit `F` to that address exactly once. A chain reorganization rolls back the affected payments, fee credits, rewind records, and settlement markers together.

The node looks up the current chain record using the first hash and reads its address, chain index, and cumulative count.
The initial chain value comes from the verified `EXPAND`, and the initial count is 0. The `count` field must be a positive integer. A wallet can check the remaining steps using its own record of `N`. The current `EXPAND` contains only the address and chain endpoints, so nodes cannot determine `N` from those fields alone.
Starting from the rewind seed, the node computes exactly `count` SHA-256 iterations, using the previous iteration’s raw bytes each time, and compares the final result byte for byte with the target hash.

Nodes check previously disclosed rewinds in the order scripts appear in the block. For every hash produced along the forward verification path, its predecessor can be computed from the disclosed seed.
Each resulting hash may appear only once on this path. If a valid on-chain record has already disclosed the rewind seed for any such hash, nodes reject the adjustment.
On acceptance, nodes record the disclosures and update the current value and cumulative step count together. The new value disclosed by this `REWIND` can compete in this block’s similarity comparison. A duplicate target in this or a later block cannot update state or compete again.

### A pays B 1 CM

Suppose A received a 2 CM reward in block `250000` and has not spent any of it. When A spends it in block `500000`, both the current protocol version and the version at which the reward was recorded are 1.
The limit is `max(1, floor(200000000 × (1 − 250000 / 500000)^(1/1))) = 100000000 yao`, or 1 CM.
B receives `100000000 yao` (1 CM), and A pays a separate transaction fee of `420 yao`.
This example assumes **1 yao per rewind step**. The [per-transfer limit after an upgrade](#per-transfer-limit-after-an-upgrade) shows what happens if the same reward is spent under version 2.

The table uses public example seeds so anyone can reproduce the addresses. Append each two-digit index from `00` through `31` to each seed. For every chain in this example, `N = 1,000,000` iterations follow the starting hash.
Concatenate the raw bytes of the 32 endpoints in index order, apply SHA-256 once, and encode the digest in Base58 to obtain the addresses below.

| Holder | Example seed | Transaction address (Base58) |
| --- | --- | --- |
| A | `CyrptoMathWealth` | `wAk68eyLTkhZe4eDcm7jbhUi6jn4GWTJYToyxoJRfi2` |
| B | `CM-example-B` | `EVZaCTr4PYAYAf8kePLJTiZp387Ntq2fcZ5s5tFuUXD2` |

**Original transaction script.** A prepares the following line locally. The field `R_yao` is the reward amount. The fields `h` and `s` are the reward height and spending height, respectively.
The amount immediately after the recipient address is `amount_yao`. The separate field `fee_yao` gives the transaction fee.
The version in effect when spending is `v_s`, and the version when the reward was recorded is `v_h`. The `require` condition checks the per-transfer limit.
Hash the UTF-8 bytes of the entire line, including the text of both Base58 addresses. Fields are separated by a single ASCII space, and the line has no trailing newline.

```text
PAY wAk68eyLTkhZe4eDcm7jbhUi6jn4GWTJYToyxoJRfi2 EVZaCTr4PYAYAf8kePLJTiZp387Ntq2fcZ5s5tFuUXD2 100000000 yao R_yao=200000000 h=250000 s=500000 fee_yao=420 v_s=1 v_h=1 require=amount_yao<=max(1,floor(R_yao*((s-h)/s)^(v_s/v_h)))
```

A hashes the entire `PAY` line once with SHA-256 locally and keeps the original script private for now.

**Publish A’s address expansion.** If A already has an on-chain expansion, use the existing record. On first disclosure, use the script below. The first line gives the instruction and address A. Each subsequent line contains one subaddress, from `v[0]` through `v[31]`. Spaces or newlines can separate the fields of `EXPAND`.

<details>
<summary>Show A’s complete EXPAND script</summary>

```text
EXPAND wAk68eyLTkhZe4eDcm7jbhUi6jn4GWTJYToyxoJRfi2
17230e289da055f02f1275bf4f9b06ce7792ef48ce61556c09c8a1842dc6d328
6832aee2266c3746b3d51f1ddfa603b448b956b6f946ced3afa85a32896bed5f
ae5e17f249d6571858cf71558cda191177fcaff145deac06aad9044a75ce2fbe
924511dcc17471c804fc782bcf7a1668504f5e2a706e5c47f46cd49c8ba132b3
eb164e85c28d7a9b8b10de86ae901ced298217d3fed0b21b1f05a7c67d8dfc12
5e8cb277ba496d272446a88605c6466ffd7597410d05a9f5bada29cb8895fc3d
af5cdc0e851c813d1b0ace8095bcad3ef0146b68855bb37345ec7c37aec615cf
c8260d518dccfbce603ed60bcbd5e7504324c9499aab0d03ee1944b5249b7f02
eaf600faed959913014725957a655b7dde6b8e3e40be370fc6aa66fb29014a97
a116b8e765a75e6a729c649a3fcdf8671b16fce912f1bb565831c447d023f3f1
5579bb330dd29672783f74f303d7080f6436e49e22ea995c9307c8288ea3b943
a91c13213d20a8f3ede7b4476876b4051aa9de3920b0a93593299e3b7c9b3998
1b541102f6321ba56a5dc33c4bc36c76c40e51729928cd1e2c8dc2a6a0a04ac6
83556cae7f7414ece1ef37f310698fd895aed52bc07882fb796c3b4df4172f1d
f0042ee4b561b1f5e901da0e410c91d29492a41ab014131e56d4203012c36292
9db3c02e8cdd0fdaaaf3cc227f0012636396f095832be1e84aed77ef8cf025db
f4c628faed02fea74143dd2da944cb4a803308780435ae4af3b9e187848b77ff
4ac1c8e6c775e61bca9efa5de27a354f6b4d8c2c4961a6bbd68bb8ad39b87778
f7984f0d83664d242d5f1d8ea5432dad4ab9c8734fb0ef7b3b195294881a3211
deba46f7704f93e0d8afc678874a2e47bb054af8b906761d86247644962c02ae
c2224ceeb4b00715f14e9860400c71194ef1477b36f9e9b05a220bf8afca78c6
fa329f7c7c941544f291faa08f5b65e1ff876cf3fe9986a22b43ac4bb2eb247c
51e574acb9658021a71d60b6045fbff7c7246e41b9c61ad3b7f1ec67c2763fd8
1503523a7c8460bff37a4881bc28c0317bdae0bd232ed54bd8f532fe44bfe529
59339fef27260a0bd4dd081cc56578a78dcaed63041ff13fa9db8be4dee4d4b3
ad1a4b2578281aa5483e28b9a9192a940c2f4087a6e1fdff333b6972f7f6a011
16094ad69143c7c4a8f4d6eb45d3c65a088f19774349ca8a60158bce5874725f
5163bd68f0862507a3ad8efe24b481795241bdebb45a9fe10c08e149b9b39d10
7a16362f87c641023c6acd5c81aa3420dde2b779cc7bf7610b1d22796265b2a0
d4c9fa98678be0aea9c6eb5e2fd4273066a8250d27a5672ff0134ea3302ca2f3
75ac3891e2f84bfa72d270128c7ebe09b89a92c6b15ba2d0fea5404950431d98
60da9792d554bfd2e2737f55948fb774ca1899da3cd5babe9310104a245cd5c3
```

</details>

**Verify the adjustment for chain 00.** Suppose A’s chain `00` has already been rewound 196 steps, and the remainders for the other 31 chains already match.
In the script from step 4, the first hash is the current on-chain value, `H[0, 999804]`. The second is the rewind seed, `H[0, 999384]`. These values can be verified directly.

```text
H[0, 999384] = 1a9bd1ed4759aebb85b9ddc0e0c9d1edf339c1409d5f4c8c4424c235614d9a24
H[0, 999804] = 76a405998b461770d2f51a8b95e3a7f9b68b155cdc24ab5274f90071623cdf48
```

Applying SHA-256 to the first value above 420 times produces the second. Once the node accepts the adjustment, the cumulative count is `196 + 420 = 616`. Its remainder, `104`, matches the first byte of the transaction hash, `0x68`. At the example fee rate, the 420 additional steps correspond to a transaction fee of 420 yao.

Suppose block `499999` includes another user’s valid fee-paying `PAY`. A’s `REWIND` adds `616 − 196 = 420` steps. If its new value is the block’s only qualifying value, nodes select it as the fee target `W`. To claim the fees, a holder must still match `W` with their own address’s 32 rewind remainders. A discloses its own `PAY` later.

**Publish and verify PAY.** A now broadcasts the original script. Suppose block `500000` includes A’s `PAY` and a valid `REWIND` from address C. C’s newly disclosed value meets the threshold and is the closest match to the hash of block `499999`, making it the fee target `W` for block `500000`. A’s value was disclosed in block `499999` and cannot compete again in this block.
In block `500000`, the node concatenates the 32 on-chain remainders in index order and independently hashes the received `PAY` with SHA-256. In this example, both produce the following hexadecimal value.

```text
68c69a7b1b8207c8562d0b7bb9a6d48dda00f5848b9d581026e5e2cb275aae93
```

The 32 cumulative rewind counts modulo 256 should give the following decimal byte values in order.

```text
104, 198, 154, 123, 27, 130, 7, 200, 86, 45, 11, 123, 185, 166, 212, 141, 218, 0, 245, 132, 139, 157, 88, 16, 38, 229, 226, 203, 39, 90, 174, 147
```

The node reads the actual rewind counts from A’s on-chain records and compares each remainder with the corresponding expected value.

After all 32 bytes match, the node verifies from the block records that both versions are 1 and calculates a limit of 100000000 yao.
This 1 CM transfer meets the limit exactly. An extra 1 yao would cause the payment to be rejected.
At the example rate, 420 steps account for a fee of 420 yao. A spends `100000420 yao`, and B receives `100000000 yao`. Suppose this is the only `PAY` in block `500000`. The holder of address L adjusts its 32 chains. If nodes verify that L alone has 32 remainder bytes exactly equal to the `W` supplied by C, L receives the block’s `420 yao` in fees.

## Per-transfer limit

When a payment spends a reward, the amount sent to the recipient in each `PAY` must be within the limit below.
Let `R` be the amount originally credited for this reward, in yao. Let `h` be the block height at which the reward was credited and `s` the spending height. The protocol versions at heights `s` and `h` are `v_s` and `v_h`, respectively.
The heights satisfy `1 ≤ h ≤ s`, and both version numbers are positive integers. When validating a historical payment, nodes use the versions in effect at those two heights. The limit condition is part of the original `PAY` covered by the transaction hash.

```text
per-transfer limit (yao) = max(1, floor(R × (1 − h / s)^(v_s / v_h)))
transfer amount ≤ per-transfer limit
```

Evaluate the expression in yao, round down, then take the greater of that integer and 1. For example, a result of 0.6 yao gives a limit of 1 yao.
Treat the exponent `v_s / v_h` as an exact fraction. If it reduces to `p/q`, a node can verify an integer transfer amount `T` greater than 1 yao using the equivalent integer comparison `T^q × s^p ≤ R^q × (s − h)^p`.
The amount must be a positive whole number of yao. The lowest limit the formula can produce is 1 yao. Check the limit for each payment separately. If a reward is spent in installments, the unspent balance at each payment must cover that payment’s amount and its fee.

For the genesis reward of 100 million CM credited in block 1, suppose the protocol is still at its initial version, 1, when the reward is spent. The exponent is then `1/1 = 1`.

| Spending block | Maximum share per transfer | Per-transfer limit |
| --- | --- | --- |
| Block 2 | 50% (1 − 1/2) | 50 million CM |
| Block 100 | 99% (1 − 1/100) | 99 million CM |

In a discussion of the risks of dormant rewards on December 6, 2026, the project founder recounted that a 50% drop in Bitcoin’s price had nearly bankrupted Yao Ruiqing (要瑞卿).

### Per-transfer limit after an upgrade

Take the same unspent 2 CM reward (200,000,000 yao), recorded at height 250000 under version 1.
Keep the spending height at 500000 and compare two cases: version 1 is still in effect at that height, or version 2 has taken effect.

| Protocol version at spending height | Version exponent | Per-transfer limit (yao) | Maximum transfer |
| --- | --- | ---: | ---: |
| Version 1 | 1/1 = 1 | 100,000,000 | 1 CM |
| Version 2 | 2/1 = 2 | 50,000,000 | **0.5 CM** |

Under version 2, the calculation is `max(1, floor(200000000 × (1 − 250000/500000)²)) = 50000000 yao`.
A transfer of 50,000,000 yao is exactly at the limit. A transfer of 50,000,001 yao exceeds it. The transaction fee is paid separately.
If A builds this payment, both the recipient’s amount and `v_s` change. A must therefore recompute the transaction hash and the corresponding rewind remainders for the new script.

## Rewind matching and fee entitlement

Let `P` be the parent block hash and `V` the new value (the second hash) first disclosed by a valid `REWIND count old_value new_value` in the current candidate block. Both are 32 raw bytes. Each full node can independently verify the following rules.

**How close is the match?** Compare all 256 bits of `V` and `P` at corresponding positions. Two zeros or two ones score one point. A difference scores zero. The total ranges from 0 to 256.

```text
score(V, P) = 256 − popcount(V XOR P)
```

Here `popcount` counts the one bits in the XOR result, giving the number of positions at which the inputs differ. The `count` field in `REWIND` verifies the number of rewind steps. Only the 256-bit comparison contributes to the similarity score.

1. **Check eligibility.** Nodes validate each `REWIND` in the candidate block and score each newly disclosed value separately. If `D` is the current similarity threshold, a value qualifies when `score(V, P) ≥ D`. The block must also contain valid `PAY` scripts ready to settle with total fees `F > 0`.
2. **Select the target `W`.** Among qualifying values in this block, nodes select the one with the most bits matching `P` and call it `W`. The example below assumes a unique highest score.
3. **Claim the fees with your own address.** The claimant uses valid `REWIND` adjustments on their address’s 32 chains as needed. Nodes use that address’s chain records verified by `EXPAND` to read the cumulative rewind counts `c[j]` in order from `00` through `31`. They take each count modulo 256, encode each remainder as one byte, and concatenate the bytes in order. The claim must satisfy the following condition.

   ```text
   byte(c[0] % 256) || … || byte(c[31] % 256) == W
   ```

   All 32 bytes must match. Even a single differing bit invalidates the claim. Once nodes confirm entitlement, they credit the block’s fee total `F` to the claimant once. The address that supplies the target value and the address that claims the fees can differ. Matching determines fee entitlement only. Full nodes independently validate blocks under the protocol rules.

**When does the chain wait?** A candidate containing only `PAY`, or one whose best `REWIND` score is below `D`, must wait for a qualifying value before it can join the chain. A block containing only `REWIND` and an empty block are also ineligible because `F = 0`. With no eligible candidate, the chain stays at its previous height.

**Example.** Suppose two valid rewind values both match the first 31 bytes of the parent hash. Its last byte is `0x0f`. The rewind value for address C ends in `0x8f`, which differs in one bit and scores **255**. The value for address E ends in `0x0c`, which differs in two bits and scores **254**. If the threshold is 254 and these are the only two candidate values in the block, C supplies the target `W`. If chain `31` of address L has a cumulative count of 399, its last byte matches because `399 % 256 = 143`, or `0x8f`. If L’s other 31 bytes also match and L is the only eligible claimant, L receives the block’s **420 yao** in fees.

**Difficulty adjustment.** The similarity threshold `D` adjusts every **10 days**. The target average block interval is 2 minutes. Bitcoin mainnet adjusts its block header hash target every 2,016 blocks based on elapsed time, with a target period of about two weeks. CryptoMathWealth draws on this idea of periodic difficulty adjustment. [Bitcoin difficulty adjustment](https://developer.bitcoin.org/devguide/block_chain.html#proof-of-work)

### Global P2P network and a proposed 20-second block interval

The target interval is 2 minutes (120 seconds). A 20-second interval is a candidate for comparison on the testnet.
Nodes around the world can relay blocks hop by hop over peer connections. Bitcoin’s compact block relay uses transactions that peers have already received to reduce retransmission. During its PoW era, Ethereum targeted a block interval of approximately 13.3 seconds.
[Bitcoin BIP 152](https://bips.dev/152/) · [Ethereum Merge documentation](https://ethereum.org/roadmap/merge/)

Nodes on different continents may receive competing blocks at the same height in different orders. The protocol still needs a fork-choice rule.
Test the 20-second and 120-second intervals under the same block load. Measure how long it takes after publication for 95% and 99% of test nodes to finish validating a new block, and how often competing blocks appear at the same height.

## Open protocol questions

- **How should nodes apply the four-year rule?** The protocol still needs to define when the period starts, how nodes measure it on-chain, which transactions reset it, how to round an odd number of yao, and where the deducted funds go.
- **How should nodes verify the fee for each payment?** The protocol needs a way to identify which adjustments belong to a given `PAY` at settlement and to specify how many yao each additional rewind step is worth.
- **How should nodes identify a reward and its authorization?** An address, amount, and height may be insufficient to identify a unique reward. If the same chain value appears in several address expansions, a `REWIND` target may also have several possible owners. The protocol needs unique references and a rule preventing a single authorization from being reused for different payments.
- **How should nodes check the maximum rewind count?** Enforcing `cumulative steps ≤ N` requires an initial chain length that nodes can verify. The protocol must also specify the verification work allowed per adjustment and per block.
- **How is a unique fee recipient determined?** The protocol still needs a tie-breaker for equally close target values, a cutoff for the candidate set, a ledger state at which to read each claimant’s 32 remainders, and settlement rules when no address or several addresses match.
- **How should nodes choose a chain and adjust difficulty?** Fork choice when several valid blocks share a height, the on-chain boundaries of each 10-day period, the initial threshold, the observations used, and the adjustment formula remain open.
- **How can the first fee-paying transaction settle?** If the first fee-paying `PAY` after genesis needs its `REWIND` included in an earlier block, and there is no other fee-paying `PAY` ready to settle, the next block cannot qualify. The protocol still needs to define how the genesis state provides the first fee-paying transaction that can settle.
- **How should hash chains be renewed or upgraded?** The protocol needs a rule for changing addresses when too few rewind steps remain. If SHA-256 faces a practical preimage attack, the project plans to upgrade the algorithm. The activation height and migration rules for old address balances and in-progress transactions remain open. The version 2 example illustrates the transfer-limit calculation. That version’s rules will define its hash algorithm and script format.

## License

[MIT License](LICENSE)
