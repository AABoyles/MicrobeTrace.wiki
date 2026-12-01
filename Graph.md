The Graph view counts nodes, links or clusters and draws the counts as a histogram, a bar or column chart, a line plot, a scatterplot or a wind rose. Use it to see how many items fall in each range or period of a variable, or how two variables relate. It replaces the Histogram, Scatterplot and Epi Curve views from earlier versions.

To open it, choose **View**, then **Graph** (under Charts).

## Opening it

The Graph needs data loaded. Choose a **Type**, a **Dataset** and an **X Variable** in the settings. The gear button (Graph Settings) opens the settings. A new Graph starts with an X Variable it chooses: the distance metric for links, a date or text field for nodes, and the cluster size for clusters.

## Reading it

- **Histogram** counts items in bins of the X Variable. Numbers are binned, dates are binned by period, and text values each get a bar.
- **Bar or Column Chart** gives one bar per value. Numbers with 50 or fewer distinct values get a bar each too.
- **Line Plot** draws the counts as a line across the bins.
- **Scatterplot** places one point per item, at its X and Y values.
- **Wind Rose** draws one rose for each value of **Stratify By** (up to 24 of the most common), with the X Variable's bins as its petals.

Bars and points take the colors of the node or link color variable. Hover over a bar for its count, or a scatterplot point for its name and values.

Items that can't be placed (undated items, missing values, or text beyond the 200 most common categories) are left out. The graph says how many above the plot.

**Dates By** sets the period for dates: Automatic (the shortest of days, weeks, months or years that gives about 60 bars or fewer), Days, Weeks (starting on Monday), Months or Years.

The Graph doesn't set the Link Threshold. To choose a threshold from the distances, use the small histogram beside **Link Threshold** (in Settings, Filtering), which you click or drag. See [Thresholds-and-Clusters](Thresholds-and-Clusters).

## Settings

- **Type**, **Dataset** (Nodes, Links or Clusters), **X Variable** and, for a scatterplot, **Y Variable**.
- **Dates By**, **Stratify By** (wind rose), **Direction** (Columns or Bars), **Counts** (Separate or Cumulative) and **Scale** (Linear or Log). Each applies only to the types that use it.
- **Color Options**, which opens the color settings.

## Exporting

The download button opens **Export Graph**. Choose PNG, JPEG, WebP or SVG and a filename. For PNG, JPEG and WebP, **Advanced** holds **Scale** and **Quality**. The image uses the background color from the settings.
