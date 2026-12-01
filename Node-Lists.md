A node list is a table with one row for each node. Its other columns, such as dates, places, groups or sequences, describe the nodes. The Network, Table, Map and other views use those columns to color, size, filter and group the nodes. Use a node list alongside a network file, such as a [link list](Link-Lists) or a [distance matrix](Distance-Matrices).

## Accepted files

A node list can be a CSV, TSV, TXT or Excel file (`.csv`, `.tsv`, `.txt`, `.xlsx` or `.xls`). The separator is detected from the contents. For an Excel file, only the first sheet is read.

MicrobeTrace guesses a file is a node list when it has an `ID` column (or `_id`), and no `Source` and `Target` columns together. Check the file's button in the [Files view](Loading-Files), and choose **Node** if it is not already selected.

## Choose the ID column

On the file's row, choose the **ID** column. Its values name the nodes. MicrobeTrace picks a column named `ID`, `Id` or `id` if there is one.

The IDs must match the IDs in your other files. Matching is exact, after the spaces around each ID are removed. The IDs in a [FASTA file](FASTA-Files), the Source and Target columns of a [link list](Link-Lists), the row names of a [distance matrix](Distance-Matrices), and the leaf names of a [Newick tree](Newick-Files) all name nodes the same way. IDs are kept as text, so `007` stays `007`.

## Sequence column

The **Sequence** selector is optional, and its default is **None**. If you choose a column, its text is that node's sequence. A node list with a sequence column is also a source of sequences, as a FASTA file is.

## Repeated and blank IDs

- A repeated ID is merged into the first node with that ID. The first row's values are kept, and later rows only fill in cells that are empty.
- A row with a blank ID is skipped.

The log reports both.

## When files disagree

Node values can come from more than one file. Where two files give a node different values, the file nearer the top of the Files view wins. The log says how many values differ. Open the [Conflicts](Conflicts) view to see them.

## IDs that match no node

If a link list names a node that appears in no node list or FASTA file, the log reports how many nodes it is. Such nodes are still in the network, but they have no attributes.
