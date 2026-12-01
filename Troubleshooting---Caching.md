MicrobeTrace keeps a copy of itself in your browser so it opens without a connection. This page covers what to do when that copy seems stale, broken, or stuck on an old version.

## How updates normally arrive

When you open MicrobeTrace while online, it checks for a new version in the background. If there is one, it downloads it but does not switch to it while you are working. Instead you see a message: "A new version is available. Click here to reload (unsaved work will be lost)." Save your session first (File > Save), then click **Reload**.

To see which version you are running, open Help > About. Compare it with the latest entry in the [changelog](https://github.com/aaboyles/MicrobeTrace/blob/master/CHANGELOG.md).

## If you never see the update message

1. Make sure you are online, then close **every** MicrobeTrace tab and window, including an installed MicrobeTrace app.
2. Open MicrobeTrace again and wait a few seconds for the message.

The old version keeps running as long as any tab is still using it, so a single reload in one tab is often not enough.

## If the page is blank, unstyled or broken

If you see "MicrobeTrace requires CSS to run", click **Refreshing the Page**. If that doesn't help, reload while bypassing the cache: Ctrl+Shift+R (Cmd+Shift+R on a Mac).

## Starting completely fresh

Help > About > "Delete everything stored in this browser…" removes the offline copy of the app, its service worker, and everything else MicrobeTrace keeps in this browser, then reloads. The next visit downloads a fresh copy.

**This also deletes your stashed sessions.** Save any stash you need to a file first (Recall from Browser, then File > Save). See [Saving and Sessions](Saving-and-Sessions).

Clearing the site's data in your browser's settings has the same effect.

## Still stuck?

See [Troubleshooting](Troubleshooting).
