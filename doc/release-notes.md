# PirateCash Core v24.0.3

PirateCash Core v24.0.3 is based on Dash Core v24.0.5. PirateCash v24.0.1
included both Dash v24.0.1 and v24.0.2, and PirateCash v24.0.2 incorporated
Dash v24.0.3. Dash skipped v24.0.4.

## Upgrading

Shut down the node or wallet before replacing the binaries. The default
`-maxmempool` increases from 300 MB to 500 MB. Masternode operators who set
a lower value must remove the setting or raise it to at least 500 before
restarting. Masternodes also require a local authenticated Corsa service
with protocol version 31 or later. See [PIP-0001](pips/pip-0001.md).

For upgrades from v23.1.x or earlier, follow the index migration and
configuration instructions in the
[PirateCash v24.0.0 release notes](release-notes/piratecash/release-notes-24.0.0.md).

## InstantSend and wallet changes

- When the mempool fills, nodes retain InstantSend-locked transactions and
  their unconfirmed ancestors. With enough locked transactions the mempool
  can grow beyond its configured limit.
- As locked transactions occupy more memory, masternodes require a higher
  fee rate to sign new locks for unconfirmed transactions. The
  `instantsendminfee` field in `getmempoolinfo` reports this rate in PIRATE/kB.
- Migrating large legacy wallets to descriptor wallets is faster. PirateCash
  staking still requires a legacy wallet.

See the [Dash v24.0.5 release notes](release-notes/dash/release-notes-24.0.5.md)
for the full upstream changes and the
[PirateCash v24.0.2 release notes](release-notes/piratecash/release-notes-24.0.2.md)
for the previous PirateCash release.
