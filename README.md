# EPICS AI: downloads

EPICS AI is the AI companion for EPICS control systems: describe a lab instrument in plain
words, and it writes, tests and deploys the EPICS IOC and a live dashboard. Nothing goes live
until a person approves it.

This repository holds the **released installers** only. Website and documentation:
**https://b-decay.com** ([Docs](https://b-decay.com/docs.html)).

## Download the latest version

| System | File |
|---|---|
| Windows 10 / 11, 64-bit (preview) | [EPICS-AI-Setup.exe](../../releases/latest/download/EPICS-AI-Setup.exe) |
| Debian, Ubuntu, Raspberry Pi OS | [epics-ai.deb](../../releases/latest/download/epics-ai.deb) |
| Other Linux | [epics-ai.tar.gz](../../releases/latest/download/epics-ai.tar.gz) |
| Checksums | [SHA256SUMS.txt](../../releases/latest/download/SHA256SUMS.txt) |

Older versions and release notes: [Releases](../../releases). What changed: [CHANGELOG.md](CHANGELOG.md).

## Install

**Windows:** run `EPICS-AI-Setup.exe`, choose *Fresh start* (or *Connect to an existing
EPICS*), then open http://localhost:8090 and sign in as `admin` with the password shown at
the end of setup.

**Debian, Ubuntu, Raspberry Pi OS:**

```bash
sudo apt install ./epics-ai.deb
epics-ai-setup        # as the user who will run EPICS: builds EPICS into ~/EPICS (20-60 min)
```

**Other Linux:**

```bash
tar xzf epics-ai.tar.gz && cd epics-ai-*/ && ./install.sh
```

Then open `http://<computer>:8090`. The first password is in `console/state/initial-password`.

## Check a download

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

On Windows: `Get-FileHash EPICS-AI-Setup.exe -Algorithm SHA256` and compare with `SHA256SUMS.txt`.
