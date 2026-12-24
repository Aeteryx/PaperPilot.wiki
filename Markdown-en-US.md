# Markdown and heading links

[Home](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[简体中文](https://github.com/Aeteryx/PaperPilot/wiki/Markdown-zh-CN)

Open `guide/summer.md`. If you see only the source, use the split-view icon at the top. The second toolbar has H1 through H4 for headings. Select a phrase and click **B** to see it turn bold in the preview.

![The summer guide with a table of stars and a packing list beside the Markdown source](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/en-US/markdown.png)

## Link to a section

Put the link near the top of a long note and the heading near the end.

```md
[Packing list](Packing list)

## Packing list

- [x] Check the forecast and moon phase
- [ ] Pack binoculars and a red flashlight
```

Click **Packing list** in the **preview**. The text in parentheses matches the heading without the `##`. If the heading is already in view, the page may barely move. Update the link when you rename the section. Web links open in a new tab or window.

## Enlarge just the source

Move the pointer to the bottom right of the editor and click the plus sign once. In the screenshot the source is at 110% and the preview is still at 100%. For a wide table, try zooming out on the preview side alone.

## Wrap a line or start a paragraph

Turn on **Word wrap** to fit long lines to the editor without inserting line breaks. A single Enter within a paragraph usually keeps the text in one paragraph in the preview. For a forced line break, type two spaces before Enter. Leave a blank line to start a new paragraph.

Leave a blank line after a table, too. Otherwise the next line of prose may appear in the first column.

## Why is part of a date range crossed out?

Try typing `1~5 and 6~10`. The two tildes can mark the text between them as deleted. Hover over the wavy underline and choose **Escape tildes**, or type `1\~5 and 6\~10`. A pencil on the file icon in the tree and tab means your changes are still unsaved.

![A syntax tip offers to escape the tildes in two date ranges](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/en-US/hints.png)

## Link to another note or show a photo

Open the whole `StarNotes` folder. In `guide/summer.md`, type `[July log](../journal/07-12.md)` and follow the link in the preview. To jump to a heading, append `#Heading` to the file name, replacing Heading with the actual heading in the other note.

Place your own `sky.jpg` beside `summer.md` and type `![Summer sky](./sky.jpg)`. Keep local images inside the folder you granted access to.

## Scroll both panes together

In split view, click the chain icon to link the panes. Scroll either side and the other follows. Click again to keep a passage in view while editing elsewhere. PaperPilot remembers this choice for each file format.

---

[Configuration files and code →](https://github.com/Aeteryx/PaperPilot/wiki/Code-en-US)
