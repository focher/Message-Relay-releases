# Versions

Every build stays at its own address, so a link to a particular version keeps
working. The current one is always at
[`/latest/`](https://dl.messagerelay.app/latest/Message-Relay.dmg).

---

## 1.0.4 — 10 December 2026

[Mac agent](https://dl.messagerelay.app/Message-Relay-1.0.4.dmg) ·
[Windows client](https://dl.messagerelay.app/Message-Relay-Setup-1.0.4.exe)

```
8de0ae69b2c54551ae1928d9e33e740467abad2d24e79c26c5cd8ef45e7e2ff3  Message-Relay-1.0.4.dmg
74e4033487bf06f0ed32020091a2a7e21810fd998d0ce3091584ac8e04bac2a3  Message-Relay-Setup-1.0.4.exe
```

### Fixed

- **Two conversations looked open at once.** Pinned conversations live in the
  grid of circles above the list and are kept out of the list below. The list
  tied its blue highlight straight to whichever conversation was open, so
  opening a pinned one handed the list a row it does not contain — and Windows
  responds to that by leaving the previous row highlighted. You would open a
  pinned conversation, see its circle ringed, and the conversation you had been
  reading stayed lit underneath as though both were open. The list now clears
  its highlight whenever the open conversation is a circle instead of a row.

### Changed

- **A reaction sent as text now quotes the message exactly.** A Mac cannot
  attach a real tapback, so a reaction travels as the sentence Apple itself
  falls back to — `Liked “dinner at 7?”`. Earlier versions shortened the quote
  at 120 characters and flattened it onto one line. That quietly broke the
  clients that turn the sentence back into a badge under the message it refers
  to: they match the quote against a message they already hold, and a quote
  that has been cut or reflowed matches nothing, so it stays on screen as a
  sentence. The quote is now the message whole and unaltered — every character,
  line breaks kept — matched against a live Messages history to be sure it is
  byte-for-byte what Apple writes. Sentences from older versions are still
  read, since they are already in people's transcripts.

## 1.0.3 — 9 December 2026

[Mac agent](https://dl.messagerelay.app/Message-Relay-1.0.3.dmg) ·
[Windows client](https://dl.messagerelay.app/Message-Relay-Setup-1.0.3.exe)

```
790bfd74d813199b2aea3d10f0e4cbe165baeedd5cbf0decaf734d26fd15c220  Message-Relay-1.0.3.dmg
34f31f8e0168aba9764049151f03f41d9bbf7480193285c5c387cd6b5d0a8162  Message-Relay-Setup-1.0.3.exe
```

### Added

- **Contact pictures, from the three places Messages keeps them.** The Windows
  client drew initials because the PC had none and no way to get any. The Mac
  now serves them: the photo somebody shared on their Contact Photo & Poster,
  the photo on their address book card, and the photo set on a group
  conversation. On a Mac with 2,222 known addresses, 102 people and 15 groups
  have one.

  Nothing new is granted. All three stores fall under the Full Disk Access the
  agent already needs for Messages; there is no Contacts permission and no
  second prompt. Pictures arrive square, scaled for display, and are cached on
  the PC so they load instantly after the first time.

- **Names from your Mac, with nothing to set up.** Your Mac holds the address
  book Messages itself uses, so it is now a contacts source alongside Google,
  iCloud and Microsoft 365 — and the only one with no sign-in, no app-specific
  password and no developer registration. **Settings → Contacts → Your Mac**.

  A PC that has no other source set up reads them on its first connection,
  because the alternative is a window full of phone numbers next to a Mac that
  knows every one of them. **Disconnect** is remembered, and the Mac is not
  asked again until you choose it.

  This includes the names attached to shared Contact Photo & Posters, which
  exist for people who are not in your address book at all. Those are labelled:
  hovering one says the name came from them rather than from you, because a
  name somebody broadcast is a different claim from one you filed yourself.
  Where both exist, your own record wins.

### Changed

- **The Windows sidebar now follows Messages.** Pinned conversations are a grid
  of faces above the list rather than rows at the top of it, and they no longer
  appear twice. Rows show the name over two lines of preview with the time at
  the top right, unread is a dot on the leading edge instead of a count on the
  trailing one, and a selected row is a rounded blue fill.

- **Groups show who is speaking.** An incoming message in a group gets the
  sender's face beside it, and a group with no photo draws its members
  clustered, as Messages does. A two-person chat no longer captions every
  incoming bubble with the only name it could possibly be.

- **People without a picture get a monogram**, not a grey blank — except for a
  bare phone number, which gets an anonymous figure. Initials made out of a
  phone number would read as a name the client had worked out.

## 1.0.2 — 6 December 2026

[Mac agent](https://dl.messagerelay.app/Message-Relay-1.0.2.dmg) ·
[Windows client](https://dl.messagerelay.app/Message-Relay-Setup-1.0.2.exe)

```
7d53b92c1face20315e2c61632282aa4603aaf1f488e041dd6d8ecf28fbad7dd  Message-Relay-1.0.2.dmg
fdeb17fa61a42d4bd74500edacd0d4fec4c7ceb18aebcacb3e28261d4770915e  Message-Relay-Setup-1.0.2.exe
```

### Fixed

- **Eight things the PC asked the Mac for were being asked at the wrong
  address.** Every route on the agent sits under `/api/v1/`, and the client
  wrote that prefix into each path by hand. Eight paths had been written
  without it, so they asked for routes the Mac does not serve and were
  refused.

  Only one of them said anything: importing your Mac's pinned conversations,
  which reported that the Mac was too old. The other seven fail quietly by
  design, on the assumption that a refusal means an older Mac without the
  feature. So **read marks never reached the Mac** — marking a conversation
  read on one PC was supposed to clear it on the Mac and on every other paired
  PC, and it only ever cleared it locally — and the send budget, the sponsor
  state and certificate rotation never reached it either.

  The prefix now lives in one place that every request goes through, and the
  protocol checks call each read-only route against a real agent, because a
  quietly swallowed refusal is exactly the shape this fault takes.

- **Messages about an out-of-date Mac named versions that no longer exist.**
  The numbering restarted at 1.0 with the rename, so "this Mac agent is older
  than 1.7.0" pointed at a release higher than anything a Mac can now report,
  and read as though a current agent were years behind. No message names a
  version any more.

- **Opening an image showed its top-left corner.** The viewer applied its zoom
  by sizing the image element but told WPF not to scale the picture to it, so
  the picture was drawn at full size and clipped to a smaller box. It now
  scales, and stays fitted when the window is resized.

- **Fit, 100% and Copy were unreadable.** The viewer's toolbar was the one
  dark surface in a light app, and those buttons take their text colour from
  the shared palette — near-black text on a near-black bar. The picture still
  sits on a dark backdrop; the bar now matches the rest of the app.

### Changed

- **Copying an image says so.** A clipboard write leaves nothing behind on
  screen, which made a button that worked look exactly like one that did
  nothing.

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

