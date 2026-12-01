The Aggregation view counts the visible nodes, links or clusters for each value of one or more fields, with one table per field. Use it when you want counts and percentages, such as how many nodes are in each group.

To open it, choose **View**, then **Aggregation** (under Tables).

## Opening it

The view needs data loaded. It opens with one table, for the node field **cluster**. To add more tables, use the settings (the gear button, Aggregation Settings).

## Reading it

Each table has one row per value. It has three columns:

- the value (an empty value shows as "(Empty)")
- the number of items with that value, headed "Number of Nodes", "Number of Links" or "Number of Clusters"
- the percentage of all the visible items

Rows are sorted by count, most common first. Only visible items are counted, so filters and the timeline change the tables.

## Settings

The **Tables** list holds one menu for each table. Each menu lists the node, link and cluster fields, grouped by their prefix.

- **Add Variable** adds a table, which starts on the node cluster field.
- The x button removes a table.
- Drag the grip handle to reorder the tables.

## Selecting and exporting

The view doesn't select anything. The download button opens **Export Aggregation**. Choose:

- **CSV (zipped)** (the default): one CSV file for each table, in a zip file.
- **Excel (XLSX)**: one sheet for each table.
- **JSON**: all the tables in one file.
