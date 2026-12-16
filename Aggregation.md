The Aggregation view counts the visible nodes, links or clusters by the values of one or two fields, in a table. Use it to see how many items fall in each group, or how two fields line up, such as group against location. It replaces the Crosstab view.

To open it, choose **View**, then **Aggregation** (under Tables). To count in more than one way at once, choose **View**, then **Aggregation** again: each copy has its own settings.

## Opening it

The view needs data loaded. It starts on the first two categorical fields of the chosen Dataset, or, if it has only one, counts by that one down the rows. If it has none, the table stays empty until you choose a variable in the settings (the gear button, Aggregation Settings).

Older sessions with a Crosstab, or with the old Aggregation, open this view. An old Aggregation reopens counting the nodes by cluster, a row for each cluster.

## Reading it

The **Column Variable** makes the columns, and the **Row Variable** makes the rows. Each cell is the number of visible items with that pair of values. Only visible items are counted, so filters and the timeline change the table.

If one variable is **None**, the table counts by the other alone:

- With the Row Variable None, there is one row, **All**, with a column for each value.
- With the Column Variable None, there is a row for each value, with its count. Click the **Number of Nodes** (or Links or Clusters) heading to sort it.

If both are None, the table says "Choose a column or a row variable to count by."

Values are sorted in natural order (2 before 10), with empty values last. Click a column heading to sort by it. Empty values show as "(Empty)".

## Settings

- **Dataset**: Nodes, Links or Clusters. This changes which fields you can choose.
- **Column Variable** and **Row Variable**: each lists None and the fields of the dataset.
- **Show**: what each cell shows. **Count**, **Percentage**, **Count (percentage)** (as 12 (3.9%)) or **Percentage (count)** (as 3.9% (12)). Percentages are of everything counted in the table.
- **Totals**: **Total column** adds up each row, and **Total row** adds up each column and the whole. Each is hidden while its variable is None. The total row stays last, whatever the sort.
- The pivot button (arrow icon, titled "Pivot Aggregation") swaps the Column and Row Variables.

## Saving

A saved session keeps each copy's settings: its dataset, its variables, what the cells show, its totals and its column orders.

## Ordering columns

Drag a column's heading to another place, or select a heading and press Alt+Left or Alt+Right to move it. The order is kept for that Column Variable, and exports follow it.

## Colors

When the Column or Row Variable is the one that nodes (or links) are colored by, under Color Nodes By or Color Links By, its columns or rows take those colors. The totals stay plain.

## Selecting and exporting

The view doesn't select anything. The download button opens **Export Aggregation**. Choose:

- **CSV** (the default)
- **Excel (XLSX)**, with one sheet
- **JSON**

The export holds the table as shown: the cells as they are shown, the totals, and the columns in their order.
