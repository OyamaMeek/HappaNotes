## [2026-12-01 20:12] 导出 Notion 编程笔记

- **需求/问题描述**
  > 将 Notion 的 C、C++、Python 和 Html 笔记保存为本地 Markdown。

- **实际实现的功能与改动**
  - 从 `Note` 导出 C、C++、Python 和 Html 四个章节。
  - 保留四个章节的 73 张原始图片。为 31 张 HEIC 原图生成 JPEG 预览，Markdown 使用相对路径引用图片。
  - 核对 4 份 Markdown、232 个代码块和全部本地图片引用，检查图片文件格式和 Markdown 行尾空白。

- **涉及文件**
  - `C/Notion.md`、`C++/Notion.md`、`Python/Notion.md`、`Html/Notion.md`
  - `C/references/notion/`、`C++/references/notion/`、`Python/references/notion/`

- **Git 提交** `ec53968 docs: import Notion programming notes`

---
