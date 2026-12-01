# Versions

Every build stays at its own address, so a link to a particular version keeps
working. The current one is always at
[`/latest/`](https://dl.messagerelay.app/latest/iMessage-Relay.dmg).

---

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
