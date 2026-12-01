The Gantt view draws each node as a row, with a bar or a dot for each of its dates. Use it to see when each node's dates fall, and how long the spans between them are.

To open it, choose **View**, then **Gantt** (under Charts). It needs a node list with a column of dates.

## Opening it

The view starts with the first date field of the nodes. If the nodes have no dates, the view says to use **Add Date** in the settings (the gear button, Gantt Settings) to choose the fields to draw.

## Reading it

- Each row is one node, labelled with its ID. Rows are ordered by the node's earliest date.
- Each date has its own color. A single date is drawn as a dot, and a start to end span as a bar.
- Hover over the chart to see the date under the pointer. Hover over a bar or dot for its node and dates.
- The date axis stays at the bottom of the view while the rows scroll.

Only visible nodes are drawn, so filters and the timeline change the chart.

## Settings

Each date in the settings has these controls:

- **Start**: the field the bar or dot starts at. A date with Start set to None isn't drawn.
- **End**: the field the span ends at. None draws a single date as a dot.
- **Color** and **Transparency**.
- **Remove** deletes the date.

**Add Date** adds another date, in the next color of a color-blind safe palette.

## Selecting and exporting

The chart doesn't select nodes. The download button opens **Export Gantt**. Choose PNG, JPEG, WebP or SVG and a filename. The export is the whole chart, including the rows out of view. For PNG, JPEG and WebP, **Advanced** holds **Scale** and **Quality**.
