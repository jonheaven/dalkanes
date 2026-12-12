# Dalkanes specification

**Version:** 0.5.1 (draft)
**Status:** Experimental. The reference indexer implements this version and its unit tests pass; remaining gaps are listed in [IMPLEMENTATION.md](IMPLEMENTATION.md). Mainnet activation is pinned at block 6,466,500 (§2). No live-chain replay is claimed. This is the last version whose rules apply from activation; every later rule change takes a future height (§2.1).
**Carrier:** `OP_RETURN` whose first push is `D1 01 …` (call) or `D1 02 …` (parcel message), §5.1
**License:** MIT

The key words MUST, MUST NOT, REQUIRED, SHALL, SHOULD, SHOULD NOT, RECOMMENDED, MAY and OPTIONAL are to be read as in RFC 2119 and RFC 8174.

Sections marked *(informative)* are guidance. Everything else is normative.

---

## 1. Overview

Dalkanes is an indexer-level metaprotocol. It adds deterministic WebAssembly contracts to Dogecoin without changing Dogecoin consensus. The design goal is state reproducible from the Dogecoin chain and a pinned execution profile. The activation height, fuel caps and interpreter version are spec constants (§2, §6.2), not operator settings. This draft is not a declaration of a production-ready consensus standard; open items are listed in IMPLEMENTATION.md.

The protocol has three on-chain actions and one off-chain action:

| Action | Carrier | Effect |
| --- | --- | --- |
| Deploy | Doginals inscription (§4) | Stores WASM code under a new contract id |
| Call | `OP_RETURN` `0xD1` message (§5) | Executes a contract and may change its storage and host ledger |
| (none) | Plain Dogecoin transactions | No Dalkanes effect |
| Simulate | Indexer API (Appendix A) | Dry-run with no state change |

A Dalkane token a wallet holds sits on a Dogecoin output (§16). Spending that output with no `0xD1` parcel message moves the balance to the first output that is not an `OP_RETURN`; a malformed or doubled `0xD1` message burns it. The host ledger (§8) is the contract's own sheet: coins move there when a parcel deposits them into a call, and a call can mint or withdraw them back onto an output. An older template may still keep an account balance in that ledger; spending a Dogecoin output does not move those account balances.

## 2. Activation

- Indexers MUST NOT process Dalkanes deploys or calls in blocks below the **activation height** for their network.
- On mainnet and testnet the activation height is a constant of this spec. Indexers MUST NOT let an operator setting move it; the reference ignores its activation environment variable on these networks.
- Regtest defaults to height `0` and MAY be overridden for development.

| Network | Activation height | Notes |
| --- | --- | --- |
| Mainnet | **6,466,500** | Chosen 2026-11-20 just above the tip at the time (6,466,091). Blocks ≥ 6,466,500 are processed; 6,466,499 and below are not. |
| Testnet | not set | Disabled (the reference uses `u32::MAX`). A future version will publish it. |
| Regtest | `0` | Overridable for development only. |

Mainnet has no Dalkanes state below 6,466,500; an indexer starts empty at that block. A deploy inscribed below the activation height is an ordinary inscription forever: it never becomes a contract, and a later call to its `block:tx` has no target (§5.4). An indexer database that processed earlier blocks under an operator setting MUST drop that state before it serves mainnet.

**A reveal that straddles activation.** The deploy reveal state of §4.1 (pending chains) starts empty at the activation height: transactions below it are never read for deploys. A multi-transaction reveal whose first transaction is below 6,466,500 therefore never deploys, even when its last transaction is at or above it; the continuation transactions find no pending chain and do not open an envelope of their own. A one-transaction reveal at 6,466,500 or later deploys normally. Vector: [vectors/deploy-reveal.json](vectors/deploy-reveal.json) `straddling_*`.

### 2.1 Rule changes

0.5.0 and 0.5.1 apply from activation because no indexer had replayed Ðalkanes when they were published; both indexers replay once, from 6,466,500, under 0.5.1. That is the last time:

- **Every rule change after 0.5.1 takes a future activation height**, announced in this spec, with its vectors, before that height is reached. Blocks below it keep the rules they were indexed under. No rule change ever again applies from 6,466,500 or from any height already indexed.
- A rule change is any change to which deploys, calls, parcel messages or senders are recognised; to execution, fuel, limits or the host ABI; to the ledger, parcel or print rules; or to the pinned interpreter and inflater versions (§6.2, §4.2). Wording that changes no outcome on any input is not a rule change.
- An implementation keeps every earlier rule set it needs to re-index from activation, selected by height, as the reference does for the 0.5 rules (§25).
- A version that fixes a consensus bug the two indexers disagree on is still a rule change: the fix takes a future height, and until then both indexers keep the behaviour this spec describes. If this spec is ambiguous, the text is clarified with a future height for any outcome that changes.

## 3. Identifiers

An **AlkaneId** is the pair `(block, tx)`:

| Field | Type | Meaning |
| --- | --- | --- |
| `block` | u64 | Height of the block containing the deploy transaction |
| `tx` | u32 | Index of the deploy transaction within that block (coinbase = 0) |

- **Display form:** `"{block}:{tx}"` in decimal, for example `5123456:7`.
- **Key form (12 bytes):** `block` as 8-byte big-endian, then `tx` as 4-byte big-endian. Storage and ledger keys use this form.
- Top-level calls use `0:0` as the caller sentinel. No reserved genesis id is installed. A print pull assigns a new id (§20).

## 4. Deploy

### 4.1 Carrier

A deploy is a Doginals inscription in P2SH `scriptSig` data, possibly spread across a chain of transactions. Which transaction reveals it, and its content type and body, are decided by the rules below and by nothing else. They do not depend on how an inscriptions indexer numbers inscriptions, on a first-sat or offset rule, on a content store, or on an indexer setting. (Up to 0.5.0 this was left to "the inscriptions indexer", and the reference gave different results in its two numbering modes.)

**Pushes.** A `scriptSig` is read as a list of pushes, from the first byte. This is the push reader of ord-dogecoin, including its length quirks, so that a deploy is revealed exactly where Doginals indexers reveal the inscription:

| Opcode | Push |
| --- | --- |
| `0x00` | the empty string |
| `0x01`–`0x4b` | that many bytes |
| `0x4c` `b1` | `b1` bytes |
| `0x4d` `b1 b2` | `b1 × 256 + 0x4d` bytes (`b2` is skipped; the length is not little-endian) |
| `0x4e` `b1 b2 b3 b4` | `b3 × 2^24 + b2 × 2^16 + b1 × 2^8 + 0x4e` bytes (`b4` is skipped) |
| `0x51`–`0x60` | one byte, the opcode minus `0x50` (1 to 16) |

Any other opcode, or a push that runs past the end of the script, makes the whole script unreadable. A **number** is a push read as a little-endian unsigned integer: the empty push is 0, and a push longer than 8 bytes is not a number.

**Grammar.** Let `S1 … Sk` be the input-0 `scriptSig`s of a chain of transactions, in order. They form:

1. **Nothing** when `S1` is unreadable, has fewer than 3 pushes, its push 0 is not the 3 bytes `ord`, push 1 is not a number, or push 1 is 0.
2. Otherwise `n` = push 1, the content type is push 2 (or empty when push 2 is not valid UTF-8), the body starts empty, and reading starts at push 3 of `S1`. Repeat:
   1. While `n > 0` and at least two pushes remain: if the next push is the number `n − 1`, append the push after it to the body, set `n` to `n − 1` and move past both; otherwise stop.
   2. If `n = 0`, the chain is **complete**. Pushes after the last chunk (ord tags: delegate, parent, metadata) are ignored for deploys.
   3. Otherwise, if there is no next script, the chain is **partial**.
   4. Otherwise the next script must be readable, have at least 2 pushes, and its push 0 must be the number `n − 1`; else the chain forms **nothing**. Reading continues at its push 0.

So a first script whose countdown is wrong (for example `ord 2 type 0 body`) is partial, not nothing: a later script can still continue it.

**Chains.** Indexers keep a set of pending chains, each keyed by the txid of its last transaction. For each transaction in block order, coinbase included, take input 0 only:

- If input 0 spends an output (any index) of a transaction that has a pending chain, append this `scriptSig` to that chain and read it. Complete: the pending chain is removed and this transaction reveals it. Partial: the pending chain is removed and stored again under this transaction's txid. Nothing: the pending chain stays as it was, and this transaction reveals nothing (even when its own `scriptSig` would open a new envelope).
- Otherwise read this `scriptSig` alone. Complete: this transaction reveals it. Partial: store it as a pending chain under this transaction's txid. Nothing: no effect.

A coinbase spends no output, so it can open a chain or reveal a one-script inscription but never continue a chain. Other inputs are never read. The **deploy transaction** is the one that completes the chain; its height and index give the AlkaneId. A reorg restores the pending chains with the rest of the block (§11). Pending chains start empty at activation (§2). Vectors: [vectors/deploy-reveal.json](vectors/deploy-reveal.json).

A completed reveal is a **deploy candidate** if any of these is true:

1. Its content type, compared case-insensitively as ASCII, contains `wasm` or `alkane`.
2. Its body begins with the 4-byte sequence `00 41 4C 4B` (`\0ALK`).
3. Its body begins with the 4-byte sequence `00 61 73 6D` (`\0asm`, the WASM magic).

A body that merely contains either sequence later on (a picture, a page) is not a candidate unless its content type matches rule 1.

Content type `application/wasm` is RECOMMENDED.

### 4.2 Body decoding

For a candidate body `B`:

1. **Start.** `B` MUST begin with `\0ALK`, `\0asm` or the gzip magic `1F 8B`. Otherwise this is not a deploy; there is no scan for a later offset, so a body with stray leading bytes is not a deploy.
2. **Framing.** Call the body `S`. If `S` begins with `\0ALK` and is at least 5 bytes long, byte 4 is the deploy version and the payload is `S[5..]`. If the version is not `0x01`, this is not a deploy. Otherwise the payload is `S`.
3. **Decompression.** If the content type contains `gzip` (compared case-insensitively as ASCII), or the payload begins with `1F 8B`, the payload MUST be gzip-inflated as §4.2.1 specifies. If inflation fails, this is not a deploy.
4. **Checks.** The result is the **code**. It MUST be 4 to 524,288 bytes long (512 KiB) and MUST begin with `\0asm`. Otherwise this is not a deploy. Indexers MUST stop inflating after 524,289 output bytes (one past the cap) and treat the body as not a deploy, rather than inflating unbounded input.

#### 4.2.1 Accepted gzip and deflate

Inflation is defined here, not by a library. A payload is accepted only when all of these hold; anything else makes the body not a deploy.

