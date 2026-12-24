# The DSPIRA amplifier

Design and fabrication files for the DSPIRA hydrogen-line low-noise amplifier, designed by Kevin Bandura at West Virginia University.
The amplifier serves the DSPIRA horn telescope at 1420 MHz.

**Who it is for:** people who want to make the amplifier board or change its design. To buy an amplifier instead, read [Amplifier options](https://rail.wvu.edu/dspira/lna/).

**Where to start:** the [Amplifier page](https://rail.wvu.edu/dspira/hardware/), or the [amplifier construction lesson](https://rail.wvu.edu/dspira/lna-construction/).

**Related:** the amplifier goes between the antenna and the receiver of the telescope in [dspira-lessons](https://github.com/WVURAIL/dspira-lessons/tree/new-site).

## Find what you need

| Folder | Contents |
| --- | --- |
| [design](design/) | Readable schematic and editable Altium files |
| [fabrication](fabrication/) | Version 3 Gerber layers and drill file |
| [assembly](assembly/) | Parts guide, component locations and the 2018 assembly guide |
| [docs](docs/) | [Design overview](docs/design-overview.md), and Kevin Bandura's [2017 design memo](docs/amplifier-design-2017.pdf) with measurements |

## Build an amplifier

1. Read the [version 3 schematic](design/amplifier-v3.pdf). Some values in it differ from the parts guide: see [this list](assembly/README.md#values-that-differ).
2. Order components using the [revision 4 parts guide](assembly/parts-guide-v4.pdf).
3. Send the eight files in [fabrication/v3](fabrication/v3/) to your board manufacturer.
4. Follow the [construction lesson](https://rail.wvu.edu/dspira/lna-construction/), using the [component locations](assembly/component-locations.jpg).

The [design overview](docs/design-overview.md) explains the amplifier and remaining documentation work.

## Names and contributions

Folders and ordinary files use lowercase names with hyphens.
Altium source names and fabrication extensions retain their tool conventions. See the [design notes](design/README.md).
This is the `new-site` branch, with the current version. The [`main` branch](https://github.com/WVURAIL/os_radio_astro_hw) keeps the original layout and gets fixes only.
Follow the [contribution guide](CONTRIBUTING.md) when updating a design or fabrication set.

## Which repository do you need?

Each part of the lab's telescope projects has a page on the website and a repository:

| You want to | On the website | Repository |
| --- | --- | --- |
| Teach a class with ready activities and worksheets | [For teachers](https://rail.wvu.edu/dspira/teach/) | [cra](https://github.com/WVURAIL/cra/tree/new-site) |
| Learn the subject, from signals to observations | [Course](https://rail.wvu.edu/dspira/course/) | [dspira](https://github.com/WVURAIL/dspira/tree/new-site) |
| Build a horn telescope and observe with it | [Build a telescope](https://rail.wvu.edu/dspira/start/) | [dspira-lessons](https://github.com/WVURAIL/dspira-lessons/tree/new-site) |
| Run the telescope software, or use its GNU Radio blocks | [Telescope software](https://rail.wvu.edu/dspira/software/) | [gr-radio_astro](https://github.com/WVURAIL/gr-radio_astro/tree/new-site) |
| Make the telescope's amplifier | [Amplifier](https://rail.wvu.edu/dspira/hardware/) | **This one** |
| Read what other telescope builders made and measured | [LightWork memos](https://rail.wvu.edu/lightwork/) | [lightwork](https://github.com/WVURAIL/lightwork/tree/new-site) |
| See how a search for pulsars works | [Pulsar search](https://rail.wvu.edu/dspira/research-examples/) | [transient-search](https://github.com/WVURAIL/transient-search) |
| Change the website itself | [rail.wvu.edu](https://rail.wvu.edu/) | [rail.wvu.github.io](https://github.com/WVURAIL/rail.wvu.github.io) |

[This picture](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/.github/REPOSITORIES.md) shows how they fit together.

## Credits and licenses

Kevin Bandura designed the amplifier through WVU's DSPIRA Research Experiences for Teachers program.
Pranav Sanghavi wrote the 2018 assembly guide.

- The board design and the fabrication files are under [CC0](LICENSE).
- The parts guide, the picture of the component locations, the 2018 assembly guide and the 2017 design memo are under the [MIT license](LICENSE-MIT.txt).
