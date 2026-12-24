# Your first file

[Home](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[简体中文](https://github.com/Aeteryx/PaperPilot/wiki/Start-zh-CN)

Already looking at this screen? Skip ahead to **Write a field note**. Desktop Edge and Chrome work well for editing files directly on disk.

![The opening screen with Open folder, Open file and New at the top left](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/en-US/start.png)

## Start the editor

1. Download `PaperPilot-3.5.0-dist.zip` from the [3.5.0 release](https://github.com/Aeteryx/PaperPilot/releases/tag/v3.5.0) and extract the whole archive.
2. On Windows with Node.js installed, open `dist` in File Explorer. Type `powershell` in the address bar, press Enter and run `node start.mjs`.
3. Open the address printed in the terminal, usually `http://127.0.0.1:8000/`. Leave the terminal open while you work.

For a Windows shortcut you can double-click, see [Offline setup](https://github.com/Aeteryx/PaperPilot/wiki/Offline-en-US).

## Write a field note

Click **New** and enter `08-08.md`. The extension tells PaperPilot which tools to show. Here we chose CRLF to match our other Windows notes.

![The new file dialog showing the filename, encoding and line endings](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/en-US/new.png)

Type these two lines and look for a heading and a checkbox in the preview.

```md
# August observing log
- [ ] Pack a red flashlight
```

Press `Ctrl+S` and choose a location if prompted. Close the file, then use **Open file** to check that your note is there. Keep your notes outside `dist` so you can replace the editor folder safely when you upgrade.

---

[Offline setup and updates →](https://github.com/Aeteryx/PaperPilot/wiki/Offline-en-US)
