# 带到离线电脑上使用

[首页](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[English](https://github.com/Aeteryx/PaperPilot/wiki/Offline-en-US)

## 在联网电脑上准备

从[下载页](https://github.com/Aeteryx/PaperPilot/releases/tag/v3.5.0)一起取回 `PaperPilot-3.5.0-dist.zip` 和同名的 `.zip.sha256` 文件。复制到目标电脑后，在压缩包所在目录打开 PowerShell，运行以下命令。

```powershell
(Get-FileHash .\PaperPilot-3.5.0-dist.zip -Algorithm SHA256).Hash
```

与校验文件逐字核对，字母大小写可以忽略。3.5.0 的压缩包应得到下面的值。如果不同，先重新复制或下载。

```text
d70d3e5ee4a520a70df916851e1c7d88a09fc7418675a361a850316a0a05c218
```

## 选一种启动方式

**目标电脑已有 Node.js**　解压后进入 `dist`，运行 `node start.mjs`。如果 8000 已占用，运行 `node start.mjs 8080`，按终端显示的地址访问。用 `Ctrl+C` 停止服务。

**Windows 双击启动**　压缩包中没有 `runtime`。在「设置 → 系统 → 系统信息」查看系统类型，提前从 [Node.js 官网](https://nodejs.org/en/download)准备匹配的 Windows 可执行文件和许可文件。新建 `dist/runtime`，把 `node.exe` 按下表改名放入。只需对应架构的一份。

| 系统架构 | 文件位置 |
| --- | --- |
| x64 | `dist/runtime/node-win-x64.exe` |
| x86 | `dist/runtime/node-win-x86.exe` |
| ARM64 | `dist/runtime/node-win-arm64.exe` |

双击 `dist/Start-PaperPilot.bat`。脚本只在上述位置寻找 Node.js，会选择可用端口并打开默认浏览器。保存工作后关闭启动窗口即可停止服务。

## 更新时保留什么

保存文件，停止服务。把新版本解压到另一个目录，复制旧的 `runtime`，启动并试开一份笔记后再处理旧目录。离线电脑无需复制 `src` 或 `node_modules`。

---

[文件夹与标签页 →](https://github.com/Aeteryx/PaperPilot/wiki/Workspace-zh-CN)
