# printer-config

My OrcaSlicer presets, shared between machines.

## Use them in OrcaSlicer

Quit OrcaSlicer, then:

```sh
git clone https://github.com/AidanZealley/printer-config.git
printer-config/scripts/link
```

This links OrcaSlicer's preset folders to `orca/`, keeping the old ones as a backup. Saving a preset in OrcaSlicer changes its file here, ready to commit. It assumes you're not signed in to Orca Cloud, which uses another folder.

**Quit OrcaSlicer before pulling**, and settle any conflict before opening it: it can delete presets it can't read.

## Slice from the command line

```sh
scripts/slice --list
scripts/slice "Voron 0.2 - 0.4" "0.20mm Standard @Voron 0.2" "Overture ABS (Black)" model.stl
```

It needs OrcaSlicer 2.5.3 or newer on Linux. On Debian 13, `scripts/setup` installs it in `~/orca`, and SolidCraft in `~/solidcraft` for making models.

## It's public

Presets hold printers' LAN addresses. `scripts/link` turns on a commit check that refuses their keys, users and passwords.
