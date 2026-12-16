The Conflicts view shows the nodes where the loaded files give different values, and lets you choose which value to use. Use it after you load more than one file that describes the same nodes.

To open it, choose **View**, then **Conflicts** (under Tables). Only one Conflicts view can be open at a time.

## Opening it

The view needs at least two files that disagree about a node. If no two files do, it says "No two files disagree about a node." The **Conflicts** entry in the View menu is dimmed in that case, and its hover text says "No disagreements about any nodes exist in the data."

## Which value is used

Where files disagree, the file nearest the top of the **Files** view wins. To change that, drag a file in the Files view by its grip handle, or focus a file and press Alt+Up or Alt+Down. Then launch again. See [Loading-Files](Loading-Files).

## Reading it

Choose a field in the **Field** menu. The menu lists each field that has conflicts, with the number of nodes, and the field with the most conflicts comes first.

The table has one row for each node. It has one column for each file that has the field, in the order of the files. The value in use is marked with a check mark. A node that you have chosen a value for has a "picked" badge.

The **Use** menu sets the file whose values the field uses. Its first choice, "The top file's", is the default. Choose another file's name to use its values for every node in the field.

## Choosing values

- To use one file's value for one node, click that value in the table.
- To go back to the field's choice for every node, press **Clear picks**.

The **seq** (sequence) field works differently. Sequences are compared when files are read. To use another file's sequences, drag that file to the top in the Files view and launch again.

The Conflicts view has no export button.
