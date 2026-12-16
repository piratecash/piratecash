PirateCash Core
==========

This is the official reference wallet for PirateCash digital currency and comprises the backbone of the PirateCash peer-to-peer network. You can [download PirateCash Core](https://p.cash/en/download/) or [build it yourself](#building) using the guides below.

Running
---------------------
The following are some helpful notes on how to run PirateCash Core on your native platform.

### Unix

Unpack the files into a directory and run:

- `bin/piratecash-qt` (GUI) or
- `bin/piratecashd` (headless)

### Windows

Unpack the files into a directory, and then run piratecash-qt.exe.

### macOS

Drag PirateCash Core to your applications folder, and then run PirateCash Core.

### Need Help?

* See the [PirateCash documentation](https://piratecash.net/)
for help and more information.
* Ask for help on [PirateCash Discord](https://discord.gg/cbTdqxx)
* Ask for help on the [PirateCash Forum](https://t.me/joinchat/FtUaLREioKVyF6EPNVtnIQ)

Building
---------------------
The following are developer notes on how to build PirateCash Core on your native platform. They are not complete guides, but include notes on the necessary libraries, compile flags, etc.

- [Dependencies](dependencies.md)
- [macOS Build Notes](build-osx.md)
- [Unix Build Notes](build-unix.md)
- [Windows Build Notes](build-windows.md)
- [OpenBSD Build Notes](build-openbsd.md)
- [NetBSD Build Notes](build-netbsd.md)
- [Android Build Notes](build-android.md)

Development
---------------------
The PirateCash Core repo's [root README](/README.md) contains relevant information on the development process and automated testing.

- [Developer Notes](developer-notes.md)
- [Productivity Notes](productivity.md)
- [Release Notes](release-notes.md)
- [PirateCash Release History](release-notes/piratecash/)
- [PirateCash Releases on GitHub](https://github.com/piratecash/piratecash/releases)
- [Original Dash Release History](release-notes/dash/)
- [Release Process](release-process.md)
- Source Code Documentation ***TODO***
- [Translation Process](translation_process.md)
- [Translation Strings Policy](translation_strings_policy.md)
- [JSON-RPC Interface](JSON-RPC-interface.md)
- [Unauthenticated REST Interface](REST-interface.md)
- [Shared Libraries](shared-libraries.md)
- [BIPS](bips.md)
- [PirateCash Improvement Proposals](pips.md)
- [Dnsseed Policy](dnsseed-policy.md)
- [Benchmarking](benchmarking.md)
- [Internal Design Docs](design/)

### Resources
* See the [PirateCash Developer Documentation](https://piratecashcore.readme.io/)
  for technical specifications and implementation details.
* Discuss on the [PirateCash Forum](https://t.me/joinchat/FtUaLREioKVyF6EPNVtnIQ), in the Development & Technical Discussion board.
* Discuss on [PirateCash Discord](https://discord.gg/cbTdqxx)
* Discuss on [PirateCash Developers Discord](http://chat.piratecashdevs.org/)

### Miscellaneous
- [Assets Attribution](assets-attribution.md)
- [piratecash.conf Configuration File](piratecash-conf.md)
- [CJDNS Support](cjdns.md)
- [Files](files.md)
- [Fuzz-testing](fuzzing.md)
- [I2P Support](i2p.md)
- [Init Scripts (systemd/upstart/openrc)](init.md)
- [Managing Wallets](managing-wallets.md)
- [Multisig Tutorial](multisig-tutorial.md)
- [P2P bad ports definition and list](p2p-bad-ports.md)
- [PSBT support](psbt.md)
- [Reduce Memory](reduce-memory.md)
- [Reduce Traffic](reduce-traffic.md)
- [Tor Support](tor.md)
- [Transaction Relay Policy](policy/README.md)
- [ZMQ](zmq.md)

License
---------------------
Distributed under the [MIT software license](/COPYING).
