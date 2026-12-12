# Upgrading thedoginalsexplorer/indexers to Ðalkanes 0.5.1

What `crates/indexer` (TDE) must change so that it and dogex replay from 6,466,500 once and record the same results. File:line references are to TDE HEAD `5706e66` (its Ðalkanes code follows spec 0.4.x), under `crates/indexer/src/`. The spec sections named are normative; the dogex file named for each item is a working reference.

After the changes, run every file in `vectors/` (the drift-free copies dogex tests against). The figures there are dogex's under 0.5.1.

## 1. Pins (`crates/indexer/Cargo.toml:25-27`)

- `wasmi = "=1.1.0"` is there. Add `wasmi_core`, `wasmi_ir`, `wasmi_collections` `"=1.1.0"` and `wasmparser = "=0.239.0"` (§6.2). Build with `--locked`.
- `flate2 = "1"` (with the `zlib-rs` backend in the lockfile) must no longer decide deploys: see item 6.

## 2. Interpreter configuration (`dalkanes/vm.rs:184-187`, `mod.rs:375`, `vm.rs:546-551`)

- `vm::engine()` uses `Config::default()` with `consume_fuel`. Set every option §6.2 lists: proposals on and off as listed (floats, memory64, multi-memory, custom page sizes, wide arithmetic and SIMD off), the stack limits, and **`CompilationMode::Eager`**. Eager compilation charges no translation fuel; with lazy translation and the shared static `ENGINE` (`mod.rs:375`, `mod.rs:769`) a contract reached twice in a call tree pays translation once, which dogex never did.
- Store limits per frame (`StoreLimits`): 32 MiB memory, 65,536 table elements, 1 memory, 1 table, 1 instance (§6.2). An initial memory over 32 MiB fails instantiation with `fuel_used` = the code fee.
- Wrap the limiter so that a host allocation failure (`LimiterError::OutOfSystemMemory`) **stops the indexer** instead of recording −1 or a failed instantiation (§6.3). dogex: `alkanes/profile.rs` `FrameLimits`.
- The static engine's code map grows for ever (wasmi's `CodeMap` is append-only). A new `Engine` per top-level call, or per frame as dogex does, avoids the leak; fuel no longer depends on it once compilation is eager.

## 3. Load-time checks and fees per frame (`vm.rs:159-166`, `vm.rs:546-560`)

In this order, for every frame (top level and nested):
1. **Code fee** 8 fuel per code byte (§6.2). Grant smaller than the fee: `out of fuel`, `fuel_used` = the grant, nothing decoded.
2. Decode (`Module::new`). Failure: `fuel_used` = the code fee.
3. **Locals cap**: any function with parameters + locals > 1,024 fails to decode (`fuel_used` = the code fee). dogex: `profile::module_shape`.
4. Initial memory over 512 pages: instantiation fails, `fuel_used` = the code fee.
5. **Initial memory fee**: 1,024 per page above 16 pages. Short: `out of fuel`, `fuel_used` = the grant.
6. `set_fuel(grant − code fee − memory fee)`, instantiate, write calldata at 0x1000, call `__dalk_execute`.

TDE charges no code fee today (`vm.rs` frame setup) and caches `Module`s per contract (`vm.rs:163`).

## 4. Host imports (`dalkanes/vm.rs:198-500`)

- **Fatal errors** (`vm.rs:198-206`): `charge` sets fuel to 0 before trapping, so `fuel_used` becomes the whole grant. Under 0.5.1 the frame traps but the failed charge is **not taken**: return `Err` and leave the meter as it was (§6.4). Same for the 513th key and the new byte cap.
- **Return data after a trap** (`vm.rs:576-582`): a trapped frame's `return_hex` is empty (§6.3). TDE keeps the last `return_data`.
- **Pointers** (`vm.rs:214`, `vm.rs:224`): `ptr < 0 → −1` already matches 0.5.1 (a negative pointer is an offset ≥ 2^31, out of bounds under the 32 MiB cap). Check that a zero-length access past the end of memory is out of bounds too (§7).
- **Order** (§7): free size caps, then the charge, then context checks, the `memory` export, reads, writes. Check each import against the list; `storage_set` and `storage_get` charge before reading memory.
- **Nested calls** (`vm.rs:482-489`): depth ≥ 8 → −1 with no charge; then 10,000; then id, memory, calldata, target code, grant 0 (each −1 with the charge kept). TDE's order already matches up to the target lookup; check the target-visibility and grant-0 steps (§7.6).
- **`sha256`** (`vm.rs:334-338`): 2,000 + 3 per byte of `min(len, 65,536)`, charged before the read (§7.4).
- **`return_data`** (`vm.rs:283`): 1 per byte of `min(len, 16,384)`, charged first. **`log`**: 100 + 1 per byte, 64 entries per frame (§7.2).
- **Storage bytes** (§7.1): add `key_len + val_len` of every staged `storage_set` to a per-call-tree counter that nested failures do not roll back; over 65,536 is fatal. Report the call tree's total with the receipt so the block can apply its cap.
- **`incoming_get`** (`vm.rs:319`): `i < 0` → −1 is right (unsigned `i`).

