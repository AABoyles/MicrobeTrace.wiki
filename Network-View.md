The Network view draws your nodes and links as a network that spreads out under forces, so nodes linked to each other sit close together. Use it to see the structure of your data: which nodes form clusters, which are isolated, and which are linked to a given node. It is at **View > Network**.

## Opening it

Load data with at least some nodes and links. Links come from a [Link-Lists](Link-Lists), [Distance-Matrices](Distance-Matrices) or [FASTA-Files](FASTA-Files) file, and only links within the [link threshold](Thresholds-and-Clusters) are drawn. A node list alone shows nodes with no links.

## Reading it

Each dot is a node and each line is a link. Nodes that are linked, directly or through other nodes, form a cluster. A node with no links is a singleton.

The network summary, one line along the bottom of the page under every view, shows nodes (and how many are selected), links, clusters and singletons. Turn it on and off with **View** > **Network Summary**, or under **Settings**, Filtering tab, **Network Summary**.

Hover over a node to see its tooltip. With **Neighbors** set to **Highlighted** on the **Network** tab, hovering also highlights the node's neighbors, which is slower on large networks.

## Moving around

Scroll to zoom. Drag empty space to pan. Drag a node to move it. The bullseye button, **Center and Scale Network**, fits the whole network in view.

To keep a node where it is, right-click it and choose **Pin Node**. The pin button in the toolbar pins or unpins all nodes. Pinned nodes stay put while the layout runs.

## Selecting

- Click a node to select it alone. Click a selected node to clear it.
- Ctrl+click a node to add it to the selection or remove it.
- Ctrl+drag a rectangle to toggle the nodes inside it.

Selection is shared: the [Table](Table), [Map](Map) and other views show the same nodes as selected.

Right-click a node for its menu: **Pin Node** (or **Unpin Node**), **Copy ID**, **Copy Sequence** and **View Attributes**, which opens a list of the node's fields.

The keyboard works too: focus the network, then use the arrow keys, N and P, G and F. The full list is under **Help > Help > Mouse and keyboard shortcuts**.

## Settings

Click the gear button, **Network Settings**, to open the panel on the left. It has four tabs:

- **Nodes**: **Label**, **Shape By** and **Size By**, each of which takes any node column.
- **Links**: **Width By**, **Dash By**, **Transparency**, **Length** and **Arrows**.
- **Network**: the Physics sliders (**Charge**, **Gravity**, **Friction**, **Link Strength**).
- **Polygons**: draw a shape around each group. **Center** picks the field that groups nodes.

Colors are set in **Settings**, on the **Styling** tab, which each **Colors…** button opens. There you choose **Color Nodes By**, **Color Links By**, and the **Nodes**, **Links**, **Selected** and **Background** colors.

## Exporting

The download button, **Export Network**, saves the view as PNG, JPEG, WebP or SVG. Under **Advanced**, set the **Scale**. The export includes the color legends, and the network summary as a line of text at the bottom, when they are showing.
