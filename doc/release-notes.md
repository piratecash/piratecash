# PirateCash Core v24.0.5

PirateCash Core v24.0.5 is based on Dash Core v24.0.7. It includes fixes for
superblock trigger selection, CoinJoin transaction relay, peer disconnection,
descriptor-wallet synchronization and the GUI.

PirateCash continues its consecutive release numbering: v24.0.5 follows
v24.0.4, which was based on Dash v24.0.6. PirateCash retains its Proof-of-Stake
consensus, network parameters, rewards, Corsa integration, checkpoint-based
header synchronization and PoS v3 support.

## Upgrading

Upgrading is strongly recommended for all nodes. Masternodes, staking nodes
and nodes that validate governance data should upgrade before the next
superblock to receive the funded-trigger selection and voting fixes.
Shut down the node or wallet before replacing the binaries.

### Corsa protocol 32

The minimum supported Corsa protocol increases from **31 to 32** on mainnet,
testnet, devnet and regtest. Masternodes require a local authenticated Corsa
service whose `/rpc/v1/system/node_status` response reports
`protocol_version` of at least **32**. Update Corsa before restarting the
masternode; a service reporting protocol 31 no longer passes the startup check.

Corsa v3.0.76 advertises protocol 32. Its `minimum_protocol_version` field
reports the oldest Corsa peer protocol it accepts and is separate from the
local service's `protocol_version` checked by PirateCash.

The existing local RPC port and credentials remain configured through
`-corsarpcport`, `-corsarpcuser` and `-corsarpcpassword`.
See [PIP-0001](pips/pip-0001.md) for the integration model.

### Node and wallet configuration

The default `-maxmempool` remains **500 MB**. Masternodes refuse to start with
a lower value: remove the setting or raise it to at least 500.

Staking still requires a legacy wallet. This release does not change PoS v3
activation heights or its 10-second staking slots. Keep the node's clock
synchronized.

For upgrades from v23.1.x or earlier, follow the index migration and
configuration instructions in the
[PirateCash v24.0.0 release notes](release-notes/piratecash/release-notes-24.0.0.md).

## Governance and superblocks

Previously, the per-masternode trigger limit could make nodes retain different
triggers depending on arrival order. A masternode operator could exploit this
to make nodes disagree about a funded superblock and reject each other's
blocks at that height.

- A trigger with sufficient funding votes is accepted regardless of the
  per-masternode trigger limit. Its creation-time limits still apply.
- Every vote received before its governance object is retained, rather than
  only the first vote for each object.
- Masternodes vote for every trigger with the same payment data as the one
  they support, so equivalent triggers can reach the same funding decision.
- Triggers that are not retained no longer consume the masternode's allowance
  or incur signature verification and storage. Malformed trigger data is
  penalized; triggers for noncurrent or invalid superblock heights are ignored
  without penalizing peers that relay them from older versions.

## CoinJoin relay

- Mined mixing transactions are remembered until their signatures are more
  than one hour old, preventing replays from exhausting a masternode's relay
  allowance and blocking its next valid mixing transaction.
- Mixing transactions signed more than one hour away from local time are
  ignored. Peers replaying transactions mined before the node's tip are
  penalized.

## P2P

- A misbehaving peer is disconnected without also disconnecting other peers
  sharing its IP address, including peers behind the same Tor exit. Address
  discouragement still applies.
- The upstream `privatebroadcast` logging category is retained alongside
  PirateCash's `staking` category.

## Wallet and GUI

- Descriptor wallets avoid redundant descriptor database writes when no new
  derivation is needed, speeding up block synchronization for SQLite wallets
  that receive many payments.
- Send-screen button labels remain readable when stylesheets have Windows
  CRLF line endings.

## Build and release tooling

- `contrib/guix/guix-attest` no longer forces SHA-256 for signatures, allowing
  signers to use ECDSA keys larger than 256 bits.

InstantSend, ChainLocks and DKG retain the network's existing spork controls;
this release does not enable these services by itself.

## Release history

Published PirateCash release notes are preserved separately from the original
Dash release notes. The requirements in those archived documents describe
their respective releases, including Corsa protocol 31 for earlier versions.

- [v24.0.4](release-notes/piratecash/release-notes-24.0.4.md)
- [v24.0.3](release-notes/piratecash/release-notes-24.0.3.md)
- [v24.0.2](release-notes/piratecash/release-notes-24.0.2.md)
- [v24.0.1](release-notes/piratecash/release-notes-24.0.1.md)
- [v24.0.0](release-notes/piratecash/release-notes-24.0.0.md)
- [v23.1.12](release-notes/piratecash/release-notes-23.1.12.md)
- [v23.1.9](release-notes/piratecash/release-notes-23.1.9.md)
- [v23.1.8](release-notes/piratecash/release-notes-23.1.8.md)
- [v23.1.7](release-notes/piratecash/release-notes-23.1.7.md)
- [v22.1.4](release-notes/piratecash/release-notes-22.1.4.md)
- [v21.1.1](release-notes/piratecash/release-notes-21.1.1.md)
- [v20.1.1](release-notes/piratecash/release-notes-20.1.1.md)
- [v19.1.2](release-notes/piratecash/release-notes-19.1.2.md)
- [v19.1.1](release-notes/piratecash/release-notes-19.1.1.md)
- [v19.1.0](release-notes/piratecash/release-notes-19.1.0.md)

## References

- [PirateCash changes since v24.0.4](https://github.com/piratecash/piratecash/compare/v24.0.4-pirate...v24.0.5-pirate)
- [PirateCash release history](release-notes/piratecash/)
- [Dash v24.0.7 release notes](release-notes/dash/release-notes-24.0.7.md)
- [Dash changes from v24.0.6 to v24.0.7](https://github.com/dashpay/dash/compare/v24.0.6...v24.0.7)
- [Corsa](https://github.com/piratecash/corsa)
- [Download PirateCash Core](https://p.cash/en/download/)
- [Report an issue](https://github.com/piratecash/piratecash/issues)
