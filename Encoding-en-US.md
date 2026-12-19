# Text encoding and line endings

[Home](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[简体中文](https://github.com/Aeteryx/PaperPilot/wiki/Encoding-zh-CN)

**If the text looks wrong, pause before saving.** Make a working copy of `journal/notes.txt`. It's a Chinese observing log saved in GBK. The first line should read “观测时间 21:30” (observing time).

## Read the original bytes again

In this example the status bar says **EUC-KR Estimated**. The time is legible, but the Chinese text looks like Korean. Click the encoding at the bottom right. In the **upper** list choose GBK, then click **Reopen with encoding**. This reads the original file without writing to it. Save any edits separately first, since reopening discards unsaved changes.

![The first guess was EUC-KR. GBK is selected in the upper list.](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/en-US/encoding.png)

If an encoding dialog appears as soon as you open the file, try GBK there. The sample covers only the beginning. PaperPilot checks the entire file when you open it. For plain ASCII, several encodings may look identical. Check with the sender if you're unsure.

## Decide what to write

The second line now reads “观测地点 湖边” (location, lakeside). Keep GBK if the file is going back to the same system. If the recipient asks for UTF-8 with a BOM, select **UTF-8 BOM** in the **lower** list, click **Convert and save** and confirm. This writes to the current file.

![The Chinese text now reads correctly. The lower control would convert the file to UTF-8 with a BOM.](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/en-US/correct.png)

## When a character won't fit

While the practice file is still in GBK, add 🌙 at the end and press `Ctrl+S`. GBK can't represent that character. PaperPilot stops before writing and identifies the position and code point, `U+1F319`.

![The error dialog identifies the character and offers to save a UTF-8 copy](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/en-US/loss.png)

To keep the symbol, choose **Save UTF-8 copy** and give it a different name. The copy includes a BOM. If the file must stay in GBK, go back and replace the symbol with a word such as “moon” before saving.

## Options for new files

| Group | Encodings |
| --- | --- |
| Unicode | UTF-8, UTF-16LE, UTF-16BE |
| Chinese | GBK, GB18030, Big5 |
| Japanese | Shift_JIS, EUC-JP |
| Korean | EUC-KR |
| European | Windows-1252, Windows-1251, Windows-1250, ISO-8859-1 |

Only UTF-8, UTF-16LE and UTF-16BE offer a byte order mark (BOM). Choose LF, CRLF or CR for new files. For mixed line endings, PaperPilot tries to preserve each existing break. New lines default to the first kind found in the file.

---

[External changes and recovery →](https://github.com/Aeteryx/PaperPilot/wiki/Changes-en-US)
