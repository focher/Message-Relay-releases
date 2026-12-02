# Versions

Every build stays at its own address, so a link to a particular version keeps
working. The current one is always at
[`/latest/`](https://dl.messagerelay.app/latest/Message-Relay.dmg).

---

## 2.0.1 — 2 December 2026

[Mac agent](https://dl.messagerelay.app/Message-Relay-2.0.1.dmg) ·
[Windows client](https://dl.messagerelay.app/Message-Relay-Setup-2.0.1.exe)

```
347499d3f0a0fe7332bee081fe3ad0c385077b5cf16b54319cea4dfd3420590a  Message-Relay-2.0.1.dmg
51c35fd29c975029a7816b412b95f04a1379edc6fa23c6320f616c0db0814498  Message-Relay-Setup-2.0.1.exe
```

### Fixed

- **2.0.0 could stop the PC finding the Mac, and say nothing about it.**
  Local Network access is a macOS permission like Full Disk Access, keyed to
  the bundle identifier — which 2.0.0 changed. A new identifier starts without
  it, and a refused app is refused in silence: its Bonjour advertisement never
  reaches the network and its own browses come back empty, with no error on
  either side. The agent looked perfectly healthy and had simply vanished from
  the PC's list of Macs.

  The agent now looks for its own advertisement at launch, which is the only
  way to find out, and says so when it cannot see itself — with the one thing
  worth knowing in the meantime, which is that *Copy Pairing String* carries
  the address and still works. Settings grew a **Local Network** row beside
  the other two permissions, with a button that opens the right pane.

  It reports "not appearing on the network" rather than "permission denied",
  because a network that drops multicast looks exactly the same from inside
  the agent and blaming the user for that would be wrong.

## 2.0.0 — 2 December 2026

[Mac agent](https://dl.messagerelay.app/Message-Relay-2.0.0.dmg) ·
[Windows client](https://dl.messagerelay.app/Message-Relay-Setup-2.0.0.exe)

```
9ebc02cca65c0995e95de3ac2501975a2826b761fe05608e4fe5530408a98b8b  Message-Relay-2.0.0.dmg
151fc975b322c4d370f41f6ad9cf8b06cc2c16cf9e4e3ee07edbb2ce68997d8e  Message-Relay-Setup-2.0.0.exe
```

### Changed

- **The rename is now complete, including the parts that were deliberately
  left alone in 1.12.0.** That release renamed everything a person reads and
  kept four identifiers at their old spelling, because each of them had a cost
  attached. This release pays those costs. A major version because of what
  follows, not because of what it adds.

  The bundle identifier is now `com.focher.messagerelay`. macOS keys Full Disk
  Access and Automation to the identifier, so **those two permissions have to
  be granted again** — the agent asks on first launch. The old grants stay in
  System Settings pointing at nothing until you remove them.

  The Bonjour service type is now `_messagerelay._tcp`. It is on the wire, so a
  1.x client cannot see a 2.x agent and a 2.x client cannot see a 1.x one.
  **Upgrade both halves together.**

  `/api/v1/health` now answers `"service": "message-relay"`. Anything matching
  on the old value needs updating.

  Settings have moved to `~/Library/Application Support/MessageRelay` on the
  Mac and `%APPDATA%\MessageRelay` on the PC.

- **Your settings and your pairing survive the move.** The folder is renamed
  rather than abandoned: the agent does it at launch, the Windows installer
  does it before it writes. That matters more than tidiness, because the TLS
  identity lives in that folder and the client pins its key — a regenerated
  identity would have meant pairing every PC again. If the move fails, the
  installer says so rather than starting quietly empty.

- **The Mac agent looks for both of the names it has had.** 1.12.0 offered to
  move an `iMessage Relay.app` to the Trash. This release also finds a 1.12.0
  copy, which carries the current file name and is told apart by its
  identifier, in either Applications folder.

- The repository, the project directory and the environment file follow the
  app: `focher/Message-Relay`, `focher/Message-Relay-releases`,
  `Message-Relay.env`. GitHub redirects the old repository addresses.

- The `latest/iMessage-Relay.dmg` and `latest/iMessage-Relay-Setup.exe`
  download aliases are no longer updated. They were kept in step through
  1.12.0 so that links already in circulation would not break on a rename;
  `latest/Message-Relay.dmg` and `latest/Message-Relay-Setup.exe` are the
  current ones.

## 1.12.0 — 1 December 2026

[Mac agent](https://dl.messagerelay.app/Message-Relay-1.12.0.dmg) ·
[Windows client](https://dl.messagerelay.app/Message-Relay-Setup-1.12.0.exe)

```
72e04544a1e9368f0a9e8dadbc48a6206ddc237a1a3829b9676b3f04ee4cbf5f  Message-Relay-1.12.0.dmg
b71ac7637e6b3ceeb93656b552b809fe08e3c31e48fa2b9368d5310a7c48a38a  Message-Relay-Setup-1.12.0.exe
```

### Changed

- **The app is called Message Relay.** Both halves, everywhere they are read:
  the menu bar item, the window titles, the About pages, the Start Menu entry,
  the Add/Remove Programs listing, the disk image, the installer, and the
  downloads themselves — `Message-Relay-1.12.0.dmg` and
  `Message-Relay-Setup-1.12.0.exe`. The Mac app bundle is now
  `Message Relay.app` and the Windows program `MessageRelay.exe`.

  Four things kept the old name on purpose, because none of them is the
  product's name and renaming each would have cost something real.

  The bundle identifier is still `com.focher.imessagerelay`. macOS keys Full
  Disk Access and Automation grants to it together with the signing
  certificate, so changing it would make every existing install lose both —
  silently, with the old grants left behind in System Settings pointing at
  nothing.

  The Bonjour service is still `_imessagerelay._tcp`. That one is on the wire:
  a client looking for one service type cannot find an agent advertising
  another, so renaming it would break discovery between any two versions,
  including the upgrade doing the renaming.

  Settings still live in `~/Library/Application Support/iMessageRelay` on the
  Mac and `%APPDATA%\iMessageRelay` on the PC. They hold the pairing token,
  the TLS identity, the contacts cache and the read marks. The client pins the
  Mac's key, so a moved — and therefore regenerated — TLS identity would mean
  every paired PC had to pair again, to fix the spelling of a folder nobody
  opens.

  And `/api/v1/health` still answers `"service": "imessage-relay"`, because it
  is a published field that something out there may be matching on.

  The upgrade therefore keeps your pairing, your permissions and your settings.
  Nothing has to be set up again.

- **Both installers clear away the copy they replace.** As far as either
  operating system is concerned a rename produces a new app rather than a new
  version of the old one, so without this an upgrade would leave two installed
  — and two relays on one Mac is not merely untidy. The listener allows local
  endpoint reuse, so both would bind the same port and a PC would reach
  whichever answered first; "Open at login" was registered by the old bundle
  and would keep starting it; and both would sit in the Full Disk Access list
  under names that look identical from inside.

  The Windows installer runs the previous uninstaller before writing, which
  takes the old program, its Start Menu shortcut and its Add/Remove Programs
  entry with it. It is asked not to delete settings, so the pairing token and
  the contacts cache survive untouched.

  The Mac cannot do that from a disk image, so the agent asks the first time it
  runs: it looks for a bundle called "iMessage Relay.app" in either
  Applications folder, checks that it really is this app rather than something
  that merely shares the name, and offers to move it to the Trash. Decline and
  it stops asking. If "Open at login" was on, it is re-registered afterwards,
  because the login item pointed at the path that just moved.

## 1.11.0 — 1 December 2026

[Mac agent](https://dl.messagerelay.app/iMessage-Relay-1.11.0.dmg) ·
[Windows client](https://dl.messagerelay.app/iMessage-Relay-Setup-1.11.0.exe)

```
d0a8923429e529d9419de6e5947f66edc6a72b6c4319ba8da095dbfddf329eb6  iMessage-Relay-1.11.0.dmg
cecd4f849d80e40a02eba2cb15a0aa815ba0fef9cfe1e25391de8144aaa4ee06  iMessage-Relay-Setup-1.11.0.exe
```

### Fixed

- **The pairing string told the PC to connect to itself.** The address the Mac
  offers started at `127.0.0.1` and stayed there, because the only thing that
  ever changed it was the user noticing the picker in Settings and choosing
  something else. So the menu bar read `http://127.0.0.1:8787`, and
  **Copy Pairing String** — the headline action of the whole menu — produced a
  string naming an address that, on the PC that pasted it, means *this PC*. It
  could not have worked anywhere.

  The listener was never the problem. The agent has accepted connections on
  every address this Mac has since the day it shipped, and still does; only the
  address it advertised was wrong. It now defaults to the first address a PC
  could actually dial — the local network, then Tailscale, in that order,
  because pairing over the LAN needs nothing installed on the PC.

  Loopback is still in the picker, since it is the right answer behind an SSH
  tunnel, and it is now chosen rather than assumed. A deliberate choice is also
  remembered, which it never was before: picking the Tailscale address used to
  last until the agent was restarted. A chosen address that this Mac no longer
  has — a new network, a new DHCP lease, Tailscale not up yet — falls back to
  the best current one rather than being handed out dead.

  Turning off **Listen on all network interfaces** now pins the offered address
  to loopback, which is the only one that could answer with that setting on.

### Added

- **An About window, and Settings › About, with the version and the release
  notes**, on the Mac. The menu bar's **About iMessage Relay…** opens a window
  of its own, which is where macOS has taught everyone to look for a version
  number; the same thing is the last section of Settings for anyone who finds
  it there. The question it answers — what is this copy, and what changed in it — is asked
  about the installed app, usually by somebody who has just been told that the
  two halves have to be the same version. Sending them to a web page to find
  out what they are already running is a poor answer.

  The notes are the repository's own CHANGELOG.md, copied into the app bundle
  at build time and parsed the same way the Windows client parses it. One
  changelog, two readers: neither app can describe a release the other does not
  have, and nobody maintains a second copy to go stale.

### Changed

- **The settings window no longer runs `openssl` on the main thread.** The
  certificate's expiry date was read by spawning `openssl` inside the view
  body, and `Process.waitUntilExit()` does not block — it spins the run loop.
  So the main queue kept draining while SwiftUI was halfway through building a
  view, which is a trap waiting for any ordinary piece of deferred work to walk
  into: the first one that did crashed the agent outright. The date is now read
  once, off the main thread, and cached.

- **The Options page no longer says traffic is unencrypted HTTP.** It has been
  TLS since 1.6.0, and the Encryption section directly above it said so — the
  two panels contradicted each other, and the wrong one was the one written in
  orange.
