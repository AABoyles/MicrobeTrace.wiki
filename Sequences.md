The Sequences view draws the sequences of your nodes as an alignment: one row per sequence, one colored cell per position. Use it to see where sequences differ, and where gaps fall. It is at **View > Phylogenetics > Sequences**.

## Opening it

The view needs sequences, from a [FASTA-Files](FASTA-Files) file or a node list with a sequence column. It draws the sequences as they are in your data. For sequences to line up, align them when you load them (see [Alignment](Alignment)). If none of your nodes has a sequence, the view says so.

## Reading it

Each row is one node, with its ID at the left. Each column is one position. Each cell is colored by its base:

- **A**, **C**, **G** and **T** each have their own color.
- **Other** (grey) covers gaps and ambiguity codes.

The key at the bottom of the view shows the colors. Letters are drawn in the cells only when the cells are at least 7 pixels wide and 8 pixels tall. Smaller cells show no letters, and the view says so.

The alignment is drawn in the background. While it is drawn, the view shows progress, with a Cancel button.

## Moving around

Drag the alignment to pan it, and scroll to zoom. The IDs stay at the left as you move.

## Settings

Click the gear button, **Sequences Settings**, to open the panel on the left.

- **Width** and **Height**: the size of each cell, in pixels.
- **Letters**: **Show** or **Hide** the base letters in the cells.

## Exporting

The download button, **Export Sequences**, saves the view as PNG, which includes the IDs and the alignment side by side. It saves the sequences as FASTA or MEGA.

## Selecting

This view does not select nodes. To work with a node, select it in the [Network-View](Network-View) or the [Table](Table).
