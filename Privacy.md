This page explains what MicrobeTrace keeps on your computer, what it never sends anywhere, and how to delete everything it has stored. The short version: your data stays in your browser.

## Your data stays in your browser

MicrobeTrace runs entirely in your browser. The files you load are read and processed on your computer, by the page's own scripts and workers. They are not uploaded to any server.

## What is stored on your computer

MicrobeTrace keeps a few things in your browser so that it works offline and so that you can come back to your work.

- **Stashed sessions.** When you use **File** > **Stash in Browser…**, a copy of the session is kept in this browser. With **Session Recovery** turned on in the Files view, MicrobeTrace also keeps automatic copies. A stashed session includes its sequences and case attributes.
- **Your license acceptance.** This is kept with the stashes, in the same place.
- **The offline copy of the app.** Your browser keeps the files the app needs to open without a connection.
- **The AI agents switch.** If you turn on WebMCP, the choice is remembered for this tab only. See [AI-Agents](AI-Agents).

Stashes and automatic copies are not encrypted. They stay in the browser after you close the tab. Anyone who can use this browser profile can read them. On a shared computer, do not stash your work, or delete it when you finish.

Saving a session to a file with **File** > **Save…** writes it to a file that you control. MicrobeTrace does not keep a copy of that file.

## Delete everything stored in this browser

To remove everything listed above, open **Help** > **About** and choose **Delete everything stored in this browser…**. MicrobeTrace asks you to confirm first. The deletion removes all stashed and automatic sessions, your license acceptance and the offline copy of the app, then reloads the page. Unsaved work in this tab is lost, and the deletion cannot be undone.

## Third parties

There are none. Nothing is sent to any other service, and there is no analytics or tracking. The map draws countries, states and counties from files that come with MicrobeTrace, so it needs no other server.

If you host your own copy, your web host keeps ordinary access logs for the page, as any web host does. See [Deployment](Deployment).

## AI agents

WebMCP lets AI agents in your browser read and change the whole session, including its data. It is off by default. See [AI-Agents](AI-Agents) before you turn it on.

## Related pages

- [Saving-and-Sessions](Saving-and-Sessions)
- [Installation](Installation)
