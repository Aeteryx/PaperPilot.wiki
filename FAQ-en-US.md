# Troubleshooting

[Home](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[简体中文](https://github.com/Aeteryx/PaperPilot/wiki/FAQ-zh-CN)

## Why does the launcher complain when Node.js is installed?

The Windows launcher looks for a specific filename under `dist/runtime`. To use your system installation, run `node start.mjs` inside `dist`. See [Offline setup](https://github.com/Aeteryx/PaperPilot/wiki/Offline-en-US) for the double-click option.

## I opened a folder. Why is the editor empty?

Click a filename in the tree to open it. If a new file is missing, clear the filter, return to the browser and give it a few seconds. Only [some formats](https://github.com/Aeteryx/PaperPilot/wiki/Code-en-US) have a preview pane.

## Why do I get a download instead of a direct save?

Try desktop Edge or Chrome at the local address shown by the launcher. Choose the file again and grant access. PaperPilot can't read back a browser download automatically. Reopen the downloaded file to check it.

## What does a failed verification mean?

Before writing, PaperPilot decodes the proposed bytes and compares the result with the full text. For direct saves it also checks for outside changes before committing, then reads the file back and compares the bytes. **If the last check fails, the disk file may already have changed.** Keep the tab open, save a separate copy and inspect the original.

## Why can I open a file but not save it?

Files of 5 MiB or more, unusually long lines or very high line counts trigger a prompt on open. Both opening and saving have a 50 MiB limit. Saving counts the actual encoded bytes, including line endings and any BOM. A new encoding can push a file over the limit. Keep the tab open, check the required encoding and consider splitting the text.

## Can I work without an internet connection?

Yes, once the runtime is in place. The bundled server accepts local connections only. The browser controls access to your files. Markdown preview limits automatic loading of remote media. Following an external link can still take you online.

---

[Building from source →](https://github.com/Aeteryx/PaperPilot/wiki/Development-en-US)
