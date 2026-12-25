# Manual: Distortion instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 2 audio analysers for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The audio analyser must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: Porta_one.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.Distortion/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

## Operate

1. Find the analyser in the OS Instruments tab.
2. Open its touch panel.
3. Open the SETUP tab to reset the unit.
4. Use KOMAND or raw SCPI for audio measurements, because the panel does not offer them.

## Screen description

The first tab holds a mode list, a value field and an ON/OFF control. Its source file calls this block a DC electronic load panel.

![The Portable One Dual Domain panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-Portable-One-Dual-Domain.png)

*The Portable One Dual Domain panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The panel looks like a load, not an analyser | `gui/Distortion.json` holds a block with the description "DC Electronic Load Control Panel" | Do not use the first tab for audio work |
| A command is refused or ignored | Many commands are not confirmed by a manual | Read `Porta_one/SOURCES.md` for the confirmed and unconfirmed rows |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- The panel does not expose the audio generator, the distortion meter or the level meter.
- Both models use the one Porta_one table.
- Many Portable One commands have no manual source, so they stay unverified.
