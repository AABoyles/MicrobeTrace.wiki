The Sankey Diagram shows how nodes or links flow from one variable to the next, with one column for each variable. Use it to see how items split across two or more fields, such as cluster, then group, then location. It was called Flow Diagram in earlier versions.

To open it, choose **View**, then **Sankey Diagram** (under Charts).

## Opening it

The diagram needs data loaded. It starts with the first two categorical fields, or with the cluster field if there are none. The gear button (Sankey Diagram Settings) opens the settings.

## Reading it

Each column is one variable in the **Variables** list, read from left to right. Each box in a column is one value of that variable, and its height is the number of items with that value. A band joins a value to the values of the next column. Its width is the number of items that go from the one value to the other.

Hover over a box or band to see its count. Labels sit beside the boxes where there is room. Only the visible items are counted, so filters and the timeline change the diagram.

## Settings

- **Dataset**: Nodes or Links. This changes which fields you can choose, and which color table the boxes use.
- **Variables**: the columns, in order.
  - **Add Variable** adds a column, which starts on the cluster field. Choose another field in its menu.
  - The x button removes a column.
  - Drag the grip handle to reorder the columns.

## Selecting and exporting

The diagram doesn't select nodes. The download button opens **Export Sankey Diagram**. Choose PNG, JPEG, WebP or SVG and a filename. For PNG, JPEG and WebP, **Advanced** holds **Scale** and **Quality**. The image uses the background color from the settings.