- **Gzip member (RFC 1952).** Bytes `1F 8B`, `CM` = 8, `FLG` with bits 5–7 zero, 4 bytes `MTIME`, `XFL`, `OS` (any values). Then, in this order and only when their flag is set: `FEXTRA` (2-byte little-endian length and that many bytes), `FNAME` (bytes up to and including a zero byte), `FCOMMENT` (the same), `FHCRC` (2 bytes that MUST equal the low 16 bits of the CRC-32 of every header byte before them). Then one raw deflate stream, then the trailer: CRC-32 of the output (little-endian) and `ISIZE` (output length mod 2^32, little-endian), which MUST both match. The trailer MUST be the last 8 bytes of the payload: a second member, padding or any other byte after it is rejected.
- **Deflate stream (RFC 1951)**, read bit by bit least-significant first, block by block until a block with `BFINAL` = 1 ends. Bits left over in the last byte after that block are ignored.
  - `BTYPE` 3 is rejected.
  - Stored block (`BTYPE` 0): skip to the next byte boundary; `LEN` MUST equal the ones' complement of `NLEN`; the `LEN` bytes MUST be present.
  - Fixed Huffman (`BTYPE` 1): the RFC's fixed codes. Literal/length symbols 286 and 287 and distance symbols 30 and 31 are rejected when they occur.
  - Dynamic Huffman (`BTYPE` 2): `HLIT` + 257 MUST be ≤ 286 and `HDIST` + 1 ≤ 30. The code-length code MUST be **complete** (its lengths fill the code space exactly). Code-length symbol 16 with no previous length is rejected, and a repeat that runs past `HLIT + HDIST + 2` lengths is rejected. Symbol 256 (end of block) MUST have a non-zero length. The literal/length code and the distance code MUST each be complete, with two exceptions RFC 1951 allows: a code with exactly one used symbol, of length 1; and a distance code with no used symbols at all (a block of literals only). Every other incomplete code, and every over-subscribed code, is rejected, even if the block never uses the missing codes.
  - A distance that reaches before the first byte of the output is rejected. A symbol that has no code (an incomplete code's empty slot reached) is rejected.
  - The output stops at 524,289 bytes (one past the code cap, §4.2 step 4); a stream that would write more is rejected.

*(Informative: the reference implements this reader itself, `src/alkanes/inflate.rs`, after zlib's `puff`. zlib, zlib-rs and miniz_oxide agree with it on every complete code; they differ among themselves on incomplete codes, which is why those are spelled out. `flate2` and `miniz_oxide` are pinned exactly in the reference, `=1.1.9` and `=0.8.9`, but are no longer on the consensus path.)* Vectors: [vectors/deflate.json](vectors/deflate.json), with negative cases for each rejection above.

Encoders SHOULD emit one of these exact forms:

- the raw module (`\0asm…`)
- `\0ALK` `0x01` followed by the raw module
- `\0ALK` `0x01` followed by the gzip of the module, with content type `application/wasm+gzip` or `application/wasm`

### 4.3 Effect

On a valid deploy in transaction index `i` of block `H`:

- **First valid deploy wins.** If AlkaneId `(H, i)` already has code, including code deployed earlier in the same block or by an earlier inscription in the same transaction, the deploy is ignored. A transaction creates at most one contract.
- Otherwise store the code under `(H, i)`, and record `code_hash = SHA-256(code)` in lowercase hex along with the metadata in [schemas/deploy-meta.schema.json](schemas/deploy-meta.schema.json).

This version does **not** validate the module at deploy time. A body that passes §4.2 but is not a loadable module is still stored. Every call to it fails at instantiation (§6.3) and gets a failure receipt.

A deploy does not execute anything. Contracts initialise themselves on their first call, conventionally opcode `0`.

## 5. Call

### 5.1 Carrier

A call is a transaction output whose `scriptPubKey` begins with `OP_RETURN` (`0x6a`), followed by data pushes that match one of the forms below. The canonical form is form A.

| Form | Pushes after `OP_RETURN` | Cellpack bytes |
| --- | --- | --- |
| A (canonical) | one push: `D1 01 ‖ cellpack` | push[0][2..] |
| B | push `D1`, push `01`, push `cellpack` (more pushes allowed and ignored) | push[2] |
| C | push `D1`, push `01 ‖ cellpack` | push[1][1..] |

Push parsing:

- Parsing starts at the byte after `OP_RETURN`. Opcodes `0x00`–`0x4b` push that many bytes. `OP_0` (`0x00`) is a push of zero bytes and counts as a push. `OP_PUSHDATA1` (`0x4c`) and `OP_PUSHDATA2` (`0x4d`, a 2-byte little-endian length) push the length they declare. Non-minimal pushes are accepted.
- Parsing stops, successfully, at the first other opcode, including `OP_PUSHDATA4` (`0x4e`), `OP_1NEGATE` and `OP_1`–`OP_16`. Later bytes are ignored. So `OP_PUSHDATA4` never carries a Dalkanes message.
- A push that runs past the end of the script means the output does not decode, as a call or as a parcel message (§16.1). If it is still a `0xD1` output (next paragraph), the transaction is ambiguous.
- Form A is exactly one push and form C exactly two. `OP_RETURN <D1 01 ‖ cellpack> OP_0` has two pushes, so it is none of the forms: a `0xD1` output that does not decode. Vectors: [vectors/parcel.json](vectors/parcel.json) `messages`.

A **`0xD1` output** is an `OP_RETURN` output whose first data push is either
- exactly the single byte `D1` (declared length 1), or
- declared length 2 or more, with its first two bytes, among those actually present in the script, equal to `D1 01` or `D1 02`.

A first push that runs past the end of the script counts only when the bytes present include `D1 01` or `D1 02`. The first push is read with its declared length: `6a 4c 00 d1` and `6a 4d 00 00 d1` have an empty first push and are not `0xD1` outputs (the `D1` after it is not in any push). An `OP_RETURN` whose first push begins with `D1` followed by any other byte (`D1 03 …`, `D1 FF`, a memo or another protocol's payload that happens to start with `0xD1`) is not a `0xD1` output, has no Dalkanes effect, and does not make the transaction ambiguous. (0.5.0 and earlier classified any first push beginning `D1`; one byte of magic made every such memo burn the transaction's parcels.) Vectors: `parcel.json` `empty_pushdata1_*`, `empty_pushdata2_*`, `memo_starting_d1_*`, `pushdata1_*_running_past_the_end_*`, `unknown_version`. A transaction carries at most one Dalkanes message:

- **No `0xD1` output:** no call. Input parcels move to the first non-`OP_RETURN` output (§16).
- **Exactly one, and it decodes** as a version `0x01` call (forms A–C above, cellpack §5.2) or a version `0x02` message (§16.1): that message applies.
- **Exactly one that does not decode** (a bad cellpack, a truncated push, a form that is none of A–C or A′–C′, a version `0x02` body that breaks §16.1), **or more than one `0xD1` output:** the transaction is ambiguous. No call runs, there is no receipt, and every input parcel burns.

The output is classified first, by its first push alone; decoding comes second. So a second `0xD1` output makes the transaction ambiguous even when it would not decode, and an `OP_RETURN` whose first push is not a `0xD1` push as defined above (another protocol's carrier, a memo, or `D1` only in a later push) is not a `0xD1` output at all.

An output whose `scriptPubKey` does not begin with `0x6a` is never a `0xD1` output, even when it is unspendable for another reason: `00 6a …` (an `OP_0` before `OP_RETURN`) is an ordinary output. It can hold a parcel (§16), although nobody can spend it, so a parcel sent there is lost; wallets SHOULD NOT build one.

Coinbase transactions are processed like any other. A coinbase may carry a call; it never has a verified sender (§6.5), because its input 0 spends nothing and its `scriptSig` is not a signature. A coinbase output can receive a parcel; spending it waits for coinbase maturity like any coinbase output.

Encoders MUST emit form A. Dogecoin Core relays by default only one `OP_RETURN` output of at most 83 script bytes, which is an 80-byte payload. So a relayable call has a cellpack of **at most 78 bytes**. A larger call is valid Dalkanes if a miner includes it, but it will not relay through default nodes.

### 5.2 Cellpack

A cellpack is a sequence of unsigned LEB128 integers, each decoding to a value of at most 128 bits:

```
target_block  target_tx  fuel  n_inputs  input[0] … input[n_inputs-1]
```

Decoding rules:

- **Varints.** A varint is at most 19 bytes. A truncated varint, a 19th byte with the continuation bit set, or a 19th byte whose low 7 bits exceed `0x03` (a value past 2^128 − 1) makes the cellpack invalid. Non-minimal encodings that still fit are accepted; writers SHOULD emit minimal ones.
- **Ranges.** `target_block` MUST be ≤ 2^64 − 1 and `target_tx` ≤ 2^32 − 1, or the cellpack is invalid. Values are never truncated.
- `n_inputs` MUST be ≤ 256, compared on the full decoded value. Otherwise the cellpack is invalid. Every listed input MUST be present.
- `fuel` above 2^64 − 1 saturates to 2^64 − 1 (it is clamped to `MAX_FUEL` anyway, §6.2).
- Bytes after the last input are ignored.
- `fuel` is the caller's requested fuel. See §6.2.

If the cellpack is invalid, the transaction has no Dalkanes effect and gets no receipt.

### 5.3 Calldata

The **calldata** passed to the guest is the inputs, each as a 16-byte little-endian u128, concatenated. Its length is `16 × n_inputs`. By convention `input[0]` is an opcode (§13).

### 5.4 Target resolution

A call in transaction `j` of block `H` can see a contract deployed in an earlier block, or deployed in block `H` by a transaction with index ≤ `j` (so a transaction can deploy and call the same contract). If no visible code exists for `(target_block, target_tx)`, the call is ignored and gets no receipt. The same visibility rule applies to targets of nested calls (§7.6).

## 6. Execution

### 6.1 Ordering and state visibility

Within a block, indexers MUST apply effects in this order:

1. Deploys, in the order the inscriptions indexer reveals them.
2. Calls, in transaction-index order.

**Sequential visibility.** Calls execute one at a time in transaction-index order. Each call sees the state left by every earlier call in the same block: storage, ledger balances, and same-block deploys subject to §5.4. Equivalently, a block's calls produce the same state as committing each call before running the next. The reference keeps an in-block overlay in front of the database and commits the block atomically.

### 6.2 Fuel

- `MAX_FUEL` = **5,000,000** per top-level call. It is a constant; there is no operator override.
- Fuel granted = `max(1, min(fuel, MAX_FUEL))`.
- Instruction fuel is the default fuel schedule of **`wasmi` 1.1.0** with `consume_fuel` enabled. The interpreter version is part of this spec: the reference pins the exact versions (`wasmi`, `wasmi_core`, `wasmi_ir` and `wasmi_collections` `=1.1.0`, and the validator `wasmparser` `=0.239.0`), and changing any of them is a rule change (§2.1). Another implementation MUST reproduce wasmi 1.1.0's fuel accounting exactly; §6.2.1 lists what that means.
- **Interpreter configuration.** The reference sets every `wasmi` 1.1.0 option explicitly and tests the result:
  - proposals `mutable-global`, `saturating-float-to-int`, `sign-extension`, `multi-value`, `bulk-memory`, `reference-types`, `tail-call` and `extended-const` **on**;
  - `floats`, `memory64`, `multi-memory`, `custom-page-sizes`, `wide-arithmetic` and `simd` **off**. A module that contains any floating-point instruction or type, a 64-bit memory or a second memory fails to decode. (The reference refuses to run at all if a build turns SIMD on.);
  - stack limits: recursion depth 1,000, value stack 1,000 to 1,000,000 cells, 2 cached stacks; `EnforcedLimits` none;
  - compilation mode **eager**: the whole module is validated and every function body is translated when the module is loaded, before any fuel is set. wasmi 1.1.0 charges translation fuel only in its lazy modes, so under eager compilation **no translation fuel is ever charged**, and the fuel a call uses does not depend on whether an indexer compiled that module before, in this frame or another. Loading is paid for by the code fee below. (0.5.0 used lazy translation, which charged each function's translation to the frame that first called it; with an engine shared between frames that made fuel depend on history.)
  - **locals**: a function whose parameters plus declared locals exceed **1,024** fails to decode (checked when the module is loaded, before translation). wasmi zeroes every local on each call, which no fuel pays for; the cap bounds that work to 1,024 cells per call, already covered by the fuel of the call instruction plus the frame's code fee. wasmi 1.1.0 itself refuses about 32,000.
- **Resource limits.** Each frame's store has these limits, checked by the interpreter before it allocates:

  | Limit | Value | On breach |
  | --- | --- | --- |
  | Linear memory size | 33,554,432 bytes (32 MiB, 512 pages) | Initial size over it: instantiation fails, `fuel_used` = the code fee. `memory.grow` past it returns −1 (no trap) and charges nothing |
  | Table size | 65,536 elements | Initial: instantiation fails. `table.grow`: returns −1 |
  | Memories / tables / instances per frame | 1 / 1 / 1 | Instantiation fails |

  A successful `memory.grow` charges wasmi's copy fuel for the new bytes (1 per 64 bytes). *(Informative: alkanes-rs caps a contract's memory at 43,554,432 bytes, `src/vm/instance.rs`. 32 MiB is the next power of two below it, at least 30 times what any canonical build declares, and keeps a full call tree, depth 0–8 or nine frames, under 288 MiB. Without a cap a module could declare 65,536 pages, 4 GiB, which the indexer would allocate before any fuel is charged.)*
- **Code fee.** Every frame, top level and nested, pays **8 fuel per byte of its code** before its module is decoded. The frame's fuel is set to `grant − fee`, and `fuel_used` includes the fee at every exit. If the fee exceeds the grant, the frame fails with `out of fuel` and `fuel_used` = the grant, without decoding. *(Informative: eager loading measured 63–275 ns per code byte in the reference, and instruction fuel about 6 ns per unit; 8 per byte keeps a load within the same order of cost as the fuel it is billed. The largest canonical build, Doge Orbital at 18,229 bytes, pays 145,832, more than the 100,000 per-message floor: a Doge Orbital pull must ask for more fuel than that in its cellpack, and cannot run on the floor alone.)*
- **Initial memory fee.** After the module is decoded, and after the locals cap and the 32 MiB cap are checked, each frame pays **1,024 fuel per page** of initial linear memory above **16 free pages** (1 MiB). If that fee exceeds what is left of the grant, the frame fails with `out of fuel` and `fuel_used` = the grant, without instantiating. A memory of 512 pages pays 507,904. *(Informative: 1,024 per 64 KiB page is wasmi's own `memory.grow` price, 1 per 64 bytes, so declaring memory costs what growing to it costs. Instantiating 512 pages took 42.6 ms in the reference against 0.17 ms for one page. Every canonical build and template declares 1 to 4 pages.)*
- Host functions charge the extra fuel listed in §7. If a host charge exceeds the remaining fuel, that is a fatal host error (§6.4): the frame traps at once.
- **Block budget.** `BLOCK_FUEL_BUDGET` = **100,000,000** per block, `MIN_MESSAGE_FUEL` = **100,000** and `FLOOR_POOL` = **10,000,000** per block. All are constants; there is no operator override. Let `R` be the budget left before a call (100,000,000 at the first call in the block) and `P` the floor pool left (10,000,000 at the first call). For each call whose target exists (§5.4), in transaction-index order:
  - `want` = `max(1, min(fuel, MAX_FUEL))`;
  - fuel granted = `min(want, max(R, min(MIN_MESSAGE_FUEL, P)))`;
  - if the grant is 0 (both `R` and `P` are spent), the call is **refused**: it does not run, its receipt is `ok: false`, `fuel_used` 0, empty return data, error `block fuel budget exhausted`, and a deposit is handled as for a failed call (§16.3);
  - otherwise, after the call, the fuel it used is paid from `R` first and the rest from `P`: `from_R = min(R, fuel_used)`, `R` ← `R − from_R`, `P` ← `max(0, P − (fuel_used − from_R))`.
  - So while the floor pool lasts, a call is not refused for an empty budget: it can use up to 100,000 fuel, enough for every Pack, Proof and fair-launch claim (§17–§20). A pull that §20.1 refuses is not executed and does not touch `R` or `P`.
  - Deploys, and messages that produce no receipt (§10), do not touch `R` or `P`. Nested calls draw from their top-level call's grant, not separately.
- Above the floor the budget is first come, first served in transaction order; there is no split by transaction size. The worst-case fuel of a block is 110,000,000. Vectors: [vectors/block-fuel.json](vectors/block-fuel.json).
- *(Informative: why the floor, and why a pool.)* Without the floor, twenty early transactions that each ask for `MAX_FUEL` and loop until they trap leave `R` = 0, and every later call in that block, including every claim, fails. The floor keeps ordinary calls working in such a block. Without the pool (0.5.0), the floor made a block's fuel unbounded: thousands of cheap calls could each burn 100,000 after the budget was spent. The pool keeps a hundred floors per block, which is more claims than a block has carried, and bounds the block at 110,000,000.
- **Block storage cap.** The storage bytes a successful top-level call wrote (§7.1, counted over its whole call tree) are added to a per-block total. A call whose bytes would take that total past **4,194,304** (4 MiB) fails: receipt `ok: false`, error `block storage cap`, with its `fuel_used` and return data, no state change, deposits refunded (§16.3). Failed calls do not add to the total. This check runs after the landing check (§16.3) and before a print birth is recorded (§20.1). *(Informative: 4 MiB is 64 calls at the per-call cap; a canonical claim writes under 200 bytes.)*

### 6.2.1 What wasmi 1.1.0 does *(normative)*

These are the interpreter behaviours that fuel results depend on. A second engine MUST match them; the reference gets them from the pinned wasmi.

- **Instruction fuel is counted on wasmi's IR, not on Wasm instructions.** wasmi translates each function into its own register-machine instructions (several Wasm instructions often become one, and some become none) and charges **1 per IR instruction**, loads, stores, calls and instance instructions included (`FuelCosts` default: base 1, 64 bytes per fuel). Matching the figures therefore needs wasmi 1.1.0's translator (`wasmi_ir` 1.1.0); this spec does not restate it, and a second engine either embeds that translator or reproduces it instruction for instruction.
- **Charged per basic block, up front.** The fuel of a straight-line run of IR instructions is charged when the run is entered, before its first instruction executes. A charge that does not fit traps **before** any instruction of that run executes, and takes nothing: `fuel_used` is what had been consumed before it. This is why a frame that loops until it runs out typically reports a figure a little below its grant.
- **Copy fees,** on top of the instruction's own cost, always rounded down: `memory.grow`, `memory.copy`, `memory.fill` and `memory.init` charge `floor(bytes / 64)` (1,024 per page grown); `table.grow`, `table.copy`, `table.fill` and `table.init` charge `floor(elements / 8)`; a call, a `return` and a multi-value copy that move `v` values charge `floor(v / 8)`.
- **Grow with too little fuel.** When `memory.grow` or `table.grow` would succeed but its fee does not fit, the frame traps out of fuel and the fee is not taken. When the grow is refused (past the 32 MiB or 65,536-element cap, §6.2), it returns −1 and charges no fee.
- **Stack limits.** At most 1,000 wasm call frames are live in one Dalkanes frame (host imports do not count; a nested Dalkanes call runs in its own instance with its own stacks). The value stack holds at most 1,000,000 cells of 8 bytes; a called function reserves the cells wasmi's translator assigns it (its parameters, its locals and its temporaries). Exceeding either traps.
- **Translation.** No fuel for translation (eager compilation, §6.2). A module wasmi cannot translate fails to decode: `fuel_used` = the code fee.

The fuel figures in the vectors ([vectors/profile2.json](vectors/profile2.json), [vectors/host-abi/cases.json](vectors/host-abi/cases.json), [vectors/mainnet-receipts.json](vectors/mainnet-receipts.json)) are what an implementation checks itself against.

### 6.3 Steps

For each call, an indexer MUST:

1. Read state lazily as the guest asks for it. There is no cap on how many keys a contract has; only the per-frame write cap (§6.4) applies.
2. Instantiate the module with only the `env` imports in §7. Importing anything else, failing validation, or lacking an exported `memory` or `__dalk_execute (i32, i32) -> i32` export makes the call fail. A start function, if present, runs under the same fuel.
3. Write the calldata into exported `memory` at offset **`0x1000`** (4096). If memory is too small, the call fails.
4. Invoke `__dalk_execute(0x1000, calldata_len)`.
5. The call **succeeds** if and only if the export returns `0`, did not trap, and no fatal host error occurred. Then commit, atomically, every contract's staged storage writes under that contract's own id (the target's and those of contracts reached through `call`, §7.6) and the staged ledger writes.
6. Otherwise, including a non-zero return, a trap or running out of fuel, discard every staged write.
7. Record a receipt (§9) on both success and failure.

`fuel_used` = granted fuel minus remaining fuel, at every exit once fuel has been granted: guest return, trap, and also instantiation or start-function failure, a missing `memory` or `__dalk_execute` export, and a failed calldata write. A start function's consumption is therefore always reported. Granted fuel includes the code fee and the initial memory fee (§6.2), so a module that fails to decode reports `fuel_used` = the code fee. An out-of-fuel trap is a trap, and its `fuel_used` is whatever wasmi 1.1.0 actually consumed plus those fees: wasmi traps when the next charge does not fit, without taking the remainder, so `fuel_used` can be a little below the grant (a frame that loops until it traps typically ends 1 short). The block budget (§6.2) is reduced by that figure. A nested child's `fuel_used` is computed the same way and is deducted from its caller (§7.6).

A frame that traps, by any cause, has **empty return data** (`return_hex` = `""`), whatever `return_data` had set before the trap. A frame that returns a non-zero status keeps the return data it set.

**The host cannot allocate.** If an indexer cannot allocate memory that a frame is entitled to under §6.2 (its initial memory, a `memory.grow` or `table.grow` within the caps, or host buffers), it MUST stop indexing at that block, without recording a receipt, a −1 or a failed instantiation. The outcome is then not decided by the rules but by the machine, so it must not enter the state. The reference panics there.

### 6.4 Fatal host errors

A fatal host error traps the frame **inside the import**: the guest runs no further instruction, the charge that did not fit is not taken, and `fuel_used` is what the frame had used before the import. The frame has failed as with any trap (§6.3): no return data, every staged write discarded. A nested child that hits one fails, and its caller sees −1 (§7.6). The fatal host errors are:

- a host charge (§7) larger than the remaining fuel, including the nested-call base charge;
- staging a 513th distinct storage key in one frame (§7.1);
- storage writes over **65,536** bytes in one call tree (§7.1).

(0.5.0 and earlier recorded the error, returned the import's error value and let the guest run on until it returned; the result was a failure either way, but the fuel and return data differed.)

### 6.5 Context values

| Value | Top-level call |
| --- | --- |
| `alkane_block` | Height of the block being indexed |
| `alkane_tx` | Index of the call transaction |
| `alkane_time` | Block header `nTime` (unix seconds) |
| `alkane_myself_*` | Target AlkaneId |
| `alkane_caller_*` | `0:0`, except a call that births a print (§20): the program it is born from |
| `alkane_value` | Koinu value of the carrier output, see below |
| `alkane_sender` | Verified sender, see below |
| `incoming_*` | Empty list |

**Attached value.** `alkane_value` is the value, in koinu, of the carrier output itself: the `0xD1` `OP_RETURN` output that holds the call (§5.1). That DOGE is provably burned. No other output counts. Most calls carry 0.

> **Security note.** A contract never receives or controls DOGE. `alkane_value` proves the caller burned that much with the call, nothing more; any payout a contract makes is a host-ledger balance (§8), never DOGE. Dogecoin Core relays `OP_RETURN` outputs with a non-zero value under default policy, but wallets may refuse to build them.

**Verified sender.** The sender is `HASH160(pubkey)`, the 20-byte payload of a Dogecoin P2PKH address, when input 0 of the call transaction meets **every** rule below. Otherwise there is no sender. The rules are stated in full here and do not depend on any library's parser.

1. **Input.** The transaction is not a coinbase, and input 0's previous output is not null. (A coinbase never has a sender.)
2. **Pushes.** The `scriptSig` is exactly two direct pushes and nothing else: one byte `L1` in `0x01`–`0x4b`, then `L1` bytes `sig`, then one byte `L2` in `0x01`–`0x4b`, then `L2` bytes `pubkey`, ending exactly at the end of the script. `OP_PUSHDATA1`, `OP_PUSHDATA2` and `OP_PUSHDATA4` are not accepted, nor are `OP_0`, `OP_1`–`OP_16`, a third push or any trailing byte. (Dogecoin Core's standardness requires minimal pushes, and a DER signature and a key are always under 76 bytes, so every standard P2PKH spend has this form.)
3. **Hash type.** The last byte of `sig` is exactly `0x01` (`SIGHASH_ALL`). Every other byte gives no sender, including `0x81` (`SIGHASH_ALL|ANYONECANPAY`) and bytes such as `0x41` or `0x21` that consensus signs as `ALL`. `SIGHASH_ALL` without `ANYONECANPAY` commits to every input and output, so the signature cannot be lifted into input 0 of another transaction; an `ANYONECANPAY` signature commits to no other input, so whoever sees one can move it into input 0 of a different transaction with the same outputs, and 0.5.0's acceptance of `0x81` made that transaction's call carry the signer's sender.
4. **Strict DER (BIP 66).** The rest of `sig` (without the hash-type byte) is `30 len 02 lenR R 02 lenS S`, where: the total is 8 to 72 bytes; `len` = total − 2; `lenR` ≥ 1, `lenS` ≥ 1, the byte before `R` and the byte before `S` are `02`, and `lenR + lenS + 6` = total; `R` and `S` are not negative (first byte < `0x80`) and have no unnecessary leading zero (a leading `0x00` only when the next byte is ≥ `0x80`). This is Dogecoin Core's `IsValidSignatureEncoding`, applied to the signature without its hash-type byte.
5. **Values.** `R` and `S`, as big-endian integers, are in `[1, n − 1]` where `n` is the secp256k1 group order, and **`S` ≤ `n / 2`** (low-S, Dogecoin Core's standardness rule `SCRIPT_VERIFY_LOW_S`). A high-S signature is rejected, not normalised.
6. **Key.** `pubkey` is 33 bytes beginning `02` or `03`, or 65 bytes beginning `04`, and is a point on the curve. Hybrid keys (`06`, `07`) and every other length or prefix are rejected.
7. **Signature.** ECDSA verification of `(R, S)` with that key succeeds over the legacy sighash for input 0 with hash type `0x01` and script code exactly `76 a9 14 ‖ HASH160(pubkey) ‖ 88 ac`. Implementations MUST NOT remove `OP_CODESEPARATOR` (`0xab`) bytes from inside its 20-byte push; a pubkey hash can contain `0xab`, and deleting it changes the sighash and loses the sender.

The sender is not checked against the output input 0 spends: the indexer need not look the previous output up. `SIGHASH_ALL` commits to every output, including the carrier, so only the key holder can make a call that names them. Vectors: [vectors/sender.json](vectors/sender.json): a mainnet Howl claim whose hash contains `0xab`, `0x01` with a compressed and an uncompressed key, and negative cases for `0x81`, `0x41`, `0x21`, a hybrid key, `OP_PUSHDATA1`/`2`/`4` pushes, a trailing push, high S, non-strict DER and a coinbase. A nested call never has a sender.

**Incoming parcels.** A version `0x01` call sees an empty list. A version `0x02` call sees the deposits routed into it (§16). Simulations may supply a list either way.

### 6.6 Determinism requirements

- The interpreter MUST be deterministic and MUST NOT expose clocks, randomness, network or filesystem access.
- Floating-point instructions and types are not available: a module that uses them fails to decode (§6.2).
- Execution MUST NOT depend on a contract's code hash, with one exception: whether a call to a print program births a print (§20.1). That test compares the SHA-256 of the deployed wasm with the hashes published in §24.

## 7. Host ABI (`env` module)

Pointers and lengths are passed as `i32`.

- **Pointers are unsigned.** A pointer is the `i32` reinterpreted as an unsigned 32-bit offset into the frame's linear memory: `-4` is offset 4,294,967,292. An access `[p, p + n)` is in bounds only when `p + n` ≤ the memory's current size in bytes, computed without overflow. A pointer is never clamped. An out-of-bounds access is not a trap: the import returns its error value (−1, 0 for `verify_schnorr` and the `ledger_mint`/`ledger_transfer`/`parcel_*` imports, nothing for void imports), as listed below.
- **Lengths.** A negative length is treated as 0. Length caps are applied to that value.
- **Ids** passed as `i64` MUST satisfy `block ≥ 0` and `0 ≤ tx ≤ 2^32 − 1`; otherwise the import returns its error value (−1 for `ledger_get`, `staticcall` and `call`; 0 for `ledger_mint`, `ledger_transfer` and `parcel_send`). Ids are never clamped or truncated.
- **Order.** Every import that charges fuel does its work in this order, and stops at the first step that fails:
  1. **Size caps** that the table below says cost nothing (`storage_get` key over 256, `storage_set` key over 256 or value over 4,096): return the error value or nothing, no charge.
  2. **The charge**, computed from the lengths (capped as the table says) and nothing else. If it does not fit, that is fatal (§6.4): the frame traps and nothing is charged.
  3. **Context checks** (no verified sender, a nested frame for a top-level-only import, an invalid id, a bad account length, a zero amount, a negative `vout`, the balance checks), then the frame's exported `memory` (missing: error value), then the **reads** of guest memory in argument order, then the **writes**. A failure here returns the error value and the charge stays taken.
  4. The effect (stage the write, set return data, append the log, stage the ledger change).

  `return_data` and `log` follow the same order (charge, then the read). §7.6 gives the order for nested calls.
- For a successful `call`, the child's return data is copied out before the child's writes are adopted; if that copy is out of bounds, `call` returns −1 and the child's writes are discarded as if it had failed (§7.6).

### 7.1 Storage

| Import | Signature | Fuel | Behavior |
| --- | --- | --- | --- |
| `storage_get` | `(key_ptr, key_len, out_ptr, out_max) -> i32` | 1,000 + key_len | `key_len` > 256: returns −1, no charge. Reads, in order: the value staged for this contract earlier in the same top-level call (including by nested calls), the stored value as of the start of the call (§6.1), else empty. A missing key reads as empty. Writes `min(len, out_max)` bytes and returns that count. So a missing or empty key returns `0`. |
| `storage_set` | `(key_ptr, key_len, val_ptr, val_len)` | 1,000 + key_len + val_len | `key_len` > 256 or `val_len` > 4,096: silent no-op, no charge. Otherwise charges, reads the key, then the value (out of bounds: no-op, charge kept), then stages the write. A 513th distinct key in this frame is fatal. Then `key_len + val_len` is added to the call tree's **write bytes**; if that total exceeds 65,536 it is fatal. A zero-length value is stored as present-but-empty. |

Storage is per contract. The persistent key is `AlkaneId (12 bytes) ‖ key`.

**Write bytes** count every `storage_set` that reached the staging step in the whole top-level call, nested frames included, and they are not given back when a nested call fails or a `staticcall` discards its writes. A rewrite of the same key counts again. The total of a successful call also counts against the block's storage cap (§6.2).

### 7.2 Output

| Import | Signature | Fuel | Behavior |
| --- | --- | --- | --- |
| `return_data` | `(ptr, len)` | 1 per byte copied | Sets the frame's return data to `min(len, 16384)` bytes. The last call wins. The fee is for `min(len, 16384)` bytes and is charged before the copy. |
| `log` | `(ptr, len)` | 100 + 1 per byte copied | Appends `min(len, 256)` bytes, decoded as lossy UTF-8, to the receipt logs. Charged before the copy. A frame keeps at most **64** entries, counting the entries it adopts from successful `call`s; later entries are charged and dropped. |

### 7.3 Context

| Import | Signature | Fuel |
| --- | --- | --- |
| `alkane_block` | `() -> i64` | 0 |
| `alkane_tx` | `() -> i64` | 0 |
| `alkane_time` | `() -> i64` | 0 |
| `alkane_value` | `() -> i64` | 0 |
| `alkane_sender` | `(out_ptr) -> i32` | 1,000 |
| `alkane_myself_block`, `alkane_myself_tx` | `() -> i64` | 0 |
| `alkane_caller_block`, `alkane_caller_tx` | `() -> i64` | 0 |
| `incoming_count` | `() -> i32` | 0 |
| `incoming_get` | `(i, out_ptr) -> i32` | 0 |

`alkane_sender` charges 1,000, then writes the 20-byte verified sender (§6.5) at `out_ptr` and returns 20. It returns −1, with the charge taken, if there is no verified sender, in a nested call, or if the write is out of bounds.

`incoming_get` writes 32 bytes: `token_block` (u64 LE), `token_tx` (u64 LE, zero-extended), `amount` (u128 LE). It returns 32, or −1 if `i` (read as unsigned, so a negative `i` is out of range) is out of range or the write is out of bounds.

### 7.4 Crypto

| Import | Signature | Fuel | Behavior |
| --- | --- | --- | --- |
| `sha256` | `(ptr, len, out_ptr) -> i32` | 2,000 + 3 per byte hashed | Charges for `m = min(len, 65536)` bytes, then hashes those `m` bytes at `ptr` and writes the 32-byte digest at `out_ptr`. Returns 32, or −1 (charge kept) if the read or the write is out of bounds. |
| `verify_schnorr` | `(msg32_ptr, pk32_ptr, sig64_ptr) -> i32` | 25,000 | BIP-340 verification of a 64-byte signature over a 32-byte message with an x-only key. Returns 1 if valid, else 0. |

A contract that needs authorisation MUST check it itself. It can use `alkane_sender` (§6.5), which ties the call to a Dogecoin key, or have the caller sign a domain-separated message and call `verify_schnorr`. A call without a verified sender is anonymous.

### 7.5 Host ledger

See §8 for the data model. Amounts are passed as two `i64` halves, `amount = (u64)lo | ((u64)hi << 64)`. Account buffers MUST be 1–32 bytes, or the call fails with the error value.

| Import | Signature | Fuel | Behavior |
| --- | --- | --- | --- |
| `ledger_get` | `(token_b: i64, token_tx: i64, acct_ptr, acct_len, out_ptr) -> i32` | 3,000 | Writes the 16-byte LE balance and returns 16, or −1 |
| `ledger_mint` | `(token_b, token_tx, to_ptr, to_len, lo: i64, hi: i64) -> i32` | 3,000 | Returns 0 unless `myself == token` and amount > 0. Adds to the balance, saturating, and returns 1. |
| `ledger_transfer` | `(token_b, token_tx, from_ptr, from_len, to_ptr, to_len, lo: i64, hi: i64) -> i32` | 3,000 | Returns 0 unless `myself == token`, amount > 0, `from` balance ≥ amount, and, when `from` is 12 bytes long, `from` is the executing contract's own id (a token may debit its own sheet but never another contract's). Otherwise returns 1. If `from == to` it stages nothing (the balance is unchanged); else it stages `from_balance - amount` and `to_balance.saturating_add(amount)`. |
| `parcel_mint` | `(vout: i32, lo: i64, hi: i64) -> i32` | 3,000 | Top-level only. Creates `amount` units of the executing contract's own id on `vout`. Returns 1, or 0 when the amount is 0, `vout` is negative, or the call is nested. If `vout` does not exist or is an `OP_RETURN`, the whole call fails when it returns (§16). |
| `parcel_withdraw` | `(vout: i32, lo: i64, hi: i64) -> i32` | 3,000 | Top-level only. Debits this contract's 12-byte account of its own id and pushes those units onto `vout`. Returns 1, or 0 when the balance is short, the amount is 0, `vout` is negative, or the call is nested. If `vout` does not exist or is an `OP_RETURN`, the whole call fails when it returns (§16). |
| `parcel_send` | `(token_b: i64, token_tx: i64, vout: i32, lo: i64, hi: i64) -> i32` | 3,000 | Top-level only. Debits this contract's 12-byte account of `token` and pushes that token onto `vout`. Returns 1, or 0 when the balance is short, the id is invalid, the amount is 0, `vout` is negative, or the call is nested. If `vout` does not exist or is an `OP_RETURN`, the whole call fails when it returns (§16). |

For every ledger and `parcel_*` import the fuel is charged first, so a call that returns 0 or −1 still pays it, and running short is fatal (§6.4). A debit made by `parcel_withdraw` or `parcel_send` is a staged ledger write: it commits only if the call succeeds and passes the landing check (§16). Several `parcel_*` calls may name the same output; the amounts add.

### 7.6 Nested calls

| Import | Signature | Behavior |
| --- | --- | --- |
| `staticcall` | `(tgt_b: i64, tgt_tx: i64, cd_ptr, cd_len, out_ptr, out_max, fuel: i64) -> i32` | Runs the target. Its writes are discarded. |
| `call` | same | Runs the target. On success, its staged writes become part of the caller's staged state. |

Rules for both:

- **Order.** Each step that fails returns −1 at once (except where it says fatal):
  1. depth: a top-level call is depth 0; a nested call from depth ≥ 8 returns −1, **with no charge**;
  2. the **base charge** of 10,000 fuel; running short is fatal (§6.4);
  3. the target id (§7 id rule);
  4. the caller's exported `memory`;
  5. the calldata read: `min(cd_len, 16384)` bytes at `cd_ptr` (a negative `cd_len` is 0);
  6. the target's code, visible under §5.4;
  7. the grant `min(remaining, max(fuel, 0))`; if it is 0 (the caller passed `fuel` ≤ 0, or has nothing left) the child does not run and its code is not loaded;
  8. the child runs; then, if it succeeded, the return-data copy (below).

  From step 3 on, a −1 keeps the base charge.
- The fuel the child uses, including its code and memory fees (§6.2), is deducted from the caller. No frame runs on fuel its caller did not have.
- Calldata is passed raw, not re-encoded.
- Child context: `myself` = target, `caller` = the calling contract, `alkane_block` and `alkane_time` inherited, `alkane_tx` = 0, `alkane_value` = 0, `incoming` empty.
- The child sees everything staged so far in the top-level call: ledger writes, and storage writes for every contract (including its own, from earlier nested calls). Below that it reads state as of the start of the call (§6.1). The target must be visible under §5.4.
- If the target does not exist, or the child fails, the nested call returns −1 and the child has no effect: every storage and ledger write it (and anything it called) staged is undone, restoring the exact staged state from before the call, and its logs are dropped. The fuel it used is still charged.
- On success it writes `min(len, out_max)` bytes of the child's return data to `out_ptr` and returns that count. If that write is out of bounds, the nested call returns −1 and the child has no effect, exactly as if it had failed. Only after a successful copy does a `call` keep the child's writes and logs. The caller frame's pending return data is replaced by the child's, until the caller sets its own.
- Storage writes are staged per contract: a child's writes always belong to the child's own id, and the caller's to the caller's. On a successful `call` the caller adopts the child's staged state; after a `staticcall`, a failed child, or a failed return-data copy, the child's writes are discarded. *(Informative: the reference shares one staged state across the call tree and keeps an undo journal per nested frame, so a nested call costs no copy of the parent's writes.)* Each frame has its own 512-distinct-key write cap (§6.4). Everything staged commits only if the top-level call succeeds (§6.3).

## 8. Host ledger

The host ledger is one global map:

```
key   = token AlkaneId (12 bytes) ‖ account (1–32 bytes)
value = balance, u128 little-endian (16 bytes)
```

- A zero balance is the same as an absent key. Indexers SHOULD delete zero entries.
- Only contract `T` can mint or transfer balances under token `T`. Contracts can read any balance.
- A 12-byte account is a contract's sheet: what was deposited into that contract (§16). `T` can debit a 12-byte account only when it is `T`'s own id. So a token cannot pull its units back out of a pool or any other contract that holds them. This matches Bitcoin Alkanes, where a contract moves what was deposited into it, not every holder's balance. Shorter and longer accounts are the token's own to define.
- **Account bytes are opaque.** The protocol does not tie them to Dogecoin addresses, keys or UTXOs. A token contract defines what an account is, and MUST enforce who can move it. A token whose `transfer` takes `from` from calldata without an authorisation check lets anyone move anyone's balance.
- *(Informative)* The reference token template (`dalkanes-token-v1`) uses the 20-byte verified sender (§6.5) as the account, so an account is a Dogecoin P2PKH address and only its key can spend it. Accounts are passed in calldata as two cells, bytes 0–15 as a u128 and bytes 16–19 as a u32, both little-endian.

## 9. Receipts

A receipt is recorded for every call whose target exists (§5.4), keyed by txid. Its fields are in [schemas/call-receipt.schema.json](schemas/call-receipt.schema.json): `txid`, `height`, `target`, `ok`, `fuel_used`, `return_hex`, `error`, `logs`, and `born` for a print pull (§20). A version `0x02` message with no call, or whose target has no code, gets no receipt.

`ok`, `fuel_used`, `return_hex` and `born` are consensus-relevant. Two indexers MUST agree on them. `error` strings and `logs` are diagnostic and MAY differ in wording.

*(Informative)* The reference also stores `tx_index`, `time`, `version`, `inputs`, `sender`, `value`, `deposits` and `outgoing` on each receipt, so explorers can show who called, what they burned, and what landed where without re-reading the transaction. These are derived from the transaction and the outcome; they are not consensus and older receipts omit them.

## 10. Invalid and no-op messages

Dalkanes has no cenotaphs for DOGE. A malformed `0xD1` message does not move DOGE. An output parcel is different: a malformed or doubled `0xD1` message burns every parcel on the inputs (§5.1, §16).

| Situation | Result |
| --- | --- |
| No `0xD1` output | Not a call; input parcels move to the first non-`OP_RETURN` output |
| One `0xD1` output that does not decode (wrong version byte, bad cellpack, truncated), or two or more `0xD1` outputs | Not a call, no receipt; input parcels burn |
| Cellpack fails §5.2 | No effect, no receipt; input parcels burn (a `0xD1` output that does not decode) |
| Target has no code | No effect, no receipt |
| Below activation height | No effect, no receipt |
| Instantiation error, trap, out of fuel, non-zero status, fatal host error | Receipt with `ok: false`, no state change |
| Block fuel budget spent (§6.2) | The call runs on the 100,000 per-message floor while the block's floor pool lasts; after that, receipt `ok: false`, `fuel_used` 0 |
| Block storage cap reached (§6.2) | Receipt `ok: false`, no state change |
| Call returns `0` but names a parcel output that is missing or an `OP_RETURN` (§16) | Receipt with `ok: false`, no state change, deposits refunded |
| Version `0x02` message with no call | No receipt; edicts and pointer route the parcels; a deposit edict goes to the pointer (§16.3) |
| Version `0x02` call whose target has no code | No receipt; parcels routed, deposits refunded to the pointer (§16.3) |
| Version `0x02` call that fails | Receipt with `ok: false`; parcels routed, deposits refunded to the pointer (§16.3) |
| Pointer or edict names a missing or `OP_RETURN` output | That amount burns; the rest of the message applies |
| Deploy that fails §4.2 | Ordinary inscription, no contract |

The Dogecoin transaction itself is always valid or invalid by Dogecoin's own rules. DOGE moves as the transaction says, whatever happens to the Dalkanes message.

## 11. Reorgs

- Dalkanes state SHOULD be fully determined by the active chain plus the pinned replay profile.
- When a block is disconnected, an indexer MUST restore the state to exactly what it was before that block was applied. That means removing code and metadata deployed in the block, removing its receipts, and restoring every storage and ledger entry it changed, including deleting entries it created. A storage key holding an empty value is present, not absent: it MUST be restored as present and empty, and a key that was absent MUST be deleted. *(Informative: the reference records the keys that were absent before the block separately from their prior values. Undo records written by reference builds before v0.3 lack that list and fall back to treating an empty prior value as absent.)* Ledger entries are never stored as zero (§8), so for them an empty prior value means absent.
- Parcels are state too: a disconnected block's spent outputs get their parcels back, the outputs it created lose theirs, and print ids it bore (§20) are removed with their code and metadata. Any derived index an indexer keeps from that state (per-address history, a listing of print slots) MUST be restored with the block, the same as the storage and ledger keys it was built from.
- A block's Dalkanes effects MUST be committed atomically with the indexer's record of having processed that block.

*(Informative)* Dogecoin targets a block about every 60 seconds under merged-mined AuxPoW. Applications SHOULD choose confirmation policies appropriate to reorg risk; this spec does not establish a settlement guarantee.

## 12. Limits (summary)

| Limit | Value |
| --- | --- |
| Code size after inflation | 4 B – 512 KiB |
| Cellpack inputs | ≤ 256 (≤ 78 bytes total for default relay) |
| `MAX_FUEL` per top-level call | 5,000,000 |
| `BLOCK_FUEL_BUDGET` per block | 100,000,000 |
| Distinct storage writes per frame | ≤ 512 |
| Storage key / value | 256 B / 4,096 B |
| Storage bytes written per call tree | 65,536 (key + value of every `storage_set`) |
| Storage bytes written per block | 4,194,304 (successful calls) |
| Floor pool per block | 10,000,000 |
| Parameters + locals per function | 1,024 |
| Free initial memory | 16 pages (1 MiB) |
| Return data | 16,384 B |
| Log entry | 256 B |
| `sha256` input | 65,536 B |
| Nested-call depth | 8 |
| Nested-call calldata | 16,384 B |
| Ledger account | 1–32 B |
| Edicts per parcel message | ≤ 16 (about 8 within the default relay limit) |
| Parcel amount per token per output | 2^128 − 1 (saturating) |
| Pointer / edict output sentinels | `u32::MAX` = no pointer, `u32::MAX − 1` = deposit into the call |
| Per-message fuel floor | 100,000 |
| Linear memory per frame | 32 MiB (512 pages) |
| Table elements per frame | 65,536 |
| Memories / tables / instances per frame | 1 / 1 / 1 |
| Log entries per frame | 64 |

Host fuel: code fee 8 per code byte per frame, initial memory 1,024 per page above 16, storage op 1,000 + 1 per byte, `return_data` 1 per byte, `log` 100 + 1 per byte, `sha256` 2,000 + 3 per byte, `verify_schnorr` 25,000, `alkane_sender` 1,000, ledger op 3,000, nested-call base 10,000.

## 13. Conventions *(informative)*

These come from the ALKANES standard contracts. They make explorers and wallets work across contracts:

| Opcode (`input[0]`) | Meaning |
| --- | --- |
| `0` | initialize (once) |
| `77` | mint |
| `99` / `100` / `101` | name / symbol / total supply (views) |
| `102`–`104` | cap / minted / value per mint (free-mint views) |
| `1000` | data / attributes. On Bitcoin this returns the bytes stored at initialize. A contract already inscribed on Dogecoin names its picture with a project card (§22) |

Fair launch (§17) and Kibble follow that numbering. Howl, Ash, Quiet, Ember, Vigil, Collar, and Bone list theirs in §18.

The `__dalk_execute` status codes other than `0` are contract-defined. A receipt records a non-zero status as `error: "status N"`. The canonical builds (§17–§21) use these:

| Status | Fair launch (§17) | Pack and beside it (§18) | Pool (§19) | Proof, Shibkane (§20, §21) |
| --- | --- | --- | --- | --- |
| 1 | — | — | empty calldata | empty calldata |
| 2 | bad calldata | bad calldata | a vout or slippage cell out of range | output index not 0–255 |
| 3 | no verified sender | no verified sender | — | no verified sender |
| 4 | could not place the coins on that output | could not place the coins on that output | — | could not place the print |
| 5 | this sender already minted | this sender already claimed | deposit does not match the op | already pulled |
| 6 | cap reached | supply is gone | amounts refused (too small, empty pool, past 63 bits) | — |
| 7 | storage read failed | this block already claimed | result below the caller's minimum | — |
| 8 | — | a deposit was attached; send a bare call | the pool could not pay out | — |
| 9 | unknown opcode | — | unknown opcode | unknown opcode |
| 10 / 11 | — | still locked / nothing is locked (den, Bone) | — | — |
| 12 / 13 | — | ledger move failed / burn short of the claim price | — | — |

The receipt errors `parcel sent to a missing or OP_RETURN output` (§16.3), `block storage cap` and `block fuel budget exhausted` (§6.2) come from the indexer, not the contract. Since 0.5.1 a call is refused for the budget only when the floor pool is spent too.

## 14. Relationship to Bitcoin ALKANES *(informative)*

| Topic | ALKANES (Bitcoin) | Dalkanes (Dogecoin) | Why |
| --- | --- | --- | --- |
| Host for messages | Protostones inside a Runestone (protorunes, protocol tag `1`) | Standalone `OP_RETURN` with `0xD1` | Ðunes (`0xD0`) has no protostone slot. An unknown even tag burns the token inputs. A call on its own byte cannot be parsed as a dunestone. |
| Deploy carrier | Gzipped WASM in a Taproot witness envelope, plus a `[1,0]` / `[3,n]` cellpack | Doginals inscription (P2SH `scriptSig`) | No Taproot or witness on Dogecoin. Doginals is the established data carrier. |
| Contract ids | `[2, n]` by sequence, `[4, n]` reserved, `[5,n]` / `[6,n]` clone | `block:tx` of a deploy. A print pull also uses `block:tx`, of the pull, and runs the inscribed program (§20). | A create transaction cannot carry WASM: Segwit is disabled, and the relayed data carrier is 83 bytes. The clone that fits is a new id whose code is an inscription already on chain. |
| Message size | Bitcoin `OP_RETURN`, much larger since Core 30 | ≤ 80-byte payload (78-byte cellpack) by default relay | Dogecoin Core policy |
| Assets | Protorune balances bound to UTXOs, with edicts, pointer and refund pointer | Version `0x02` parcels bound to outputs, plus the host ledger while a contract holds coins (§16). Not Ðunes. | Own marker and own rules, same UTXO idea. A dunestone has no protostone tag, so the parcel is a `0xD1` message. |
| Caller identity | Context with incoming parcels, plus the full transaction and block (`__load_transaction`, `__load_block`) | `alkane_sender`: the P2PKH key that signed input 0 with `SIGHASH_ALL`; contracts can also verify Schnorr signatures | A signature and key do not fit in a 78-byte cellpack, so the transaction's own signature is the authorisation |
| Runtime | `wasmi` fuel inside the METASHREW WASM indexer | `wasmi` 1.1.0 (pinned) fuel inside a native indexer | Same metering idea, no separate METASHREW process |
| Fuel budget | 100M per block, split by vsize, 90k minimum per message | 5M per call; 100M per block, first come first served in tx order above a 100k minimum per message drawn from a 10M pool (§6.2); every frame also pays 8 fuel per code byte | Same block ceiling and a similar minimum, simpler allocation |
| Contract ABI | `__execute`, `__request_context` / `__load_context`, `__request_storage` / `__load_storage`, `__call` / `__staticcall` / `__delegatecall`, `__returndatacopy`, … | `__dalk_execute(ptr, len)`, plus the `env` imports in §7 | Smaller ABI. ALKANES contracts must be ported. |
| Genesis contracts | DIESEL at `[2,0]` | No hard-coded genesis installation found. Templates are ordinary deploys. | No equivalent bootstrap implementation |
| Activation | Block 880,000 | Mainnet block 6,466,500 (spec constant, §2); testnet not set | |

## 15. Reserved and future work *(informative)*

- A size-weighted split of the block budget (the per-message floor is in §6.2).
- A per-transaction caller context (inputs and outputs) for contracts.
- Sequence ids `[2, n]` and reserved ids `[4, n]`. A print clone is specified in §20. Bitcoin's factory path that carries new WASM in the create transaction does not fit this chain.
- Module validation at deploy.
- Publishing the testnet activation height (§2).

## 16. Output parcels (version `0x02`)

Version `0x01` remains a contract call and is not a parcel message. Version `0x02` is a parcel message. It is its own `OP_RETURN` payload, not a tag inside a dunestone. Ðunes keep their own rules. An unknown even tag in a dunestone still burns that dune's inputs.

A **parcel** is an amount of one Dalkane bound to one transaction output. An output can hold parcels of several tokens; per token the amounts add, saturating at 2^128 − 1. An `OP_RETURN` output (one whose `scriptPubKey` begins with `0x6a`) never holds a parcel. Every other output can, including an empty or non-standard script. A parcel moves only when its output is spent.

### 16.1 Message format

The message is the `0xD1` output of §5.1 in one of two push forms:

| Form | Pushes after `OP_RETURN` | Body |
| --- | --- | --- |
| A′ (canonical) | one push `D1 02 ‖ rest`, then any further pushes, which are ignored | push[0][1..] |
| C′ | push `D1`, push `02 ‖ rest`, then any further pushes, which are ignored | push[1] |

Encoders MUST emit form A′. Unlike call form A, form A′ tolerates trailing pushes. The version byte must begin the push that carries the rest: `D1`, `02`, `rest` as three pushes does not decode. Push parsing is §5.1.

The body is the version byte and then these LEB128 fields, each read with the varint rules of §5.2:

1. Version byte `0x02`.
2. **Pointer.** `u32::MAX` (4,294,967,295) means no pointer. `u32::MAX − 1` (4,294,967,294) means the call's deposit (§16.3). Any other value is an output index. A value above `u32::MAX` does not decode.
3. **Edict count**, at most 16. A larger count does not decode.
4. **Each edict:** token block (≤ 2^64 − 1), token tx (≤ 2^32 − 1), amount (u128), output (≤ 2^32 − 1). A value out of range does not decode. Amount `0` means the rest of that token. Output `u32::MAX − 1` deposits into the call. Output `u32::MAX` is not the no-pointer sentinel here: it names an output that does not exist, so the amount burns (§16.2).
5. **Has call:** `0` or `1`. Any other value does not decode. If `1`, a cellpack (§5.2) follows and must decode.

Every field must be present. Bytes after the last field (after the cellpack, or after a has-call of `0`) are ignored. A body that does not decode makes the transaction ambiguous (§5.1): no call runs and every input parcel burns.

At the default 80-byte relay limit a message carries roughly eight edicts at current block heights; sixteen fit only in a larger, non-relayed carrier.

Vectors: [vectors/parcel.json](vectors/parcel.json) (`messages`, `scripts`).

### 16.2 Routing

An indexer gathers every parcel on the inputs, in input order, merging amounts of the same token, and removes them from the spent outputs. It then assigns them by the transaction's message (§5.1):

- **No parcel message** (no `0xD1` output, or a version `0x01` call): everything goes to the first output that is not an `OP_RETURN`. If every output is an `OP_RETURN`, it burns. This is the Runes rule: an ordinary wallet can consolidate without destroying the asset. The cost is that a plain payment from a parcel output hands the parcel to that output, often the payee. Wallets SHOULD guard parcel outputs as they guard inscription postage.
- **Ambiguous** (§5.1): everything burns.
- **A version `0x02` message:**
  1. Edicts run in order. An edict for a token the inputs do not carry, or one already used up by earlier edicts, does nothing. Otherwise it takes `amount`, or what is left if `amount` is 0 or larger than what is left.
  2. What an edict takes goes to its output. Output `u32::MAX − 1` deposits it into the call (§16.3). An output that does not exist or is an `OP_RETURN` (any `OP_RETURN`, not only the carrier) burns it.
  3. Whatever the edicts did not take goes to the pointer, by the same rule. No pointer burns it.

There is no "split across all outputs" edict. Runes treats an edict output equal to the number of outputs as an even split; here that index is a missing output, and the amount burns.

Vectors: [vectors/parcel.json](vectors/parcel.json) (`routing`).

### 16.3 Deposits and the call

Deposits are the amounts routed to `u32::MAX − 1`, by edicts or by the pointer, merged per token.

- A deposit is credited to the called contract's host-ledger sheet (§8: account = the contract's 12-byte id) only when the call succeeds and passes the landing check below. The call sees the deposits through `incoming_count` / `incoming_get`, one entry per token.
- If there is no call, the target has no code (§5.4), the call fails, or a print birth is refused (§20), the deposit goes to the pointer when the pointer names an output that can hold it, and otherwise burns. A pointer of `u32::MAX − 1`, or no pointer, cannot hold it, so in those cases a refund burns.
- When the call runs, `alkane_value` is the koinu on this `0xD1` output (§6.5).

Routing happens before the call executes, in the same transaction. Parcels a successful call creates are added afterwards.

`env.parcel_mint(vout, amount_lo, amount_hi)` on a successful top-level call creates `amount` units of the called alkane on that output. The reference template `dalkanes-utxo-token-v1` exposes this as opcode `77` with cells `(77, vout, amount)`. `env.parcel_withdraw` does the same for units of the called alkane already on the contract's own account. `env.parcel_send` does it for any token that account holds, which is how a pool pays the other leg of a swap.

**Landing check.** A contract cannot see the transaction's outputs. So when a call returns `0`, the indexer checks every output that `parcel_mint`, `parcel_withdraw` or `parcel_send` named. If any of them does not exist or is an `OP_RETURN`, the call fails: receipt `ok: false` (error `parcel sent to a missing or OP_RETURN output`), with the fuel it used and its return data, no state change, and any deposit refunded as above. Units are never silently dropped, and a one-per-sender mint is not spent on an output that cannot hold it.

Spending an output that holds a parcel in a transaction with only a version `0x01` call moves the parcel to the first non-`OP_RETURN` output, and the call still runs. Such a call cannot deposit the parcel; that takes a version `0x02` message.

### 16.4 Sending part of a balance *(informative)*

There is no transfer inscription and no account balance to debit. A wallet's balance is the sum of the parcels on the outputs it controls, and a send is one ordinary transaction that spends some of those outputs and says where each amount goes. To send 4 of a token from a coin holding 16:

| | Inputs | Outputs |
| --- | --- | --- |
| 0 | the coin holding 16 | `OP_RETURN` parcel message: pointer `2`, edict `(token, 4, 1)` |
| 1 | DOGE for the fee, holding no parcels | recipient's address, dust value: receives 4 |
| 2 | | sender's own address, dust value: receives the other 12 by the pointer |
| 3 | | sender's DOGE change |

The edict sends 4 to output 1. The pointer sends everything the edicts did not take, here the other 12, to output 2. Any other token on the spent coins also follows the pointer, so it stays with the sender. Vector `send_four_keep_the_rest` in [vectors/parcel.json](vectors/parcel.json) is this message for token `6474082:35`: `6a0cd1020201e2928b0323040100`.

| | DRC-20 | Dalkanes |
| --- | --- | --- |
| Balance lives in | the indexer's account table | parcels on outputs |
| Send part of it | inscribe a `transfer` for the amount, then send that inscription | one transaction: an edict for the amount, the pointer for the change |
| Transactions per send | 2 (inscribe, then send) | 1 |
| Several recipients | one transfer inscription each | several edicts in one message |
| Split a coin (for example, to list part of it) | inscribe a transfer for the part | edicts to two of your own outputs |

Wallets SHOULD:

- pick fee inputs that hold no parcels, and check with the indexer before signing (a fee input's parcels follow the pointer, or the first real output when there is no message);
- always set the pointer to an output the sender controls, never "no pointer", unless a burn is the intent;
- keep each parcel output above the dust limit, like inscription postage;
- refuse to broadcast when the parcel message is not the output the wallet built, or when a parcel input was dropped while signing.

### 16.5 Marketplace sales *(informative)*

This is a recommended layout for a marketplace sale of a whole coin, not a consensus rule. A market MAY use a version `0x02` message instead, for example to name the buyer output or to keep some other parcel on the seller's coin from following the item.

§16.2 with no parcel message sends every parcel to the first output that is not an `OP_RETURN`. A sale can therefore carry no `0xD1` output, and the buyer's item output is index 0. The usual postage is 0.001 DOGE, the same landing as a Dune sale with no dunestone.

Dogecoin is legacy P2PKH, so `SIGHASH_SINGLE` commits to an index. The seller signs the listed coin at the index the final sale will use. The recommended slot is index 2, the same as a typical Doginal or Dune sale, with hash type `SIGHASH_SINGLE|ANYONECANPAY` (`0x83`):

```
inputs                             outputs
0  buyer padding                   0  buyer     the parcel, on 0.001 DOGE
1  buyer padding                   1  buyer     the pads, merged
2  seller's listed coin  (0x83)    2  seller    the price, minus any market fee
3+ buyer payment                   3  market fee, when there is one
                                   4… buyer     fresh pads, then change
```

Input 2 and output 2 are the only things the seller's signature covers. A buyer who does not already have two clean padding coins and a payment coin first makes a self-transfer that creates them, then spends those pads as inputs 0 and 1. The buyer signs their own inputs `SIGHASH_ALL`.

> **Security note: the `SIGHASH_SINGLE` bug.** Under the legacy sighash Dogecoin inherits from Bitcoin, a `SIGHASH_SINGLE` signature on an input whose index has **no output of the same index** signs the constant `1` (the digest `01 00 … 00`), not the transaction. Such a signature is valid for that key in **any** transaction, so whoever sees it can spend every coin of that key that is signed the same way. A seller MUST sign `0x83` only at an index where the sale transaction has an output (index 2 above, which always exists), and a market MUST check this before it relays a listing. A wallet MUST refuse to produce a `SIGHASH_SINGLE` signature for an index past the last output. A `0x83` signature in input 0 never gives a sender (§6.5).

A listing is one whole coin. A market SHOULD accept a listing only when:

- the coin is unspent and confirmed, and the indexer has reached its block;
- the coin is at most 0.1 DOGE (with no message, the coin's DOGE goes to the buyer with the parcel);
- the coin carries exactly one Dalkane balance, and a print's amount is 1.

A print is listed under its collection (the program id, `clone_of`), and is still found by its own `block:tx`.

## 17. Fair-launch tokens *(informative)*

A fair-launch token is a contract whose bytecode is the canonical build of a name, a symbol, a cap, and a mint size. The indexer labels it only when rebuilding those parameters produces the same code hash. A file that copies the header and changes the rules does not match.

The rules baked into that build: no premine, one mint per verified sender address, mint size fixed, cap a multiple of that size. Opcode `77` takes the output index only. Views `99`–`103` return name, symbol, minted, cap, and mint size. Units are created with `parcel_mint` on that output.

`POST /api/alkanes/launch/build` accepts those four parameters and returns the deploy body. It does not accept bytecode.

## 18. The Pack *(informative)*

Howl, Ash, and Vigil are three canonical builds. An indexer labels a deploy only when its bytecode hash matches that build. A patched copy is a different contract.

| | Howl | Ash | Vigil |
| --- | --- | --- | --- |
| Supply | 2,048, minted into the contract on the first claim | 1,000 | 1,440 |
| Claim | Opcode `77`, once per sender and once per block. Size is 16, 8, 4, 2, then 1, cutting every 1,440 blocks from the first claim. The call burns 0.01 DOGE per coin (`alkane_value`) | Opcode `77`. One coin per 1,000,000 koinu burned on the carrier, at most 10, once per sender, one mint per block | Opcode `77`, one coin, once per sender, one claim per block |
| What a Ðune cannot do | The supply is born inside the program. A den (opcode `78`) holds a deposit for 1,440 blocks. Rise (opcode `79`) returns it, plus 1 from the treasury when any remain | The mint amount is the DOGE the call destroys. That DOGE is not paid to anyone | After the first claim, the gate is open only for the first 20 blocks of each 1,440-block cycle, and only one claim lands in each of those blocks |

One claim per block is the monopoly limit that does not charge a second price for showing up. A new wallet is still a new claim. It has to wait for its own block. Howl's burn and Ember's rising burn make a pile of wallets destroy DOGE, and that DOGE is not paid to anyone.

Quiet, Ember, Collar, Bone, and Kibble are canonical builds beside the Pack. Quiet's opcode `77` mints `min(16, blocks since the previous claim)`, or 1 on the first claim, cap 1,024. Ember's opcode `77` mints one coin whose burn is `(minted + 1) × 0.01` DOGE, cap 256. Collar's opcode `77` takes exactly one Howl, one Ash, and one Vigil, keeps them, and mints one Collar. The three ids are baked into that bytecode. Bone's opcode `78` locks a Howl deposit for 1,440 blocks and opcode `79` returns it and mints one Bone. Howl's id is baked into that bytecode.

Kibble is the flagship fungible. Bitcoin Alkanes installs DIESEL at reserved id `[2,0]`, and that mint is a race for position in the block. Dogecoin has no reserved id (§14), so Kibble is an ordinary inscription of this build. Opcode `77` mints 10,000 onto the named output, once per verified sender and once per block, until the cap of 432,000,000 (43,200 claims). A missed block stays open for a later claim, so filling the cap takes at least 43,200 blocks and longer when blocks are missed. The call takes no deposit and burns no DOGE. Views `99`–`103` return the name `Kibble`, the symbol `KIBBLE`, minted, the cap, and the mint size.

Opcode `99` is the name and `100` is the symbol on every build in this section. Howl's `101` is the treasury still in the contract: 0 until the first claim mints 2,048 onto the contract, then what remains. `102` is the era since that claim, 0 before it and through the first 1,440 blocks. `103` is the claim size for that era: 16, then 8, 4, 2, then 1. `104` is the coins this sender has in a den, and `105` is the block height when that den unlocks. Both are 0 when there is no verified sender, or nothing is locked. `106` is 1 when this sender has already claimed, and 0 otherwise. Ash's `101`–`103` are minted, the cap 1,000, and 1,000,000 koinu per coin. Quiet's `101`–`102` are minted and the cap 1,024. Ember's `101`–`103` are minted, the cap 256, and the koinu the next mint burns, `(minted + 1) × 1,000,000`. Vigil's `101`–`103` are minted, the cap 1,440, and 1 while the claim window is open. Collar's `101` and Bone's `101` are minted.

`GET /api/alkanes/howl/build`, `/ash/build`, `/vigil/build`, `/quiet/build`, `/ember/build`, and `/kibble/build` return those deploy bodies. Collar and Bone take the baked ids as query parameters. `POST /api/alkanes/preview` runs one of those builds before it is inscribed. None of these routes accept bytecode.

## 19. Pool *(informative)*

A pool is one deploy and one pair. The two token ids are part of the bytecode, built like a fair-launch token from its parameters, so there is no initialisation call anyone could front-run. The legs are in canonical order, `leg0 < leg1` comparing `block` then `tx`, so a pair has exactly one canonical build. The indexer labels a deploy `pool`, with its `pair`, only when rebuilding that pair reproduces the code hash. A patched copy is a different contract.

Bitcoin Alkanes price a swap inside the call, and the protostone carries the alkanes being sold. The amounts here are the edicts. The cellpack carries only the opcode, the output, and slippage limits. An 80-byte payload has no room for a reserve list, and it does not need one.

| Opcode | Cellpack | Edicts |
| --- | --- | --- |
| `3` add | `(3, vout, min_lp)`: the output that receives LP, and the least LP to accept | both legs, deposited into the call |
| `2` swap | `(2, min_out, vout)`: the least to receive, and the output that receives the other leg | one leg, deposited |
| `4` remove | `(4, vout, min0, min1)`: the output that receives both legs, and the least of each | this pool's own LP, deposited |

Views: `99` name, `100` symbol, `101` LP supply, `102` leg0 reserve, `103` leg1 reserve, `104` the pair as four little-endian u64s (`leg0.block`, `leg0.tx`, `leg1.block`, `leg1.tx`). A missing slippage cell reads as `0` (no limit). `vout` must be at most 255. Views and unknown opcodes take no deposit: a call that deposits into one fails, so the deposit goes back to the pointer (§16).

The fee is 30 basis points and stays in the reserves. The first add mints `floor(sqrt(amount0 * amount1)) - 1000` LP and locks 1,000 in the supply; it fails unless the root exceeds 1,000. Later LP is `min(amount0 * supply / reserve0, amount1 * supply / reserve1)`; the excess of the over-supplied leg stays in the reserves, so a wallet SHOULD deposit at the current ratio. A swap pays `reserve_out * f / (reserve_in + f)` with `f = amount_in * 997 / 1000`. Remove pays `reserve * lp / supply` of each leg and accepts only a deposit of the pool's own id; the 1,000 locked LP can never be removed. All divisions floor. Every amount and reserve must fit in an unsigned 63-bit integer; products are taken in 128 bits, and a result that would not fit fails the call.

The reserves are the contract's ledger. No key can spend them. The pointer on the parcel message is the caller's own output, so a failed add, swap, or remove returns the deposit. LP moves with an ordinary edict after it is minted.

> **Security note.** No token can debit the pool's sheet (§7.5, §8), so a leg's contract cannot pull its units back out of the reserves. It can still mint without limit and sell into the pool. Wallets SHOULD show whether each leg is a canonical build (§17, §18) and warn otherwise.

`GET /api/alkanes/pool/build?leg0={block:tx}&leg1={block:tx}` returns that deploy body, with the legs put in canonical order. It does not accept bytecode. Selling a Ðalkane for DOGE is not this pool. That sale is a PSDT: the seller signs the parcel input and the DOGE output they want, and the buyer adds a `0x02` pointer so the parcel follows the output they receive.

## 20. Proof

§20.1 is normative and applies to the three print programs: Proof (this section), Shibkane (§21) and Doge Orbital (§23). The rest of §20, §21 and §23 describes the canonical programs; their behaviour comes from their bytecode, not from extra rules.

One inscription of the canonical bytecode is the program. The indexer labels that deploy `proof` only when the SHA-256 of its wasm equals the Proof hash in §24, which is what `GET /api/alkanes/proof/build` returns. A patched copy is a different program. The route does not accept bytecode.

### 20.1 Print births

A deployed contract is a **print program** when the SHA-256 of its wasm equals the Proof, Shibkane or Doge Orbital hash in §24. Nothing else makes it one: not a label, a route, a project card (§22) or the inscription's content type. A contract born by §20.1 is a **print**, and a print is never a print program.

A **pull** is a call (§5, version `0x01` or `0x02`) whose target is a print program and whose first input is `77`. For every pull an indexer MUST do the following.

1. **Refuse before execution** when any of these holds. Let `count` be the program's key `0x10` read as a little-endian u64 (absent is 0).
   - `count` is at least the collection cap: 420 for each of the three programs.
   - This block's height is below 6,475,700 (that is, `height < 6,475,700`), and the program's key `0x14`, read the same way, equals this block's height. From height 6,475,700 on (`height >= 6,475,700`), this check is not made. Several pulls of one program may succeed in that block, in transaction order. Blocks below 6,475,700 are left as indexed. There is no replay.
   - The call has a verified sender (§6.5) and the program has key `0x15` followed by that 20-byte sender.
   - This transaction already created a contract id (a deploy, §4). One transaction has one id.

   A refused pull runs no code. Its receipt is `ok: false`, `fuel_used` 0, empty return data and no `born`. It does not use the block fuel budget (§6.2), writes nothing, and does not use up the block or the address. A deposit is handled as for a failed call (§16.3). The error text is informative; the reference uses `the collection is full`, `this block already pulled`, `this address already pulled` and `this transaction already deploys a contract`.
2. **Otherwise run the program as the print.** The print's id is this transaction's `block:tx`. The call executes the program's code with `myself` set to that id, the caller set to the program (§6.5), the print's own empty storage, and the call's inputs, fuel grant, attached value, verified sender and deposits. Deposits are credited to the print's sheet while it runs (§16.3).
3. **On success** (the call returns `0` and passes the landing check, §16.3), the print becomes a contract with the program's code, and the receipt's `born` is the print id (§9). In addition to the call's own writes, the indexer MUST write, with `index` = `count`:
   - on the program, key `0x10` = `count + 1` as a little-endian u64;
   - on the program, key `0x11` followed by `index` as a little-endian u32 = the print id, `block` then `tx`, each a little-endian u64 (16 bytes);
   - on the program, key `0x14` = this block's height as a little-endian u64;
   - on the program, when there is a verified sender, key `0x15` followed by the 20 sender bytes = the single byte `0x01`;
   - on the print, key `0x13` = `index` as a little-endian u64.

   The canonical programs do not write these keys themselves. Running as the print, they write the print's keys `0x01`, `0x02` and `0x12` (the parent id, read from the caller).
4. **On failure** no id is created and none of the keys in step 3 are written, so the block and the address are not used up.
5. A call whose target is a print, including opcode `77`, is an ordinary call (§5). The canonical programs fail a second `77` on a print.

A reorg undoes a birth with the rest of its block (§11).

"One pull per verified sender" means one per address. It limits addresses, not people: a new address can pull again.

Opcode `77` on that program, with an output index, births a print. The print's id is the pull transaction's own `block:tx`. The indexer runs the inscribed program as that id: the pull's storage and the one minted parcel belong to the print, and a second `77` on the same print fails. A later `77` on the program births another print, until the collection gate below. Two prints do not add. A transaction that deploys a contract cannot also be a print, because one transaction has one id.

The pull requires a verified sender. It stores the block height, the transaction index, the block time, and the 20-byte sender, and it mints one unit of the print onto that output. The program is not inscribed again.

A Proof collection births 420 prints. One pull per verified sender address (§20.1). Before height 6,475,700, also one pull per block. The indexer refuses the birth before execution when key `0x10` is already 420, when the height is below 6,475,700 (`height < 6,475,700`) and key `0x14` is this block's height, or when key `0x15` followed by the 20-byte sender is present. The receipt is `ok: false` and `fuel_used` is 0, with `the collection is full`, `this block already pulled`, or `this address already pulled`, and no new id. The block fuel budget is unchanged. A refused pull does not consume the block or the address. On a successful pull the indexer writes `0x14` as the height, u64 little-endian, and key `0x15` followed by the 20-byte sender, whose value is the single byte `0x01`. Opcode `106` returns 420. Shibkane uses this same gate, with the cap in §21.

Opcode `200` returns an SVG drawn only from that stored record. Opcode `201` returns the palette, the form, the cut when the form is a flower or a lattice, the plate, the caption, and the block, index, and time, from the same SHA-256. Before the pull, `200` returns a sheet marked unpulled and `201` says so. Views `99`–`102` are the name, the symbol, how many units this id has minted, and the cap of this id, which is 1.

Bitcoin's Orbital draft (not Alkanes core) puts membership on the parent. Opcode `77` there calls a template id and the parent records the new supply-1 child. The child returns one metadata document, and each attribute has a stable id beside its label. The specified picture is data the contract draws. Dogecoin has no template id and no witness, so the inscribed program is the template and the picture stays opcode `200`. The birth also records the print, because the program runs as the new id and cannot write the parent's storage.

The birth runs the program as the new id with the program as its caller (§6.5), which is how the program learns its parent.

On the parent, key `0x10` is the count as a little-endian u64. The first print is index 0. Key `0x11` followed by the index as a little-endian u32 holds the child id: block then tx, each a little-endian u64. On the print, key `0x12` is the parent id in that same sixteen bytes, written by the program from the caller, and key `0x13` is this print's index as a little-endian u64. The indexer writes `0x10`, the slot, and `0x13` when the pull succeeds. A second indexer that runs the program and skips those three keys will not see the collection.

Opcode `103` returns the count, or 0 when `0x10` is absent. Opcode `104` takes an index and returns that sixteen-byte id, or status 6 when the slot is empty. Opcode `105` returns the bytes `dalkane-orbital/1`. Opcode `202` returns one text document. A pulled print includes the standards line, `collection <block>:<tx>`, `index <n>`, then `palette`, `form`, `cut` when the form is a flower or a lattice, `plate`, `caption`, and the stored block, transaction index, and time. An unpulled sheet returns the standards line and says it is unpulled. `GET /api/alkanes/{block}/{tx}` includes `orbital` for these two programs: the standards tag, the count and the first 48 prints on a parent, and the parent id and index on a print. Opcode `104` is how a reader past 48 asks for the rest.

The picture is a sacred-geometry print. It uses integer arithmetic. The program does not roll a die. It hashes the stored block height, transaction index, time, and sender, and reads that digest. The circles sit on a six-fold lattice: the distance between two centers is the radius, so each circle passes through its neighbors.

| Byte | Below | Result |
| --- | --- | --- |
| 0 | 110, 160, 196, 224, 244 | Palette: Vellum, Lapis, Temple, Moon, Night, then Gilt |
| 1 | 64, 112, 160, 200, 232 | Form: Flower, Merkaba, Cube, Vesica, Seal, then Lattice |
| 2 | — | How many rings, and which vesica |
| 3 | — | Which circle, triangle, or star is drawn in the second ink |
| 5 | 190, 220, 244 | Plate: Plain, Crops, Frame, then Flood |
| 6 | 24 | A line is set under the plate. Otherwise the sheet has none |
| 7 | low three bits | Caption: `much wow`, `such sacred`, `very hash`, `so rare`, `wow`, `to the moon`, `much proof`, `such coin` |
| 8 | low two bits | Cut of a flower or lattice: Full, Seed, Ring, then Petal |

A later view reads the stored record. It does not read the clock again.

### Showing a print *(informative)*

A print is not a Doginal. The inscription is the program, and its content is WASM. A client that paints that file paints no picture.

A wallet reads holdings with `POST /api/alkanes/outputs`. `GET /api/alkanes/markets` includes `clone_of`: the inscribed program's id when this id was born by a pull, and empty on the factory. When `clone_of` is set and `kind` is `proof`, `shibkane`, or `doge`, the holding is one collectible. Show it with inscriptions, tagged as a Dalkane so it is not read as a Doginal, and leave the one unit out of the fungible token list. The factory stays with the tokens. Pack tokens use a project card (§22) or a picture the site ships with that build. They do not use opcode `200`.

A deploy list, a contract index, and the markets table follow the same split. Show the factory once, the row whose `clone_of` is empty. A print is a contract, and it is not a second deploy: leave it out of that list. Hang the prints on the factory. The count is opcode `103` (storage key `0x10`). Opcode `104` is one print id per index. The collection page is that parent plus those prints. Each print still has its own page, opened from the collection or by searching its `block:tx`, and that page names `clone_of` and the index. A birth stays visible in activity, on the receipt's `born`. Grouping is a presentation of `clone_of`. It does not change which ids exist.

A print is always one unit: a successful pull mints one unit, and the cap of that id is 1 (views `99`–`102`). A Proof, Shibkane, or Doge Orbital collection caps at 420 (§20.1).

The picture is opcode `200` on the print's own id. `POST /api/alkanes/simulate` with `inputs: [200]` returns `return_hex`. Decode those bytes as UTF-8. The document is an SVG. A client SHOULD refuse one that contains `script`, `javascript:`, or `foreignObject`. The same call on a receipt's `born` id is the thumbnail for that birth on a chart point and an activity row. Opcode `202` is the text beside the picture, not a second image.

Opcode `77` on a print, rather than on the inscribed program, does not birth another id. Shibkane (§21) uses this same birth. A call receipt includes `born` set to the new id.

## 21. Shibkanes

A Shibkane is the dog drawing that was the first Proof picture, kept as its own canonical bytecode. It is a print program (§20.1) when the SHA-256 of its wasm equals the Shibkane hash in §24, which is what `GET /api/alkanes/shibkane/build` returns. Opcode `77` births a Shibkane the same way it births a Proof, including the collection keys in §20 and the same refusal before execution. A Shibkane collection births 420 prints, under the §20.1 gate: the cap, one pull per verified sender, and one pull per block only before height 6,475,700. The receipts are the same as §20. On a successful pull the indexer writes `0x14` and `0x15` as §20 describes. The cap of each print is 1. Opcode `106` returns 420. Opcodes `99`–`102`, `103`–`105`, `200`, `201`, and `202` are the same shape. The document's attributes are `palette`, `pose`, `look`, `mark`, `gear`, `plate`, `ears`, and `caption`. The SVG is a dog. A Shibkane is not a Proof, and the two do not merge.

The picture uses integer arithmetic. The program hashes the stored block height, transaction index, time, and sender, and reads that digest. Ears are part of the drawing and of the document, so a client that lists attributes does not drop a difference the picture shows.

| Byte | Below | Result |
| --- | --- | --- |
| 0 | 140, 180, 210, 230, 248 | Palette: Paper, Blueprint, Newsprint, Solar, Void, then Gold |
| 1 | 102, 178, 224 | Pose: Front, Sit, Stand, then Poster |
| 2 | 120, 180, 220, 244 | Look: Calm, Smile, Tongue, Wide, then Laser |
| 3 | 160, 210, 240 | Mark: Plain, Spot, Ear, then Belly. Ear here is a patch, not the silhouette |
| 4 | 190, 215, 234, 248 | Gear: None, Collar, Glasses, Hat, then Crown |
| 5 | 200, 230, 246 | Plate: Plain, Crops, Sun, then Flood |
| 6 | 16 | A caption is set. Otherwise the sheet has none |
| 7 | low two bits | Caption: `wow`, `much proof`, `such coin`, `very hash` |
| 8 | low two bits | Ears: Point, Tall, Wide, then Flop |

## 22. Project card

Bitcoin Alkanes do not compile a logo into the program. The stock free-mint reads witness payload 0 during initialize, stores it, and opcode `1000` returns those bytes. Indexers call that view and publish the result as the logo. Dogecoin has no witness, and an `OP_RETURN` cannot hold a PNG. The picture is its own Doginals inscription. The card is a second inscription that points the contract at that picture.

This does not change the program, the contract id, or the activation height. Contracts already inscribed keep their ids. A new program may also implement opcode `1000` so a view returns an inscription id. When a project card is present, indexers use the card.

### 22.1 Carrier

A project card is a Doginals inscription whose content type is `application/json` (a leading match, compared case-insensitively). The body is at most 2,048 bytes of JSON:

| Field | Rule |
| --- | --- |
| `dalkane` | Required. `block:tx` of an inscribed contract. Not a print (`clone_of` is empty). |
| `image` | Required. Inscription id `txid` + `i` + index, 64 hex digits. That inscription is already indexed and its content type begins with `image/`. |
| `name` | Optional. At most 64 characters. |
| `description` | Optional. At most 280 characters. |
| `links` | Optional. At most 4 objects `{ "label", "url" }`. The label is at most 32 characters. The url is `http://` or `https://`, at most 200 characters, with no whitespace. |

The schema is [schemas/project-card.schema.json](schemas/project-card.schema.json).

### 22.2 Who may write it

The reveal redeem starts with the signer's pubkey and `OP_CHECKSIGVERIFY`. Core has already checked that signature. The indexer takes `hash160` of that pubkey.

That hash must equal the deployer recorded for `dalkane`. The deployer is the same pubkey hash from the transaction that revealed the contract. A print has no deployer. A contract indexed before this field existed is filled at startup by reading that reveal from the shadow block index, then from Core for a height the shadow does not have.

The same key may inscribe a later card. The later card replaces the stored one. A different key's card is ignored. If the picture inscription is not indexed yet, the card is ignored: inscribe the picture, wait until it is in an earlier block, then inscribe the card.

### 22.3 What an indexer stores

The card is not a field of the program and not a call. It lives beside the contract, keyed by the alkane id. A reorg restores the previous card. An alkanes replay does not delete it.

`GET /api/alkanes/markets` and `GET /api/alkanes/{block}/{tx}` include `card` (the stored object, or null) and `deployer` (the P2PKH address of the reveal key, or null). Clients show `card.image` through the inscription content route. A missing card may fall back to a picture the site shipped with the pack.

---

## 23. Doge Orbital

Doge Orbital is the site mark, kept as its own canonical bytecode. It is a print program (§20.1) when the SHA-256 of its wasm equals the Doge Orbital hash in §24, which is what `GET /api/alkanes/doge/build` returns. The build embeds the site mark with curves flattened so opcode `200`'s SVG fits in the 16,384-byte return (§6). A longer face is cut off and is not a picture. The published hash is of that build. Opcode `77` births a print the same way it births a Proof, including the collection keys in §20 and the same refusal. A Doge Orbital collection births 420 prints, under the §20.1 gate: the cap, one pull per verified sender, and one pull per block only before height 6,475,700. The cap of each print is 1. Opcode `106` returns 420. Opcode `200` returns the face. The paths are the mark. The pull chooses a palette, and each coat color is that palette's tint of the original channel. Classic multiplies by 255, so the face is the mark as it ships. The darkest ink stays. Opcode `201` returns the palette. Opcode `202` returns the standards line, the collection, the index, and `palette`. A Doge Orbital is not a Shibkane and not a Proof.

| Byte | Below | Palette |
| --- | --- | --- |
| 0 | 70, 120, 170, 210, 240 | Classic, Night, Sakura, Sea, Ember, then Ghost |

## 24. Canonical code hashes

Each row is the SHA-256 of a canonical build's wasm (the deploy payload after the `\0ALK` header, §4.2). The reference recognises these builds by comparing against this table, not by rebuilding, so a compiler update cannot change what it recognises. Its tests rebuild each one and check that the bytes still hash to this table.

Only the print programs change state (§20.1). For every other row the hash only sets a label (`canon` in the API) and has no consensus effect.

| Build | Label | SHA-256 of the wasm | Bytes | On mainnet | Effect |
| --- | --- | --- | --- | --- | --- |
| Proof (§20) | `proof` | `7c9b14ca1babaf1ee229f26a49b89e8d54e7ad86af6adc228492e273ec9e1694` | 8,728 | `6475242:19` | Print births (§20.1) |
| Shibkane (§21) | `shibkane` | `b69f0aa9b8cd66335d1c08fa6c86d3af7d6b0def30c8d8688eff6ebefe9c71a4` | 7,412 | not inscribed | Print births (§20.1) |
| Doge Orbital (§23) | `doge` | `119e9ce93d3c7291167fdc86ba74320c7926ba98b94fb23aad194fdafa70ffef` | 18,229 | not inscribed | Print births (§20.1) |
| Howl (§18) | `howl` | `5b9fa2476e0e669aa3126cbdb4c172c29a0685e5bc0e831411e96d7836a5a916` | 2,433 | `6474082:35` | Label |
| Ash (§18) | `ash` | `0d48882f4c3a5a564e6a0db55d04daa5ef7c60b765e7cbe5965a4324133999f6` | 1,101 | `6474109:50` | Label |
| Vigil (§18) | `vigil` | `9fa39d1c852c1113f25fbae64cb87ca628f1e151586e3c11db88c51d15548148` | 1,065 | `6474109:48` | Label |
| Quiet (§18) | `quiet` | `6a0d1a554907a38c1505b25829aeaa6dc600bb69cbf76c793ee1019ca5494f78` | 1,043 | `6474180:51` | Label |
| Ember (§18) | `ember` | `9f0b242421ddac33991e66e6fca4242b6a356c602d7e61c40baec65b55664194` | 1,012 | `6474188:29` | Label |
| Kibble (§18) | `kibble` | `ee4c6e7ba6096c1ed5908485135a107f793f8295c2baa0c6e4734a8c9e16a3dd` | 987 | `6474606:65` | Label |
| Collar (§18), Howl `6474082:35`, Ash `6474109:50`, Vigil `6474109:48` baked in | `collar` | `66c3610d07e8f2fee6db975f52fe41c74bae826847cbc446146ae42334b315c0` | 1,230 | `6474195:85` | Label |
| Bone (§18), Howl `6474082:35` baked in | `bone` | `cbb467a319b130e53724de61aba4eb32f2d33ebe2d28b4fcf3a182f79f8d808e` | 1,132 | `6474201:39` | Label |

Builds with parameters have no single hash: a fair-launch token (§17), a pool (§19), and a Collar or Bone with other ids baked in. The reference labels those by rebuilding the parameters it reads from the header and comparing hashes. They are labels only. The reference pins its WAT compiler (`wat` 1.255.0) so those rebuilds stay stable.

A change to any build in the first three rows is a new program with a new hash. An indexer MUST NOT treat a superseded or patched Proof, Shibkane or Doge Orbital as a print program unless a later version of this table lists it. The same wasm then gets no `proof`, `shibkane` or `doge` label, and §20.1 does not apply: no cap, no one-per-block refusal, and no one-per-address refusal.

The live Proof `6475242:19` is the Proof row. These hashes are not in the table. An indexer that gates them refuses a pull the reference accepts:

| Prefix | What it is |
| --- | --- |
| `43a9ebb3` | An earlier Proof body |
| `3cba3028` | A Shibkane body from 2026-11-26 |
| `9e9bfc04` | A Shibkane body from 2026-11-26 |

`7c9b14ca` is the current Proof row, not an earlier one. The Shibkane row is the capped build (opcode `106` returns 420). The Doge Orbital row is the build whose opcode `200` face fits in the 16,384-byte return. [vectors/canonical-builds.json](vectors/canonical-builds.json) is this table. The build routes in Appendix A return the same bytes. dogex and doginals.lol are not the public copy of these hashes.

## 25. Changes from 0.4

0.5.0 and 0.5.1 (2026-12-11) change execution and deploy rules **from activation (block 6,466,500)**, not from a later height. There is no earlier rule set to keep: both indexers of Ðalkanes (dogex and thedoginalsexplorer/indexers) replay once from 6,466,500 under 0.5.1. Receipts recorded under 0.4 are superseded by that replay. In dogex the 0.4 behaviour survives only in tests that document the difference (it is called "profile 1" there, the 0.5 rules "profile 2"). No later change applies from activation (§2.1). The first table is 0.5.0; the second is what 0.5.1 changes on top of it.

| Area | 0.4 | 0.5 (§) |
| --- | --- | --- |
| Deploy candidates | body *contains* `\0ALK` or `\0asm` | body *begins with* them (§4.1) |
| Locating the body | scan for the first `\0ALK` / `\0asm` | must start at offset 0 (§4.2) |
| Gzip | first member, trailing bytes ignored | exactly one member, nothing after it (§4.2) |
| wasmi proposals | `floats`, `memory64`, `multi-memory` on | off (§6.2) |
| Store limits | none (4 GiB memory possible) | 32 MiB memory, 65,536 table elements, 1 memory / table / instance (§6.2) |
| Code fee | none; validation unmetered | 1 fuel per code byte, every frame (§6.2) |
| Block budget | `R` = 0 refuses the call (`block fuel budget exhausted`) | 100,000 per-message floor; no call is refused (§6.2) |
| `return_data` / `log` | free, logs unlimited | 1 per byte / 100 + 1 per byte, 64 log entries (§7.2) |
| Nested call with no fuel | child still gets 1 unit, unbilled | child does not run, returns −1 (§7.6) |

| Area | 0.5.0 | 0.5.1 (§) |
| --- | --- | --- |
| Sender | `0x01` or `0x81`; "two pushes" with any push opcode; lax DER, high S normalised; any 33/65-byte key the library parsed, hybrid included | `0x01` only; exactly two direct pushes; strict DER (BIP 66) and low S; keys `02`/`03` (33 bytes) or `04` (65 bytes) only; a coinbase never has a sender (§6.5) |
| `0xD1` output | first push begins `D1` | first push is exactly `D1`, or begins `D1 01` / `D1 02`; a memo beginning `D1 xx` is not a carrier (§5.1) |
| Deploy reveal | "as the inscriptions indexer recognises it" (dogex: depended on `DOGEX_NUMBERING`) | push reader, grammar and chain rules written out, one path; a reveal begun below activation never deploys (§4.1, §2) |
| Gzip / deflate | as `flate2` 1.1 reads it | an exact accepted subset: incomplete Huffman codes rejected except the two RFC 1951 cases (§4.2.1) |
| Compilation | lazy: translation fuel charged to the first caller, dependent on engine sharing | eager: no translation fuel (§6.2) |
| Code fee | 1 per byte | 8 per byte (§6.2) |
| Initial memory | free up to 32 MiB | 1,024 fuel per page above 16 pages (§6.2) |
| Locals | up to wasmi's limit (about 32,000) | parameters + locals ≤ 1,024 per function (§6.2) |
| Fuel out inside a host import | error recorded, guest runs on | the frame traps at once; the failed charge is not taken (§6.4) |
| Return data after a trap | what was set before the trap | empty (§6.3) |
| Host import order | unspecified; dogex checked the id before the nested-call charge | caps, charge, checks, memory, reads, writes; nested calls charge before the id (§7, §7.6) |
| Pointers | dogex clamped a negative `alkane_sender` pointer to 0 | unsigned 32-bit offsets, never clamped (§7) |
| `sha256` | 2,000 | 2,000 + 3 per byte (§7.4) |
| Storage bytes | no byte cap | 65,536 per call tree (fatal), 4 MiB per block (§7.1, §6.2) |
| Per-message floor | unlimited after the budget | drawn from a 10,000,000 pool per block; refused when both are spent (§6.2) |
| Host out of memory | unspecified | the indexer stops (§6.3) |
| Interpreter pins | `wasmi` `=1.1.0` | also `wasmi_core`, `wasmi_ir`, `wasmi_collections` `=1.1.0` and `wasmparser` `=0.239.0`; wasmi's fuel behaviours written down (§6.2.1) |
| Governance | — | every later rule change takes a future height (§2.1) |

Effect on results: every canonical build (§24), the fair-launch, pool and token templates load and return the same values (each declares at most 4 pages and uses few locals, so the memory fee and the locals cap do not touch them); their `fuel_used` rises by 8 times their code size plus the per-byte host fees, less the lazy translation fuel 0.4 charged. The four Proof prints re-run to `fuel_used` 77,956 (0.5.0: 19,947; 0.4: 11,219); the other cases in [vectors/mainnet-receipts.json](vectors/mainnet-receipts.json) carry their 0.4 figures, marked `"rules": "0.4"`, until the replay. A call whose cellpack asked for less fuel than its 0.5.1 cost now traps out of fuel; the cellpack fuel of the recorded calls was not kept, so only the replay shows whether any did. No recorded mainnet carrier, sender or deploy is classified differently under 0.5.1 in the vectors. Vectors for each row: [vectors/profile2.json](vectors/profile2.json) (0.4 and 0.5.1 outcome side by side).

## Appendix A. Indexer HTTP API *(informative)*

The reference indexer serves these routes. They are not part of consensus. An explorer SHOULD expose contract `class` and a per-collection prints list, as these routes do, so a wallet is not tied to one indexer:

| Route | Purpose |
| --- | --- |
| `GET /api/alkanes` | Recent deploys |
| `GET /api/alkanes/{block}/{tx}` | Metadata, code hash and recent calls |
| `GET /api/alkanes/{block}/{tx}/storage` | Storage peek. `key_hex` returns that one key: `value_hex` is the bytes, or null when the key is absent |
| `GET /api/alkanes/{block}/{tx}/inspect` | ABI-aware read methods, for known templates |
| `GET /api/alkanes/calls[?target=block:tx]`, `GET /api/alkanes/calls/{txid}` | Receipts, newest first (by height and transaction index, not txid) |
| `GET /api/alkanes/events?limit&before=height:tx` | Every transaction that touched Dalkanes, newest first: the message kind, parcels spent, routed, burned and deposited, parcels a call issued, the receipt, and the owner address of each output |
| `GET /api/alkanes/{block}/{tx}/activity?limit&before=height:tx` | The same rows for one token: claims, mints, transfers, plain spends that moved it, burns and failed calls |
| `GET /api/alkanes/{block}/{tx}/history` | Per-block series (calls, successful calls, units issued, burned, moved, deposited, DOGE burned on carriers) and totals, for charts |
| `GET /api/alkanes/ledger/{block}/{tx}/{account}` | Host-ledger balance (contract sheet, or an account template) |
| `GET /api/alkanes/output/{txid}/{vout}` | Parcel balances on one output |
| `POST /api/alkanes/outputs` | Parcel balances on up to 500 outputs in one call (`{"outpoints": ["txid:vout", …]}`); returns only outputs that hold something. A wallet reads its holdings this way. |
| `GET /api/alkanes/{block}/{tx}/holders` | Addresses holding the token on their outputs, largest first, with holder count, output count and circulating units. A holder is the address an output pays. For a print collection the holders are the owners of its prints, and circulating is how many prints are held |
| `GET /api/alkanes/{block}/{tx}/prints` | A collection's prints in birth order, each with its index, id, and the output that holds it when the index knows |
| `GET /api/alkanes/{block}/{tx}/claimed?sender=` | Whether that P2PKH address, or 20-byte hash, has already pulled. `full` is true at 420 |
| `GET /api/alkanes/markets` | Recent deploys with kind, label, `class` (`token`, `collection`, `print`, `other`), recent calls, holder count and circulating units, plus name, symbol, cap and minted for canonical builds (§17–§19). `class=` keeps only that class. `prints=0` omits born prints and keeps filling the page with factories, so a burst of prints cannot hide a collection. `card` and `deployer` are the project card (§22). `clone_of` is the inscribed program when this id is a print, and empty on the factory (§20) |
| `POST /api/alkanes/simulate` | Dry run against committed state. Accepts `value`, `fuel`, `incoming` and a sender override. Credits `incoming` to the contract's sheet first, as a real deposit would; for a pull (§20.1), that sheet is the would-be print's, not the program's. Rejects malformed cells rather than dropping them. Returns per-contract `contract_writes` and the `outgoing` parcels a real call would place. Fuel and a pull are specified in the paragraph after this table. |
| `GET /api/alkanes/pool/build?leg0=&leg1=` | Canonical pool deploy body for a pair (§19) |
| `GET /api/alkanes/proof/build` | Canonical Proof deploy body (§20) |
| `GET /api/alkanes/shibkane/build` | Canonical Shibkane deploy body (§21) |
| `GET /api/alkanes/doge/build` | Canonical Doge Orbital deploy body (§23) |
| `POST /api/alkanes/build-call` | Builds a form-A `OP_RETURN` script |
| `GET /api/alkanes/templates[/{name}]` | Reference contract templates |
| `POST /api/alkanes/launch/build` | Canonical fair-launch deploy body from name, symbol, cap, and mint size |

A dry run of a pull applies the same pre-run refusals as a block (§20.1), then runs the program as the new id with the program as its caller and the print's storage empty. The response includes `born`. When the request does not set a height, `born` uses one past the last indexed height and transaction index 1. That id is a placeholder. The mined pull's id is its own `block:tx`. A dry run that answers `ok` for a block or an address the gate would refuse is wrong, and a wallet must not sign from it. A refused dry run has `ok: false`, `fuel_used` 0, and no `born`. This is not consensus. A block still applies §20.1 on its own.

A wallet MUST NOT broadcast a claim or a pull when a dry run for that sender, at one past the indexed tip, is not ok. The fee is spent either way: Dogecoin confirms the transaction, and the program or the gate mints nothing. Two refusals are not a reason to hold the signature, because the transaction is mined in a later block: `this block already claimed`, `this block already pulled`, and status 7. The address refusal (status 5, `this address already claimed`, `this address already pulled`) and a full supply (status 6, `the collection is full`) are. A wallet that has broadcast a claim for that sender and target, and has not yet seen its receipt, MUST NOT broadcast another. The program refusing inside the wasm does not save the fee. The check has to happen before the signature.

Dry-run fuel follows §6.2: the grant is `max(1, min(requested, MAX_FUEL))`. If the request omits `fuel`, the grant is `MAX_FUEL`. A requested fuel of 0 therefore grants 1, not the cap. The dry run is a single call with that grant, as if it were first in a new block; it does not consume, and does not apply, the residual budget of a block still being indexed. A wallet SHOULD pass the same fuel it will put in the cellpack, or a dry run at the 5,000,000 cap can look successful for a call that will be mined with less. The cost includes the code fee of every frame (§6.2), so a call needs at least 8 times its target's code size in fuel before it runs a single instruction.

The reference accepts `sender_hex` (20-byte hex). An implementation MAY also accept a Dogecoin P2PKH address as `sender`; both name the same 20-byte verified-sender payload (§6.5).

## Appendix B. Worked example

Call contract `100:1` with fuel 100,000 and one input, opcode `0`:

```
cellpack  = 64 01 a0 8d 06 01 00
payload   = d1 01 64 01 a0 8d 06 01 00
script    = 6a 09 d1 01 64 01 a0 8d 06 01 00
calldata  = 00000000000000000000000000000000   (one u128 LE)
```

More cases are in [vectors/](vectors/).