## 5. Block fuel and storage (`dalkanes/mod.rs:711-770`, `mod.rs:908`)

- `mod.rs:748-755` refuses every call when `R` = 0 and grants `min(budget)`. 0.5.1: `want = max(1, min(fuel, MAX_FUEL))`, grant = `min(want, max(R, min(100,000, P)))` with a 10,000,000 floor pool `P` per block. A grant of 0 refuses the call (`ok: false`, `fuel_used` 0, error `block fuel budget exhausted`). After the call, `fuel_used` is paid from `R` first and the rest from `P` (§6.2). Vectors: `block-fuel.json`.
- Block storage cap: a successful call whose storage bytes would take the block past 4,194,304 fails with error `block storage cap` (after the landing check, before a print birth is recorded).
- A pull refused by §20.1 touches neither `R` nor `P` (already so at `mod.rs:747`).

## 6. Deploys (`dalkanes/wire.rs:221-270`, `dalkanes/mod.rs:844-855`, `lib.rs:1581-1602`, `lib.rs:2669-2696`)

- **Candidate** (`wire.rs:226-228`): body must *begin with* `\0ALK` or `\0asm`, or the content type contains `wasm`/`alkane`; no `find` anywhere in the body (§4.1). No prefix scan when locating the body (§4.2).
- **Gzip** (`wire.rs:255-257`): `flate2::read::GzDecoder` ignores trailing bytes and, with `zlib-rs`, rejects incomplete codes differently from miniz. Replace it with the exact reader of §4.2.1: one member, nothing after it, complete Huffman codes except the two RFC 1951 cases, the listed header rules, output stop at 524,289 bytes. dogex's `src/alkanes/inflate.rs` is a dependency-free reader written after zlib's `puff`, with those rules. Vectors: `deflate.json`.
- **Reveal** (§4.1): TDE takes deploys from the inscription content tree (`mod.rs:844`), which exists only when `content_store == "full"` (`lib.rs:1602`) and follows ord's first-sat / offset-0 rules (`lib.rs:1593`). 0.5.1 defines the reveal without them: read input 0 of every transaction (coinbase included) with the ord-dogecoin push reader (`lib.rs:2669` is that reader, quirks included), apply the grammar, and keep Ðalkanes' own pending chains keyed by the last txid, empty at activation, restored on reorg. A deploy must not depend on the content store setting or on which output or sat the inscription lands on. Vectors: `deploy-reveal.json`.

## 7. Wire (`dalkanes/wire.rs:75-82`)

- `is_d1_output` accepts any first push beginning `D1`. 0.5.1: the first push is exactly `D1` (declared length 1), or has declared length ≥ 2 and its present bytes begin `D1 01` or `D1 02` (§5.1). A truncated first push counts only when those two bytes are present. Vectors: `parcel.json` `messages` (`unknown_version` is now `none`; `memo_starting_d1_*`; `pushdata1_*_running_past_the_end_*`).

## 8. Sender (`dalkanes/sig.rs:110-156`)

- `two_pushes` (`sig.rs:110-131`) accepts `OP_PUSHDATA1`/`2`. 0.5.1: exactly two direct pushes `0x01`–`0x4b`, nothing after (§6.5 rule 2).
- `sender` (`sig.rs:138-140`) has no coinbase check: input 0 with a null prevout has no sender.
- Hash type (`sig.rs:145`): `0x01` only; drop `0x81`.
- `from_der_lax` + `normalize_s` (`sig.rs:149-150`): replace with strict DER (BIP 66 on the signature without its hash-type byte), `R`, `S` in [1, n−1], and reject `S > n/2`; then parse the compact `(R, S)` and verify.
- `PublicKey::from_slice` (`sig.rs:148`) accepts hybrid keys `06`/`07`. Check the prefix first: `02`/`03` with 33 bytes or `04` with 65 bytes.
- Vectors: `sender.json` (14 cases).

## 9. Print gate (`dalkanes/mod.rs:724-738`)

- Already compares the SHA-256 of the deployed wasm with the §24 table (`canon_of(&hex::encode(Sha256::digest(&code)))`). Keep it that way; do not gate on a stored label.
- `mod.rs:752-754` makes the would-be print id visible before execution; dogex does so only when the birth commits. Unreachable today (no print program imports `call`), but a future print program could see itself. Make it visible only at commit (§20.1 step 3).

## 10. Smaller items

- `lib.rs:2799-2808` reads output values as `f64` and rounds `value × 1e8`. Exact only below 2^53 koinu; parse the decimal string so `alkane_value` (§6.5) is exact.
- Parcel amounts saturate at 2^128 − 1 (`mod.rs:422-427`): already so.

## 11. Replay

Drop every Ðalkanes tree (code, meta, storage, ledger, receipts, parcels, births, activity) and re-run from 6,466,500 under 0.5.1, re-deriving deploys from the blocks. The four Proof prints in `mainnet-receipts.json` give the expected `fuel_used` under 0.5.1; the 23 cases marked `"rules": "0.4"` are 0.4 figures, and only the two replays can confirm theirs.
