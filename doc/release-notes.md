# PirateCash Core v24.0.4

PirateCash Core v24.0.4 is based on Dash Core v24.0.6. It includes fixes for
masternode governance voting, denial-of-service issues, ChainLock validation,
the masternode list database, startup and the GUI.

PirateCash uses consecutive release numbers: v24.0.4 follows v24.0.3, which
was based on Dash v24.0.5. PirateCash retains its Proof-of-Stake consensus,
network parameters, rewards, Corsa integration, checkpoint-based header
synchronization and PoS v3 support.

## Upgrading

Upgrading is strongly recommended for all nodes, especially masternodes and
nodes that validate governance data. Shut down the node or wallet before
replacing the binaries.

The default `-maxmempool` remains 500 MB, as introduced in PirateCash v24.0.3.
Masternodes refuse to start with a value below 500: remove a lower setting
or raise it to at least 500. Masternodes also require a local authenticated
Corsa service with protocol version 31 or later. See [PIP-0001](pips/pip-0001.md).

Staking still requires a legacy wallet. This release does not change the PoS
v3 activation heights or its 10-second staking slots. Keep the node's clock
synchronized.

For upgrades from v23.1.x or earlier, follow the index migration and
configuration instructions in the
[PirateCash v24.0.0 release notes](release-notes/piratecash/release-notes-24.0.0.md).

## Governance

- Votes and superblock triggers must use the masternode's actual collateral
  outpoint. Once `v24` enables extended addresses, Tor, I2P or domain address
  aliases can no longer be used to cast additional votes for the same
  masternode. Invalid alias votes relayed by older peers are ignored without
  penalizing those peers.
- Superblock trigger rate limits also apply during governance synchronization.
  Triggers for invalid heights or more than two superblock cycles ahead are
  rejected on every network, and expired triggers are not stored.
- Initial governance synchronization finishes after at most five minutes and
  continues requesting missing votes afterwards.

## ChainLocks

- Reusing a known ChainLock to skip signature verification requires the same
  block hash as well as the same height.
- Superblock payment checks are skipped only for blocks on the ChainLocked
  chain, rather than all blocks at or below its height.

These fixes retain validation that a node without the corresponding
ChainLock already performs. ChainLocks, InstantSend and DKG remain subject
to the network's existing spork settings; this release does not enable them.

## Denial-of-service fixes

- Pending InstantSend locks awaiting signature verification are limited to
  16 MiB in total, replacing a count-only limit that allowed excessive memory
  usage for locks with many inputs.
- CoinJoin collateral requires exactly one input and one output, preventing
  expensive validation of oversized collateral transactions.
- DKG members that sent no contribution cannot use complaints to exclude
  other quorum members.
- Temporary eviction protection for new inbound masternode connections is
  bounded per network group and in total. Evicted connections are closed
  promptly so connection bursts do not displace extra peers.

## Masternode database and startup

- Fixed `EvoDB list diff mismatch` aborts when reconnecting a block, including
  after `invalidateblock`, and the repeated startup abort that could follow.
- A node synchronized from an empty data directory no longer scans every
  stored masternode list on its first restart. `-forceevodbrepair` still
  explicitly requests the scan.

## GUI

- Fixed a shutdown crash while blocks are still being connected.
- Fixed a transaction-list crash when a transaction with many wallet outputs
  arrives during synchronization.
- Fixed light pixels outside rounded macOS context-menu corners in the Light
  and Dark themes.

## References

- [PirateCash changes since v24.0.3](https://github.com/piratecash/piratecash/compare/v24.0.3-pirate...v24.0.4-pirate)
- [PirateCash v24.0.3 release notes](release-notes/piratecash/release-notes-24.0.3.md)
- [Dash v24.0.6 release notes](release-notes/dash/release-notes-24.0.6.md)
- [Dash changes from v24.0.5 to v24.0.6](https://github.com/dashpay/dash/compare/v24.0.5...v24.0.6)
- [Download PirateCash Core](https://p.cash/en/download/)
- [Report an issue](https://github.com/piratecash/piratecash/issues)
