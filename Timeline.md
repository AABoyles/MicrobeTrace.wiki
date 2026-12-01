The timeline is a slider along the bottom of the window. It moves a date along a node field, and hides the nodes dated after it. The views that draw the visible nodes and links follow it. Use it to see how the network and the charts looked as of a given date.

The timeline is not a view. You turn it on in the settings.

## Turning it on

Choose **Settings** in the menu bar, then the **Timeline** tab. Under **Timeline By**, choose the node date field the slider runs along. Choose **None** to turn the timeline off, and the bar closes.

## Reading it

The slider has the dates of the field as its scale, and its handle starts at the latest date, so every node shows. Drag the handle to move the date. The date is written above the handle.

- A node dated on or before the handle is shown. A node dated after it is hidden.
- A node with no date is always shown.
- A link is shown only when both of its nodes are shown.

The name of the field is to the right of the **Play** button. Click it to rename it. The new name is kept when you leave the field.

While the timeline is on, the network's **Pin** button is disabled.

## Playing it

**Play** moves the handle from the first date to the last, in about 30 seconds. Press **Pause** to stop it. If the handle is at the end, Play starts again from the beginning. Dragging the handle also pauses it.

## Which views it changes

Any view that counts or draws the visible nodes and links follows the timeline. Examples are the network, the Graph, Aggregation, Crosstab, Sankey Diagram and Gantt.

## Selecting and exporting

The timeline has no export. To keep a dated view, export the view while the handle is where you want it, using that view's own export button.
