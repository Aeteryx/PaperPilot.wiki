# 常见问题

[首页](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[English](https://github.com/Aeteryx/PaperPilot/wiki/FAQ-en-US)

## 已经安装了 Node.js，双击还是报错？

启动脚本只认 `dist/runtime` 下指定名称的程序。使用系统安装的 Node.js 时，进入 `dist` 运行 `node start.mjs`。双击方式见[离线部署](https://github.com/Aeteryx/PaperPilot/wiki/Offline-zh-CN)。

## 为什么打开文件夹后右边还是空的？

左边列出文件后，还要点一个文件名才会打开正文。找不到刚建的文件时，先清空搜索框，再切回浏览器等几秒。只有部分格式有[双栏预览](https://github.com/Aeteryx/PaperPilot/wiki/Code-zh-CN)。

## 只能下载副本，不能直接保存？

用桌面版 Edge 或 Chrome 打开启动窗口给出的本机地址，重新选择文件并授权。通过下载保存时，编辑器无法读回下载的文件，建议自己重新打开检查。

## 保存之前和之后分别检查什么？

写入前会把目标编码生成的字节重新解码，与全文比较。直接保存到磁盘时，提交前还会检查原文件是否变动，写后读回并逐字节核对。**如果写后核对失败，磁盘内容可能已经变化。** 保留编辑页，先另存副本，再检查原文件。

## 文件打开时没超限，为什么保存不了？

达到 5 MiB、行数很多或单行很长时，打开前会询问。打开和保存的上限都是 50 MiB。保存按实际字节计算，包含换行和 BOM，转换编码后可能变大。先保留当前页面，确认需要的编码，再考虑分成几个文件。

## 断网能用吗？

准备好运行环境后可以断网编辑。随附的服务只接受本机连接，文件由浏览器按授权访问。Markdown 预览限制远程媒体自动加载，主动点击外部链接仍可能访问网络。

---

[从源码运行与构建 →](https://github.com/Aeteryx/PaperPilot/wiki/Development-zh-CN)
