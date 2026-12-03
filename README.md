# EPICS AI

**Connect lab instruments to EPICS by describing them in plain words.**

EPICS AI is an [EPICS 7](https://epics-controls.org) control system with an AI assistant built
in. You tell it what you have ("a power supply on 192.168.1.20, I want voltage and current with
a graph and an alarm above 2 A"). The assistant talks to the device, writes the EPICS IOC and
a live dashboard, and tests them in a sandbox. Then it shows you exactly what will change, and
**you** press Deploy. After that it is ordinary EPICS: the IOC runs as a service, keeps
measuring when the AI is gone, and works with any EPICS client (CS-Studio / Phoebus, `caget`,
pyepics, archivers).

Website and documentation: **https://b-decay.com** ([Docs](https://b-decay.com/docs.html)).
This repository holds the **released installers** and the [changelog](CHANGELOG.md).

## Download

| System | File |
|---|---|
| Windows 10 / 11, 64-bit (preview) | [EPICS-AI-Setup.exe](../../releases/latest/download/EPICS-AI-Setup.exe) |
| Debian, Ubuntu, Raspberry Pi OS | [epics-ai.deb](../../releases/latest/download/epics-ai.deb) |
| Other Linux | [epics-ai.tar.gz](../../releases/latest/download/epics-ai.tar.gz) |
| Checksums | [SHA256SUMS.txt](../../releases/latest/download/SHA256SUMS.txt) |

Older versions and release notes: [Releases](../../releases).

## Who it is for

Labs, test benches and small facilities that want their instruments in EPICS without
writing IOCs, database records and protocol files by hand. That includes power supplies,
multimeters, DAQ units, PLCs, sensors and microcontrollers. EPICS experts save time on the
routine part, and newcomers get a working, standard EPICS setup they can read and change
later.

## How it works

```mermaid
flowchart LR
    A["💬 <b>You describe</b><br/>the device"] --> B["🔍 <b>AI probes it</b><br/>who are you? (read-only)"]
    B --> C["⚙️ <b>AI writes</b><br/>IOC + dashboard"]
    C --> D["🧪 <b>Sandbox test</b><br/>every value read once"]
    D --> E{"👤 <b>You review</b><br/>the diff"}
    E -- Deploy --> F["✅ <b>Live in EPICS</b><br/>runs as a service"]
    E -- change it --> C
```

| Step | What happens |
|---|---|
| 💬 **Describe** | *"ESP32 sensor on 10.0.0.5:3333, temperature and humidity, alarm above 80 °C, with a graph"* |
| 🔍 **Probe** | The assistant asks the device who it is (`*IDN?`), listens, reads Modbus registers. Probing never sends settings. |
| ⚙️ **Write** | The IOC (`st.cmd`, records, protocol file, alarms), a web dashboard and a Phoebus display (`.bob`). |
| 🧪 **Test** | A copy boots in a sandbox on private ports, and every value is read once. |
| 👤 **Review** | You see the exact diff, the safety notes and the test result. Nothing goes live until you press **Deploy**. |
| ✅ **Run** | One IOC service per device, started at boot, with a snapshot, rollback and an audit log for every change. |

## How the parts fit together

```mermaid
flowchart TB
    you(["👩‍🔬 You, in a browser"])
    ai(["🤖 Claude Code or Codex<br/>your own subscription"])
    clients(["📈 Any EPICS client<br/>Phoebus · caget · pyepics · archivers"])

    subgraph box["🖥️ Your PC or Raspberry Pi"]
        console["<b>AI console</b> :8090<br/>chat · devices · configuration · screens"]
        gui["<b>Web GUI</b> :8080<br/>live panels · dashboards"]
        tools["<b>EPICS AI tools</b><br/>probe · generate · validate · deploy"]
        iocs["<b>EPICS 7 IOCs</b><br/>one per device"]
    end

    devices(["🔌 Your instruments<br/>TCP · serial · USB · Modbus"])

    you --> console
    you --> gui
    console <--> ai
    ai --> tools
    tools --> iocs
    gui --> iocs
    clients --> iocs
    iocs <--> devices
```

The AI only works through the EPICS AI tools, and a person approves every change. Once a
device is deployed, it keeps running without the AI.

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

- **Windows 10 / 11 (64-bit)**, or **Debian / Ubuntu / Raspberry Pi OS** on a PC or a
  Raspberry Pi (tested on a Raspberry Pi 5).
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
sudo apt install ./epics-ai.deb
epics-ai-setup        # as the user who will run EPICS (not root): builds EPICS into ~/EPICS
```

**Other Linux:**

```bash
tar xzf epics-ai.tar.gz && cd epics-ai-*/ && ./install.sh
```

Then open http://localhost:8090 on that computer and sign in as `admin`. The first password
is in `~/EPICS/console/state/initial-password`; change it on the Settings page. The services
start at boot.

## First steps

1. In the console, open **Accounts** and sign in to Claude or Codex.
2. Start a simulator (Configuration → *Running on top*) or connect a real device.
3. Tell the assistant what you have and what you want to see. Review the proposal and press
   **Deploy**.
4. Open the device's dashboard in the web GUI (http://localhost:8080).

## Update

- **Windows:** run the new `EPICS-AI-Setup.exe`. Your data is kept.
- **Linux:** `sudo apt install ./epics-ai.deb`, then run `epics-ai-setup` again. It updates
  the program and keeps your IOCs, screens and settings.

## Check a download

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

On Windows: `Get-FileHash EPICS-AI-Setup.exe -Algorithm SHA256` and compare with
`SHA256SUMS.txt`.

## Status

EPICS AI is a **preview**: it is in daily use in a lab, but expect rough edges, especially on
Windows. The source code is not public. Questions and feedback: see
[b-decay.com](https://b-decay.com).
