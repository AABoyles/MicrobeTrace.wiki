The Crosstab view counts the visible nodes, links or clusters for each pair of values of two fields, in a grid. Use it to see how two fields line up, such as group against location.

To open it, choose **View**, then **Crosstab** (under Tables).

## Opening it

The view needs data loaded. It starts on the first two categorical fields of the chosen Dataset. If the dataset has none, the table stays empty until you choose an **X Variable** and a **Y Variable** in the settings (the gear button, Crosstab Settings).

## Reading it

The Y Variable's values make the rows, and the X Variable's values make the columns, under a heading that names the X Variable. Each cell is the number of visible items with that pair of values. Values are sorted in natural order (2 before 10), with empty values last.

Only visible items are counted, so filters and the timeline change the table.

## Settings

- **Dataset**: Nodes, Links or Clusters. This changes which fields you can choose.
- **X Variable** and **Y Variable**.
- The pivot button (arrow icon, titled "Pivot Crosstab") swaps the X and Y Variables.

## Selecting and exporting

The view doesn't select anything. The download button opens **Export Crosstab**. Choose:

- **CSV** (the default)
- **Excel (XLSX)**, with one sheet named for the two variables
- **JSON**, with one object for each row
