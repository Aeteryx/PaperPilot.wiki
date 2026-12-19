# External changes and recovery

[Home](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[简体中文](https://github.com/Aeteryx/PaperPilot/wiki/Changes-zh-CN)

## Two editors changed the July log

You've typed “22:10 Spotted a meteor” in PaperPilot. Before you save, another editor writes a wind report to the same file. When you return to the browser, you'll see a choice like this.

![The July log has changed on disk while the editor has unsaved text](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/en-US/conflict.png)

To keep both entries, choose **Save a copy…** and use a name like `07-12-copy.md`. Open the original and the copy, compare the times and merge the entries you want into the original before saving.

- **Keep editing** leaves your text in the editor. PaperPilot checks the disk again before saving.
- **Discard and reload** reads the version on disk. Once you confirm, the unsaved meteor sighting is gone.

While in the foreground, PaperPilot normally checks every two seconds. It also checks when you return to the browser or switch file tabs. A background tab shows ⚠ until you select it and see the dialog. Files created elsewhere appear in the tree as it updates.

## What survives a refresh?

On refresh in the same browser tab, PaperPilot tries to restore the folder, expanded directories, file tabs, active file and encoding choices. The browser may ask for permission again. A different port, cleared site data or another browser may mean picking the folder again.

**Refreshing won't recover unsaved text.** Save before reloading, closing the page or stopping the server.

---

[Language, theme and shortcuts →](https://github.com/Aeteryx/PaperPilot/wiki/Keys-en-US)
