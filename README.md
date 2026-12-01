# Message Relay — downloads

This repository exists to hold the published builds of
[Message Relay](https://messagerelay.app) and nothing else. There is no source
code here; downloading is the only thing it is for.

Both halves of the product are released together and are meant to run at the
same version. The Windows client tells you if they have drifted.

| | |
|---|---|
| **Mac agent** | `iMessage-Relay-<version>.dmg` — the menu bar app that reads and sends through Messages |
| **Windows client** | `iMessage-Relay-Setup-<version>.exe` — the app that shows them on a PC |

**[Download the latest release](https://github.com/focher/iMessage-Relay-releases/releases/latest)**

## Before you install

Neither download carries a certificate that Apple or Microsoft issued, so both
operating systems will warn you once.

- **macOS** does not vouch for a signature it did not issue. Right-click the
  app and choose *Open* the first time, or follow
  [the longer version](https://messagerelay.app/gatekeeper) if macOS refuses
  outright.
- **Windows** SmartScreen shows *Windows protected your PC*. Choose *More
  info*, then *Run anyway*.

This is deliberate rather than an oversight: signing the Mac app with an Apple
Developer ID would give Apple a switch that turns off every copy already
installed, including yours. [What that means](https://messagerelay.app/risks).

## Verifying a download

Every release lists the SHA-256 of both files. To check one:

```
shasum -a 256 iMessage-Relay-1.11.0.dmg          # macOS
certutil -hashfile iMessage-Relay-Setup-1.11.0.exe SHA256   # Windows
```

## Help

[Setup and FAQ](https://messagerelay.app/support) ·
[What Apple could do](https://messagerelay.app/risks) ·
hello@messagerelay.app
