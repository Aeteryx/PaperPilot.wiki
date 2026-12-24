# Configuration files and code

[Home](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[简体中文](https://github.com/Aeteryx/PaperPilot/wiki/Code-zh-CN)

Use the chain icon in split view to toggle synchronized scrolling. Markdown, JSON, XML, YAML and SVG each remember their own setting.

## Find a star in a JSON file

Open `data/targets.json`. In the preview, expand `targets` and then `0` to find Vega. Change the first `magnitude` in the editor from `0.03` to `0.04`. Watch the value change on the right, then press `Ctrl+Z` to undo.

![Dark theme with the targets array expanded to show Vega as its first item](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/en-US/json.png)

Collapse `location` and `equipment` to keep your place in a long file. If the tree disappears after an edit, run validation and check the last comma or quote you touched. Formatting changes the source layout. To inspect a file without editing it, use the tree.

| File | Tools and preview |
| --- | --- |
| JSON and `.webmanifest` | Validate, format or minify. Expand objects and arrays. |
| YAML and YML | Validate, format and browse each document separately. Try `data/sites.yaml`. |
| XML, XSD, XSL and XSLT | Validate and inspect elements, attributes and text. |
| SVG | Check the XML and view the graphic. Scripts and external resources are disabled in the preview. |

## Where did the preview go when I opened a script?

Split view is available for Markdown and the formats above. Open `scripts/chart.js` and the editor takes the full width. Try formatting it and compare the spacing after the commas in the array.

- JavaScript includes `.js`, `.mjs` and `.cjs`. CSS includes `.module.css` and `.min.css`. Both have syntax highlighting and formatting.
- Python (`.py`, `.pyw`, `.pyi`) and batch files (`.bat`, `.cmd`) have syntax highlighting and snippets. Run scripts in their own environments.

---

[Text encoding and line endings →](https://github.com/Aeteryx/PaperPilot/wiki/Encoding-en-US)
