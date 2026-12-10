# TiPeerToPeer

TiPeerToPeer is the peer-to-peer remote access client used by [Tiflux](https://tiflux.com). It is a modified version of [RustDesk](https://github.com/rustdesk/rustdesk) 1.5.4, built for Windows and distributed only through the Tiflux agent.

This project is not affiliated with or endorsed by the RustDesk project. "RustDesk" is used here only to identify where the code comes from.

## License and source code

TiPeerToPeer is licensed under the [GNU Affero General Public License v3.0](../LICENCE), the same license as RustDesk. Every release on the [Releases](https://github.com/tiflux/tipeertopeer/releases) page links to the exact commit it was built from, and the About screen of the app shows that commit too. The `libs/hbb_common` submodule comes from [tiflux/hbb_common](https://github.com/tiflux/hbb_common).

## What is changed from RustDesk

The changes are a short series of commits on top of the upstream tag, so `git log 1.5.4..master` lists all of them:

- app name, rendezvous/relay server and server public key set to Tiflux;
- built-in options: server, security and websocket settings hidden, no account, no device registration, no update check or auto-update;
- Windows silent install into a given folder (`--silent-install "<dir>"`), with `TiPeerToPeer.exe` as the executable;
- Tiflux icons and texts; About screen with the commit, the AGPL-3.0 notice, the modification notice and the source link;
- standalone file transfer hidden outside a session;
- Tiflux CI workflows (`.github/workflows/tiflux-*.yml`).

## Builds and releases

- Every pull request and every push to `develop` builds the Windows x64 package without signing.
- A merge into `master` builds again, signs the binaries with the Tiflux code signing certificate and publishes a GitHub Release versioned `1.5.4+N`, with `TiPeerToPeer.zip`, `TiPeerToPeer-install.exe` and `SHA256SUMS`.

## Updating to a new RustDesk version

Rebase the Tiflux commits onto the next upstream tag (and `libs/hbb_common` onto the matching upstream commit), open a pull request into `develop` and check the build. The upstream README is kept untouched in [README.md](../README.md) so updates do not conflict.
