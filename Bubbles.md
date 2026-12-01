Sometimes you need to show how nodes are distributed across groups without showing who is linked to whom. The Bubbles view draws every visible node as a bubble, with no links, and arranges them by the values of the fields you choose. It is at **View > Charts > Bubbles**. We built it for populations affected by stigmatized conditions, who may not want to see pictures of likely transmission.

## Opening it

Load your data, then open the view. It needs no links. Each visible node is one bubble.

## Reading it

Bubbles spread out and settle into place. If you set **X** or **Y**, bubbles with the same value of that field are grouped into one column or row, and the value is printed on the axis. With **X** and **Y** set to **None**, the bubbles are pulled toward the middle.

Bubble colors come from the **Color Options** button on the **Nodes** tab. It opens the **Styling** settings, where **Color Nodes By** chooses the field that colors the bubbles.

You cannot drag individual bubbles. The layout moves them for you, as the groups and the **Charge** setting change.

## Settings

Click the gear button, **Bubbles Settings**, to open the panel on the left. It has two tabs.

- **Nodes**: **Size** sets the bubble radius, and **Color Options** opens the color settings.
- **Layout**:
  - **X** and **Y** choose the field that groups bubbles across the view or down it.
  - **Charge** sets how hard bubbles push each other apart. Higher spreads them out.

## Selecting and exporting

Click a bubble to select it. Selected bubbles show in the selected color, and the other views show the same nodes as selected.

The download button, **Export Bubbles**, saves the chart as PNG, JPEG, WebP or SVG. Under **Advanced**, set the **Scale** and the **Quality**.

To see the links between the same nodes, use the [Network-View](Network-View).
