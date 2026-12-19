# 第一次打开 PaperPilot

[首页](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[English](https://github.com/Aeteryx/PaperPilot/wiki/Start-en-US)

如果已经看到下面的画面，可以直接打开一份笔记。建议用桌面版 Edge 或 Chrome，方便从浏览器直接读写本地文件。

![启动后，左上角依次是打开文件夹、打开文件和新建](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/zh-CN/start.png)

## 从压缩包启动

1. 在 [3.4.0 下载页](https://github.com/Aeteryx/PaperPilot/releases/tag/v3.4.0) 选择 `PaperPilot-3.4.0-dist.zip`，完整解压。
2. 电脑已安装 Node.js 时，在 `dist` 文件夹的地址栏输入 `powershell` 并回车，运行 `node start.mjs`。
3. 打开终端显示的地址，默认是 `http://127.0.0.1:8000/`。编辑期间保留终端窗口。

想双击启动，或目标电脑没有 Node.js？先看[离线准备](https://github.com/Aeteryx/PaperPilot/wiki/Offline-zh-CN)。

## 写一份观测记录

点「新建」，输入 `08-08.md`。扩展名决定工具栏里有哪些按钮。下面选了 CRLF，方便跟已有的 Windows 笔记保持一致。

![新建窗口中的文件名、编码和换行符](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/zh-CN/new.png)

在编辑区输入下面两行，看看右侧标题和清单的样式。

```md
# 八月观测记录
- [ ] 带上红光手电
```

按 `Ctrl+S` 保存，按浏览器提示选择位置。关掉这个文件，再点「打开文件」读回来，确认清单还在。把笔记放在 `dist` 之外，升级时就不用担心它被一起替换。

---

[带到离线电脑上使用 →](https://github.com/Aeteryx/PaperPilot/wiki/Offline-zh-CN)
