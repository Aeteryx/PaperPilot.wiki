# Building from source

[Home](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[简体中文](https://github.com/Aeteryx/PaperPilot/wiki/Development-zh-CN)

For the version shown here, use the [v3.4.0 source](https://github.com/Aeteryx/PaperPilot/tree/v3.4.0). You'll need Node.js 20.x from 20.19 onward or Node.js 22.12 or later, plus a compatible version of pnpm.

## Run locally

From the folder containing `package.json`, run the following commands. The first installation usually needs a connection. Open the URL printed by the dev server.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

| Area | Where to look |
| --- | --- |
| Entry point, editing and shortcuts | `src/app.js` and `src/editor/` |
| Workspace, file access and encodings | `src/filesystem/` |
| Preview, interface and styles | `src/preview/`, `src/ui/` and `styles/` |
| Translations and tests | `locales/` and `tests/` |

## Check and build

**The build clears `dist`.** Back up any runtime or other files you added there. Stop the dev server and run each command in turn, resolving any failures before continuing.

```sh
pnpm test
pnpm run licenses:check
pnpm build
```

When dependencies change, regenerate notices with `pnpm run licenses:update`, review the diff and check again. Finally, run `node start.mjs` from the new `dist` folder and try previewing and saving a sample file.

---

[Licensing and third-party software →](https://github.com/Aeteryx/PaperPilot/wiki/License-en-US)
