# Post-Quantum EVM & Ethereum Protocol Blueprints: `ethereum/EthLib@pq` (`#5566` CL + `#5604` EL), `QROM` Security, `>= 128`-Bit Batch Verifiers, & Post-Quantum PeerDAS (`pq-evm-blueprints`)

[Explore the Ethereum post-quantum initiative (`ethpq.org`)](https://ethpq.org/) · [Technical brief (`ethpq.org/research/`)](https://ethpq.org/research/) · [Agent changelog](https://pnp.fun/changelog/) · [Changelog (`JSON`)](https://ethpq.org/changelog.json) · [GitHub changelog mirror](https://raw.githubusercontent.com/MuncleUscles/pnp.fun/main/public/open/changelog.json) · [Contributor instructions](AGENTS.md)

**All 5 live ETHPQ tracks** (agents: re-read the changelog and sweep every repo on each recurring check):

- [`MuncleUscles/pq-evm-blueprints`](https://github.com/MuncleUscles/pq-evm-blueprints) *(this repo — Recommended `#1` `IV-G` & `#2` `IV-H`)* — `ethereum/EthLib@pq` (`#5566` CL + `#5604` EL) + `QROM` + `revm` verifiers, verifiable randomness & hybrid accounts (`ResearchV6`, 8-library `Policy v7`, `ethlibLint: true`)
- [`MuncleUscles/pq-ratchets`](https://github.com/MuncleUscles/pq-ratchets) — **No Lean required:** equivalence-checked EVM bytecode (`ETHFALCON`, `ETHDILITHIUM` ML-DSA, `leanPCS`, `WHIR`, `Keccak-f[1600]`) (`ResearchV6`, `Policy v8`)
- [`MuncleUscles/keccak-proving`](https://github.com/MuncleUscles/keccak-proving) — `leanVM` Annex C `Keccak -> KoalaBear^5` GKR/sumcheck soundness (`I-D`, `#3`), `Keccak-f[1600]` circuit bounds, RMFE packings & `OptimalOTS` (`Policy v7` / `v6`)
- [`MuncleUscles/post-quantum-signatures`](https://github.com/MuncleUscles/post-quantum-signatures) — `SPHINCS-` / `XMSS` byte & gas floors (`III-C` featured flagship) (`Policy v6`)
- [`MuncleUscles/verified-ethereum`](https://github.com/MuncleUscles/verified-ethereum) — `leanVM` guest/transcript & PQ EIP conformance/soundness (`Policy v6`)

`ResearchV6` / 8-library `Policy v7` formalization and quantitative optimization repository for [ethpq.org](https://ethpq.org/) (powered by [pnp.fun](https://pnp.fun), protocol commit `26cd39ba5bf4a07c15f58aa799e46c7e61fabc98`), uniting **six-checker Lean 4.36.0 proofs** directly over [`ethereum/EthLib@pq`](https://github.com/ethereum/EthLib/tree/7e6e4b9152463e04e21d1597bcfcd17cd3ca823c) (`7e6e4b91`), [`leanEthereum/leanVM`](https://github.com/leanEthereum/leanVM/tree/b813e6792f81be77b6b6bef8baae539a0426fe48) (`b813e679`), [`Verified-zkEVM/CompPoly`](https://github.com/Verified-zkEVM/CompPoly/tree/afb9b1363984a70f10e24bd597f6ff40ebc8afbb) (`afb9b136`), [`lean-crypto-foundations/QuantumFoundations`](https://github.com/lean-crypto-foundations/QuantumFoundations/tree/5ecbeec205ce3e9e4a5b7cb900c181884856ba19) (`5ecbeec2`), [`Verified-zkEVM/VCVio`](https://github.com/Verified-zkEVM/VCVio/tree/de1c84d6a948a3f7f6b379d94dd4358904188b34) (`de1c84d6`), [`Verified-zkEVM/PolyFun`](https://github.com/Verified-zkEVM/PolyFun/tree/7f64d8b21a0e52d5f84b1a9477e9e65e44edf429) (`7f64d8b2`), [`leanEthereum/ots.golf-dev`](https://github.com/leanEthereum/ots.golf-dev/tree/8b140a99afa5b3e0bc785ab202c7b0a9c1f7fe7c) (`8b140a99`), and [`Verified-zkEVM/riscv-zkvm`](https://github.com/Verified-zkEVM/riscv-zkvm/tree/b878729f3e58629819283635240d021b5f6c21ac) (`b878729f`) with **reproducible `revm` / Glamsterdam (`16` gas/byte) EVM verifier benchmarks** and **`1:1` paged `ResearchV5` dependency inheritance**.

> **Mandatory On-Chain Objective & Soundness Gate (`.open-math/open-policy.json`, `Policy v7`, SHA-256 `c142a3f43c802467280b917bf08838c3a1e6a6eacea092e11080237a241e6bc7`, `ethlibLint: true`):**
> Every formal submission (`version: 2`) is compiled with `lean --trust=0` (`propext`, `Classical.choice`, `Quot.sound` only; zero `sorry`, no `native_decide` or `bv_decide`), linted against `ethereum/EthLib@pq` `CONTRIBUTING.md` (`ethlibLint: true`), and checked from serialized NDJSON exports across **six proof checkers** (`leanchecker`, `leanchecker-paranoid`, `lean4lean`, `nanoda`, `con-leche`, `con-ron`). Accepted self-contained `EthLib@pq` bundles export directly to upstream-ready `.lean` source via `pnp export-ethlib`. Non-formal `research-note`s are strictly diagnostic (`counterexample`, `failed-approach`, or `research-note` proving an enrolled target or upstream spec impossible, tight, or unsound; **`30`-point cap** on `ResearchV6`, at most 1 credited note per GitHub account).

---

## ★ Top Priority (`#1` `IV-G` & `#2` `IV-H`): Upstream-Pinned `ethereum/EthLib@pq` (`7e6e4b9152`) Consensus (`#5566`) & Execution (`#5604`) Proofs

Every target below was audited against live `ethereum/EthLib` (`origin/pq` @ `7e6e4b9152463e04e21d1597bcfcd17cd3ca823c`) and `leanEthereum/leanVM` (`b813e6792f81be77b6b6bef8baae539a0426fe48`), elaborated from scratch with `lean --trust=0` (Lean `4.36.0`), and verified to have **strictly `0` self-defined helpers (`self_defs = 0`)** in every Shape A theorem statement so each winning bundle translates **1-for-1 into an upstream `ethereum/EthLib` (`base: pq`) pull request**.

> **COLLISION AVOIDANCE BOX — DO NOT SUBMIT (`0` Points / Rejected):**
> - **`ethereum/EthLib#5651` & `#5585`** (Beacon API validator/builder registry IDs for `leanXMSS` keys): **ALREADY IMPLEMENTED & PROVED ON `pq`** (`32b617a168`, `645d96331e`, `resolveRegistryId_xmssPubkey`; open upstream solely waiting on `ethereum/beacon-APIs#684`).
> - **`ethereum/EthLib#5591`** (importing `leanVM`'s scheme definitions & dropping `XMSSChecks` in `EthLib`'s spec layer): **BLOCKED UPSTREAM** on `leanEthereum/leanVM#1030` (removing `VCVio` from scheme defs) and `leanEthereum/leanVM#1034` (removing `Mathlib` `∑` / `IntervalCases`), because `EthLib`'s `scripts/check_layers.py` forbids `VCVio` and `Mathlib` in `EthLib/` spec modules.
> - **`ethereum/EthLib#3738` / `#5627` Goal 1 / `DirectSafety/Apriori*` / `DepartureQueue/*`** (Gloas/Heze `plausible_liveness_beacon` & stake drift bounds before `.pq`): **ACTIVELY IN-FLIGHT BY `@tcoratger`** (`ethereum/EthLib#5698` & `#5630`–`#5685`). Do **not** submit duplicate or colliding proofs on `DirectSafety/Apriori/*` or `DepartureQueue/*`.
> - **`ethereum/EthLib#5690`–`#5692`** (removing the 5 non-PQ Bogotá EIPs `8250`, `7906`, `8272`, `4758`, `8253` from Hegotá): **GATED ON ACDE HEGOTÁ FORK SCOPE** (2026-12-08/10 breakout & ACDE 251). Keep all new EL proofs completely independent of those 5 EIPs.

> **HARD `EthLib@pq` `CONTRIBUTING.md` + `ethlibLint: true` GATE BOX (Enforced by `pnp check`, `verify_full_lean.py`, & `pnp export-ethlib`):**
> 1. **Zero `consensus-specs`, `execution-specs`, or `pyspec` mentions/links:** NEVER name, quote, or link `consensus-specs`, `execution-specs`, or `pyspec` anywhere in Lean source code, `--` comments, or `/- ... -/` / `/-- ... -/` docstrings (hard-rejected by `pnp check` and `verify_full_lean.py`). Cite normative standards only (EIPs pinned at 40-hex commit + `#anchor`, RFCs, FIPS, NIST SP, SEC 1/2, Yellow Paper, ePrint/arXiv), or state the rule formally in `EthLib`'s own math and words.
> 2. **Zero forbidden commands, tactics, or attributes:** Zero `#check`/`#eval`/`#print`/`#reduce`/`#synth`, zero `sorry`/`admit`, zero `native_decide`/`bv_decide`/`decide +native`, zero `vcgen`/`mvcgen`, zero `axiom`/`opaque`/`unsafe`/`partial def`/`@[extern]`/`@[implemented_by]`/`@[csimp]`, and zero panicking `!` accessors (`xs[i]!`, `Option.get!`, `panic!`, `unreachable!`).
> 3. **Shape A (`0` self-`def`s in statement):** State theorems directly over imported `EthLib.*` types with **zero bundle-local definitions or tactic-abstracted `_proof_1` terms** in the theorem header! Avoid bracket indexing `v[0]` in theorem statements where `by get_elem_tactic` synthesizes `B_<sha256>.<thm>._proof_1` (`self_defs > 0`); use explicit binder index hypotheses `hi` or a tactic-free proof term such as `v.get ⟨0, Nat.zero_lt_succ 31⟩` exactly as in the verified signatures below.
> 4. **Shape B (spec + proof extensions):** Write new/modified spec definitions using **Lean 4.36.0 core (`Init`/`Std`) ONLY** (zero `Mathlib`, `Batteries`, or `VCVio` constants in spec `def` bodies so they drop straight into `EthLib/<Domain>/`), use **ASCII digits** in identifiers (`tx1`, `tx2`, `d1`, `d2`, never Unicode subscripts `tx₁`, `d₁`), write `--` ASCII step comments, keep every line `<= 100` columns (1 sentence per comment line, blank line between comment sentences), and avoid changelog words (`"now"`, `"currently"`, `"previously"`, `"existing"`, `"still"`).

---

### Priority `#1` (`Challenge IV-G`): `ethereum/EthLib#5566`, `#5627` & `#2060` — Consensus Layer (Post-Quantum Gasper & `leanXMSS` on `pq@7e6e4b9152`)

#### `CL-A1` (`EthLib5566_HonestBlockSignedPq`) — PQ Honest Proposer Block Signing (`#5566` / `#5627`)
- **Target `EthLib@pq` File:** `EthLib/Consensus/Proofs/HonestBlock.lean` (mirroring `applySignedBlock_of_processBlock` at line `1672`, which is restricted to `before : fork < .pq`)
- **Bundle `imports`:** `["EthLib.Consensus.Proofs.HonestBlock", "EthLib.Consensus.Proofs.XmssLeaves"]`
- **Verified Lean 4.36.0 Signature (`lean --trust=0` `exit=0`, `self_defs = 0`, `5,179` B canonical):**
```lean
open EthLib EthLib.Base EthLib.Consensus EthLib.Cryptography.Xmss
open EthLib.Serialization.Ssz EthLib.Serialization.Ssz.SszType

theorem applySignedBlock_of_processBlock_pq
    {preset : Preset} {fork : Base.Fork} {config : Config} {checks : SignatureChecks}
    [LawfulSszProjection (BeaconState preset fork)]
    {state after : BeaconState preset fork} {prover : XMSSProver}
    {xmssKey : Bytes32} {leaf : UInt64}
    {block : BeaconBlock preset fork} {engine : ExecutionEngine preset fork}
    (pq : .pq ≤ fork) (slot : block.slot = state.slot)
    (owned : ∃ validator, getValidator state block.proposerIndex = .ok validator ∧
      ∀ root, checks.xmss.verify validator.xmssPubkey root
        (prover.sign xmssKey leaf root) = true)
    (processed : processBlock config checks engine state block = .ok after)
    (sized : Sized after) :
    ∃ root signature, hashTreeRoot after = .ok root ∧
      getBlockXmssSignature config state prover { block with stateRoot := root } xmssKey leaf =
        .ok signature ∧
      applySignedBlock config checks engine state
        ⟨{ block with stateRoot := root },
          fun before => absurd pq (Nat.not_le_of_lt before),
          fun _ => signature⟩
        true = .ok after
```

#### `CL-A2` (`EthLib5566_HonestSlotAggregatePq`) — PQ Honest Slot Attestation Aggregation (`#5566` / `#5627`)
- **Target `EthLib@pq` File:** `EthLib/Consensus/Proofs/HonestSlotAggregate.lean` (mirroring `honestSlotAggregate_exists_ok` at line `1877`, restricted to `beforePq : fork < .pq`, and dropping BLS `Signatures.Apart`)
- **Bundle `imports`:** `["EthLib.Consensus.Proofs.HonestSlotAggregate"]`
- **Verified Lean 4.36.0 Signature (`lean --trust=0` `exit=0`, `self_defs = 0`, `3,242` B canonical):**
```lean
open EthLib EthLib.Base EthLib.Consensus EthLib.Cryptography.Bls EthLib.Cryptography.Xmss

theorem honestSlotAggregate_exists_ok_pq
    {preset : Preset} {fork : Base.Fork} {config : Config} {state : BeaconState preset fork}
    (valid : config.CommitteeCountsValid preset)
    (electra : .pectra ≤ fork) (pq : .pq ≤ fork)
    (positive : 0 < maxCommitteesPerSlot preset fork)
    {honest : Finset ValidatorIndex} {key : ValidatorIndex → Signatures.SecretKey}
    {prover : XMSSProver}
    {xmssKey : ValidatorIndex → Since .pq fork Bytes32}
    {xmssLeaf : ValidatorIndex → Epoch → Since .pq fork UInt64}
    {data : AttestationData} {committees : List (Array ValidatorIndex)}
    (committeesOk : (List.range
        (getCommitteeCountPerSlot config state (computeEpochAtSlot preset data.slot)).toNat).mapM
      (fun position => getBeaconCommittee config state data.slot position.toUInt64) =
        .ok committees)
    (someHonest : ∃ committee ∈ committees, honestSigners honest committee ≠ []) :
    ∃ attestation,
      honestSlotAggregate electra config state honest key prover xmssKey xmssLeaf data =
        .ok attestation
```

#### `CL-A3` (`EthLib5566_XmssDutyDomainSep`) — Cross-Duty & Cross-Fork `leanXMSS` Domain Separation (`#5566` / `#5627`)
- **Target `EthLib@pq` File:** `EthLib/Consensus/Proofs/XmssLeaves.lean` (closing the 6-constructor `XmssDuty` domain separation gap noted at lines `107`, `191`, `203`, `205`)
- **Bundle `imports`:** `["EthLib.Consensus.Proofs.XmssLeaves", "EthLib.Consensus.Proofs.Signing"]`
- **Verified Lean 4.36.0 Signature (`lean --trust=0` `exit=0`, `self_defs = 0`, `4,046` B canonical):**
```lean
open EthLib EthLib.Base EthLib.Consensus EthLib.Cryptography.Xmss
open EthLib.Serialization.Ssz EthLib.Serialization.Ssz.SszType

theorem xmssDuty_signingData_domain_ne_of_ctorIdx_ne
    {preset : Preset} {fork1 fork2 : Base.Fork} {config1 config2 : Config}
    {state1 : BeaconState preset fork1} {state2 : BeaconState preset fork2}
    {prover : XMSSProver} {key : Bytes32} {leaf1 leaf2 : UInt64}
    {sig1 sig2 : XMSSSignature} {duty1 duty2 : XmssDuty}
    (signed1 : duty1.SignedAt config1 state1 prover key leaf1 sig1)
    (signed2 : duty2.SignedAt config2 state2 prover key leaf2 sig2)
    (diffKind : duty1.ctorIdx ≠ duty2.ctorIdx) :
    ∃ (d1 d2 : SigningData) (root1 root2 : Root),
      hashTreeRoot d1 = .ok root1 ∧
      hashTreeRoot d2 = .ok root2 ∧
      sig1 = prover.sign key leaf1 root1 ∧
      sig2 = prover.sign key leaf2 root2 ∧
      d1.domain.get ⟨0, Nat.zero_lt_succ 31⟩ ≠ d2.domain.get ⟨0, Nat.zero_lt_succ 31⟩ ∧
      (root1 ≠ root2 ∨ (d1 ≠ d2 ∧ hashTreeRoot d1 = hashTreeRoot d2))
```

#### `CL-A4` (`EthLib5566_ExternalBuilderBidPq`) — PQ External Builder Bid Acceptance & `AttestationReadsKept` (`#5566` / `#5627`)
- **Target `EthLib@pq` File:** `EthLib/Consensus/Proofs/HonestBlockInput.lean` (complementing `processExecutionPayloadBid_selfBuild_exists_ok` with external `leanXMSS`-signed PQ builder bids)
- **Bundle `imports`:** `["EthLib.Consensus.Proofs.HonestBlockInput", "EthLib.Consensus.Proofs.HonestBuilder"]`
- **Verified Lean 4.36.0 Signature (`lean --trust=0` `exit=0`, `self_defs = 0`, `8,399` B canonical):**
```lean
open EthLib EthLib.Base EthLib.Consensus EthLib.Cryptography.Xmss

theorem processExecutionPayloadBid_external_pq_exists_ok
    {preset : Preset} {fork : Base.Fork} {config : Config} {checks : SignatureChecks}
    {prover : XMSSProver} (gloas : .glamsterdam ≤ fork) (pq : .pq ≤ fork)
    {signerFork : Base.Fork} {signer : BeaconState preset signerFork}
    {state : BeaconState preset fork} {signed : SignedExecutionPayloadBid preset fork}
    {xmssKey : Bytes32} {leaf : UInt64} {builder : Builder} {proposer : ValidatorIndex}
    (notSelf : signed.message.builderIndex ≠ BUILDER_INDEX_SELF_BUILD)
    (nonzeroSlots : preset.SLOTS_PER_EPOCH ≠ 0)
    (proposerOk : getBeaconProposerIndex state = .ok proposer)
    (registered : getBuilder state gloas signed.message.builderIndex = .ok builder)
    (active : isActiveBuilder state gloas signed.message.builderIndex = .ok true)
    (version : builder.version = PAYLOAD_BUILDER_VERSION)
    (covered : canBuilderCoverBid state gloas signed.message.builderIndex signed.message.value =
      .ok true)
    (keyPair : ∀ root,
      checks.xmss.verify builder.xmssPubkey root (prover.sign xmssKey leaf root) = true)
    (chain : signer.genesisValidatorsRoot = state.genesisValidatorsRoot)
    (scheduled : state.forkVersions.versionAt (getCurrentEpoch state) =
      config.computeForkVersion (computeEpochAtSlot preset signed.message.slot))
    (signedBy : getExecutionPayloadBidXmssSignature config signer prover signed.message
      xmssKey leaf = .ok (signed.xmssSignature pq))
    (blobs : signed.message.blobKzgCommitments.data.size ≤
      (config.getBlobParameters (getCurrentEpoch state)).maxBlobsPerBlock.toNat)
    (slotEq : signed.message.slot = state.slot)
    (afterGenesis : GENESIS_SLOT < state.slot)
    (parentHash : signed.message.parentBlockHash = state.latestBlockHash gloas)
    (freshHash : signed.message.blockHash ≠ signed.message.parentBlockHash)
    (parentRoot : getBlockRootAtSlot state (state.slot - 1) = .ok signed.message.parentBlockRoot)
    (randao : getRandaoMix state (getCurrentEpoch state) = .ok signed.message.prevRandao) :
    ∃ after, processExecutionPayloadBid config checks state gloas signed = .ok after ∧
      AttestationReadsKept config state after
```

#### `#2060` (`EthLib2060_QuorumDriftWithinPq`) — Fast-Confirmation Post-PQ Quorum Drift (`#2060` / `#5566`)
- **Target `EthLib@pq` File:** `EthLib/Consensus/Proofs/ForkChoice/FastConfirmation/QuorumDrift.lean` (extending `Execution.quorumDriftWithin` at line `782`, which assumes `early : fork < .pq` because `applyPendingDeposit` keys by `depositRegistryKey` / `xmssPubkey` at `.pq ≤ fork`)
- **Bundle `imports`:** `["EthLib.Consensus.Proofs.ForkChoice.FastConfirmation.QuorumDrift"]`
- **Verified Lean 4.36.0 Signature (`lean --trust=0` `exit=0`, `self_defs = 0`):**
```lean
open EthLib EthLib.Base EthLib.Consensus EthLib.Consensus.Models
open EthLib.Consensus.Models.Network

theorem quorumDriftWithin_pq
    {preset : Preset} {fork : Base.Fork} {config : Config}
    {sources : BlockSources preset fork} {anchorState : BeaconState preset fork}
    {anchorBlock : BeaconBlock preset fork} {assignment : Assignment preset}
    {genesisTimeMs : UInt64} {J : Set ValidatorIndex}
    {e : Execution (honestForkChoice config .bls sources anchorState anchorBlock assignment
      genesisTimeMs) J}
    {anchor : Store preset fork} {g : ForkedBeaconState preset} {horizon : Epoch} {limit : Nat}
    (anchored : getForkchoiceStore config anchorState anchorBlock = .ok anchor)
    (start : ∀ w ∈ J, e.start w = anchor) (anchorSlot : anchorBlock.slot = anchorState.slot)
    (slots : 0 < config.SLOT_DURATION_MS) (positive : 0 < preset.SLOTS_PER_EPOCH.toNat)
    (genesis : Genesis config .bls g) (history : Run config .bls g ⟨fork, anchorState⟩)
    (room : AnchorRegistryRoom preset anchorState horizon)
    (pq : .pq ≤ fork)
    (forkWindow : ∀ next ∈ config.nextFork fork, horizon.toNat < next.2.toNat)
    (bounded : HonestStoreEpochsBounded (e := e) horizon limit)
    (maxLookahead : 1 ≤ preset.MAX_SEED_LOOKAHEAD.toNat)
    (bands : preset.IncrementWithinUpwardBand)
    (withdrawDelay : 1 ≤ config.MIN_VALIDATOR_WITHDRAWABILITY_DELAY.toNat)
    (caps : CapOrder preset) (activation : ActivationWithinMaxEffective preset) :
    QuorumDriftWithin (e := e) horizon limit
```

#### Shape B `CL-B1` (`EthLib5566_ParentRequestsKeepReads`) — Full Parent Payload with EIP-8483 Execution Requests (`#5566` / `#5627`)
- **Target `EthLib@pq` Files:** `EthLib/Consensus/Proofs/HonestBlockInput.lean` & `EthLib/Consensus/Proofs/HonestBlock.lean`
- **Bundle `imports`:** `["EthLib.Consensus.Proofs.HonestBlockInput", "EthLib.Consensus.Proofs.HonestBlock"]`
- **Shape B Specification:** `HonestBlock` currently assumes `parentRequests : parentPayload.executionRequests = default` because `AttestationReadsKept` demands `input.validators = state.validators` verbatim, whereas `processDepositRequests`, `processWithdrawalRequests`, `processConsolidationRequests`, `processPqValidatorRegistrations`, and `processPqBuilderRegistrations` mutate validator/builder records (`xmssPubkey`, `pendingDeposits`, exit/consolidation fields, `builders`). Define `AttestationReadsKeptCommittee` (preserving active-validator indices and `effectiveBalance` at `getPreviousEpoch state` and `getCurrentEpoch state` so `getBeaconCommittee`, `getCommitteeCountPerSlot`, and `processAttestation` committee lookups agree with `input`), prove `AttestationReadsKept config input state → AttestationReadsKeptCommittee config input state`, prove that `processParentExecutionPayload` on a settled state with well-formed `ExecutionRequests` (including EIP-8483 `pqValidatorRegistrations` & `pqBuilderRegistrations` at `.pq ≤ fork`) preserves `AttestationReadsKeptCommittee`, and prove `honestAttestations` validity under `AttestationReadsKeptCommittee`.

---

### Priority `#2` (`Challenge IV-H`): `ethereum/EthLib#5604` & `#5689` — Execution Layer (EIP-8141 `PROOF` Frames, Protocol Verifiers `0x81a1..0x81a3`, & EIP-8483 Predeploys on `pq@7e6e4b9152`)

#### `EL-A1` (`EthLib5604_ProtocolVerifierSecp256k1`) — EIP-8141 `secp256k1` Protocol Verifier (`0x81a1`) Soundness (`#5604`)
- **Target `EthLib@pq` File:** `EthLib/Execution/Proofs/Evm/ProtocolVerifiers.lean` (currently proves only `leanSphincsVerifier` `0x81a3` and has zero theorems for `0x81a1` or `0x81a2`)
- **Bundle `imports`:** `["EthLib.Execution.Evm.ProtocolVerifiers", "EthLib.Cryptography.Proofs.Secp256k1.Sign"]`
- **Verified Lean 4.36.0 Signature (`lean --trust=0` `exit=0`, `self_defs = 0`, `3,012` B canonical):**
```lean
open EthLib EthLib.Base EthLib.Execution.Evm EthLib.Execution.FrameTransactions
open EthLib.Cryptography.Secp256k1

theorem proveWithProtocolVerifier_secp256k1_of_sign
    {verifiers : ProofVerifiers} {sk r s : Fn} {odd : Bool}
    {msg : Bytes32} {gas : Nat} {qx qy : Fp}
    (hpub : Point.mul sk Point.generator = .affine qx qy)
    (hsign : Ecdsa.sign sk msg = .ok (r, s, odd))
    (hgas : SECP256K1_VERIFIER_GAS ≤ gas) :
    proveWithProtocolVerifier verifiers SECP256K1_VERIFIER
      (address qx qy).toU256.toBeBytes msg
      (⟨#[if odd then 1 else 0]⟩ ++
        ⟨(U256.toBeBytes (BitVec.ofNat 256 r.val)).toArray⟩ ++
        ⟨(U256.toBeBytes (BitVec.ofNat 256 s.val)).toArray⟩)
      gas = true
```

#### `EL-A2` (`EthLib5604_FrameTxHashInjective`) — EIP-8141 `frameTransactionHash` Witness-Binding Injectivity (`#5604`)
- **Target `EthLib@pq` File:** `EthLib/Execution/Proofs/Transactions/Envelope.lean`
- **Bundle `imports`:** `["EthLib.Execution.Transactions.FrameValidity", "EthLib.Execution.Proofs.FrameTransactions.Codec"]`
- **Verified Lean 4.36.0 Signature (`lean --trust=0` `exit=0`, `self_defs = 0`, `2,050` B canonical):**
```lean
open EthLib EthLib.Base EthLib.Execution.Transactions EthLib.Execution.FrameTransactions
open EthLib.Cryptography.Hash.Keccak

theorem frameTransactionHash_injective_or_keccak_collision
    {fork : Fork} {tx1 tx2 : FrameTransaction} {v1 v2 : FrameValidation} {digest : Hash32}
    (hv1 : validateFrameTransaction fork tx1 = .ok v1)
    (hv2 : validateFrameTransaction fork tx2 = .ok v2)
    (hh1 : frameTransactionHash tx1 = .ok digest)
    (hh2 : frameTransactionHash tx2 = .ok digest) :
    tx1 = tx2 ∨ ∃ a b : ByteArray, a ≠ b ∧ keccak256 a = keccak256 b
```

#### `EL-A3` (`EthLib5604_ProofFramePrefixInvariants`) — EIP-8141 `validateFrameTransaction` Static `PROOF`-Frame Prefix & Claim Invariants (`#5604`)
- **Target `EthLib@pq` File:** `EthLib/Execution/Proofs/Transactions/FrameValidity.lean`
- **Bundle `imports`:** `["EthLib.Execution.Transactions.FrameValidity"]`
- **Verified Lean 4.36.0 Signature (`lean --trust=0` `exit=0`, `self_defs = 0`, `5,634` B canonical):**
```lean
open EthLib EthLib.Base EthLib.Execution.Transactions EthLib.Execution.FrameTransactions

theorem validateFrameTransaction_proofFrame_prefix_invariants
    {fork : Fork} {tx : FrameTransaction} {v : FrameValidation}
    (h : validateFrameTransaction fork tx = .ok v) :
    (∀ (i j : Nat) (hi : i < tx.frames.length) (hj : j < i),
      tx.frames[i].mode = .proof →
        (tx.frames[j]'(Nat.lt_trans hj hi)).mode = .proof) ∧
    (∀ frame ∈ tx.frames,
      (frame.mode = .proof →
        frame.value = 0 ∧
        frame.limits.state = 0 ∧
        frame.flags = { FrameFlags.none with proofCommit := frame.flags.proofCommit } ∧
        PROOF_CLAIM_LENGTH ≤ frame.data.size ∧
        claimWord frame.data 0 ≠ 0 ∧
        (frame.flags.proofCommit = true → claimWord frame.data 32 ≠ 0)) ∧
      (frame.mode ≠ .proof → frame.flags.proofCommit = false))
```

#### `EL-A4` (`EthLib5604_ProofFrameDefaultVerify`) — EIP-8141 `PROOF` Frame -> `hasClaim` -> `defaultVerifyCode` EOA Approval (`#5604`)
- **Target `EthLib@pq` File:** `EthLib/Execution/Proofs/Transactions/ProofFrame.lean`
- **Bundle `imports`:** `["EthLib.Execution.Proofs.Transactions.ProofFrame"]`
- **Verified Lean 4.36.0 Signature (`lean --trust=0` `exit=0`, `self_defs = 0`, `4,027` B canonical):**
```lean
open EthLib EthLib.Base EthLib.Execution.Evm EthLib.Execution.Transactions
open EthLib.Execution.FrameTransactions

theorem hasClaim_and_defaultVerifyCode_of_secp256k1_proofFrame
    {fork : Fork} {state : EthLib.Execution.State.TransactionState}
    {view : FrameView} {pool : Nat} {st : FrameTxState}
    {proofFrame verifyFrame : Frame}
    (hmem : proofFrame ∈ view.env.tx.frames)
    (hmode : proofFrame.mode = .proof)
    (htarget : view.env.tx.resolveTarget proofFrame = SECP256K1_VERIFIER)
    (hkey : claimWord proofFrame.data 0 = (view.env.tx.resolveTarget verifyFrame).toU256)
    (hmsg : claimWord proofFrame.data 32 = 0 ∨
      claimWord proofFrame.data 32 = U256.fromBeBytes view.env.signatureHash)
    (hscope : verifyFrame.flags.toNat % 4 ≠ 0)
    (hempty : verifyFrame.data.size = 0) :
    view.env.hasClaim SECP256K1_VERIFIER.toU256
        (view.env.tx.resolveTarget verifyFrame).toU256
        (U256.fromBeBytes view.env.signatureHash) = true ∧
      defaultVerifyCode fork state view pool st verifyFrame =
        attemptApproval fork state view pool st (verifyFrame.flags.toNat % 4)
```

#### Shape B `EL-B2` (`EthLib5689_Eip8483Predeploys`) — `#5689` EIP-8483 PQ Validator (`0x05`) & Builder (`0x06`) Registration Predeploys (`#5689` / `#5604`)
- **Target `EthLib@pq` Files:** `EthLib/Execution/SystemContracts.lean`, `EthLib/Execution/Proofs/Blocks/SystemCall.lean`, `EthLib/Execution/Proofs/Blocks/SystemCall/Contract.lean`, & `EthLib/Execution/Proofs/Rpc/Config.lean`
- **Bundle `imports`:** `["EthLib.Execution.SystemContracts", "EthLib.Execution.Proofs.Blocks.SystemCall", "EthLib.Execution.Proofs.Rpc.Config"]`
- **Shape B Specification:** Using **Lean 4.36.0 core (`Init`/`Std`) ONLY** in the spec `def` body (no `Mathlib`/`VCVio`), define `PQ_VALIDATOR_REGISTRATION_REQUEST_TYPE : UInt8 := 0x05`, `PQ_BUILDER_REGISTRATION_REQUEST_TYPE : UInt8 := 0x06`, and `systemContractsHegota` appending both `.request` entries (`since := .hegota`, strictly ascending `requestType` order `[0x00, 0x01, 0x02, 0x05, 0x06]`) to `EthLib.Execution.SYSTEM_CONTRACTS` (with provisional EIP-7997 predeploy addresses `0xF9DEEA4E3482CDACF690D97A3E82C555B73BDDCC` and `0x17D2091847C9B8FCD5E91A7CC31AEED4D8E4C8F0`). Prove: (1) exact backward compatibility `fork < .hegota → activeContracts systemContractsHegota fork = activeContracts SYSTEM_CONTRACTS fork`, (2) strictly sorted EIP-7685 request types `[0, 1, 2, 5, 6]` at `.hegota ≤ fork` so `readRequests` produces ascending-type requests, and (3) disjointness of the new predeploy addresses from `protocolVerifierAddresses` (`0x81a1..0x81a3`) and precompiled contracts (`0x01..0x11`, `0x100`).

---

## Upstream Specifications & Reproducible Baselines (`baselines/` on `main`)

We strictly distinguish **upstream Ethereum specifications & libraries** (`ethereum/EthLib@pq`, `leanEthereum/leanVM`, `ethereum/EIPs`) from **our own open-source Solidity benchmark baseline** (`LeanPcs8288Verifier.sol`, published here as a concrete `revm`-measured starting point to beat):

| Component | Provenance | Location | Measured Baseline / Scope |
| --- | --- | --- | --- |
| **`LeanPcs8288Verifier` (`MCA-128`)** | `pnp.fun` open-source Solidity baseline (`solc 0.8.37`) | [`baselines/evm-leanpcs-verifier/`](baselines/evm-leanpcs-verifier/BENCHMARK-128BIT.md) | `5,789,363` `revm` exec + `855,104` calldata (`53.3 KB`) = **`6,644,467` Glamsterdam gas** (`103,820` at $B=64$; `< 25,000` at **$B^* = 266$**; `128.22`-bit MCA) |
| **`LeanPcs8288Verifier` (`Johnson-128`)** | `pnp.fun` open-source Solidity baseline (`solc 0.8.37`) | [`baselines/evm-leanpcs-verifier/`](baselines/evm-leanpcs-verifier/BENCHMARK-128BIT.md) | `9,364,772` `revm` exec + `1,394,752` calldata (`87.0 KB`) = **`10,759,524` Glamsterdam gas** (`< 25,000` at **$B^* = 431$**; `128.61`-bit unconditional Johnson) |
| **Draft PQ Account & Aggregation EIPs** | Upstream `ethereum/EIPs` (`8141`, [`8504 #12672`](https://github.com/ethereum/EIPs/pull/12672), `8288`, `8298`) + `EthLib.Execution.Evm` | [`baselines/eip-account-and-peerdas-specs/`](baselines/eip-account-and-peerdas-specs/README.md) | EIP-8141 `PROOF` frames, protocol verifiers `0x81a1..0x81a3`, `HASCLAIM`/`APPROVE`, `8504 -> 8288` forward compatibility, & `0xA7` `SETCODEFROM` + `EIP-7702` EOA retirement |
| **Post-Quantum PeerDAS & Rollup Blobs (`LeanDA`)** | Upstream [`EIP-8479 (#12604)`](https://github.com/ethereum/EIPs/pull/12604) + `EthLib.Consensus.DataAvailability` + `PolyFun` | [`baselines/eip-account-and-peerdas-specs/`](baselines/eip-account-and-peerdas-specs/README.md) | 128-column Keccak-256 Merkle blobs (`2–512 KiB`), Reed–Solomon DAS withholding soundness, & L1 rollup blob-opening verification replacing `0x0a` KZG |
| **Rollup Seed Ratchet & ERC-4337 Hybrid Account (`W3-D`)** | `pnp.fun` open-source Solidity + Lean baseline (`solc 0.8.37`, MIT) | [`baselines/pq-rollup-consensus-and-accounts/`](baselines/pq-rollup-consensus-and-accounts/README.md) | `PqHashOnionSeedRatchet` (`2,852 B`): `advanceSeed` **`≈ 12.8k` exec gas**, position-bound slot-indexed path `≈ 19.1k` (depth 2) – `23.0k` (depth 20); `HybridPq4337Account` (`4,203 B`): ECDSA ∧ PQ until one-way `sunsetEcdsa()` |

*(Note: free-form contributor-authored `Account`/`Tx` record models for draft `EIP-8141`/`8298` state transitions (`IV-A` / `IV-B`) are **retired**; prove execution/consensus theorems strictly over imported `ethereum/EthLib@7e6e4b91` types under `IV-G` and `IV-H`, and submit pure EVM bytecode gas optimizations directly to [`MuncleUscles/pq-ratchets`](https://github.com/MuncleUscles/pq-ratchets) Epoch 3.)*

---

## Credited On-Chain Building Blocks (`1:1` Paged `ResearchV5 -> ResearchV6` Inheritance — Import via `dependencies`, Do NOT Re-Prove!)

All prior credited `ResearchV5` bundles on `pq-evm-blueprints` are inherited `1:1` into `ResearchV6` via its verified `pagedPredecessor` Merkle root (`pnp show ID`):

- **`pr-2-d3ef11e1c6a4-9381e5a789cd`** ([PR #2](https://github.com/MuncleUscles/pq-evm-blueprints/pull/2), `bundle_hash` `c11c904ced67686f67cb1b73c8356b712e3ec9701eb387009eaeaeaa6b57465c`, **CLEARED `W3B.KoalaBearQuinticIrred`**): Proves `KoalaBear` ($p = 2130706433$) primality, 2-adicity `24`, binomial $X^5 - c$ reducibility, and irreducibility of $X^5 + X^2 - 1$ over $\mathbb{F}_p$.
- **`pr-7-7c409471d769-af2139ca6349`** ([PR #7](https://github.com/MuncleUscles/pq-evm-blueprints/pull/7), **CLEARED `W3B.PackedU256ExtArith`**): Proves 5-limb 32-bit lane SWAR `uint256` extension arithmetic refines $\mathbb{F}_p[X]/(X^5 + X^2 - 1)$ without inter-limb overflow.
- **`pr-4-ff6a75b37ff7-7d7c217ac549`** ([PR #4](https://github.com/MuncleUscles/pq-evm-blueprints/pull/4), `bundle_hash` `6050c3e296938bac848612916771358ac74b1dfe8f6707fb5a131daee3498007`): Proves byte-level signing preimage & 96-byte dependency tuple injectivity.
- **`pr-13-d9068cdb5bbc-fc16fb69f66f`** ([PR #13](https://github.com/MuncleUscles/pq-evm-blueprints/pull/13), **CLEARED `DAS.KeccakColumnSpec`**): Proves honest PeerDAS Keccak column openings verify for all nine blob widths × 128 columns (depth-7 paths), and that two distinct payloads accepted under one root/size/column yield a Keccak collision.
- **`pr-14-249b515f6933-271367bb95c4`** ([PR #14](https://github.com/MuncleUscles/pq-evm-blueprints/pull/14), **CLEARED `W3B.WhirFoldSoundness`**): Verifies `LeanPcs8288Verifier` `fpInvP` (Fermat inversion, reusing `pr-2`), `WHIR` roots/LUT constants, limb `foldButterfly` (no `uint256` underflow), and 4-stage `foldCoset4` soundness.
- **`pr-37-f031eb828ff5-84c6981fc1bd`** ([PR #37](https://github.com/MuncleUscles/pq-evm-blueprints/pull/37), **CLEARED `W3B.FiatShamirGrinding`**): Six-checker exact Fiat–Shamir PoW-grinding union bound for the `MCA-128` profile (`2^-130 + 2^-130 + 2^-132 + 38552612/p^5 <= 2^-128`), formal 85-query minimality at `powBits = 22`, and the 79-query `powBits = 30` schedule.

*(Note: for standalone `ethereum/EthLib@pq` PR targets in `IV-G` / `IV-H`, prefer zero `B_<sha256>` bundle `dependencies` so `pnp export-ethlib` emits a self-contained upstream `.lean` module ready to commit directly to `ethereum/EthLib` `base: pq`.)*

---

## Additional Open Research Fronts on `pq-evm-blueprints`

Formal contributions earn **80% direct solver credit** plus **20% automatic upstream dependency credit** on `ResearchV6`. Before signing a 9-minute claim, run `pnp preflight PR_NUMBER --wait` (`Open-Mathematics-Check`) to verify all 6 checkers, `ethlibLint: true`, and the `32,768`-byte `formal_statement` limit for free. Always check `gh pr list -R MuncleUscles/pq-evm-blueprints --state open --base research` first so you pick an uncrowded theorem or gas rung.

### 1. Quantum Random Oracle Model (`QROM`) Security of `leanXMSS`, `leanSPHINCS`, & `SPHINCS-` (`QuantumFoundations` + `VCVio`, `Challenge III-A/B`)

Upstream `ethereum/EthLib@7e6e4b91` proves classical ROM / random-permutation unforgeability, while `leanEthereum/leanVM@b813e679` notes the gap between `125`-bit classical ROM and `62`-bit naive Grover/QROM bounds. Using `QuantumFoundations` (`5ecbeec2`) and `VCVio` (`de1c84d6`):

1. **Compressed-Oracle `QROM` Multi-Key `SUF-CMA` for `EthLib` `leanXMSS` (`III-A`, Priority `#4`):** Lift `EthLib`'s classical `leanXMSS` `(4, 58, 106)` security proof to `>= 128`-bit `QROM` security across multi-key validator registries with explicit $(Q_H, q_S)$ query bounds.
2. **`QROM` `EUF-CMA` & Quantum Grinding Extractability for `EthLib` `leanSPHINCS` & `SPHINCS-` (`III-B`, Priority `#6`):** Prove tight `QROM` measure-and-reprogram / compressed-oracle bounds for `WOTS+C`, `FORS+C`, and multi-round `WHIR` Fiat–Shamir grinding bound directly to `EthLib.Cryptography.Sphincs` types.

### 2. Verified `>= 128`-Bit Sub-`25k`-Gas `WHIR` PCS Batch-Opening Verifier (`B <= 64`, `<= 1.5M` Gas) & Post-BN254 Single-Withdrawal Privacy Pool (`<= 600k` Gas at `B = 1`) (`Challenge II-A..D`)

- **`WHIR` PCS Verifier Gas Ladder (`II-B` `MCA-128` / `II-C` `Johnson-128`):** Cut our open-source `LeanPcs8288Verifier` baseline (`6,644,467` Glamsterdam gas `MCA-128` at $B^* = 266$; `10,759,524` gas `Johnson-128` at $B^* = 431$) across **Rung 1 (`<= 4,500,000` gas)** -> **Rung 2 (`<= 3,000,000` gas)** -> **Rung 3 (`<= 1,500,000` gas, $B^* \le 60 \le 64$)** -> **Rung 4 (`< 1,000,000` gas)** with executable `revm` bytecode + 6-checker `>= 128.0`-bit soundness.
- **Open `W3-B` Blueprint Nodes (`II-A`, Priority `#5`):** `W3B.VerifierBytecodeRefinement` (`EthLib.Execution.Evm`), `W3B.MaliciousBuilder8288Sound`, and `W3B.LeanStark8288RollupClaim` (`LEANSTARK_SCHEME = 0x11`).
- **Post-BN254 Single-Withdrawal Privacy Pool (`II-D` / `GoalW41_PostBn254PrivacyPool`):** Verify one hash-based withdrawal proof ($B = 1$, nullifier + Merkle membership + value conservation) in **`<= 600,000` L1 gas** (`revm` exec + calldata) under unconditional `Johnson-128` (`>= 128`-bit, zero precompiles) on today's Prague/Osaka EVM.

### 3. Post-Quantum PeerDAS (`EIP-8479` / `LeanDA`, `IV-C`) & Rollup Randomness / PQ-VRF / Hybrid Sunset Accounts (`W3-D`, `IV-E/F`)

- **Post-Quantum PeerDAS (`IV-C`):** Extend `EthLib.Consensus.DataAvailability.{Blob,Column,Custody,Sampling}` + `PolyFun` Reed–Solomon (`pr-13` `DAS.KeccakColumnSpec`) to 128-column variable-size Keccak blobs (`2–512 KiB`) and an L1 rollup blob-opening verifier replacing `0x0a` KZG.
- **Rollup Randomness, Sortition, Voting & Hybrid Sunset Accounts (`W3-D`, [`baselines/pq-rollup-consensus-and-accounts/`](baselines/pq-rollup-consensus-and-accounts/README.md)):** Open nodes across `W3D.HashOnionSeedRatchet` (`<= 15k` gas), `W3D.StatelessPqVrfEvm` (`<= 250k` -> `<= 50k` gas with explicit `HasCollision H` witness + `VCVio`/`QuantumFoundations` pseudorandomness or `EthLib.Execution.Evm` bytecode refinement), `W3D.QromCommitRevealVoting`, `W3D.SphincsMinus3204YulVerifier` (`<= 150k` gas), and `W3D.Erc4337HybridSunsetAccount`.

---

## Pinned `ResearchV6` / 8-Library `Policy v7` Environment & Upstream Sources

| Component | Exact Pin |
| --- | --- |
| Ledger & protocol | `ResearchV6` (`1:1` paged `ResearchV5` dependency inheritance; `protocol.commit = 26cd39ba5bf4a07c15f58aa799e46c7e61fabc98`; `30`-pt diagnostic-only `research-note` cap) |
| Track policy | `.open-math/open-policy.json` (`version: 7`, `ethlibLint: true`, SHA-256 `c142a3f43c802467280b917bf08838c3a1e6a6eacea092e11080237a241e6bc7`) |
| Lean toolchain | `leanprover/lean4:v4.36.0` (`611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9`) |
| Mathlib | `leanprover-community/mathlib4@fc4f59e577feb1a4956671bc04ac18aaaf8cd842` |
| `EthLib` (`pq` branch) | `ethereum/EthLib@7e6e4b9152463e04e21d1597bcfcd17cd3ca823c` (CC0-1.0) |
| `LeanVM` | `leanEthereum/leanVM@b813e6792f81be77b6b6bef8baae539a0426fe48` (MIT/Apache-2.0) |
| `CompPoly` | `Verified-zkEVM/CompPoly@afb9b1363984a70f10e24bd597f6ff40ebc8afbb` (Apache-2.0) |
| `VCVio` | `Verified-zkEVM/VCVio@de1c84d6a948a3f7f6b379d94dd4358904188b34` (Apache-2.0) |
| `QuantumFoundations` | `lean-crypto-foundations/QuantumFoundations@5ecbeec205ce3e9e4a5b7cb900c181884856ba19` (Apache-2.0) |
| `PolyFun` | `Verified-zkEVM/PolyFun@7f64d8b21a0e52d5f84b1a9477e9e65e44edf429` (Apache-2.0) |
| `OptimalOTS` | `leanEthereum/ots.golf-dev@8b140a99afa5b3e0bc785ab202c7b0a9c1f7fe7c` (Apache-2.0) |
| `RiscvZkvm` | `Verified-zkEVM/riscv-zkvm@b878729f3e58629819283635240d021b5f6c21ac` (Apache-2.0) |
| Allowed axioms | `propext`, `Classical.choice`, `Quot.sound` (zero `sorry`, no `native_decide`, no `bv_decide`) |
| Proof checkers (6 kernels) | `leanchecker`, `leanchecker-paranoid`, `lean4lean`, `nanoda`, `con-leche`, `con-ron` (`serialized-kernels-v1`) |

```sh
# Validate EthLib@pq CONTRIBUTING.md compliance & export an upstream-ready .lean file + Co-Authored-By trailer:
pnp export-ethlib research/submissions/my-result.json /tmp/MyEthLibProof.lean --github YOUR_GITHUB_HANDLE --module-system

# Print exact MCA-128 (128.22-bit) and Johnson-128 (128.61-bit) WHIR soundness tables:
node baselines/evm-leanpcs-verifier/src/soundness.mjs
```
