# Changelog

Each release has a section `## v<version>`. The release workflow (`.github/workflows/ci.yml`,
job `release`) uses that section as the release notes and copies this file to the public
downloads repository. Write the section before you push the tag.

## v0.1.0

First public preview.

- Connect lab instruments by describing them: the assistant probes the device, writes the
  EPICS IOC and a dashboard, and tests them in a sandbox. A person presses Deploy.
- Connections: SCPI / text over TCP, serial, USB-TMC and VXI-11 (Linux), Modbus TCP and RTU,
  soft channels, and web APIs or databases through feeder programs.
- AI console: chat with Claude Code or Codex, devices, the Configuration page, Screens.
- Web GUI with live panels, dashboards and read-only display pages.
- Safety: the AI cannot deploy or write to instruments from the console; snapshots, rollback
  and an audit log for every change.
- Windows 10/11 installer (preview), a Debian package and a tarball for Linux.
