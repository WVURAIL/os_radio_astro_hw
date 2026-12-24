# The DSPIRA amplifier

Design and fabrication files for the DSPIRA hydrogen-line low-noise amplifier, designed by Kevin Bandura at West Virginia University.
The amplifier serves the DSPIRA horn telescope at 1420 MHz.

**Who it is for:** people who want to make the amplifier board or change its design. To buy an amplifier instead, read [Amplifier options](https://rail.wvu.edu/dspira/LNA).

**Where to start:** the [Amplifier page](https://rail.wvu.edu/dspira/hardware/), or the [amplifier construction lesson](https://rail.wvu.edu/dspira/DetailedLNAInstructions).

**Related:** the amplifier goes between the antenna and the receiver of the telescope in [dspira-lessons](https://github.com/WVURAIL/dspira-lessons/tree/new-site).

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

Each part of the lab's telescope projects has a page on the website and a repository:

| You want to | On the website | Repository |
| --- | --- | --- |
| Teach a class with ready activities and worksheets | [For teachers](https://rail.wvu.edu/dspira/teach/) | [cra](https://github.com/WVURAIL/cra/tree/new-site) |
| Learn the subject, from signals to observations | [Course](https://rail.wvu.edu/dspira/course/) | [dspira](https://github.com/WVURAIL/dspira/tree/new-site) |
| Build a horn telescope and observe with it | [Build a telescope](https://rail.wvu.edu/dspira/start/) | [dspira-lessons](https://github.com/WVURAIL/dspira-lessons/tree/new-site) |
| Run the telescope software, or use its GNU Radio blocks | [Telescope software](https://rail.wvu.edu/dspira/software/) | [gr-radio_astro](https://github.com/WVURAIL/gr-radio_astro/tree/new-site), where the package is called gr-rail |
| Make the telescope's amplifier | [Amplifier](https://rail.wvu.edu/dspira/hardware/) | **This one** |
| Read what other telescope builders made and measured | [LightWork memos](https://rail.wvu.edu/lightwork/) | [lightwork](https://github.com/WVURAIL/lightwork/tree/new-site) |
| See how a search for pulsars works | [Pulsar search](https://rail.wvu.edu/dspira/research-examples/) | [gr-transient](https://github.com/WVURAIL/gr-transient/tree/new-site) |
| Change the website itself | [rail.wvu.edu](https://rail.wvu.edu/) | [rail.wvu.github.io](https://github.com/WVURAIL/rail.wvu.github.io) |

[This picture](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/.github/REPOSITORIES.md) shows how they fit together.

## Credits and licenses

Kevin Bandura designed the amplifier through WVU's DSPIRA Research Experiences for Teachers program.
The board design retains its [CC0 notice](LICENSE).
Imported assembly documents retain their separate [MIT notices](licenses/).
