# Versions

Every build stays at its own address, so a link to a particular version keeps
working. The current one is always at
[`/latest/`](https://dl.messagerelay.app/latest/Message-Relay.dmg).

---

## 1.0.1 — 2 December 2026

[Mac agent](https://dl.messagerelay.app/Message-Relay-1.0.1.dmg) ·
[Windows client](https://dl.messagerelay.app/Message-Relay-Setup-1.0.1.exe)

```
ce92050b678571b45afd275487fcd4cfe0913545c7eb56296d1a80104b10cc32  Message-Relay-1.0.1.dmg
da0c8ace67d90928fca06049d45e8f640d7269f8fbdb3e32b84a302a5a8366b2  Message-Relay-Setup-1.0.1.exe
```

### Fixed

- **Asking for Automation access did nothing unless Messages happened to be
  open.** macOS will only answer the question while the app being automated is
  running, because the check addresses an Apple event to a process; with
  Messages closed it reports "not running" and shows no prompt at all. The
  agent read that as "not granted", so Settings claimed the permission was
  missing and the Request button sat there doing nothing, silently.

  It now starts Messages first — without bringing it to the front — waits for
  it to actually answer rather than merely exist, and then asks. If you refuse,
  it says so and offers System Settings, because macOS records a refusal and
  never asks twice. If Messages will not start, it says that instead of leaving
  the row looking the same as before you clicked.

  This only became reachable with the rename: anyone who had already granted
  Automation never needed that button.

- **Opening Settings could stutter the menu bar.** The Automation check is a
  synchronous Apple event round trip to Messages, and it was running on the
  main thread every time the window opened and every time you pressed
  Re-check. Nothing waits on the answer, so it no longer blocks the interface
  for it.

- **A damaged settings file is no longer overwritten.** If `config.json`
  exists but cannot be read, the agent used to start from defaults and
  immediately save them over the top — minting a new access token, un-pairing
  every PC, and destroying the old token in the process, which was very likely
  still readable in the file. It now leaves the file exactly as it is, says
  which file and why, and refuses to start until it is valid. A missing file
  is still an ordinary first run.

### Changed

- **Copying now confirms itself.** Copy Pairing String and the address both
  worked and said nothing, which looks exactly like a menu item that did
  nothing. The menu bar icon flashes a tick for a moment after either.

## 1.0.0 — 2 December 2026

[Mac agent](https://dl.messagerelay.app/Message-Relay-1.0.0.dmg) ·
[Windows client](https://dl.messagerelay.app/Message-Relay-Setup-1.0.0.exe)

```
24062a64e959f8e9a5ad8e68b3fced1d42d0aefb7e436aea377ba84c7ce741ae  Message-Relay-1.0.0.dmg
7084be043c1eb2dde4dd911e46837c22e8df6494681055022af61fb971cd0ce3  Message-Relay-Setup-1.0.0.exe
```

First release of Message Relay. Everything before this shipped under a
different name and has been withdrawn; the version numbering starts again
here.

### Added

- **Read and reply to Messages from a Windows PC.** A menu bar agent on the
  Mac exposes Messages over an authenticated API on your own local network,
  and a native Windows client reads and sends through it. The Mac does all the
  talking to Apple. Nothing is relayed through anybody's server, and there is
  no account to make.

- **Conversations as Messages has them.** History, group chats,
  read and delivered status, and iMessage, SMS and RCS alike. New messages
  arrive over Server-Sent Events, usually within a second or two of landing on
  the Mac.

- **Contact names** from Google Contacts, iCloud or Microsoft 365, with an
  indicator for whether the name was matched on a phone number (☎) or an email
  address (✉) — and a partial match is labelled as one rather than presented
  as certainty.

- **Inline images**, transcoded on the Mac so HEIC and AVIF display on Windows
  without extra codecs, and a composer that accepts a pasted screenshot or a
  file copied in Explorer.

- **Link previews** decoded from the preview Messages already built on the
  Mac, so the PC never requests the link itself and no sender learns when you
  opened their message.

- **Spam and unknown senders** as Messages already sorted them — Primary,
  Unknown and Junk read from Apple's own flags rather than guessed at — plus
  pinned conversations, with a one-time import of the pins already set on the
  Mac.

- **Encrypted end to end**, with a certificate the Mac generates and a private
  key that never leaves it. The client pins the exact public key the pairing
  string named, which is stricter than a CA check; either app can replace it.
  There is no plain-HTTP listener and no option to enable one.

- **Works away from home** over Tailscale, which the agent detects and labels
  in its address picker.

- **Sending is rate-limited on the Mac** — 1,000 per 12 hours and 20 per
  minute by default — because Apple restricts Apple IDs that send at machine
  speed. Sending can also be switched off entirely, leaving a read-only relay.

- **Free.** Every feature, on every PC, with no account, no trial and nothing
  that expires. The apps ask at most three times ever whether you want to
  sponsor the project for $1 a month; it unlocks nothing, because nothing is
  locked.

### Changed

- **The app is called Message Relay, and the rename goes all the way down.**
  The bundle identifier is `app.messagerelay`, matching the domain it is
  published under. The Bonjour service type is `_messagerelay._tcp` and
  `/api/v1/health` answers `"service": "message-relay"`. Settings live in
  `~/Library/Application Support/MessageRelay` on the Mac and
  `%APPDATA%\MessageRelay` on the PC.

- **Upgrading from an earlier build: your settings and your pairing survive.**
  The data folder is renamed rather than abandoned — the agent does it at
  launch, the Windows installer does it before it writes. That matters more
  than tidiness, because the TLS identity lives in that folder and the client
  pins its key; a fresh identity would mean pairing every PC again. If the
  move fails, the installer says so rather than starting quietly empty.

  Two things do not survive, and cannot. macOS keys **Full Disk Access**,
  **Automation** and **Local Network** to the bundle identifier, so all three
  have to be granted again; the agent asks, and the old entries stay in System
  Settings pointing at nothing until you remove them. And the service type is
  on the wire, so an old half cannot discover a new one — **upgrade the Mac
  and the PC together.**

  The Mac agent offers to move an older copy to the Trash, under either name
  it has had, in either Applications folder. Worth accepting: two agents on
  one Mac compete for the same port and the same login item, and neither says
  so.

- **The agent says when this Mac is not appearing on the network.** Local
  Network access is refused in silence — a denied app's Bonjour advertisement
  never reaches the network, its own browses come back empty, and nothing
  reports an error at either end. So the agent looks for its own
  advertisement, which is the only way to find out, and tells you when it
  cannot see itself. Settings carries a **Local Network** row beside the other
  two permissions, and `/api/v1/status` reports `local_network`.

  It says "not appearing on the network" rather than "permission denied",
  because a network that drops multicast looks exactly the same from inside
  the agent, and blaming you for that would be wrong. *Copy Pairing String*
  carries the address and works either way.

