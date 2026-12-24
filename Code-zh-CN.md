# 查看配置与整理代码

[首页](https://github.com/Aeteryx/PaperPilot/wiki/Home)　/　[English](https://github.com/Aeteryx/PaperPilot/wiki/Code-en-US)

双栏视图的链环按钮可以开关同步滚动。Markdown、JSON、XML、YAML 和 SVG 各自记住设置。

## 在 JSON 里找一颗星

打开 `data/targets.json`，在预览树中依次展开 `targets` 和 `0`，找到织女星 Vega。把左侧第一个 `magnitude` 从 `0.03` 改成 `0.04`，观察右侧数值，再按 `Ctrl+Z` 撤销。

![深色主题下展开 targets 数组，第一项是 Vega](https://raw.githubusercontent.com/wiki/Aeteryx/PaperPilot/images/zh-CN/json.png)

配置文件很长时，可以先折叠 `location` 和 `equipment`。如果树没有正常显示，先点工具栏的验证按钮，检查刚改过的逗号和引号。格式化会改动原文的排版，只想读结构时用右侧的树就够了。

| 文件 | 可以做什么 |
| --- | --- |
| JSON、`.webmanifest` | 验证、格式化、压缩，逐层展开对象和数组 |
| YAML、YML | 验证、格式化，分文档查看结构树。可用 `data/sites.yaml` 试一下 |
| XML、XSD、XSL、XSLT | 验证，展开元素、属性和文本 |
| SVG | 检查 XML，查看图形。预览禁用脚本和外部资源 |

## 为什么打开脚本后右栏不见了？

预览适用于上表中的格式和 Markdown。打开 `scripts/chart.js` 后，编辑区会用满宽度。试着点格式化，再对比数组中逗号后的空格。

- JavaScript 支持 `.js`、`.mjs`、`.cjs`。CSS 包括 `.module.css` 和 `.min.css`。两者都可以高亮和格式化。
- Python 支持 `.py`、`.pyw`、`.pyi`，批处理支持 `.bat` 和 `.cmd`。工具栏提供代码片段，运行脚本需要相应的外部环境。

---

[乱码、编码转换与换行符 →](https://github.com/Aeteryx/PaperPilot/wiki/Encoding-zh-CN)
