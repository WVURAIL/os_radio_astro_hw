# Contributing

Keep board designs, fabrication files, and amplifier assembly guides here.
Send lessons to the [DSPIRA website](https://rail.wvu.edu/dspira/). Its [guide](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/CONTRIBUTING.md) says where each one goes.
Send GNU Radio programs to [gr-radio_astro](https://github.com/WVURAIL/gr-radio_astro/tree/new-site).

These files are on the `new-site` branch. Choose it as the base of a pull request; GitHub suggests `main`, which keeps the original files.

## File organization

- Put editable board files and readable schematics in `design/`.
- Put each fabrication revision in its own `fabrication/vN/` folder.
- Keep fabrication folders limited to the files a board manufacturer needs.
- Put parts guides, assembly guides and component images in `assembly/`. Give each guide its revision or year in the name, and keep a Word file beside its PDF.
- Put design explanations in `docs/` and record import details in the commit description.
- Preserve author credits and license notices when importing material.

Use descriptive lowercase names with hyphens.
Keep conventional Altium and Gerber extensions.
The existing Altium filenames are an exception because the PCB embeds references to the schematic name.
Rename those sources only within an Altium project that updates and verifies those associations.

## Before publishing

Include the board revision, editable sources, fabrication outputs, and any new measurements.
Review copper layers, solder masks, silkscreens, board outline, and drill data together after a design change.
Export a matching schematic PDF when updating the editable sources.

The lab website copies some of these documents once a day. If one of them is missing here, the build stops and the website is not updated.
So when you rename or delete a document, change these files at the same time:

- [hardware_publication.json](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/_data/hardware_publication.json): the files that the website copies.
- [hardware_documents.json](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/_data/hardware_documents.json): the list for teachers.
- [hardware.md](https://github.com/WVURAIL/dspira-lessons/blob/new-site/pages/hardware.md): the Amplifier page.
- [2020-08-14-lna-construction.md](https://github.com/WVURAIL/dspira-lessons/blob/new-site/_posts/2020-08-14-lna-construction.md): the construction lesson, which links the parts guide and shows the picture of the component locations.

If you change a component value, check the table in [assembly](assembly/README.md#values-that-differ) too.

The repository has no machine-readable bill of materials.
Export one from Altium and verify it against the schematic and parts guide before publishing it.
