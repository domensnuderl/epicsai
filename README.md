# EPICS AI

An [EPICS 7](https://epics-controls.org) installation with an AI assistant that connects lab
instruments for you.

You describe an instrument and what you want to see. The assistant asks the device who it is,
writes the IOC (`st.cmd`, records, protocol file, alarm limits) and a dashboard, and boots it
in a sandbox to check that every channel reads. You review the changes and press Deploy. The
result is standard EPICS: plain files you can read and edit, one IOC service per device,
reachable from any Channel Access client (Phoebus, `caget`, pyepics, archivers). The IOCs
keep running without the AI.

<p align="center">
  <img src="images/console.png" width="900"
       alt="The AI console: a chat that connected a Keithley DAQ6510, the device list, and the instrument's live dashboard">
</p>

Website and documentation: **https://b-decay.com** ([Docs](https://b-decay.com/docs.html)).
This repository holds the **released installers** and the [changelog](CHANGELOG.md).

## Download

| System | File |
|---|---|
| Windows 10 / 11, 64-bit (preview) | [EPICS-AI-Setup.exe](../../releases/latest/download/EPICS-AI-Setup.exe) |
| Ubuntu, Debian, Linux PC (Intel / AMD, 64-bit) | [epics-ai-amd64.deb](../../releases/latest/download/epics-ai-amd64.deb) |
| Raspberry Pi (64-bit Raspberry Pi OS) | [epics-ai-arm64.deb](../../releases/latest/download/epics-ai-arm64.deb) |
| Linux PC, without installing a package | [epics-ai-linux-amd64.tar.gz](../../releases/latest/download/epics-ai-linux-amd64.tar.gz) |
| Raspberry Pi, without installing a package | [epics-ai-linux-arm64.tar.gz](../../releases/latest/download/epics-ai-linux-arm64.tar.gz) |
| Checksums | [SHA256SUMS.txt](../../releases/latest/download/SHA256SUMS.txt) |

Which one? On Windows, the `.exe`. On a normal Linux PC (`uname -m` prints `x86_64`), the
`amd64` file. On a Raspberry Pi 4 or 5 running the 64-bit system (`uname -m` prints
`aarch64`), the `arm64` file. The 32-bit Raspberry Pi OS is not supported. Choose the `.deb`
if you can use `apt`; the `.tar.gz` holds the same files for when you cannot install a package.

Older versions and release notes: [Releases](../../releases).

## Who it is for

Labs and facilities that use EPICS, or want to, and want to bring new instruments into it
faster. The usual work of adding a device (records, protocol files, startup script, service,
screens) is done by the assistant; you check and approve the result. It has been tested in
nuclear applications.

Typical devices: power supplies, multimeters, DAQ units, PLCs, sensors and microcontrollers
that talk SCPI or a text protocol, or Modbus.

## How it works

Four steps. You only do the first and the last.

```
 1. YOU   Describe it      "A temperature logger on 192.168.1.30. I want the three
             |               temperatures with a graph and an alarm above 40 °C."
             v
 2. AI    It builds        It asks the instrument who it is, then writes the EPICS IOC,
             |               the alarm limits and a dashboard into a draft.
             v
 3. AI    It tests         The draft starts in a sandbox and every channel is read back.
             |               Your running system is not touched.
             v
 4. YOU   You approve      You see the diff of every file and the test result.
                             It goes live only when you press Deploy.
```

Then EPICS takes over: the instrument runs as an ordinary EPICS service, and every change
has a snapshot you can roll back to.

Step 4 in the console: what will change, the test result and the safety notes, then Deploy.

<p align="center">
  <img src="images/deploy.png" width="420"
       alt="The Deploy dialog: validation passed, the files that will be added, safety notes, and the Deploy button">
</p>

How the parts connect: the assistant works only through the EPICS AI tools and writes
drafts; your Deploy click installs them as EPICS IOCs.

<p align="center">
  <img src="images/architecture.png" width="900"
       alt="Architecture: you, the AI console, the AI assistant, EPICS AI tools, drafts and sandbox, EPICS IOCs, dashboards and your instruments">
</p>

## What you get

- **EPICS 7** with the common support modules (asyn, StreamDevice, Modbus, autosave, calc,
  sscan, busy, sequencer, iocStats). Every device runs the same IOC program with its own
  configuration, so adding an instrument means text files, not compiling.
- **Connections:** SCPI and text protocols over TCP, serial ports, USB-TMC and VXI-11 (LAN /
  GPIB, Linux), Modbus TCP and RTU, soft channels, and web APIs or databases through small
  *feeder* programs.
- **AI console** (port 8090, login required): a chat with the assistant next to your device
  list, with buttons to Deploy, Roll back, Start and Stop. It has a *Configuration* page for
  every setting (connection, channels, alarm limits, files) and user accounts for your team.
- **Web GUI** (port 8080): live panels for every value with alarm colours, setpoints and
  on/off switches, dashboards (gauges, charts, LEDs, sliders…), IOC logs and start/stop.
- **Screens:** ask the assistant for an overview page or a small multi-page app ("a main page
  with the power and a second page with the temperatures") and edit it in a live preview.
- **Simulators** for trying everything without hardware (a power supply, a sensor, a Modbus
  module, a DAQ unit).
- **Works with your own AI tools too:** the same functions are available as an MCP server, so
  Claude Code, Codex or any MCP client on that computer can use them.

## Safety

- **A person approves every change.** In the console the assistant drafts and tests, and
  cannot deploy, start or stop IOCs, or write values to instruments itself.
- **Writing values to instruments is off for the AI by default.** When you turn it on, it is
  limited to the channels you list.
- **Nothing is lost.** Every deploy takes a snapshot first, a failed check rolls back
  automatically, and every change (yours and the AI's) is written to an audit log.
- **Local first.** EPICS, the GUI and the console run on your own computer. By default they
  can only be opened from that computer, and you choose whether to open them to your lab
  network. In normal operation the only outside connection is the AI service.
- Do not expose EPICS Channel Access ports (5064/5065) or the web GUI to the internet. The
  GUI has no login: anyone who can open it can control the devices.

## What you need

- **Windows 10 / 11 (64-bit)**, or on Linux **Ubuntu 22.04 or newer, Debian 12 or newer, or
  Raspberry Pi OS 64-bit** (Bookworm or newer), on a PC (amd64) or a Raspberry Pi (arm64; tested
  on a Raspberry Pi 5). The packages bring their own Python.
- **An AI subscription of your own**: Claude Code (Claude Pro / Max) or Codex (ChatGPT). You
  sign in from the console's Accounts page. Without it, EPICS, the GUI and dashboards still
  work; only the assistant is unavailable.
- On Linux, 20–60 minutes for the first setup: EPICS is built on the machine.

## Install

**Windows:** run `EPICS-AI-Setup.exe` and choose one of:

- *Fresh start*: EPICS, the GUI and the console on this PC.
- *Connect to an existing EPICS*: only the console and the AI, for a system that already
  runs EPICS elsewhere.

Then open http://localhost:8090 and sign in as `admin` with the password shown at the end of
setup. Your data (IOCs, screens, settings) is kept in `C:\EPICS-AI\data`, also across updates
and uninstalls.

**Debian, Ubuntu, Raspberry Pi OS:**

```bash
sudo apt install ./epics-ai-amd64.deb     # on a Raspberry Pi: ./epics-ai-arm64.deb
epics-ai-setup        # as the user who will run EPICS (not root): builds EPICS into ~/EPICS
```

**Other Debian-family Linux:**

```bash
tar xzf epics-ai-linux-amd64.tar.gz && cd epics-ai-*/ && ./install.sh   # arm64: epics-ai-linux-arm64.tar.gz
```

Then open http://localhost:8090 on that computer and sign in as `admin`. The first password
is in `~/EPICS/console/state/initial-password` (for the `.tar.gz`, in
`console/state/initial-password` of the extracted folder, `epics-ai-<version>/`); change it on
the Settings page. The services start at boot.

## First steps

1. In the console, open **Accounts** and sign in to Claude or Codex.
2. Start a simulator (Configuration → *Running on top*) or connect a real device.
3. Tell the assistant what you have and what you want to see. Review the proposal and press
   **Deploy**.
4. Open the device's dashboard in the web GUI (http://localhost:8080).

## Update

- **Windows:** run the new `EPICS-AI-Setup.exe`. Your data is kept.
- **Linux (`.deb`):** `sudo apt install ./epics-ai-amd64.deb` (or `arm64`), then run
  `epics-ai-setup` again, from a terminal or ssh. If you installed into another folder than
  `~/EPICS` (`epics-ai-setup DIR`), pass the same folder again: `epics-ai-setup DIR`.
- **Linux (`.tar.gz`):** extract the new release next to the old one and run its updater on
  the folder you installed, from a terminal or ssh (it needs `rsync`):

  ```bash
  tar xzf epics-ai-linux-amd64.tar.gz    # makes a folder epics-ai-<version>/
  new=epics-ai-0.3.0                     # the folder it made
  old=/path/to/your/installation        # the folder you installed before
  EPICS_AI_SOURCE="$PWD/$new" "$new/packaging/linux/epics-ai-setup" "$old"
  ```

  Your installation stays in the old folder; the extracted new one can be deleted afterwards.

Both stop the GUI and the console while they replace the program, start them again at the
end, and remove files the old version had and the new one does not. They keep your IOCs,
screens and settings files.

## Check a download

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

On Windows: `Get-FileHash EPICS-AI-Setup.exe -Algorithm SHA256` and compare with
`SHA256SUMS.txt`.

## Status

EPICS AI is a **preview**. It has been tested in nuclear applications, where it has been
reliable so far and has shortened the time needed to bring instruments into EPICS. Expect
rough edges, especially on Windows. The source code is not public. Questions and feedback: see
[b-decay.com](https://b-decay.com).
