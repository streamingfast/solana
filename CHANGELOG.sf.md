# StreamingFast Fork Changelog

This file tracks StreamingFast-specific changes to this fork of
[anza-xyz/agave](https://github.com/anza-xyz/agave). Upstream changes are documented in
[CHANGELOG.md](CHANGELOG.md).

## v5.0.0-beta.0-fh3.0

> [!WARNING]
> Agave 5.0 is a beta of a new major line. It runs Alpenglow consensus only: it cannot follow a
> cluster that has not activated `alpenglow`.

### Changed

- Merged upstream `v5.0.0-beta.0`, which brings in 183 upstream commits on top of
  `v5.0.0-alpha.2`. The merge was clean: no conflicts. The tree differs from upstream by the same
  files as `v5.0.0-alpha.2-fh3.0`.

- The Geyser plugin interface is unchanged: Agave still pins `agave-geyser-plugin-interface`
  `=8.0.0`, and the sources of `geyser-plugin-manager` and `geyser-plugin-host` are unchanged
  (only the host's test plugin is now built by a build script, #17148). Use
  firehose-geyser-plugin `v5.0.0-beta.0-fh3.0`, built against the same Agave crates.

- Rust toolchain moves from `1.99.1` to `1.100.1`, as upstream.

### Changes to block content

- No field, transaction kind or reward kind changes. Replay executes and reports transactions one
  at a time with their index in the block (#17362), as the unified scheduler already did.

- Replay now cancels a slot that finality excludes (#17044). The transactions it replayed before
  the cancellation are already sent to plugins, but the bank is never frozen, confirmed or
  rooted, like an abandoned fork.

- Epoch rewards only follow the Alpenglow rules (#17265), which mainnet-beta, testnet and devnet
  already use.

- The bundled Token-2022 program, used by `solana-test-validator` and local clusters, moves from
  10.0.0 to 11.1.0 (#17406), the version deployed on mainnet-beta and devnet.

### Feature activations

- `v5.0.0-beta.0` uses the feature IDs of the 4.5.0 rekeying (#17332, #17394), the same as Agave
  4.5.x. The `v5.0.0-alpha.2` IDs are no longer checked.

- Added `reject_unregistered_static_syscalls` (SIMD-0706): deploying or upgrading a program that
  references an unknown syscall or `sol_alloc_free_` fails. Programs already deployed are not
  rechecked. Not activated on any cluster.

- Agave no longer checks `account_data_direct_mapping`, `virtual_address_space_adjustments`
  (#17605) and `deplete_cu_meter_on_vm_failure` (#17525), which are active on mainnet-beta,
  testnet and devnet, so their behavior is unchanged there.

- Removed `remaining_compute_units_syscall_enabled` with the `sol_remaining_compute_units`
  syscall (#17329), and `libsecp256k1_fail_on_bad_count`, `chained_merkle_conflict_duplicate_proofs`,
  `verify_retransmitter_signature`, `vote_only_retransmitter_signed_fec_sets`,
  `deprecate_legacy_vote_ixs` and `full_inflation::devnet_and_testnet`, none of them activated
  on any cluster. `disable_sbpf_v0_execution` and `reenable_sbpf_v0_execution` exist in test
  builds only.

- Since the last check, `set_lamports_per_byte_to_2575`, `disable_sbpf_v0_v1_v2_deployment` and
  `loader_v3_set_program_data_to_elf_length` are activated on mainnet-beta. They change values
  only. Statuses checked on 2026-12-23.

## v5.0.0-alpha.2-fh3.0

> [!WARNING]
> Agave 5.0 is an alpha of a new major line, built from Agave's `master` branch. It runs
> Alpenglow consensus only: it cannot follow a cluster that has not activated `alpenglow`.

### Changed

- Merged upstream `v5.0.0-alpha.2`, which brings in the 288 commits of Agave's `master` branch
  since the `v4.5` branch was cut. The 30 conflicts all came from `v4.5` backports whose original
  commits are part of `v5.0.0-alpha.2`, and were resolved to the upstream version. The tree
  differs from upstream by the same files as `v4.5.0-rc.1-fh3.0`.

- The Geyser plugin interface moves from `agave-geyser-plugin-interface` `6.0.0` to `8.0.0`
  (#16974, #16779, #16158). Account updates are sent as `ReplicaAccountInfoV5` (`V0_0_5`, no
  `rent_epoch`), and transactions as `ReplicaTransactionInfoV5` (`V0_0_5`, no `is_vote`). Plugins
  get a new `notify_bank_creation` callback, and `Dead` now comes through `update_bank_status`.
  A plugin that does not handle the `V0_0_5` versions receives no transaction: use
  firehose-geyser-plugin `v5.0.0-alpha.2-fh3.0` or later.

- The vote account filter in `geyser-plugin-manager/src/accounts_update_notifier.rs` is kept
  as is. Upstream rewrote the notifier around `ReplicaAccountInfoV5` and bank IDs, and the filter
  still applies to both account update paths (bank and snapshot restore).

- Rust toolchain stays at `1.99.1`.

### Changes to block content

- `TransactionStatusMeta` has a new `loaded_accounts_data_size` field (#16216). Agave stores it
  in the ledger and returns it from RPC, but the Geyser notification does not carry it, so
  Firehose blocks do not have it.

- TowerBFT is removed (#16595 and related commits): Confirmed and Rooted come from Alpenglow only, and
  the vote program rejects every TowerBFT vote instruction, whatever the status of
  `deprecate_legacy_vote_ixs` (#16828). Such a transaction fails with `InvalidInstructionData`.

### Feature activations

- Added `raise_block_limit_200ms_60m`, `_70m`, `_80m`, `_90m` and `_100m` (SIMD-0698, block
  compute limit) and `increase_tx_v1_account_lock_limit_128`. `increase_tx_v1_account_lock_limit`
  is renamed `increase_tx_v1_account_lock_limit_96` with the same ID. None of them is activated
  on any cluster (checked 2026-12-15), and none changes the block's shape. The two account lock
  limit features are already requested on mainnet-beta, so they activate at its next epoch
  boundary.

- `v5.0.0-alpha.2` does not have the new feature IDs of `v4.5.0` (#17335): it still checks the
  30 previous IDs. Among them, `alpenglow_fast_leader_handover`, `relax_fee_payer_constraint`,
  `set_lamports_per_byte_to_1322` and `_696`, `enable_big_mod_exp_syscall`,
  `remaining_compute_units_syscall_enabled`, `raise_cpi_nesting_limit_to_8` and
  `unbound_loader_v3_instruction_data` are requested on mainnet-beta under the previous ID, so a
  `v5.0.0-alpha.2` node activates them at the next epoch boundary while a `v4.5.0` node ignores
  the request.

- Agave no longer checks `raise_block_limits_to_100m`, `custom_commission_collector`,
  `relax_post_exec_min_balance_check`, `loaderv3_programdata_size_floor` and
  `deprecate_legacy_vote_ixs`. All but the last are active on mainnet-beta, testnet and devnet,
  so their behavior is unchanged there.

## v4.5.0-fh3.0

> [!NOTE]
> Includes **v4.5.0-rc.0** and **v4.5.0-rc.1**.

### Changed

- Merged upstream `v4.5.0`, which brings in 8 upstream commits on top of `v4.5.0-rc.1`. The
  merge was clean: no conflicts. The tree differs from upstream by the same files as
  `v4.5.0-rc.1-fh3.0`.

- The Geyser plugin interface is unchanged: Agave still pins
  `agave-geyser-plugin-interface = "=6.0.0"`, and `geyser-plugin-manager`,
  `geyser-plugin-host`, `transaction-status`, `rpc-client` and `rpc-client-api` are identical
  to `v4.5.0-rc.1`. Consumers only need to re-pin versions.

- Rust toolchain stays at `1.99.1`.

### Changes to block content

- None. No change in this release reaches the runtime, the Geyser notifiers or
  `transaction-status`.

### Feature activations

- 30 features not yet activated on any cluster get new IDs, now held by a multisig (#17335):
  among them `block_revenue_sharing`, `relax_fee_payer_constraint`,
  `alpenglow_fast_leader_handover`, `double_disinflation_rate`, `replace_ata_with_p_ata` and
  the `set_lamports_per_byte_to_*` features. Activation requests made under the old IDs are
  ignored. No feature is added or removed.

### Upstream changes worth knowing about

- Turbine drops shreds more than 30,000 slots (about 100 minutes) ahead of the local root,
  instead of half an epoch, and BLS certificates use the same bound (#17321). A node further
  behind than that cannot catch up through repair and has to start again from a recent
  snapshot.

## v4.5.0-rc.1-fh3.0

> [!NOTE]
> Includes **v4.5.0-rc.0**.

### Changed

- Merged upstream `v4.5.0-rc.1`, which brings in 17 upstream
  commits. The merge was clean: no conflicts. The tree differs from upstream by the same files
  as `v4.5.0-beta.0-fh3.0`.

- The Geyser plugin interface is unchanged: Agave still pins
  `agave-geyser-plugin-interface = "=6.0.0"`, and `geyser-plugin-manager`,
  `geyser-plugin-host`, `transaction-status`, `rpc-client` and `rpc-client-api` are identical
  to `v4.5.0-beta.0`. Consumers only need to re-pin versions.

- Rust toolchain stays at `1.99.1`.

- Releases now go through `sfreleaser` (`.sfreleaser`, `kind: application`, `variant: chain`): a
  pull request on a `release/*` branch that adds a section to `CHANGELOG.sf.md` gets a draft
  release (`sf-draft-release.yml`), and merging it creates the tag and publishes the release
  (`sf-publish-release.yml`), which then starts the Docker image build.
  `docker-publish.yml` is renamed `sf-release.yml` and now only builds for `*-fh*` tags and
  manual dispatch.

### Changes to block content

- Loader-v3 `DeployWithMaxDataLen` and `Upgrade` instructions with a read-only Program,
  ProgramData or Spill account fail again as in `v4.4`, later in the instruction (for example
  `ReadonlyDataModified` instead of `InvalidArgument`), with different logs and compute units
  (#16852). The access violation handler no longer touches or grows an account when the
  requested access does not fit in the allowed growth (#17083). The instruction fails with an
  access violation as before, so only the internal account state of an already failing.
  This is not feature-gated.

### Feature activations

- No feature gates are added, removed or rekeyed: `feature-set` is identical to
  `v4.5.0-beta.0`.

### Upstream changes worth knowing about

- Alpenglow votes are retransmitted 3 times (#17098), and a BLS certificate with a compressed
  signature is rejected without banning its sender (#17109), so 4.4 relays are not banned
  during the rollout.
- The vendored `anza-quinn` crates move to `vendor.2` (#17132).
- The `SplitFile` storage format, used at startup for account storage files too large for
  an AppendVec, moves to version `1.0.0` (#16884). A node that wrote split files with
  `v4.5.0-beta.0` may have to start again from a snapshot.
- The account-scan RPC methods (`getProgramAccounts`, `getTokenAccountsByOwner`, …) are
  deprecated, and `/v0/circulating-supply` requires `--full-rpc-api` (#17061, #17000).

## v4.5.0-beta.0-fh3.0

### Changed

- Merged upstream `v4.5.0-beta.0` (previously `v4.4.1`), moving the fork from the `v4.4`
  release line to `v4.5` and bringing in 740 upstream commits.

  The `v4.4` backports reached `v4.5` as cherry-picks, so a plain merge conflicts on them
  (64 files). The merge was resolved by taking the upstream `v4.5.0-beta.0` tree wholesale
  and re-applying the fork delta on top, so the tree differs from upstream only by
  `Dockerfile`, `CHANGELOG.sf.md`, the novote guard in
  `geyser-plugin-manager/src/accounts_update_notifier.rs`, and the three workflows in
  `.github/workflows/` (`docker-publish.yml`, `dependabot.yml`, `secret-scanning.yml`).
  The novote guard applied unchanged.

- Rust toolchain moves from `1.98.1` to `1.99.1`.

### Geyser plugin interface

`v4.5` breaks the plugin build. The Firehose Geyser plugin must be updated before it can load
into this build:

- Agave now pins `agave-geyser-plugin-interface = "=6.0.0"`. The only source change from
  `5.0.0` is a new `ReplicaAccountInfoV4` (V3 plus `txn_index: Option<usize>`) and a new
  `ReplicaAccountInfoVersions::V0_0_4` variant. Agave `v4.5.0-beta.0` still only sends
  `V0_0_3`, but plugins matching on the enum must add the arm.
- The interface now depends on `solana-reward-info` 9, where `RewardType` is
  `#[non_exhaustive]` and gains `BlockRevenueSharing`. `solana-message` and
  `solana-transaction` move to 6.
- Plugin loading moved to a new `agave-geyser-plugin-host` crate (#14905). The config format
  (`libpath`, optional `name`) and the `_create_plugin` entry point are unchanged.
- `Dead` slot notifications now go through `update_bank_status` with the bank ID (#16156)
  instead of `update_slot_status`.

### Changes to block content

- Block metadata rewards always have `commission: None` and the rate in `commission_bps`
  (#16725). This was already the case on clusters where `commission_rate_in_basis_points`
  is active, and now also applies when replaying slots from before its activation.
- Once `block_revenue_sharing` is active (not activated on mainnet-beta or testnet as of
  2026-11-10), epoch reward distribution adds a `BlockRevenueSharing` reward per stake
  account next to its `Staking` reward, and the `Staking` amount no longer includes the
  block revenue share (#16130).
- Under Alpenglow, `getBlock` with `confirmed` commitment returns `BlockStatusNotAvailableYet`
  until the slot is both complete and rooted (#15418).
- `solana-test-validator` always runs Alpenglow (#15665), and `solana-genesis` no longer
  accepts `--alpenglow` (#15666).

### Feature activations

- New features, none activated on mainnet-beta or testnet as of 2026-11-10:
  `core_bpf_hash_validation`, `early_instruction_trace_overflow_detection`,
  `increase_tx_v1_account_lock_limit`, `invoke_signed_v2`,
  `loader_v3_allow_prefunded_programdata`, `loader_v3_remove_extend_program`,
  `pass_input_metadata_in_vm_r3_r5`, `remove_runtime_float_ops`, `replace_ata_with_p_ata`,
  `secp256r1_syscall_enabled`, `single_program_runtime_environment`,
  `unbound_loader_v3_instruction_data`, `stricter_shred_validation`. They change values
  (compute units, logs, errors, reward amounts), not the block shape.
- `alpenglow_fast_leader_handover` and `enable_big_mod_exp_syscall` have new feature IDs.
  `increase_tx_account_lock_limit` was removed.
- `loaderv3_programdata_size_floor` activated on mainnet-beta at slot 466128000.

## v4.4.1-fh3.0

### Changed

- Merged upstream `v4.4.1` (previously `v4.4.0`), which brings in 7 upstream commits. The
  merge was clean: no conflicts. The tree differs from upstream by the same files as
  `v4.4.0-fh3.0`.

- The Geyser plugin interface is unchanged: Agave still pins
  `agave-geyser-plugin-interface = "=5.0.0"`, and `transaction-status`,
  `transaction-context`, the `rpc-client` crates and `geyser-plugin-manager` are identical to
  `v4.4.0`. Consumers only need to re-pin versions.

- Rust toolchain stays at `1.98.1`.

### Feature activations

- Adds `loaderv3_programdata_size_floor` (`8whkDenELnfwYLirBc4Wb4H2Z1z5K7tiykpdxJS7cWg1`),
  not activated on mainnet-beta, testnet or devnet as of 2026-11-05. Once active, a
  transaction that invokes a loader-v3 program is charged at least
  `size_of_programdata_metadata()` for the program's ProgramData account toward its loaded
  accounts data size, even when that account is missing or smaller. Some transactions can
  then fail with `MaxLoadedAccountsDataSizeExceeded` where they succeeded before. The
  Firehose block shape does not change: these show up as failed transactions with that
  error. Until the feature is active, ProgramData accounts are read-locked implicitly, which
  changes scheduling only.

## v4.4.0-fh3.0

- Merged upstream `v4.4.0`

## v4.4.0-rc.1-fh3.0

### Changed

- Merged upstream `v4.4.0-rc.1` (previously `v4.4.0-beta.1`), which brings in 25 upstream
  commits. The merge was clean: no conflicts. The tree differs from upstream only by
  `Dockerfile`, `CHANGELOG.sf.md`, the novote guard in
  `geyser-plugin-manager/src/accounts_update_notifier.rs`, and the three workflows in
  `.github/workflows/` (`docker-publish.yml`, `dependabot.yml`, `secret-scanning.yml`).

  Released as image `ghcr.io/streamingfast/solana:v4.4.0-rc.1-fh3.0`.

- The novote guard is still required. Under Alpenglow, votes are no longer transactions, but
  `calc_vote_rewards_update_vote_states` (`runtime/src/block_component_processor/vote_reward.rs`)
  stores the rewarded vote accounts with `bank.store_accounts` on every block, and upstream
  sends those writes to Geyser plugins without filtering on the owner.

- The Geyser plugin interface is unchanged: Agave still pins
  `agave-geyser-plugin-interface = "=5.0.0"`, and `transaction-status`, `rpc-client` and
  `rpc-client-api` are byte-for-byte identical to `v4.4.0-beta.1`. Consumers only need to
  re-pin versions.

- Rust toolchain stays at `1.98.1`.

### Feature activations

- No feature gates are added, removed or rekeyed: `feature-set` is identical to
  `v4.4.0-beta.1`.

### Upstream changes worth knowing about

- Footer verification (clock bounds, finalization certificate) runs while the block's
  transactions are still executing (#16048). The footer still waits for every transaction to
  finish before it writes the vote reward accounts, so the order of account notifications is
  unchanged.
- `ComputeMeter` moves from `InvokeContext` to `TransactionContext`, and
  `TransactionContext::new` takes a `ComputeMeter` argument (#15818, #16405).
- The vote state is serialized with `wincode` (#15972, #15986), and the vote reward path
  allocates vote accounts without zeroing them first (#16101).
- The stakes cache checks the `StakeStateV2` tag in `check_and_store()` (#16050).
- The accounts write cache always keeps at least 32 slots, so account hash lookups read from
  the write cache instead of storage (#16061).
- Replay and its hash/verify thread pools use dedicated jemalloc arenas, through a new
  `jemalloc` crate (#15423, #15656, #16008).
- The streamer allows 3000 unstaked connections (was 2000). Each unstaked peer gets 400 TPS
  (was 200) below the throttling threshold and 100 TPS (was 200) above it (#15610, #15611).
- The banking stage keeps Alpenglow leader window timing across recovery and reports
  `NOT_LEADER` once the window expires (#15885).
- PoH caches the start bank's fields so pruned banks are freed (#16302).
- `blstrs` is replaced by a vendored copy (#15773).

## v4.4.0-beta.1-fh3.0

### Changed

- Merged upstream `v4.4.0-beta.1` (previously `v4.4.0-beta.0`), which brings in 15
  upstream commits. The merge was clean: no conflicts. The tree differs from upstream only by
  `Dockerfile`, `.github/workflows/docker-publish.yml`, `CHANGELOG.sf.md`, the novote guard
  in `geyser-plugin-manager/src/accounts_update_notifier.rs`, and the two workflows below.

  Released as image `ghcr.io/streamingfast/solana:v4.4.0-beta.1-fh3.0`.

- Added the StreamingFast pull request checks that `release/4.x` requires before merging:
  `.github/workflows/dependabot.yml` (`dependency-review`) and
  `.github/workflows/secret-scanning.yml` (`check-secrets`).

- The Geyser plugin interface is unchanged: Agave still pins
  `agave-geyser-plugin-interface = "=5.0.0"`, and `transaction-status`,
  `transaction-context` and the `rpc-client` crates are byte-for-byte identical to
  `v4.4.0-beta.0`. Consumers only need to re-pin versions.

- Rust toolchain stays at `1.98.1`.

### Feature activations

- `block_revenue_sharing` (SIMD-0123) is rekeyed from
  `7MYx95UBiJufqnumyN7HfskJ9vKdcGMmhreVguqrE97K` to
  `Crbnc267wkJvFhYakqwWWX57sx5bkrftJLekzy6yWKLT` (#15795), because its behavior changed.
  The new ID is not activated on mainnet or testnet (checked 2026-10-14). The effect on the
  Firehose block is the same as before: block fees can be split into two `Fee` rewards, one
  of them to an address other than the leader.

### Upstream changes worth knowing about

- The vote program's `DepositDelegatorRewards` instruction always returns an error
  (#15795).
- `clone_and_filter_for_vat` only counts `pending_delegator_rewards` when SIMD-0123 is
  active (#15529).
- Banking stage buffers transactions using Alpenglow slot timing (#15589, #15886).
- Bigtable upload stops at the blockstore's max root (#15804).
- `quinn` and `quinn-proto` are replaced by vendored `anza-quinn 0.11.12` and
  `anza-quinn-proto 0.11.18` (#15954).
- The program cache extracts entries using the rooted access slot (#15811), and the
  epoch-boundary program cache preparation restarts less often (#15766).
- Loader-v1/v2 programs have their ELF header checked earlier (#15544).
- `agave-validator wait-for-restart-window` ignores identity-not-found errors while
  waiting (#15617).

## v4.4.0-beta.0-fh3.0

### Changed

- Merged upstream `v4.4.0-beta.0` (previously `v4.3.0`), moving the fork from the `v4.3`
  release line to `v4.4` and bringing in 476 upstream commits.

  Released as image `ghcr.io/streamingfast/solana:v4.4.0-beta.0-fh3.0`.

  The `v4.3` backports reached `v4.4` as cherry-picks, so a plain merge conflicts on them.
  The merge was resolved by taking the upstream `v4.4.0-beta.0` tree wholesale and
  re-applying the fork delta on top, so the tree differs from upstream only by
  `Dockerfile`, `.github/workflows/docker-publish.yml`, `CHANGELOG.sf.md` and the novote
  guard in `geyser-plugin-manager/src/accounts_update_notifier.rs`. The novote guard
  applied unchanged.

- Rust toolchain moves from `1.97.1` to `1.98.1`.

### Geyser plugin interface

`v4.4` breaks the plugin interface. The Firehose Geyser plugin must be updated before it
can load into this build:

- `geyser-plugin-interface` is no longer in this repository. Agave now depends on the
  published `agave-geyser-plugin-interface = "=5.0.0"` crate (#15388), so plugins pin that
  version instead of the Agave release version.
- Transaction status metadata and rewards are now the interface's own mirror types in
  `transaction_status_meta` (`TransactionStatusMeta<'a>`, `InnerInstructions<'a>`,
  `TransactionTokenBalance<'a>`, `Reward<'a>`, `RewardsAndNumPartitions<'a>`, ...) instead
  of the `solana_transaction_status` types (#15032). `ReplicaTransactionInfoVersions` only
  has `V0_0_4(ReplicaTransactionInfoV4)`, and `ReplicaBlockInfoVersions` only has
  `V0_0_5(ReplicaBlockInfoV5)`; the older variants are gone.
- The block footer is now the interface's own mirror type in `block_footer`
  (`VersionedBlockFooter<'a>`) instead of `solana_entry::block_component` (#14982).
  `ReplicaBlockFooterInfoVersions` only has `V0_0_2`.
- Callback names and the `*_for_bank` / `update_bank_status` split from `v4.3` are
  unchanged.

Other consumer-facing crates that changed: `transaction-status` (`parse_stake` rewritten
for the new `solana-stake-interface` major), `transaction-context`, and `rpc-client`
(V1 message serialization fix, #15309).

### Upstream changes worth knowing about

- `getLeaderSchedule` accepts a `keyByVoteAccount` option (#13796), and returns an error
  when the requested validator has no leader schedule (#12197).
- `getTransaction` and `getSignatureStatuses` support `minContextSlot` (#15091).
- `BanksServer` no longer runs a TCP server (#12056).
- The txv1 and SIMD-0391 feature gate checks were removed (#15270, #14994).

## v4.3.0-fh3.0

### Changed

- Merged upstream `v4.3.0` (previously `v4.3.0-rc.1`), which brings in 5 upstream commits.
  The merge was clean: no conflicts, and the fork delta is unchanged. The tree still differs
  from upstream only by `Dockerfile`, `.github/workflows/docker-publish.yml`,
  `CHANGELOG.sf.md` and the novote guard in
  `geyser-plugin-manager/src/accounts_update_notifier.rs`.

  Released as image `ghcr.io/streamingfast/solana:v4.3.0-fh3.0`.

- The Geyser plugin interface is byte-for-byte identical between `v4.3.0-rc.1` and
  `v4.3.0`, as are `transaction-status`, `transaction-context` and the `rpc-client` crates.
  Consumers only need to re-pin versions.

- Rust toolchain stays at `1.97.1`.

- Validated with the `solana-battlefield` test suite against a `solana-test-validator`
  built from this branch, running the Firehose Geyser plugin at Agave `4.3.0`.

### Upstream changes worth knowing about

- The CLI gained `vote-update-commission-bps` and `vote-update-commission-collector`, which
  set a vote account's commission in basis points and its commission collector, per
  commission kind (`inflation-rewards` or `block-revenue`) (#15074, #15075).
- `votor-transport` reports a peer's datagram misconfiguration as `peer_config_error` in its
  send error stats (#15070).
- `cargo audit` ignores RUSTSEC-2026-0285 (rustls accepting TLS 1.3 handshake messages at the
  wrong encryption level) (#15302).

## v4.3.0-rc.0-fh3.0

### Changed

- Merged upstream `v4.3.0-rc.0` (previously `v4.3.0-beta.2`), which brings in the 16
  upstream commits released as `v4.3.0-beta.3` and `v4.3.0-rc.0`. The merge was clean: no
  conflicts, and the fork delta is unchanged. The tree still differs from upstream only by
  `Dockerfile`, `.github/workflows/docker-publish.yml`, `CHANGELOG.sf.md` and the novote
  guard in `geyser-plugin-manager/src/accounts_update_notifier.rs`.

  Released as image `ghcr.io/streamingfast/solana:v4.3.0-rc.0-fh3.0`.

- The Geyser plugin interface is byte-for-byte identical between `v4.3.0-beta.2` and
  `v4.3.0-rc.0`, as are `transaction-status`, `transaction-context` and the `rpc-client`
  crates. Consumers only need to re-pin versions.

- Rust toolchain stays at `1.97.1`.

### Upstream changes worth knowing about

- `storage-proto` reconstructs V1 messages instead of downgrading them to V0 (#14874).
  `From<generated::Message> for VersionedMessage` branched on `versioned`, which is true
  for V0 and V1 alike, so every stored V1 transaction came back as a V0 with its
  compute-budget request dropped and its version misreported. This is the Bigtable /
  storage-proto decode path, not the Geyser path: the Firehose Geyser plugin builds its
  protobuf straight from `VersionedMessage` and already reads the V1 config.
- RPC rejects `base58` encoding for transactions of version 1 and above (#15039).
- `get_program_deployment_slot()` gained the missing owner check on `programdata`
  accounts (#14784).
- Two program-cache changes were reverted: the slot-based extract criteria (#14484) and
  the `ProgramCacheMatchCriteria` cleanup (#14509).
- Snapshot archives always include tombstones (#14867).
- `TpuClientNext` dropped datagram support and uses streams only (#14810).

## v4.3.0-beta.2-fh3.0

### Changed

- Merged upstream `v4.3.0-beta.2` (previously `v4.2.1`), moving the fork from the `v4.2`
  release line to `v4.3`. `v4.3.0-beta.2` is the most recent upstream tag with published
  binaries that is actually running on devnet (`v4.3.0-beta.1` has no artifacts and its
  crates were yanked after a `cargo audit` failure on RUSTSEC-2026-0258).

  Released as image `ghcr.io/streamingfast/solana:v4.3.0-beta.2-fh3.0`.

  Because `v4.2` and `v4.3` diverged upstream and `v4.2.1` fixes reached `v4.3` as
  cherry-picks rather than merges, the merge base is far behind both tags. The merge was
  therefore resolved by taking the upstream `v4.3.0-beta.2` tree wholesale and
  re-applying the fork delta on top, so the tree differs from upstream only by the four
  fork-owned files (`Dockerfile`, `.github/workflows/docker-publish.yml`,
  `CHANGELOG.sf.md`, and the novote guard in
  `geyser-plugin-manager/src/accounts_update_notifier.rs`).

- The novote guard follows upstream's split of `notify_plugins_of_account_update` into
  `notify_plugins_of_account_update_for_bank` and
  `notify_plugins_of_account_update_from_snapshot`. Behaviour is unchanged: vote-owned
  accounts are never forwarded to plugins, while deletions still are.

### Geyser plugin interface

`v4.3` is an Alpenglow release and changes the plugin interface substantially, though
backwards-compatibly — every new callback has a default implementation delegating to the
old one:

- `update_account`, `notify_transaction`, `notify_entry` and `notify_block_metadata` are
  deprecated since `4.3.0` in favour of `update_account_from_snapshot`,
  `update_account_for_bank`, `notify_transaction_for_bank`, `notify_entry_for_bank` and
  `notify_block_metadata_for_bank`, which carry a `BankId` identifying the concrete bank
  instance.
- `update_slot_status` is now only called for statuses with no bank (`FirstShredReceived`,
  `Completed`, `Dead`); bank-scoped statuses (`Confirmed`, `Processed`, `Rooted`,
  `CreatedBank`) go to the new `update_bank_status`.
- New Alpenglow callbacks: `notify_block_footer` (gated on
  `block_footer_notifications_enabled`), `notify_entry_update_parent` and
  `notify_deshred_update_parent`, with the matching
  `ReplicaBlockFooterInfo`, `ReplicaEntryUpdateParentInfo` and
  `ReplicaDeshredUpdateParentInfo` types.

Other consumer-facing crates that changed: `transaction-status` (large rewrite of
confidential-transfer, confidential-mint-burn and permissioned-burn token extension
parsing), `account-decoder` (`parse_sysvar`), and `transaction-context`.

Rust toolchain moves from `1.96.1` to `1.97.1`.

## v4.2.0-fh3.0

### Changed

- Merged upstream `v4.2.0` (previously `v4.2.0-rc.0`), covering `v4.2.0-rc.1` and the
  final release. The merge was conflict-free: no upstream commit in this range touches
  any fork-specific file.

  Released as image `ghcr.io/streamingfast/solana:v4.2.0-fh3.0`.

  Notable upstream changes in this range: migration to `spl-token-2022-interface` 3.x
  with parsing for the `PermissionedBurn` and token `Batch` instructions, `runtime` no
  longer rewriting inactive stakes, a larger stack size for the accounts-hasher rayon
  pool, PoH waking replay after controller-message completion, and the default
  incremental snapshot interval dropping to 200 slots.

  No change to the Geyser plugin interface: `geyser-plugin-interface`,
  `geyser-plugin-manager`, `transaction-context`, `rpc-client` and `rpc-client-api` are
  byte-identical to `v4.2.0-rc.0`. `transaction-status` and `account-decoder` did change
  — the token-2022 3.x migration adds `PermissionedBurn` extension parsing and new parsed
  instruction variants, so consumers decoding parsed token instructions see additional
  variants. Rust toolchain stays at `1.96.1`.

## v4.2.0-rc.0-fh3.0

### Changed

- Merged upstream `v4.2.0-rc.0` (previously `v4.2.0-beta.1`).

  Released as image `ghcr.io/streamingfast/solana:v4.2.0-rc.0-fh3.0`.

- Release tags now use the Firehose protocol suffix `-fh3.0` instead of `-novote`, so
  Solana matches the tag convention used by the other StreamingFast chain forks. The
  suffix names the Firehose protocol version the build speaks; the novote behaviour
  itself is unchanged.

  Notable upstream changes in this range: vendored `rust-rocksdb` fork
  (`[patch.crates-io]`), `crossbeam-epoch` bump for RUSTSEC-2026-0204, parallel account
  loading for stake-account lt hash updates, `receive_and_buffer` status-cache check
  removal, and XDP packet-drop performance work.

  No change to the Geyser plugin interface: `geyser-plugin-interface`,
  `geyser-plugin-manager`, `transaction-status`, `transaction-context`, `rpc-client` and
  `rpc-client-api` are byte-identical to `v4.2.0-beta.1`. Rust toolchain stays at
  `1.96.1`.

- Added this file to record fork-specific changes without touching the upstream
  `CHANGELOG.md`.

## v4.2.0-beta.1-novote

### Added

- `Dockerfile` and `.github/workflows/docker-publish.yml` building and publishing
  `ghcr.io/streamingfast/solana:<tag>` on every pushed tag.

### Changed

- `geyser-plugin-manager`: never notify plugins of accounts owned by the Vote program
  (the "novote" behaviour), for both live account updates and accounts restored from
  snapshot. Account deletions are still forwarded, since a deletion can carry a
  `write_version` above an ephemeral account creation and must null it out on startup.
