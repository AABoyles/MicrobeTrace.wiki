A session is your work in MicrobeTrace: the data you loaded and the settings you chose. Save a session to carry on later, on the same computer or another. Stashes and automatic recovery keep copies in your browser, which is quicker but less safe; see [Privacy](Privacy).

## Save a session

Choose **File** > **Save…**, or press Ctrl+S (⌘+S on a Mac). The Save dialog has these settings:

- **File Name**: filled in for you, from the date. Change it if you like.
- **Format**: **MicrobeTrace session** keeps everything, so you can carry on later. **HIV-TRACE** saves the network in the format HIV-TRACE reads.
- **Compress the file**: checked by default. It saves a smaller `.zip` that holds the session. You can open the `.zip` directly, without unzipping it.

Press **Save**. The file is downloaded to your computer. Nothing is sent anywhere.

## Open a session

Choose **File** > **Open…** and pick a `.microbetrace` file, a `.zip` made by **Save…**, or an HIV-TRACE output file. A session file dropped on the Files view opens the same way.

If you have data loaded, MicrobeTrace asks **Replace the current session?** Press **Replace** to open the file, **Stash Current First** to keep the current session in your browser first, or **Cancel**. Unsaved changes are lost when you replace.

**Open…** is not the same as **Add Data**. **Add Data** reads raw files (such as CSVs and FASTA files) into the Files view. See [Loading Files](Loading-Files).

## Stash in Browser

Choose **File** > **Stash in Browser…**, enter a **Stash name**, and press **Stash**. The stash is kept in this browser, on this computer.

To bring one back, choose **File** > **Recall from Browser…**. Stashes are listed newest first. Select one and press **Recall**, or double-click it. **Delete** removes a stash, and an **Undo** message appears for a while.

## Automatic stashing

In the Files view, set **Session Recovery** to **On**. MicrobeTrace then keeps a copy of the session in this browser every minute. If the session ends unexpectedly, the next time you start MicrobeTrace it asks whether to **Restore** the copy, **Discard** it, or **Decide Later**. A restored copy is kept as a stash named "Recovered session". Session Recovery is **Off** by default.

## Export from a view

Each view has a download button that exports what it shows: an image (PNG, JPEG or SVG), a Newick file for the [Phylogenetic Tree](Phylogenetic-Tree), or the rows of the [Table](Table). The Files view's **Resave** button saves a loaded file's contents as it was.

## Privacy

Stashes, and automatic copies if Session Recovery is on, include the sequences and are kept unencrypted in this browser's storage. They stay there after the tab closes, and anyone who can use this browser profile can read them. On a shared computer, do not stash, or delete them. To delete everything MicrobeTrace keeps in this browser, choose **Help** > **About**, then **Delete everything stored in this browser…**.
