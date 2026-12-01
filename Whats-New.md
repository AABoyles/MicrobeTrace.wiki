This page summarizes the changes you will notice in recent versions of MicrobeTrace, newest first. The [full changelog](https://github.com/aaboyles/MicrobeTrace/blob/master/CHANGELOG.md) is the full record, with every change and the pull request behind it.

## 0.8.0 (2026-11-30)

- Genetic distances agree with HIV-TRACE's tn93 under every ambiguity strategy.
- **Sequences with N are farther apart under Average**, the default ambiguity strategy. N and ? now count as any base, as they do in tn93. Re-check any links you judged by the old distances. See [Distance-Metrics](Distance-Metrics).
- A pair with no distance, or a saturated one, is placed further apart than any measured pair in a tree, with a warning. See [Phylogenetic-Tree](Phylogenetic-Tree).
- One **Graph** view replaces the Histogram, Scatterplot and Epi Curve. See [Graph](Graph).
- More than one of a view can be open, each with its own settings.
- **Flow Diagram** is now called **Sankey Diagram**. See [Sankey-Diagram](Sankey-Diagram).
- One **Map** replaces the Map, Choropleth and Globe views. It works offline and needs no other server. See [Map](Map).
- PDF export is removed from Aggregation and Crosstab. CSV and Excel export remain.
- Exported SVGs and images keep their styles.
- A Newick tree loads together with a FASTA file of the same IDs.
- The page loads faster, because libraries load when a feature first needs them.

## 0.7.1 (2026-11-20)

- Smith-Waterman alignment is much faster, and has a Band Width setting. See [Alignment](Alignment).
- Links can be told apart by dash pattern as well as color (Dash By).
- In the network, **G** selects the focused node's neighbours, and Shift+G adds them to the selection.
- The tree, heatmap and sequences views compute in the background, with progress and a Cancel button.
- A file cut off mid-row keeps its header, and a distance matrix with a repeated ID is refused with a message that names the ID.
- Sequences that differ only in letter case are no longer reported as conflicting between files.
- The demo session has all 88 nodes, with current field names.

## 0.7.0 (2026-11-19)

- Distances are computed by a WebAssembly engine. The metrics include TN93, TN92, K2P, JC69, SNPs and Hamming. See [Distance-Metrics](Distance-Metrics).
- Several metrics can be computed for the same sequences, and links can be filtered on any of them.
- Ambiguous bases can be averaged, resolved, skipped, or handled as HIV-TRACE does with `-g`.
- Alignments use a consensus built from your sequences as the default reference.
- A phylogenetic tree can be built from a Newick file. See [Newick-Files](Newick-Files).
- The 2D network is drawn on the GPU and is called **Network**. The Pixi and 3D views are removed.
- The **Conflicts** view shows where files disagree about a node. The file nearest the top of the list wins. See [Conflicts](Conflicts).
- The WebMCP tools let AI agents use MicrobeTrace in the browser. They are off by default. See [AI-Agents](AI-Agents).
- The interface follows your system's dark mode setting.
- Saved sessions are checked before they replace your current session. A file that is not a session leaves your work as it is.

## Related pages

- [Installation](Installation)
- [Troubleshooting](Troubleshooting)
