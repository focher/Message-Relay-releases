# Message Relay — downloads

The published builds of [Message Relay](https://messagerelay.app): read and
send your iMessages from a Windows PC, through a Mac you already own.

**There is no source code in this repository, and there never will be.** It
holds the download links and the version history, and nothing else. This is
also why it carries no tags and no GitHub Releases: GitHub attaches a
"Source code" archive to every release automatically and offers no way to
decline, so this project does not use them.

## Download

| | |
|---|---|
| **Mac agent** | [Message-Relay.dmg](https://dl.messagerelay.app/latest/Message-Relay.dmg) — the menu bar app that reads and sends through Messages. macOS 13 or later. |
| **Windows client** | [Message-Relay-Setup.exe](https://dl.messagerelay.app/latest/Message-Relay-Setup.exe) — the app you actually look at. Windows 10 1809 or later, 64-bit. |

Both halves are needed, and they are meant to run at the same version. The
Windows client tells you if they have drifted.

Files are served from `dl.messagerelay.app`. Every version stays at its own
address — see [CHANGELOG.md](CHANGELOG.md) — so a link to a particular build
keeps working.

## This used to be called iMessage Relay

The app was renamed in 1.12.0, and 2.0.0 finished the job — the bundle
identifier, the Bonjour service type and the settings folder as well.

Your settings and your pairing carry over: the Mac agent renames its folder at
launch, the Windows installer renames its own before it writes. Two things do
not, and neither can be helped.

- **macOS permissions have to be granted again.** Full Disk Access,
  Automation and Local Network are all keyed to the bundle identifier, which
  changed. The agent asks on first launch; the old entries in System Settings
  point at nothing. Until Local Network is granted the PC cannot find the Mac
  on its own — *Copy Pairing String* from the menu bar still works, because it
  carries the address.
- **Upgrade both halves together.** The Bonjour service type changed too, so a
  1.x client cannot find a 2.x agent, or the other way round.

The `latest/iMessage-Relay*` links from before the rename are no longer kept up
to date. Use `latest/Message-Relay.dmg` and `latest/Message-Relay-Setup.exe`.

## Before you install

Neither download carries a certificate that Apple or Microsoft issued, so both
operating systems warn you once.

- **macOS** does not vouch for a signature it did not issue. Right-click the
  app and choose *Open* on the first launch, or follow
  [the longer version](https://messagerelay.app/gatekeeper) if macOS refuses
  outright.
- **Windows** SmartScreen shows *Windows protected your PC*. Choose *More
  info*, then *Run anyway*.

This is deliberate rather than an oversight. Signing the Mac app with an Apple
Developer ID would hand Apple a switch that turns off every copy already
installed, including yours — [what that means](https://messagerelay.app/risks).

## Verifying a download

Every version in [CHANGELOG.md](CHANGELOG.md) lists the SHA-256 of both files.

```
shasum -a 256 Message-Relay-2.0.1.dmg                      # macOS
certutil -hashfile Message-Relay-Setup-2.0.1.exe SHA256    # Windows
```

## Help

[Setup and FAQ](https://messagerelay.app/support) ·
[What Apple could do](https://messagerelay.app/risks) ·
hello@messagerelay.app
