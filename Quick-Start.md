This walkthrough takes about five minutes. It uses the built-in demo data, so you need no files of your own. You will open the network, change the Link Threshold, color the nodes, look at the Table and Map, and save your session.

## 1. Open MicrobeTrace

Go to <https://aaboyles.github.io/MicrobeTrace/>. You do not need to install anything (see [Installation](Installation)).

## 2. Load the demo data

The app opens on the Files view. If it is not showing, choose **File** > **Add Data**. Under "No data to hand?", click **Try the demo data**.

The demo is a saved session of 88 nodes, with sequences and links already computed. It loads straight away, so you do not need to press **Launch**.

## 3. Look at the network

The Network view opens with the nodes and links. Each line is a link within the Link Threshold, and each cluster is a group of nodes connected by links. The network summary, along the bottom of the page, shows how many links, clusters and singletons there are. See [Network-View](Network-View) for moving around the view.

## 4. Change the Link Threshold

Choose **Settings** from the menu bar, then the **Filtering** tab. Lower the **Link Threshold** to 0.01 (or click the histogram above it). Watch links disappear, and clusters break apart where a link was needed to join them. Put it back to 0.015 when you are done. What the threshold means is explained in [Thresholds-and-Clusters](Thresholds-and-Clusters).

## 5. Color the nodes

In **Settings**, choose the **Styling** tab. Set **Color Nodes By** to a column, such as `gender`. The nodes take a color for each value, and the color key appears on the network.

## 6. Open the Table and the Map

Choose **View** > **Tables** > **Table** to see the nodes as rows, and **View** > **Maps** > **Map** to see them on a map. The Map needs latitude and longitude, or country, state, county or zipcode columns. If the data lacks them, the view says what it needs. Its settings (the gear) let you choose the columns. See [Map](Map) and [Table](Table).

## 7. Save your session

Choose **File** > **Save…**. Enter a file name, keep the format as **MicrobeTrace session**, and click **Save**. Open the file later with **File** > **Open…**. See [Saving-and-Sessions](Saving-and-Sessions).

## Next steps

- [Loading-Files](Loading-Files) explains the kinds of file MicrobeTrace reads.
- [Distance-Metrics](Distance-Metrics) explains the distances the links are based on.
- [Troubleshooting](Troubleshooting) covers common problems.
