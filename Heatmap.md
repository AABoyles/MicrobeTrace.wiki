The Heatmap view shows the distance between every pair of nodes as a grid of colored cells. Use it to see at a glance which pairs are close and which are far, and which nodes form groups. It is at **View > Charts > Heatmap**.

## Opening it

The heatmap needs distances: sequences from a [FASTA-Files](FASTA-Files) file, or a [Distance-Matrices](Distance-Matrices) file. Computing it can take a moment, and the view shows its progress until it is ready. It builds the matrix for up to 3,000 nodes. With more, the view says the matrix is too large and suggests filtering the data.

## Interpreting

Each cell is the distance between two nodes. The diagonal, from bottom left to top right, compares each node with itself, so its distance is zero. The scale on the right shows the colors, from the smallest distance (**Low**) to the largest (**High**). Hover over a cell to see the two IDs and their distance.

A grey cell means there is no distance for that pair, and a note above the grid says so. The metric named on the scale is the one chosen in the **Filter Links on** setting, described in [Distance-Metrics](Distance-Metrics).

## Settings

Click the gear button, **Heatmap Settings**, to open the panel on the left.

- **Invert**: flip the **X-Axis**, the **Y-Axis**, or both. By default the first node is at the bottom and the first column is at the left.
- **Color Scheme**: the **Low**, **Middle** and **High** colors. Click a swatch to pick another color.
- **Axis Labels**: show or hide the node IDs along the axes. They are hidden by default, because labels for more than a couple of dozen nodes are hard to read.

## Exporting

The download button, **Export Heatmap**, saves the heatmap as PNG, JPEG, WebP or SVG, or its distances as CSV or Excel (XLSX). Under **Advanced**, set the **Scale** of the picture and its **Quality**. Images are saved from this view's own export button. The old **File > Save Image** item is gone.

## Selecting

The heatmap does not select nodes. To look at the nodes behind a cell, select them in the [Network-View](Network-View) or the [Table](Table).
