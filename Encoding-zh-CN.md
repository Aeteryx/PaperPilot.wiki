# 乱码、编码转换与换行符

[首页](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[English](https://github.com/Aeteryx/PaperPilot/wiki/Encoding-en-US)

**看到乱码先别保存。** 用 `journal/notes.txt` 练习时，请先复制一份。这是用 GBK 保存的中文观测记录，第一行应是「观测时间 21:30」。

## 先把字读对

这次打开时，右下角显示「EUC-KR 推测」。数字还能认出来，汉字却读错了。点右下角的编码，在**上方**选择 GBK，点「按编码重新打开」。这一步只读原文件。如果你已经改过内容，先另存副本，重新打开会放弃未保存的修改。

![原文件被推测为 EUC-KR，编码菜单上半区已选 GBK](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/zh-CN/encoding.png)

如果一开始就弹出编码选择窗口，可以直接选 GBK 看预览。预览只取开头，确认打开时才检查全文。纯英文和数字往往无法区分多种编码，最好问一下文件的提供者。

## 再决定是否转换

现在能看到「观测地点 湖边」了。还要把文件交回原来的 GBK 系统，就用原编码保存。接收方要求 UTF-8 BOM 时，才在菜单**下方**选择它，点「转换并保存」并确认。这会写入当前文件。

![按 GBK 重新打开后中文正常，下半区是转换并保存](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/zh-CN/correct.png)

## 如果某个字符存不进去

在仍为 GBK 的练习文件末尾加上 🌙，按 `Ctrl+S`。GBK 表示不了这个字符，PaperPilot 会停止写入，并指出字符的位置和码位 `U+1F319`。

![保存失败提示中的字符、行列和另存 UTF-8 副本按钮](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/zh-CN/loss.png)

要保留符号，选「另存 UTF-8 副本」，换个文件名，副本带 BOM。必须交付 GBK 时，返回编辑，把符号改成「月亮」再保存。

## 新建文件时怎么选

| 类别 | 可选编码 |
| --- | --- |
| Unicode | UTF-8, UTF-16LE, UTF-16BE |
| 中文 | GBK, GB18030, Big5 |
| 日文 | Shift_JIS, EUC-JP |
| 韩文 | EUC-KR |
| 欧洲语言 | Windows-1252, Windows-1251, Windows-1250, ISO-8859-1 |

只有 UTF-8、UTF-16LE 和 UTF-16BE 提供 BOM 选项。换行可选 LF、CRLF 或 CR。已有文件会尽量保留各处的换行方式，新增行默认沿用文件中最先出现的那一种。

---

[外部修改与刷新恢复 →](https://github.com/Aeteryx/PaperPilot/wiki/Changes-zh-CN)
