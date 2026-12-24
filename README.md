# The DSPIRA amplifier

Design and fabrication files for the DSPIRA hydrogen-line low-noise amplifier, designed by Kevin Bandura at West Virginia University.
The amplifier serves the DSPIRA horn telescope at 1420 MHz.

**Who it is for:** people who want to make the amplifier board or change its design. To buy an amplifier instead, read [Amplifier options](https://rail.wvu.edu/dspira/LNA).

**Where to start:** the [hardware guide](https://rail.wvu.edu/dspira/hardware/), or the [amplifier construction lesson](https://rail.wvu.edu/dspira/DetailedLNAInstructions).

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

## Names and contributions

Folders and ordinary files use lowercase names with hyphens.
Altium source names and fabrication extensions retain their tool conventions. See the [design notes](design/README.md).
This is the `new-site` branch, with the current version. The [`main` branch](https://github.com/WVURAIL/os_radio_astro_hw) keeps the original layout and gets fixes only. The [file map](docs/file-map.json) shows where each of its files is on this branch.
Follow the [contribution guide](CONTRIBUTING.md) when updating a design or fabrication set.

## Which repository do you need?

The lab's telescope projects are in eight repositories, one for each purpose:

| You want to | Repository |
| --- | --- |
| Teach a class with ready activities and worksheets | [cra](https://github.com/WVURAIL/cra/tree/new-site) |
| Take the whole course, from signals to observations | [dspira](https://github.com/WVURAIL/dspira/tree/new-site) |
| Build a horn telescope and observe with it | [dspira-lessons](https://github.com/WVURAIL/dspira-lessons/tree/new-site) |
| Run the telescope software, or use its GNU Radio blocks | [gr-radio_astro](https://github.com/WVURAIL/gr-radio_astro/tree/new-site), where the package is called gr-rail |
| Make the telescope's amplifier | **This one** |
| Read what other telescope builders made and measured | [lightwork](https://github.com/WVURAIL/lightwork/tree/new-site) |
| See how a search for pulsars works | [gr-transient](https://github.com/WVURAIL/gr-transient/tree/new-site) |
| Change the website itself | [rail.wvu.github.io](https://github.com/WVURAIL/rail.wvu.github.io) |

[This chart](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/.github/REPOSITORIES.md) shows how they are related.

## Credits and licenses

Kevin Bandura designed the amplifier through WVU's DSPIRA Research Experiences for Teachers program.
The board design retains its [CC0 notice](LICENSE).
Imported assembly documents retain their separate [MIT notices](licenses/).
