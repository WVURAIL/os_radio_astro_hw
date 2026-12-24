# Contributing

Keep board designs, fabrication files, and amplifier assembly references here.
Send lessons to the [DSPIRA website](https://rail.wvu.edu/dspira/). Its [guide](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/CONTRIBUTING.md) says where each one goes.
Send GNU Radio programs to [gr-rail](https://github.com/WVURAIL/gr-radio_astro/tree/gr-rail).

These files are on the `dspira-hardware` branch. Choose it as the base of a pull request; GitHub suggests `main`, which keeps the original files.

## File organization

- Put editable board files and readable schematics in `design/`.
- Put each fabrication revision in its own `fabrication/vN/` folder.
- Keep fabrication folders limited to the files a board manufacturer needs.
- Put current parts guides and component images in `assembly/`.
- Keep earlier assembly documents in `assembly/reference/`, with their revision or date in the name.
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

For file moves, verify that the design and fabrication bytes remain unchanged.
Add old-to-new paths to `docs/file-map.json` and update the links on the DSPIRA website. Its list of these documents is [hardware_documents.json](https://github.com/WVURAIL/rail.wvu.github.io/blob/main/dspira/_data/hardware_documents.json).

The repository has no machine-readable bill of materials.
Export one from Altium and verify it against the schematic and parts guide before publishing it.

## Check the repository

Use Python 3.12 in a virtual environment, then run:

```sh
python -m pip install -r ci/requirements.txt
python scripts/check-hardware-files.py
```

The same check runs on pushes and pull requests. It checks historical file-map
paths, readable PDF structure, matching Word/PDF files, and the complete version 3
fabrication set with basic Gerber/drill markers. A new board revision needs its
own reviewed file list before extending the check.

These checks do not compare rendered Word/PDF content, verify a BOM, prove
schematic/layout agreement, or validate electrical or manufacturing behavior.
Do the manual design review above as well.
