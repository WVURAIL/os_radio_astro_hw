# DSPIRA hardware

Design and fabrication files for the DSPIRA hydrogen-line low-noise amplifier, designed by Kevin Bandura at West Virginia University.
The amplifier serves the DSPIRA horn telescope at 1420 MHz.

Start with the [hardware guide](https://rail.wvu.edu/dspira/hardware/) or the [amplifier construction lesson](https://rail.wvu.edu/dspira/DetailedLNAInstructions).

## Find what you need

| Folder | Contents |
| --- | --- |
| [design](design/) | Readable schematic and editable Altium files |
| [fabrication](fabrication/) | Version 3 Gerber layers and drill file |
| [assembly](assembly/) | Parts ordering guide and component locations |
| [assembly/reference](assembly/reference/) | Earlier parts and assembly guides |
| [docs](docs/) | Design overview, original design memo, and file history |
| [licenses](licenses/) | Original notices for imported assembly material |

## Build an amplifier

1. Review the [version 3 schematic](design/amplifier-v3.pdf) and match the documents to your board revision.
2. Order components using the [revision 4 parts guide](assembly/parts-guide-v4.pdf).
3. Send the eight files in [fabrication/v3](fabrication/v3/) to your board manufacturer.
4. Follow the [construction lesson](https://rail.wvu.edu/dspira/DetailedLNAInstructions), using the [component locations](assembly/component-locations.jpg).

The [design overview](docs/design-overview.md) explains the amplifier and remaining documentation work.
For commercial alternatives, see the [amplifier options lesson](https://rail.wvu.edu/dspira/LNA).

## Names and contributions

Folders and ordinary files use lowercase names with hyphens.
Altium source names and fabrication extensions retain their tool conventions. See the [design notes](design/README.md).
The [`main` branch](https://github.com/WVURAIL/os_radio_astro_hw) keeps the original layout. The [file map](docs/file-map.json) shows where each of its files is on this branch.
Follow the [contribution guide](CONTRIBUTING.md) when updating a design or fabrication set.

See the [repository map](https://rail.wvu.edu/dspira/repository-map/) for related projects.

Lessons belong on the [DSPIRA website](https://rail.wvu.edu/dspira/); its [guide](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/CONTRIBUTING.md) says where each one goes.
GNU Radio programs belong in [gr-rail](https://github.com/WVURAIL/gr-radio_astro/tree/new-site).

## Credits and licenses

Kevin Bandura designed the amplifier through WVU's DSPIRA Research Experiences for Teachers program.
The board design retains its [CC0 notice](LICENSE).
Imported assembly documents retain their separate [MIT notices](licenses/).
