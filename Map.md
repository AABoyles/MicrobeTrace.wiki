The Map view places your nodes on a map, by where their locations say they are, and can shade countries, states or counties by how many nodes each holds. Use it when your data has places. It is at **View > Maps > Map**.

## Opening it

The map needs location columns in your node data. Open the gear button, **Map Settings**, and on the **Data** tab choose the columns that hold them:

- **Latitude** and **Longitude**, for the most precise location.
- **Zipcode**, **County**, **State** and **Country**, for places named in the data.

A node uses the most precise location it has. A node with no usable location is not drawn. If your columns are named `lat`, `lon`, `country` and so on, MicrobeTrace picks them for you.

## Reading it

Each node is a point at its location, and links are lines between them. Nodes at exactly the same place are spread slightly apart by **Jitter** (on the **Nodes** tab); **Reroll** picks new offsets.

To shade regions, go to the **Layers** tab, open **Shading**, and choose **Countries**, **States** or **Counties** under **Shade**. Each region is colored by its count of nodes, from the **Fewest nodes** color to the **Most nodes** color. The shading counts by the field you chose on the **Data** tab for that kind of region, so counting by county needs a county column.

## Projection and layers

Choose a projection on the **Layers** tab, under **Projection**:

- **Flat**: the world, flat.
- **United States**: the United States, with Alaska and Hawaii inset.
- **Globe**: a globe you can turn. The play button turns it on its own.

Under **Outlines**, show or hide **Borders**, **States**, **Counties** and **Gridlines**. To draw your own shapes, load GeoJSON files under **User-Provided**.

## Moving around

Drag to pan the flat map, or turn the globe. Scroll, or use the zoom buttons, to zoom. The bullseye button, **Fit to the Nodes**, frames the nodes. The arrow keys pan, and + and - zoom when the map has focus.

## Privacy

Many online maps download map tiles as you pan and zoom. The map server can log which tiles you request, and at close zoom a tile can cover a very small area. If someone with access to that server knew what you were studying, they could infer things about the places you looked at. MicrobeTrace does not do this. The countries, states, counties and ZIP code locations come with the app, so the map draws them from files on your own copy and contacts no map server. It works offline. See [Privacy](Privacy) for the rest of what the app stores and sends.

## Selecting and exporting

Click a node to select it alone. Ctrl+click adds it to the selection or removes it. Selected nodes show in the selected color, as they do in the other views.

The download button, **Export Map**, saves PNG, JPEG or WebP images at the size of the view, or the map's data as GeoJSON.
