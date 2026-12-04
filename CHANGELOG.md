# Changelog

Each release has a section `## v<version>`. The release workflow (`.github/workflows/ci.yml`,
job `release`) uses that section as the release notes and copies this file to the public
downloads repository. Write the section before you push the tag.

## v0.2.0

Compiled Linux packages.

- Linux packages are now built per architecture: `epics-ai-amd64.deb` for a PC and
  `epics-ai-arm64.deb` for a Raspberry Pi (64-bit Raspberry Pi OS). Tarballs for both are
  `epics-ai-linux-amd64.tar.gz` and `epics-ai-linux-arm64.tar.gz`. 32-bit Raspberry Pi OS is not
  supported. The old `epics-ai.deb` and `epics-ai.tar.gz` are gone.
- The packages bring their own Python 3.13, so the version of the system Python no longer
  matters, and the packages you installed into the system do not affect EPICS AI.
- The program code is compiled, and the packages no longer contain the Python source of the
  program, its tests or the developer notes. The web pages and the assistant's instructions
  are still readable.
- Updating with `epics-ai-setup` stops the Python services (GUI, console, dashboards,
  feeders) while it replaces the program, starts them again at the end, and removes files that
  the old version had and the new one does not. Your IOCs, screens and settings files are kept.
  `epics-ai-setup` refuses to update a git checkout, and refuses to set up a second
  installation in a new folder while the services run an existing one (it names the folder to
  pass instead). A tarball installation is updated with the `epics-ai-setup` in the new
  tarball (see the README).
- The bundled Python has no `pip`. Python packages someone added to the old `gui/.venv` are
  not carried over to the new one; `install.sh` names them in a warning.
- A license (`LICENSE`) and the third-party notices (`THIRD-PARTY-NOTICES.txt`) are included.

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
