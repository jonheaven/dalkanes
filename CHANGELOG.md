# Changelog

## 0.5.1 (draft, 2026-12-11)

Folds in every fix from two adversarial reviews of 0.5.0 (execution, and wire/ledger). Like 0.5.0 these rules apply **from activation (6,466,500)**: no indexer had replayed yet, and both (dogex, thedoginalsexplorer/indexers) replay once under 0.5.1. It is the last version to do so: §2.1 (new) requires every later rule change to take a future activation height. `TDE_UPGRADE.md` lists what thedoginalsexplorer/indexers must change.

Splits between implementations:

- §6.5 verified sender, written without reference to any library: not a coinbase; `scriptSig` exactly two direct pushes (`0x01`–`0x4b`; no `OP_PUSHDATA1/2/4`, no `OP_0`/`OP_N`, nothing after); hash type exactly `0x01` (`0x81` dropped: an `ANYONECANPAY` signature can be moved into input 0 of another transaction); strict DER (BIP 66) and low S (`S` ≤ n/2, rejected, not normalised), `R`, `S` in [1, n−1]; key `02`/`03` with 33 bytes or `04` with 65 bytes (hybrid rejected). `sender.json`: 14 cases (3 with a sender, 11 without).
- §6.4: running out of fuel inside a host import (and every other fatal host error) traps the frame at once; the failed charge is not taken and `fuel_used` is what was used before the import. 0.5.0 recorded the error and let the guest run on.
- §6.2: eager compilation. wasmi 1.1.0 charges translation fuel only when translating lazily (checked in its source and measured: lazy 430 fuel on a first call that costs 66 eagerly), so no translation fuel enters consensus and fuel no longer depends on whether an engine had compiled the module before.
- §4.2.1 (new): the accepted gzip/deflate subset is specified bit by bit. Incomplete Huffman codes are rejected except the two RFC 1951 allows (a single code of length 1; a distance code with no codes). The reference inflates with its own `puff`-style reader (`src/alkanes/inflate.rs`); `flate2` `=1.1.9` and `miniz_oxide` `=0.8.9` are pinned but off the consensus path. Every canonical build at gzip levels 0–9 and every vector deploy still inflates. `deflate.json`: 29 cases, including the single length-2 code miniz_oxide accepts and zlib refuses.
- §7, §7.6: the order of checks and charges in every import (free size caps, then the charge, then context checks, memory, reads, writes); the nested-call fee comes after the depth check and before the id, memory and calldata checks, which return −1 with the fee kept; return data is empty after a trap; pointers are unsigned 32-bit offsets, out of range returns the error value, never clamped (dogex clamped `alkane_sender`'s pointer to 0).

Future reindexes avoided now:

- §5.1: a `0xD1` output's first push is exactly `D1`, or begins `D1 01` / `D1 02`. A memo starting `D1 xx` (for example Cyrillic UTF-8) is no longer a carrier and no longer burns the transaction's parcels. `parcel.json`: `unknown_version` is now `none`; new memo cases. No recorded mainnet carrier changes.
- §4.1: the deploy reveal (ord-dogecoin push reader and its PUSHDATA2/4 length quirks, the grammar, pending chains keyed by the last txid, coinbase rules) is written into the spec and no longer depends on the Doginals numbering mode. A reveal begun below activation never deploys (§2). `deploy-reveal.json`: 21 cases.
- Replay: deploys are re-derived from the blocks under 0.5.1, never copied from a stored 0.4 acceptance; the print gate (§20.1) compares the deployed wasm's hash with §24, not a stored label.

DoS caps (every canonical build still runs with unchanged results):

- §6.2 code fee 1 → **8** fuel per code byte (eager loading measured 63–275 ns per byte, instruction fuel about 6 ns per unit).
- §6.2 initial memory: **1,024** fuel per page above **16** free pages (wasmi's own `memory.grow` price; canonical builds and templates declare 1–4 pages).
- §6.2 locals: parameters + locals ≤ **1,024** per function, or the module fails to decode (wasmi's limit is about 32,000; a 30,000-local call took 26 µs to zero against 0.2 µs at 1,024). There is no separate per-call zeroing charge: wasmi 1.1.0 has no hook to charge it, and the cap bounds the work.
- §7.1 storage: **65,536** bytes written per call tree (fatal) and **4,194,304** per block (`block storage cap`).
- §7.4 `sha256`: 2,000 + **3** per byte (measured 17.9 ns per byte).
- §6.2 the 100,000 per-message floor draws from a **10,000,000** pool per block; when the budget and the pool are both spent the call is refused (`block fuel budget exhausted`, `fuel_used` 0). The worst block is 110,000,000 fuel.
- §6.3: if the host cannot allocate memory a frame is entitled to, the indexer stops; it never records −1 or a failed instantiation.

Pinning and process:

- `wasmi`, `wasmi_core`, `wasmi_ir`, `wasmi_collections` `=1.1.0` and `wasmparser` `=0.239.0` pinned. §6.2.1 (new) writes down the wasmi behaviours fuel depends on: fuel per IR instruction charged per basic block up front, copy fees, grow with too little fuel, stack limits.
- §2.1 (new): governance. Every later rule change takes a future activation height announced in advance.
- §5.1 / §16.1 wording (a truncated push does not decode; edict output `u32::MAX` burns); §5.1 `00 6a` outputs are ordinary outputs that can hold (and lose) a parcel; §16.5 warns about the `SIGHASH_SINGLE` bug; `reference/decoder.ts` saturates parcel amounts at 2^128 − 1 and has the new carrier rule.

Vectors: `profile2.json` (constants; new cases for initial memory, locals, a host charge that does not fit, `sha256`, the storage byte cap, nested-call fee order, the floor pool), `host-abi/cases.json` (15 cases: a trap inside a host import, a negative pointer, nested fee order), `block-fuel.json` (`floor_pool_runs_dry`), `mainnet-receipts.json` (the four Proof prints re-run: 19,947 → **77,956**; the 23 `"rules": "0.4"` cases unchanged).

## 0.5.0 (draft, 2026-12-11)

The rules drafted in 0.4.4 as "Profile 2" apply **from activation (block 6,466,500)**. Decided 2026-12-11 while Ðalkanes is early: two indexers (dogex, thedoginalsexplorer/indexers), a few dozen calls, and both replay from 6,466,500. There is no second rule set and no later activation height. §25 is now a short "Changes from 0.4" table; the rules themselves are in the main sections:

- §4.1, §4.2: deploy candidates must *begin with* `\0ALK` / `\0asm` (or match the content type); no scan for a later offset; gzip must be exactly one member with nothing after it.
- §6.2: wasmi proposals `floats`, `memory64`, `multi-memory` off; store limits (32 MiB memory, 65,536 table elements, one memory, table and instance per frame); a code fee of 1 fuel per code byte for every frame; `MIN_MESSAGE_FUEL` 100,000, so no call is refused for an empty block budget (the `block fuel budget exhausted` receipt is gone).
- §6.3: `fuel_used` includes the code fee; a module that fails to decode reports the fee. After an out-of-fuel trap `fuel_used` is what wasmi consumed (a looping frame ends 1 short of its grant).
- §6.6: floating point is not available.
- §7.2: `return_data` 1 fuel per byte; `log` 100 + 1 per byte, 64 entries per frame.
- §7.6: a nested call whose grant would be 0 does not run (no free unit).
- §10, §12, §13, §14, §15, Appendix A updated to match.
- Vectors, all figures produced by dogex under 0.5: `host-abi/cases.json` (`start_function_out_of_fuel` 100,000 → 99,999), `block-fuel.json` (burners use 4,999,999; the 21st call runs on the floor), `mainnet-receipts.json` (the four Proof prints re-run: 11,219 → 19,947; every other case is marked `"rules": "0.4"` and keeps its recorded figure until the replay), `profile2.json` (0.4 and 0.5 outcome side by side).
- Replay: both indexers must re-index Ðalkanes from 6,466,500. Receipts and any state derived from fuel figures or from deploys recognised only by the old scan change.

## 0.4.4 (draft, 2026-12-11)

From a review of the runtime and wire code against this text. Two corrections where the reference deviated from the spec (fixed in dogex with no activation height), clarifications of the then-current rules, and a draft of the stricter rules (superseded by 0.5.0, which applies them from activation).

- Header: the version line said 0.4.1 after 0.4.2 and 0.4.3 were released; it now says 0.4.4.
- §6.5 (correction, reference only): the verified sender needs the hash-type byte to be exactly `0x01` or `0x81`. dogex accepted any byte whose low five bits were 1 (`0x41`, `0x21`, ...). The spec's "base type `SIGHASH_ALL`" wording is now explicit. `sender.json`: four signed cases.
- §5.1 (correction, reference only): `OP_PUSHDATA1`/`OP_PUSHDATA2` push the length they declare when deciding whether an output is a `0xD1` output, so `6a 4c 00 d1` and `6a 4d 00 00 d1` are not. dogex (and `reference/decoder.ts`) looked at the byte after the length field. `parcel.json`: four cases.
- §4.2: gzip inflation pinned (first member only, CRC-32 and `ISIZE` checked, header checks, trailing bytes ignored; 0.5.0 rejects trailing bytes).
- §6.2: the full wasmi 1.1.0 configuration is listed (proposals, stack limits, lazy translation, no store limits); the reference now sets every option explicitly and tests it. The block-budget starvation attack is documented.
- §7.6: the unbilled nested fuel unit is documented.
- §6.3 (text corrected to the pinned interpreter): after an out-of-fuel trap, `fuel_used` is what wasmi 1.1.0 consumed, which can be below the grant and is 0 when the first charge does not fit. The text said remaining fuel is 0. The reference has always reported wasmi's figure; found by `profile2.json` `code_fee_larger_than_the_grant`. Kept in 0.5.0.
- §25 (new, draft): stricter rules ("Profile 2"; in 0.5.0 they apply from activation): memory ≤ 32 MiB, table ≤ 65,536, one memory/table/instance; no floats, memory64 or multi-memory; a code fee of 1 fuel per code byte per frame; `return_data` and `log` fuel and a 64-entry log cap; no nested call on 0 fuel; a 100,000 per-message fuel floor; strict deploy decoding. `vectors/profile2.json`.
- Re-check advice: the §6.5 and §5.1 corrections can change a stored result only for a call signed with an unusual hash type or a transaction with an empty `PUSHDATA1/2` `OP_RETURN` before its `0xD1` output. An indexer built on the old reference should scan for both and re-index from the first one found.

### Also in 0.4.4: clarifications collected after 0.4.3

Clarifications only. No birth rule or stored-key change.

- §16.5 (informative): a recommended marketplace sale layout. No parcel message, so §16.2 puts the item on output 0. The seller signs `SIGHASH_SINGLE|ANYONECANPAY` at index 2. A listing is one confirmed, indexed, unspent coin of at most 0.1 DOGE that carries exactly one Dalkane; a print's amount is 1.
- Appendix A: `class=` on `GET /api/alkanes/markets` keeps only that class. Explorers should expose `class` and a per-collection prints list.
- §20 "Showing a print": a print is always one unit, and a Proof, Shibkane, or Doge Orbital collection caps at 420 (already in §20.1 and the programs).
- §20 "Showing a print": a deploy list, contract index, and markets table show the factory once. Prints (`clone_of` set) hang on that collection and keep their own page. Activity still shows each birth.
- Appendix A: a wallet must not broadcast a claim or a pull whose dry run, one block past the tip, would not count. A same-block slot refusal (status 7) does not hold the signature. An address that already claimed, or a full supply, does. A second broadcast waits until the first receipt is indexed.
- §6.2: a §20.1 refusal is decided before the block-budget test. When both would apply, the receipt is the gate refusal and `R` is unchanged. `ok`, `fuel_used`, and `born` already match either order.
- §6.3: an out-of-fuel trap records `fuel_used` as the grant, not 0. An indexer that stored 0 for those receipts diverges on a consensus field and has to replay those calls. The receipt file through block 6,475,565 has no such trap.
- §24: the Doge Orbital row is only `119e9ce9…` (18,229 bytes). `aeafccfe…` was replaced. A print is one unit. A Proof, Shibkane, or Doge Orbital collection caps at 420.
- Appendix A: `class`, `prints=0`, `/prints`, and `/claimed`. A collection's holders are the owners of its prints.

- README status line now says v0.4.3 (it still said v0.4.1).
- §20.1 writes the per-block lock test as `height < 6,475,700` / `height >= 6,475,700`, so the 6,475,700 boundary cannot be read as exclusive of that height.
- §11: a derived index (per-address history, a listing of print slots) rolls back with the block, the same as the keys it was built from.
- Appendix A: dry-run fuel follows §6.2 (omitted is `MAX_FUEL`; 0 grants 1); a dry run does not apply the residual live-block budget; a wallet should pass the fuel it will put in the cellpack; `incoming` on a pull is credited to the would-be print; a Dogecoin P2PKH `sender` is allowed beside `sender_hex`.

## 0.4.3 (2026-11-27)

- §20.1: from height 6,475,700 a print program may birth more than one print in a block. The cap of 420 and one pull per verified sender stay. Below that height the per-block refusal stands, and those blocks are not replayed. Proof, Shibkane and Doge Orbital share it. The inscribed programs do not change.

## 0.4.2 (2026-11-27)

Answers for doginals.store / thedoginalsexplorer after their notes in pull request 3. No birth rule changes. An indexer that already follows §24 does not reindex.

- §24 names three wasm hashes that are not print programs (`43a9ebb3`, `3cba3028`, `9e9bfc04`) and says the live Proof `6475242:19` is the current Proof row `7c9b14ca`. [vectors/canonical-builds.json](vectors/canonical-builds.json) is the §24 table.
- Appendix A: a dry run of a pull applies the §20.1 refusals, runs the birth, and returns `born`. A wallet must not sign a dry run the gate would refuse.

## 0.4.1 (2026-11-27)

This pass pins and documents what the reference already does. It changes no rule, no receipt and no stored key, so no indexer needs to reindex.

- §20.1 (normative): print births. Which contracts are print programs, when a pull is refused before execution, the print's id and caller, and the keys `0x10`, `0x11`, `0x13`, `0x14` and `0x15` written on success. §20, §21 and §23 are no longer marked informative.
- §24: the table of canonical code hashes. Print programs are recognised by these hashes; the other rows are labels only. §6.6 notes that births are the one place execution depends on a code hash.
- "One pull per verified sender" now says what it means: one per address, not one per person.
- §23: the Doge Orbital hash is of the build with CRLF line ends, whatever a checkout uses. Before this, an LF checkout of the reference built a different hash.
- vectors/mainnet-receipts.json: the Proof program's deploy, the four mainnet Proof prints, two refused pulls, and the other calls through block 6,475,565, each with a note on how it was checked.

The items below were listed as Unreleased and ship with 0.4.1.


- §23: Doge Orbital. One inscribed copy of the site mark. Opcode `77` births a print until 420, with Proof's refusal. Opcode `200` returns that face. Classic is untinted. Night, Sakura, Sea, Ember, and Ghost multiply the coat channels. `POST /api/alkanes/preview` accepts `kind: doge`. Nothing here is inscribed by this change.

- §21: a Shibkane collection stops at 420. One pull per block, one pull per verified sender. Opcode `106` returns 420. The indexer uses the same refusal as Proof. The document names `ears` (Point, Tall, Wide, Flop) from the low two bits of hash byte 8, which the picture already drew. Nothing here is inscribed by this change. `POST /api/alkanes/preview` accepts `kind: shibkane`.

- §20: how a client shows a print. The inscription is the program. A holding with `clone_of` set is one collectible, tagged as a Dalkane, and the picture is opcode `200` from `POST /api/alkanes/simulate`, decoded as SVG. The factory stays a token. Appendix A names `clone_of` on `GET /api/alkanes/markets`.

- §18: view opcodes for Howl, Ash, Quiet, Ember, Vigil, Collar, and Bone. Howl's `101` is the treasury left in the contract. `102` is the era, `103` the claim size, `104` the coins this sender has in a den, `105` the unlock height, and `106` is 1 when this sender has claimed.
- §20: the first print is index 0. A refused pull records `fuel_used` 0 and leaves the block fuel budget unchanged. Key `0x15` followed by the sender stores the single byte `0x01`.

- §6.5: a call that births a print (§20) runs with the program as its caller, not `0:0`; §20 says so where the print's parent key is described. The canonical Proof and Shibkane builds already read it.

- `vectors/mainnet-receipts.json`: the 13 mainnet calls with a receipt through block 6,475,327, on which dogex and an independent indexer agree (ok, fuel_used, return_hex).

- §20: a Proof collection stops at 420. One pull per block, one pull per verified sender. Opcode `106` returns 420. The indexer refuses a birth past the cap, in a block that already pulled, or from an address that already pulled. Nothing here is inscribed by this change.

- §18: Kibble, a canonical build beside the Pack. Opcode `77` mints 10,000, once per verified sender and once per block, cap 432,000,000. A missed block stays open. No deposit, no burn, no reserved id. `GET /api/alkanes/kibble/build` returns that bytecode and does not accept a replacement. Nothing here is inscribed by this change.

- §20 and §21: a Proof or Shibkane collection records each print. Opcode `103` is the count, `104` is the print at an index, `105` is the tag `dalkane-orbital/1`, and `202` is one metadata document. Opcode `200` stays the SVG. The parent cannot be written by the program while it runs as the new id, so the birth writes the count, the slot, and the child's index. No template id, and nothing is inscribed by this change.

- §22: a project card. The deployer of an already inscribed contract inscribes an `application/json` body that names the contract and an image inscription. The reveal key must match the contract's reveal key. A later card from that key replaces it. Opcode `1000` on Bitcoin returns witness bytes stored at initialize; Dogecoin has no witness, so the picture is its own inscription. No program is re-inscribed and the activation height does not move.

Edge-case pass. No consensus rule changed: every sentence below states what the reference already does, now with vectors.

- §5.1: `OP_0` counts as a push, so form A followed by `OP_0` is a broken `0xD1` output; `OP_1`–`OP_16`, `OP_1NEGATE` and `OP_PUSHDATA4` stop parsing. A transaction's `0xD1` outputs are classified by the first push before anything decodes. Coinbase transactions are processed like any other and have no sender.
- §6.5: the sender's script code is the P2PKH script as data. Removing `0xab` bytes from inside the pubkey hash loses the sender. `vectors/sender.json` is the mainnet Howl claim that hit this in the reference before dogex `73be46b`.
- §16 split into §16.1 format, §16.2 routing, §16.3 deposits, §16.4 sending part of a balance. New in the text: form C′ and trailing pushes after form A′; a pointer above `u32::MAX` or a has-call other than 0/1 does not decode; the pointer may be `u32::MAX − 1` and then deposits the remainder (a refund of it burns); edicts clamp, skip tokens the inputs lack, and run in order; there is no Runes split edict; per-token amounts saturate at 2^128 − 1; any non-`OP_RETURN` script can hold a parcel.
- §7.5: `parcel_send` also returns 0 for a zero amount or a nested call; fuel is charged before any `parcel_*` check.
- §9: `born` is consensus-relevant. The reference's informative receipt fields are listed and in the schema.
- §10: rows for a `0x02` message with no call, a missing target, a failed call, and a burned edict.
- §11: parcels and print ids are restored on a reorg.
- §13: status codes of the canonical builds.
- §2: a database that indexed below activation must drop that state.
- Appendix A: `/api/alkanes/events`, `/{id}/activity` and `/{id}/history`; `/calls` is ordered by height.
- `reference/decoder.ts` follows v0.4: `classifyMessage`, parcel encode/decode and routing. `extractCall` and `attachedValue` no longer take the first output that decodes.
- `vectors/parcel.json` and `vectors/sender.json`, mirrored by dogex tests `message_edge_cases`, `routing_edge_cases` and `howl_mainnet_claim_has_a_sender`.

- A pull of an inscribed Proof or Shibkane births a print. The new id is that transaction's `block:tx`, the inscribed program is what runs, and the parcel is of the new id. The program is not inscribed again. A create that carries new WASM still does not fit Dogecoin (§14, §20).

- `vectors/host-abi/rollback_parent_bad_buffer.wat`, `rollback_parent_failed_child.wat` and `rollback_parent_grandchild.wat` did not parse: part of each header comment had wrapped onto lines that were not comments. Those lines are comments again; the modules are unchanged.
- §7.5 lists `parcel_mint` and `parcel_withdraw`. Each costs 3,000 fuel, returns 1 or 0, and returns 0 from a nested call, the same as `parcel_send`.
- The README lists an independent indexer.

## Pack limits — 2026-11-26

No wire change. Howl burns 0.01 DOGE per coin claimed and accepts one claim per block. Ash's cap is 1,000 and a claim mints at most 10, one mint per block. Vigil accepts one claim per block, so a 20-block window mints at most 20. Quiet, Ember, Collar, and Bone are additional canonical builds in [spec.md §18](spec.md#18-the-pack-informative). `POST /api/alkanes/preview` runs those builds before they are inscribed. Nothing here was inscribed.

## Proof — 2026-11-26

No wire change. A new canonical build, [spec.md §20](spec.md#20-proof-informative). One deploy, one pull, one parcel. The SVG and the traits are the SHA-256 of the pull's block, transaction index, time, and sender. `GET /api/alkanes/proof/build` returns that bytecode and does not accept a replacement.

The picture was revised the same day, before anything was inscribed. Proof is a sacred-geometry print: a flower of life, a merkaba, Metatron’s cube, a vesica, a seal, or a lattice. The line under the plate, when there is one, is a Doge phrase rather than a printer’s abbreviation. The dog drawing from the first pass is a separate canonical build, [spec.md §21](spec.md#21-shibkanes-informative). `GET /api/alkanes/shibkane/build` returns that bytecode. The cap of each Proof and each Shibkane is still 1.

## 0.4.0 — 2026-11-25

Output parcels. A wallet balance sits on a Dogecoin output. The host ledger is the sheet a contract holds after a deposit. This does not change version `0x01` calls. No parcel exists on chain until something mints one, so indexers pick this up by opening the new `alkane_outpoint` column — they do not replay `0x01` history.

- Version `0x02` parcel: pointer, edicts, optional cellpack call (§16).
- Spending an output that holds a parcel with no `0xD1` message (or with a version `0x01` call) moves it to the first non-`OP_RETURN` output, as Runes do. A malformed or doubled `0xD1` message burns it.
- `env.parcel_mint` creates units of the called alkane on an output. Template `dalkanes-utxo-token-v1`, opcode `77`.
- Fair-launch bytecode is built from name, symbol, cap, and mint size. The indexer labels a contract only when that rebuild matches the code hash (§17).
- Deposit output `u32::MAX - 1` fills `incoming_*` and, on a successful call, the contract's ledger sheet.
- `env.parcel_withdraw` moves the called alkane from the contract's own ledger account onto an output.
- Canonical Pack builds: Howl (scheduled claim and den), Ash (mint from burned DOGE), Vigil (a daily block window). An indexer labels them only when the bytecode hash matches.
- `env.parcel_send` pays any token the contract holds onto an output. The canonical pool (§19) uses it: edicts are the amounts, the cellpack is the opcode, LP is a parcel, and 30 bps stays in the reserves.

Hardening pass before 0.4.0 ships (same day, nothing was on chain yet):

- **Pool.** The pair is now part of the bytecode (no `init` to front-run) and the indexer records `pair`. Remove accepts only the pool's own LP; before this, a deposit of any self-minted token could drain the reserves. Products are 128-bit, sums are checked, and add/remove take `min_lp` / `min0` / `min1`. Opcode `1` is gone.
- **Landing check (§16).** A call that sends a parcel to a missing or `OP_RETURN` output fails as a whole and refunds its deposit, instead of succeeding while the units vanish. This also protects one-per-sender mints from being spent on a bad vout.
- **No-call deposits** go to the pointer, as §16 already said; the reference had burned them.
- **Unmentioned parcels follow the first real output.** A spend with no `0xD1` message, or with only a version `0x01` call, moves input parcels to the first non-`OP_RETURN` output instead of burning them. A version `0x01` call no longer destroys the parcels its inputs carry.
- **Ambiguous is a burn.** Two or more `0xD1` outputs, or one that does not decode, run no call and burn the input parcels. Before this, a `0x01` and a `0x02` call in one transaction both ran and the second receipt overwrote the first.
- **`ledger_transfer` cannot debit another contract's sheet.** A 12-byte `from` must be the executing contract's own id, so a token cannot pull its units back out of a pool. No existing template debits another contract's 12-byte account.
- Every `OP_RETURN` output burns an edict sent to it, not only the first one.
- Pool views (`99`–`104`) refuse a deposit, so a stray deposit returns to the pointer instead of sitting on the pool's sheet outside the reserves.
- The Howl build did not parse (one extra parenthesis in opcode `106`), so building or recognising it would have stopped the reference indexer. Fixed; Howl's code hash is the one this build produces.
- Simulate credits deposits to the contract's sheet like the indexer, rejects malformed cells, and returns `outgoing`. Simulate and inspect are concurrency-limited; inspect views are capped at 1,000,000 fuel.

## 0.3.0 — 2026-11-20

Closes the open execution and reorg gaps from 0.2. Consensus-relevant: the block budget and `fuel_used` changes alter receipts, so every indexer must run a 0.3 build from mainnet activation (block 6,466,500).

- Per-block fuel budget `BLOCK_FUEL_BUDGET` = 100,000,000, pinned (§6.2, §12), with vectors in `vectors/block-fuel.json`. Exhausted calls get `ok: false`, `fuel_used: 0`.
- `fuel_used` is reported for every exit after fuel is granted, including start-function and instantiation failures (§6.3).
- A nested `call` keeps a child's writes only after the return-data copy succeeds; a bad buffer returns −1 and discards them (§7, §7.6). Failed children roll back exactly, including grandchildren.
- Reorgs restore a stored empty value as present and delete keys that were absent (§11).
- New host-ABI cases for nested rollback and setup-failure fuel; `burner.wat` for the budget vectors.

## 0.2.1 — 2026-11-20

- Mainnet activation height set to block 6,466,500 (§2), just above the 2026-11-20 tip of 6,466,091. Testnet remains unset; regtest unchanged.

## 0.2.0 — 2026-11-20

Experimental-state corrections, deliberately incompatible with the earlier source-audit profile; reindex before using this profile. Mainnet/testnet activation remains unset and off.

- Sequential in-block state; first-valid deploy per tx; nested writes keep the callee namespace; self-transfers no longer inflate balances.
- Sender proof from input 0 P2PKH SIGHASH_ALL; `alkane_sender` import; token v1 binds transfers to that sender and uses 20-byte address-payload accounts.
- Retired predictable dice and fictional DOGE-custody AMM; removed dice code-hash exception. `alkane_value` is the value burned in the carrier OP_RETURN.
- wasmi 1.1.0 and max fuel pinned; public-network activation cannot be overridden by environment.
- Lazy reads replace capped snapshots; gzip inflation bounded; checked integer decoding; strict explorer parsers.
- Added implementation-test-derived negative parser vectors and WAT cases for lazy reads, nested namespaces, self-transfer and sender visibility.

## 0.1.0 — 2026-11-20

The first public repository of the experimental draft. It records the implementation as read from source on this date. It does not claim mainnet readiness, live verification or production interoperability.

- A fresh public repository. The private draft history was deliberately not exported.
- The original draft text and three cellpack vectors were carried over, with the vector bytes recomputed and checked against the TypeScript helper only.
- A source-audit implementation status was added, with blocking defects listed.
- The ALKANES comparison and the Dogecoin carrier constraints were added.
- A TypeScript wire helper, its vector checker and JSON schemas were added.
- Activation is described as operator-configured. Mainnet and testnet default to disabled.
