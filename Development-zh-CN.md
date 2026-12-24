# 从源码运行与构建

[首页](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[English](https://github.com/Aeteryx/PaperPilot/wiki/Development-en-US)

只想用编辑器，可以跳过这一页。要复现截图里的版本，请使用 [v3.5.0 源码](https://github.com/Aeteryx/PaperPilot/tree/v3.5.0)。准备 Node.js 20.19 以上的 20.x 版本，或 22.12 及以上版本，以及兼容的 pnpm。

## 本地开发

在含有 `package.json` 的目录运行下面的命令。首次安装通常需要联网。启动后打开终端给出的地址。

```sh
pnpm install --frozen-lockfile
pnpm dev
```

| 想了解的功能 | 从哪里看 |
| --- | --- |
| 应用入口、编辑器、快捷键 | `src/app.js`、`src/editor/` |
| 工作区、文件读写和编码 | `src/filesystem/` |
| 预览、界面和样式 | `src/preview/`、`src/ui/`、`styles/` |
| 多语言文案与测试 | `locales/`、`tests/` |

## 检查与构建

**构建会清空 `dist`。** 先将自行添加的 `runtime` 和其他文件备份到目录外。停止开发服务后逐条执行，遇到报错先处理。

```sh
pnpm test
pnpm run licenses:check
pnpm build
```

依赖变更时，用 `pnpm run licenses:update` 更新声明，检查差异后重新核对。最后进入生成的 `dist`，用 `node start.mjs` 试开一份示例，确认预览和保存都能用。

---

[使用许可与第三方组件 →](https://github.com/Aeteryx/PaperPilot/wiki/License-zh-CN)
