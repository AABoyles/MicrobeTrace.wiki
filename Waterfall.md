The Waterfall view lists the clusters, the nodes in a chosen cluster, and the links of a chosen node, one column at a time. Use it to work down from a cluster to one node's links.

To open it, choose **View**, then **Waterfall** (under Tables). It needs links, from a link list, a distance matrix, or sequences close enough to link.

## Reading it

The view has three lists side by side.

- **Clusters** (heading: Nodes). Each cluster shows its number of nodes. Choose one to show its links, the links per node and its average distance. A cluster of one node isn't listed, and the view says how many were left out.
- **Nodes** (heading: Degree). These are the nodes of the chosen cluster, with their degree (their number of links). Choose one to show its other values.
- **Links** (heading: Distance). These are the links of the chosen node. The number shown is the distance on the metric chosen in **Filter Links on** (in Settings, Filtering). Choose a link to show its other values.

Choose an item again to clear it. Only visible clusters and links are listed, so filters and the timeline change the lists.

## Settings

The Waterfall has no settings pane. The distance it shows is set by **Filter Links on** in the global settings (Settings, Filtering). See [Distance-Metrics](Distance-Metrics).

## Selecting and exporting

Choosing an item in the Waterfall doesn't select nodes in the network. The Waterfall has no export button. To save the values in a file, use the [Table](Table) view, which exports its rows.
