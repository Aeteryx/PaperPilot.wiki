# Offline setup and updates

[Home](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[简体中文](https://github.com/Aeteryx/PaperPilot/wiki/Offline-zh-CN)

## Before going offline

Get `PaperPilot-3.4.0-dist.zip` and its `.zip.sha256` file from the [release page](https://github.com/Aeteryx/PaperPilot/releases/tag/v3.4.0). After copying both files, run this in PowerShell on the destination computer, in the folder containing the ZIP.

```powershell
(Get-FileHash .\PaperPilot-3.4.0-dist.zip -Algorithm SHA256).Hash
```

Compare the result with the checksum file. Letter case doesn't matter. For 3.4.0, expect the value below. If it differs, copy or download the archive again before using it.

```text
8dc33d17851cc0b2412c3bc3189f3b9e28e67697a8a140bd943cbed1792c3d4f
```

## Choose how to start

**Node.js already installed** — Extract the ZIP and run `node start.mjs` from `dist`. If port 8000 is busy, try `node start.mjs 8080`. Open the address printed in the terminal. Press `Ctrl+C` there to stop the server.

**Double-click on Windows** — The ZIP omits `runtime`. Check **Settings → System → About → System type**. While online, get a compatible Windows binary from [Node.js](https://nodejs.org/en/download) and keep its license files. Create `dist/runtime` and rename `node.exe` to match your system. You only need one row from this table.

| Architecture | File location |
| --- | --- |
| x64 | `dist/runtime/node-win-x64.exe` |
| x86 | `dist/runtime/node-win-x86.exe` |
| ARM64 | `dist/runtime/node-win-arm64.exe` |

Double-click `dist/Start-PaperPilot.bat`. It looks for Node.js only in that folder, picks an available port and opens your default browser. Save your work before closing the launcher window to stop the server.

## When you upgrade

Save your files and stop the server. Extract the new version to a separate folder, copy over `runtime` and open a note to check the new setup before retiring the old folder. You can leave `src` and `node_modules` on the development machine.

---

[Folders and tabs →](https://github.com/Aeteryx/PaperPilot/wiki/Workspace-en-US)
