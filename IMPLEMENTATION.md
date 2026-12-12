# Implementation status

Updated 2026-12-11 for v0.4.4. The reference is dogex; its implementation source is not yet public. This is still experimental, **not a production-readiness or live-chain-replay claim**.

Version `0x02` output parcels, `parcel_mint`, and the `dalkanes-utxo-token-v1` template are in the reference. Version `0x01` calls are unchanged. Opening the indexer creates the `alkane_outpoint` column; existing `0x01` receipts do not need a replay.

Fair-launch tokens are built by `POST /api/alkanes/launch/build` from name, symbol, cap, and mint size. The indexer stores `launch` on the deploy metadata only when the bytecode hashes to that build. doginals.lol inscribes the returned deploy body; it does not accept an uploaded WASM file.

Proof is a canonical build beside Howl, Ash, Vigil, and the pool. `GET /api/alkanes/proof/build` returns it. The indexer sets `canon` to `proof` only when the hash matches. Opcode `77` mints one parcel and freezes the picture. Opcodes `200` and `201` read that record back.

## Corrected and covered by reference tests

- Same-block deploy visibility and sequential storage/ledger writes through a block overlay. Later deploys are invisible to earlier calls; a transaction can deploy and call its own contract. First valid deploy per transaction wins.
- Nested writes remain under the callee's id. Children see staged storage/ledger state; staticcall and failed child writes are discarded. The call tree shares one staged state with a per-frame undo journal (no copy of the parent's writes per nested call); a failed child, a staticcall or a failed return-data copy rolls back exactly, including writes made by grandchildren.
- A successful child's writes are kept only after its return data is copied to the caller; an out-of-bounds buffer makes `call` return −1 and discards them.
- `fuel_used` is reported at every exit after fuel is granted, including instantiation/start-function failure, missing exports and a failed calldata write.
- Per-block fuel budget: `BLOCK_FUEL_BUDGET` = 100,000,000, pinned (§6.2). Calls are granted `min(requested, MAX_FUEL, remaining)`; once it is spent, later calls in the block get an exhausted receipt with `fuel_used` 0. Vectors in [vectors/block-fuel.json](vectors/block-fuel.json).
- Reorg undo distinguishes an absent storage key from a stored empty value and restores each exactly. Older undo records fall back to the previous rule.
- Self-transfer succeeds without changing the balance (and still requires a sufficient balance).
- Token v1 transfers spend only the verified sender's P2PKH hash160 account. Input 0's SIGHASH_ALL signature commits to the carrier. Sender identity is unavailable to nested calls. Token v0's bytecode cannot be repaired in place and remains unsafe; it is recognised as retired, not offered for deploy.
- The dice code-hash exception is gone. Dice is retired (predictable randomness), and custody-AMM is retired (no DOGE custody). Template routes report retirement rather than serve deploy bytes.
- `alkane_value` is the koinu burned in the carrier OP_RETURN, not change guessed from unrelated outputs. Prediction/market examples are burn/play-money demonstrations; no contract can pay out DOGE.
- wasmi pinned exactly to 1.1.0; max fuel pinned at 5,000,000. Mainnet activation is the spec constant 6,466,500 and testnet stays disabled; neither honours environment overrides.
- Code, storage and ledger reads are lazy; no 8,192-storage-key or 50,000-ledger-key snapshot caps.
- Gzip inflation stops at 512 KiB + 1, rejecting oversized output. LEB128 is checked for u128 overflow; ids and input counts are range-checked.
- dogexplorer and WatchDoge require the version byte and mirror the strict decoder; WatchDoge walks output scripts rather than scanning arbitrary transaction bytes.

The reference's targeted Alkanes and activation tests pass on Linux. Positive and negative wire cases are mirrored in [vectors/parser.json](vectors/parser.json) and the explorers' tests; host WAT cases are in [vectors/host-abi/](vectors/host-abi/). The TypeScript helper passes the wire vector checker. None of this replaces independent replay or an audit.

## Remaining gaps / migration warnings

- **0.4.4 corrections (re-check, not yet scanned).** The reference now accepts only hash types `0x01`/`0x81` for the verified sender (§6.5) and reads the declared length of an `OP_PUSHDATA1/2` first push when classifying `0xD1` outputs (§5.1). Both were reference bugs against the existing text, fixed with no activation height. Either can change a stored result only if mainnet has a call whose input 0 is signed with another `ALL`-based byte, or a transaction with `6a 4c 00 d1…` / `6a 4d 00 00 d1…` beside its call. Nobody has scanned for these yet; scan from 6,466,500 and replay from the first hit, if any.
- **Profile 2 (§25) is drafted, not scheduled.** dogex has `DALKANES_PROFILE2_HEIGHT = None` and implements §25.1–§25.3 in the runtime and §25.4–§25.5 as helpers (`profile::block_fuel_grant`, `is_deploy_candidate_at`, `inflate_wasm_at`). The block updater still calls the Profile 1 grant and deploy decoding; it must switch to those helpers before a height is set. `vectors/profile2.json` is checked by forcing `H` in tests.

