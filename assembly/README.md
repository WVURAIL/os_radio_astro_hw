# Amplifier assembly

| Document | What it is for |
| --- | --- |
| [Parts guide, revision 4](parts-guide-v4.pdf) | The parts to order, with part numbers. The construction lesson uses this guide. |
| [Component locations](component-locations.jpg) | A picture that shows where each part goes on the board |
| [2018 assembly guide](assembly-guide-2018.pdf) | The component values of June 2018, with a schematic and the board layout, by Pranav Sanghavi |

The [construction lesson](https://rail.wvu.edu/dspira/lna-construction/) has the soldering instructions, videos and coating guidance.
The [version 3 schematic](../design/amplifier-v3.pdf) is with the design files.

## Values that differ

The revision number of the parts guide is separate from the version of the board.
Compare these values with your board before you order parts:

| Part | Version 3 schematic (2017) | 2018 assembly guide | Parts guide, revision 4 |
| --- | --- | --- | --- |
| C6 | 27 pF | 9.1 pF | 27 pF |
| C9 | 330 nF | 330 nF in the schematic, 330 pF in the table | 330 pF |
| C15 | 27 pF | 6.8 pF | 6.8 pF |
| C16 | not shown | not shown | 10 µF |
| R6 | 5.8 Ω | 17.4 Ω | 17.4 Ω |
| R8 | 50 Ω | 150 Ω | 50 Ω |
| R9, R10 | 870 Ω | 287 Ω | 287 Ω |
| IC1 | LM2940 | LM2940 | LM2940, but the Digikey number is for an LM2937 |

The other resistors, capacitors and inductors have the same values in all three documents.
If you don't know which values fit your board, ask [rail@wvu.edu](mailto:rail@wvu.edu).

## Changing a guide

The Word file of each guide is beside its PDF. Change the Word file and export the PDF again.
Keep the blue header with its gold line, the Arial text and the page numbers. Don't change the scale of the drawings.
Teachers find both files in the [teaching resources](https://rail.wvu.edu/dspira/teaching-resources/#amplifier-assembly).
