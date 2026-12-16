The Table view lists your nodes, links or clusters as rows, with one column for each field. Use it to read exact values, sort them, and pick out rows to select in the other views. It is at **View > Tables > Table**.

## Opening it

Open the view once you have loaded data. Choose what to list in the settings (the gear button, Table Settings): **Nodes**, **Links** or **Clusters**. **Links** lists only the links that are visible, so links hidden by the [link threshold](Thresholds-and-Clusters) do not appear.

## Choosing columns

The settings list a checkbox for each field of the rows you are viewing, in two columns. The first five are checked at first. Check the fields you want: the table shows the checked columns, in the order of the checkboxes.

To move a column, drag its heading to another place, or select the heading and press Alt+Left or Alt+Right. The checkboxes follow the column.

With many fields, type in **Find** to list only the columns whose names have that text in them. **Check all** and **Uncheck all** check or uncheck every column listed.

Each dataset keeps its own columns and their order, and a saved session keeps them, with the dataset chosen. A second copy of the Table (**View > Tables > Table** again) has its own.

## Sorting

Click a column heading to sort the rows by that column.

## Colors

Each row takes the color that the network gives its node or link, under Color Nodes By or Color Links By, with black or white text where that reads better. With no variable chosen, the rows are plain.

## Selecting

Click a row to select its node. Click it again to clear the selection. Selected rows move to the top and are outlined in the selected color.

Selection works both ways. Nodes you select in the [Network-View](Network-View), on the [Map](Map) or in another view show as selected here.

To find nodes, use the search box in the top bar, which says **Search nodes by ID** and searches the field chosen in the **Search field** menu beside it. The **Aa** button matches case, and the **ab** button matches whole words. Searching selects the nodes that match.

## Exporting

The download button, **Export Table**, saves the rows as CSV, Excel (XLSX) or JSON. Give the file a name in **Filename**, then choose **Columns**:

- **All columns** (the default): every field of each row, not only the columns you checked.
- **As shown**: the checked columns, in their order, and the rows in the order the table shows them.