- **Code hashes are constants (v0.4.1).** The reference compares each canonical build's code hash with the constants in §24 instead of rebuilding the WAT at runtime, and its tests check that the rebuilt bytes still equal them. `wat` is pinned to 1.255.0 for the `/build` routes and the parameter builds (fair launch, pool, other Collar and Bone ids), which are still recognised by rebuild. The Doge Orbital build now normalises `doge.svg` to CRLF, so an LF checkout gives the published hash. The hashes equal what the reference already produced, so nothing needs a reindex.
- **Second indexer (thedoginalsexplorer/indexers), checked 2026-11-27.** Both recognise every canonical contract deployed so far by the same hash. Both recorded the same receipts through block 6,475,327, and the four Proof prints re-run to the same receipts in the reference runtime. Later non-Proof calls in the vectors come from the second indexer and are not yet compared with the reference. Differences:
  - The Doge Orbital hash in §24 is `119e9ce9…` (18,229 bytes). It replaced `aeafccfe…`. Only the row in the table is a print program. Nothing with either hash is inscribed. Shibkane is `b69f0aa9…`. An older Proof body (`43a9ebb3…`) is not in the table and is not a print program.
  - A pull in a transaction that also deploys is refused by both, but it checks the deploy before the collection gate, so its error text can differ. Error text is informative.
  - It writes the birth keys before the program's own writes; the reference writes them after. The two only differ if a program writes `0x10`, `0x11`, `0x13`, `0x14` or `0x15` itself, which no canonical build does.
  - Labels for builds that only get a label (pool, fair launch) are computed differently. They are not consensus.

- **Sender and `0xab` (replay needed).** Reference builds before dogex `73be46b` (2026-11-26) deleted `0xab` bytes from inside the P2PKH script code, so a key whose HASH160 contains `0xab` had no sender (§6.5). The first mainnet Howl claim (tx `9d361c83…`, block 6,474,090) got `status 3` under such a build; the rule gives it a sender, so it claims. Any indexer that processed blocks from 6,474,090 with an affected build must replay from the activation height. [vectors/sender.json](vectors/sender.json) catches the bug.
- **Pre-activation state.** Early reference databases indexed below 6,466,500 under an operator setting. The reference now drops that state once at startup (contracts, storage, ledger, receipts and parcels with ids or heights below activation) so it matches an indexer that starts empty at activation (§2).
- **Activity index (informative).** The reference keeps one row per transaction that touched Dalkanes, globally and per token, for `/api/alkanes/events`, `/activity` and `/history`. It is derived during the same pass and removed on a reorg; it is not state. Receipts carry the informative fields listed in §9. Before this index, "recent calls" walked receipts in txid order, which is not time order.

- **Reindex required (pre-mainnet databases only).** v0.2 deliberately changed experimental state semantics, and v0.3 changes receipts for setup failures and adds the block budget. Mainnet has no Dalkanes state before block 6,466,500, so a mainnet indexer built from v0.3 needs no reindex. Do not reuse an old Dalkanes database as if it were v0.3 state. No automatic migration or historical-state compatibility is claimed.
- **Activation.** Mainnet activates at block 6,466,500 (§2); an indexer needs the v0.3 reference build before that block. Testnet remains off. Environment overrides work on regtest only.
- **Existing templates.** Deployed v0 token bytecode remains unauthenticated. Existing dice gets no synthetic stake parcel. Retired templates are not made safe by explorer labels. New token initialization is first-caller-wins; deploy and initialize atomically in one transaction if an initial allocation matters.
- No module validation at deploy, float-free subset, independent runtime implementation, adversarial fuzzing, or chain replay has been completed.
- **Unmentioned parcels go to the first real output.** With no `0xD1` message, parcels move to the first non-`OP_RETURN` output, as Runes do, so an unaware wallet's consolidation keeps them. A plain payment from a parcel output hands the parcel to the payee. Wallets should still guard parcel outputs the way Doginal wallets guard inscription postage.
- **Pool legs.** `ledger_transfer` refuses to debit a 12-byte account other than the executing contract's own, so no token can pull its units out of a pool's sheet. A non-canonical token can still mint without limit, so sites should still label any pool whose legs are not a recognised canonical hash.
- **One mint per sender is as farmable as on Bitcoin.** A new key costs a fee. This is left as is for now.
- Wallet: wow (`@wow/web`) builds calls with a strict encoder that round-trips through a dogex-equivalent parser, burns any `alkane_value` on the carrier OP_RETURN (default 0, explicit confirmation), uses token v1's 20-byte account cells, and checks before broadcast that input 0 is the sender's P2PKH spend signed SIGHASH_ALL. Other wallets must do the same; nothing here is a deposit.
