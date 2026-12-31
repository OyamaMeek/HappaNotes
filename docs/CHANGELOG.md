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

## [2026-12-01 23:03] Python 期末复习知识汇总

- **需求/问题描述**
  > 结合 Python 笔记与题库生成详细的复习知识汇总，保留 Markdown 和 4:3 iPad 尺寸 PDF 两种格式。

- **实际实现的功能与改动**
  - 按 15 章整理笔记与三份题库，覆盖 114 个作答点，含答案总表、存疑题说明和考前速查。
  - 生成 4:3 横版 PDF，带目录、书签和页边章节跳转。
  - 运行 60 个代码块，核对 180 处输出。核对题库可取得的答案、答案总表与各章题目一致。

- **涉及文件**
  - `Python/期末复习汇总.md`
  - `Python/期末复习汇总.pdf`

- **Git 提交** `ada6822 docs(python): add final exam review summary`

---

## [2026-12-04 00:22] 整理 C 语言复习笔记

- **需求/问题描述**
  > 整理仓库中的 C 语言笔记。

- **实际实现的功能与改动**
  - 根据 8 张手写扫描件整理补码、数据类型、格式化输入输出、运算符、循环、数组、字符串和常用库函数，保留原图出处。
  - 用 Clang 严格编译 5 个 C17 程序，核对 10 次运行的输出与退出状态。检查 8 张原图和 Notion 导出笔记的相对链接。

- **涉及文件**
  - `C/261204.md`
  - `C/references/261204/` 下的 8 张 JPEG
  - `memory/` 下的项目记录

- **Git 提交** `efbf9bb docs(c): organize December 4 review notes`

---

## [2026-12-04 07:56] 合并 C 语言笔记到 README

- **需求/问题描述**
  > 将 `C/Notion.md` 和 `C/261204.md` 的全部内容合并到 `C/README.md`。

- **实际实现的功能与改动**
  - 合并两份笔记全文，调整标题层级并添加目录。复习笔记通过篇内链接跳转到较早的 Notion 课堂笔记。
  - 对照两份笔记核对正文，确认 111 个代码块一致，检查 36 个原图资源和 6 处篇内链接。

- **涉及文件**
  - `C/README.md`
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`

- **Git 提交** `6cf2eca docs(c): consolidate notes in README`

---

## [2026-12-05 22:05] 整理 12 月 5 日 C 语言课堂笔记

- **需求/问题描述**
  > 把 `C/references/261205/` 的 C 语言课堂照片整理成 Markdown 笔记。

- **实际实现的功能与改动**
  - 按折半查找、选择排序、二维数组、字符串、存储类别、常用头文件和指针参数 7 个主题编写 `C/261205.md`，示例改写为 C17，并注明课件中 `return;`、`gets`、`Math.h` 等写法的问题。
  - 从 9 张 HEIC 照片截取屏幕区域，生成不含拍摄地点等元数据的 JPEG 预览供笔记引用。原始 HEIC 含 GPS 坐标，部分照片拍到任课老师，未加入仓库。
  - 7 个 C 代码块用 `-std=c17 -Wall -Wextra -Wpedantic` 编译无警告，运行结果与笔记中的输出一致。9 个图片链接均指向仓库内文件。

- **涉及文件**
  - `C/261205.md`
  - `C/references/261205/` 下的 9 张 JPEG
  - `memory/` 下的项目记录

- **Git 提交** `7c66bba docs(c): organize December 5 class notes`

---

## [2026-12-05 23:20] 将 12 月 5 日 C 语言课堂笔记整理进 Notion

- **需求/问题描述**
  > 把当天的 C 语言笔记整理进 Notion。

- **实际实现的功能与改动**
  - 将 `C/261205.md` 整理到 Notion 的 `Note` 页面下的 `C` 栏目，按日期保留七个主题及其示例和输出。
  - 从 Notion 回读并核对栏目位置、七段 C17 代码及十一处来源链接，其中九处链接指向课件截图。

- **涉及文件**
  - `docs/CHANGELOG.md`

- **Git 提交** `4a852f5 docs(c): record Notion notes sync`

---

## [2026-12-07 23:06] 更新 HTML 课程笔记（261130、261207）

- **需求/问题描述**
  > 更新 HTML 笔记。

- **实际实现的功能与改动**
  - 根据 `WebDesignCourse` 仓库在 `261123` 之后的新增提交（`character8/section7` 与 `assignments/261207`），更新 `Html/Notion.md` 的导语与课程索引，新增 `261130 · 盒模型与后台布局实践复盘` 与 `261207 · 登录与注册页面综合实践` 两节正文，补充 3 道复习自测题与答案、2 条练习建议及材料来源。
  - 同步上述更新到 Notion 的 [Note](https://app.notion.com/39a867d026d98085bf78daf357a53c5a) → `Html` 栏目。
  - 验证：检查新增 2 段 HTML 标签闭合、3 段 CSS 规则括号平衡、2 段 JavaScript 经 Node 语法解析通过；回读 Notion 确认写入成功且其他栏目完好（`Note` 页面中部受 Notion 接口截断限制，`261207` 后半段、自测题与来源均已直接回读核对，导语与课程索引经精确匹配无警告更新）；`git diff --check` 通过。未执行浏览器交互与视觉检查。

- **涉及文件**
  - `Html/Notion.md` (+290 / -4)
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交** `028853b docs(html): update notes for 261130 and 261207`

---

## [2026-12-08 00:16] 登录与注册页面从零练习笔记

- **需求/问题描述**
  > 整理独立完成登录与注册页面作业所需的知识，先写成 Markdown，再放入 Notion 的 HTML 笔记。

- **实际实现的功能与改动**
  - 用逐步练习讲解页面互跳、表单控件、原生校验、背景与卡片布局，补充自测答案和压缩提交清单。
  - 将笔记加入本地 HTML 课程索引，并同步至 Notion 的 [Note](https://app.notion.com/39a867d026d98085bf78daf357a53c5a) → `Html`，放在登录与注册页面综合实践之后。
  - 核对字段关联、单选分组、CSS 片段结构和课程素材路径。回读 Notion，确认正文、6 个代码块和清单与 Markdown 一致。`git diff --check` 通过。

- **涉及文件**
  - `Html/261208.md`、`Html/Notion.md`
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交** `08cd495 docs(html): add login and registration practice guide`

---

## [2026-12-08 00:35] 整理 2024 级 C 语言真题每日自测

- **需求/问题描述**：
  > 根据复习计划和 A、B 卷合订本，整理可直接练习的每日自测。

- **实际实现的功能与改动**：
  - 编排 7 天共 28 题，优先覆盖函数、数组、指针和字符串。每题提供作答区、折叠答案、简明解析和原卷出处。
  - 核对 33 处原卷编号、11 组选项和 15 个填空答案。按 C17 编译 12 段示例，17 组运行用例通过。

- **涉及文件**：
  - `C/24真题每日自测.md`
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`d0999bf docs(c): add seven-day exam self-test`

---

## [2026-12-08 14:52] 整理 2024 级 C 语言未学章节知识清单

- **需求/问题描述**：
  > C 语言课程才上到函数，结构体等后续章节还没讲。把真题里涉及的内容和重点单独整理成一份详细的知识清单。

- **实际实现的功能与改动**：
  - 从零讲解指针、结构体、文件、宏定义四块，覆盖 A、B 卷中这四块的 22 道判断、单选、阅读题和 A33、A35、B33 三段填空，每条注明真题题号或教材补充重点。
  - 附 12 段可运行示例、自测清单和原卷口径说明。
  - 用 Clang 按 C17 编译运行 12 段示例，输出与文中一致；A32 原题初值省略内层花括号，`-Wall` 给出写法提示，文中已说明。另测宏嵌套展开、嵌套结构体成员访问和 `p->bir->y` 的编译错误。`git diff --check` 通过。

- **涉及文件**：
  - `C/24真题未学章节知识清单.md`
  - `.gitignore`（忽略临时目录 `.scratch/`）
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`57df522 docs(c): add checklist for untaught exam chapters`

---

## [2026-12-08 15:05] 提交 2024 级 C 语言复习计划与 A、B 卷合订本

- **需求/问题描述**：
  > 把复习计划和合订本与知识清单一起提交。

- **实际实现的功能与改动**：
  - 将此前只在本地的复习计划和合订本纳入仓库，知识清单、每日自测中指向它们的链接在仓库中可以打开。

- **涉及文件**：
  - `C/24真题复习计划.md`
  - `C/references/261205/24试卷/2024级C语言A-B卷合订.md`
  - `memory/progress.md`、`docs/CHANGELOG.md`

- **Git 提交**：与本条记录同一次提交

---

## [2026-12-08 15:12] 生成未学章节知识清单 iPad 版 PDF

- **需求/问题描述**：
  > 为知识清单生成一份 4:3 的 iPad 版 PDF。

- **实际实现的功能与改动**：
  - 生成 35 页 768×576 pt 横版 PDF。封面用 A、B 卷 64 格题号条标出四章的 22 道考题，指针、结构体、文件、宏定义各用一种颜色，章首附本章题号条。
  - 带 31 个书签，封面图例与目录可点击跳转，第 2 页起右侧章节标签可点击跳到各章。
  - 代码与引导句、运行输出编为一组避免跨页拆开，超过 22 行的代码允许分页并保留至少 6 行。
  - Chrome 把部分汉字的文本映射写成康熙部首码位，导致 iPad 上搜不到“文件”“为止”等词。生成后改写字体的 ToUnicode 表，抽取文本中的部首字符由 249 个降为 0。
  - 生成脚本放在被忽略的 `.scratch/pdf/`，不入库。

- **涉及文件**：
  - `C/24真题未学章节知识清单-iPad.pdf`
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`027d1db docs(c): add iPad PDF of the untaught chapter checklist`

---

## [2026-12-09 11:26] 整理 Html 期末知识清单

- **需求/问题描述**：
  > 把 HTML 的笔记整理成一份期末知识清单。

- **实际实现的功能与改动**：
  - 依据 `Html/Notion.md` 与 `Html/261208.md`，按 15 章编写勾选式清单，覆盖 261012—261208 全部课程内容，标注必背、易错和补充三类条目。
  - 收录列表编号、合并单元格列数、盒模型宽度和选择器权重四类计算，附考前默写代码、28 条易错对照和 28 道带折叠答案的自测题。
  - 课程资料中没有期末范围说明，清单按全部已讲内容整理。

- **验证**：用 Python `html.parser` 检查 7 段 HTML 的标签配对，检查 5 段 CSS 的括号配对，用 `node --check` 检查 JavaScript 语法，核对目录 15 个锚点。

- **涉及文件**：
  - `Html/期末知识清单.md`
  - `memory/progress.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：与本条记录同一次提交

---

## [2026-12-12 09:22] 同步 Html 期末知识清单到 Notion

- **需求/问题描述**：
  > 把知识清单放到 Notion 的 Html 栏目里，不建子页面，直接放内容。

- **实际实现的功能与改动**：
  - 在 Notion `Note` → `Html` 中新增二级折叠标题「期末知识清单」，放在「登录与注册页面从零练习」与「复习自测与常见问题」之间。
  - 章节标题按 Notion 折叠层级降一级。去掉页内目录和指向本地文件的链接，参考答案改用 Notion 折叠块。

- **验证**：回读 Notion 页面，确认 16 个章节标题、28 个小节标题、140 个勾选项、13 个代码块和参考答案折叠块完整。除新增部分外，页面其余内容与写入前一致。

- **涉及文件**：
  - Notion `Note` → `Html`
  - `memory/progress.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`76f41b6 docs: record Notion sync of the HTML final review checklist`

---

## [2026-12-14 13:03] Python 期末复习重点

- **需求/问题描述**
  > 结合 261214 的课堂录音和 Python 课件整理重点复习内容。

- **实际实现的功能与改动**
  - 按复习顺序整理字符串、流程控制、列表与元组、表达式和基础判断，附录音时间、课件页码、三份复习题题号和 5 道自测。
  - 核对 45 分 40 秒录音的转写时间覆盖和课件文字。运行 6 段 Python 示例及 3 个变式，核对自测、切片和列表操作结果，检查 Markdown 结构及相对链接。

- **涉及文件**
  - `Python/261214.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`d03beb1 docs(python): organize December 14 exam review priorities`

---

## [2026-12-21 10:55] 补充 Python 期末复习课录音

- **需求/问题描述**
  > 将 12 月 21 日新增录音的复习内容合并到上次笔记。

- **实际实现的功能与改动**
  - 更新复习顺序，注明题型和章节分值估计。补充异常处理、面向对象、文件读写、冒泡排序选择填空与考前提醒。
  - 核对 77 个连续转写片段、课件页码与题号。运行 6 段示例、3 个变式和 6 个题库程序，验证 5 种异常处理结构、实例方法、多继承和 6 种文件模式，检查 11 张表格与链接。

- **涉及文件**
  - `Python/261214.md`
  - `memory/plan.md`、`memory/verify.md`、`memory/progress.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`e95b075 docs(python): incorporate December 21 exam review`

---

## [2026-12-21 11:52] 按课堂重点和个人改答整理 Python 复习笔记

- **需求/问题描述**
  > 对照两份手写复习资料和两次录音，优先复习老师提到的考点与个人错题。

- **实际实现的功能与改动**
  - 核对两份 PDF 共 188 页中的 17 页手写标记。卷二判断 21 计入改答，第 20 题单列复查。补充录音时间、蓝本练习页码和两道集合变式。
  - 验证集合去重、成员判断和切片异常，运行 6 段示例、3 个原有变式及 6 个题库程序，检查 Markdown 表格和链接。

- **涉及文件**
  - `Python/261214.md`
  - `memory/plan.md`、`memory/verify.md`、`memory/progress.md`、`memory/gotchas.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`ecaebfe docs(python): prioritize lecture topics and marked mistakes`

---

## [2026-12-21 13:28] Python 期末模拟卷

- **需求/问题描述**
  > 根据老师点名的考点和个人错题出一套模拟卷，答案与解析集中在卷末。

- **实际实现的功能与改动**
  - 编写 60 题、100 分的模拟卷，覆盖集合去重、切片、流程控制与冒泡排序等，PDF 第 1–6 页为试题，第 7–10 页为答案与解析。
  - 运行 7 段程序，核对 8 个空、分值和答案。逐页检查 A4 渲染结果，回读 PDF 对照 60 道题、160 个选项和 60 条解析。

- **涉及文件**
  - `Python/期末模拟卷.md`、`Python/期末模拟卷.pdf`
  - `memory/plan.md`、`memory/verify.md`、`memory/progress.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`4253496 docs(python): add final practice exam with solutions at the end`

---

## [2026-12-21 13:49] 调整 Python 期末模拟卷双面排版

- **需求/问题描述**
  > 每张纸正面放题目，背面放本页的答案与解析。

- **实际实现的功能与改动**
  - PDF 共 6 张 A4 纸、12 页，设置长边翻页。Markdown 在每组题目后折叠解析。
  - 比对原卷 60 道题、160 个选项和 60 条解析，运行 7 段程序。核对页面配对、书签和双面打印设置，逐页检查渲染结果。

- **涉及文件**
  - `Python/期末模拟卷.md`、`Python/期末模拟卷.pdf`
  - `memory/plan.md`、`memory/verify.md`、`memory/progress.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`176875e docs(python): pair exam questions with solutions on reverse pages`

---

## [2026-12-21 13:53] Python 期末模拟卷 iPad 横屏版

- **需求/问题描述**
  > 将试卷排成适合 iPad 阅读的 4:3 横屏版，题目与对应解析交替出现。

- **实际实现的功能与改动**
  - 将 60 题分为 14 组。每段程序与选项并排显示，解析页列出完整程序，页底提供跳转。保留 A4 打印版。
  - 检查 28 页渲染及 1024 × 768 页面尺寸，核对 160 个选项、60 条解析、28 个书签和 56 个链接目标，运行 7 段程序。

- **涉及文件**
  - `Python/期末模拟卷-iPad.pdf`、`Python/期末模拟卷.md`
  - `memory/plan.md`、`memory/verify.md`、`memory/progress.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`0a8b7fb docs(python): add 4:3 iPad practice exam with linked solutions`

---

## [2026-12-21 14:06] 同步 Python 复习汇总并更新蓝本

- **需求/问题描述**
  > 先将复习汇总写入 Notion，再在蓝本补充 12 月 21 日复习课重点与个人错题，保留原笔迹。

- **实际实现的功能与改动**
  - 在 Note 的 Python 栏新增可折叠的期末复习汇总。回读确认 16 章、114 个作答点及 67 个代码块，原栏目内容保留。
  - 本地备份原 PDF，增加封面入口和第 6 页课堂补充，在第 143–149 页加入重点索引、集合错题与复查、冒泡排序、课件第 7–9 章自测和解析。
  - 对比 142 页渲染结果，确认新增区域以外的页面与手写作答保持一致。核对 640 个原链接和 64 个新增链接，实测集合、排序、异常结构和文件读写。

- **涉及文件**
  - Notion 的 Note → Python → 期末复习汇总
  - `Python/references/261221/期末复习汇总261214.pdf`（仅本地，含手写作答）
  - `memory/plan.md`、`memory/verify.md`、`memory/progress.md`、`docs/CHANGELOG.md`

- **Git 提交**：`bb45886 docs(python): record Notion review and annotated PDF update`

---

## [2026-12-21 15:19] 合并两次 Python 复习课重点

- **需求/问题描述**
  > 按考点合并 12 月 14 日与 21 日的复习重点，保留个人改答、复查题与手写作答。

- **实际实现的功能与改动**
  - Notion 合并为一个复习栏，蓝本第 4–6 页统一练习顺序、题号和考试范围，第 143 页索引六个填空程序。原路径下已无蓝本，从已核验的 149 页副本另存合并版。
  - 回读确认 16 章和 114 个作答点保留。检查 11 个改版页、740 个链接、11 个书签，逐页比对其余 138 页和手写内容。运行示例、变式和六个填空程序。

- **涉及文件**
  - `Python/261214.md`、Notion 的 Python 期末复习汇总及本地蓝本合并版
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`

- **Git 提交**：`96badf9 docs(python): merge both review lessons by topic`

---

## [2026-12-22 23:42] 在 Notion 的 Html 栏目开头整理 12 月 22 日笔记

- **需求/问题描述**
  > 将提供的 HTML 与 CSS 学习笔记放在 Html 栏目最前面。

- **实际实现的功能与改动**
  - 在课程说明前新增日期折叠标题，按主题整理 11 个问题和复习速查表，本地引用保留文件路径和行号。
  - 回读核对 33 个代码与计算示例以及 26 张表格，确认其余正文与写入前一致。

- **涉及文件**
  - Notion 的 Note → Html
  - `memory/plan.md`、`memory/verify.md`、`memory/progress.md`、`docs/CHANGELOG.md`

- **Git 提交**：`2cba585 docs(html): record December 22 Notion notes`

---

## [2026-12-24 11:49] 整理仓库历史

- **需求/问题描述**
  > 清理指定的项目资料及其历史版本，保留其余课程与本地改动。

- **实际实现的功能与改动**
  - 重建 main 的相关提交，更新保留记录中的提交编号，整理本地检查点和缓存。
  - 逐次比对保留的课程文件、作者、时间与提交说明。核对 28 个未跟踪文件、未提交记录、其他分支及 stash，Git 完整性与空白检查通过。
  - 已核对远端 main 与本地一致。托管平台仍可通过旧提交编号访问部分历史快照。
  - 清理旧引用日志后，核对 378 个目标对象均已移除，50 个无关失效对象全部保留。再次运行 Git 完整性检查通过。

- **涉及文件**
  - `docs/CHANGELOG.md`
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`

- **Git 提交**：`d160078 chore: record repository history cleanup`

---

## [2026-12-27 22:39] 线性代数期末复习资料

- **需求/问题描述**
  > 根据线性代数录音和课件整理复习资料。

- **实际实现的功能与改动**
  - 对照 12 月 27 日录音和 89 张照片，整理五章内容、考前速查、18 道例题和 3 道证明。标注回听位置、课件页码与照片编号，说明第 53 页原题在实数范围内的结论。
  - 按课堂公布的题型和分值编写 22 道自测题及逐题解析，提供 Markdown 和带目录、速查及题解跳转的 23 页 PDF。
  - 核对 566 段连续转写、照片编号及 87 处时间标注。复算例题和自测，检查题号、分值、650 处公式和 54 个 Markdown 链接。逐页检查 PDF 渲染和中文正文，核对 23 个书签与 146 个内部跳转。

- **涉及文件**
  - `Math/LinearAlgebra/期末复习.md`、`Math/LinearAlgebra/期末复习.pdf`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`

- **Git 提交**：`328d179 docs(math): add linear algebra final review and practice exam`

---

## [2026-12-27 23:08] 补全线性代数例题、重构 UI 样式并生成 4:3 iPad 版 PDF

- **需求/问题描述**：
  > 核对线性代数期末复习中是否包含全部课堂例题并补全遗漏项，重写 PDF 的 UI 样式，同时生成一份 4:3 适合 iPad 阅读的 PDF。

- **实际实现的功能与改动**：
  - [例题核对与补全]：逐张核对全部 89 张课件照片与 566 段录音转写，补全 3 处遗漏课堂项（第 3 章第二道秩不变性填空题、第 4 章线性无关含参小计算题 $\lambda\ne 1$、第 4 章齐次通解板书反例 $2\xi_1+k_2\xi_2+\cdots+k_t\xi_t$），并还原照片 4982 三个三阶初等矩阵、例 9 与例 16 选择题四选项、照片 5022 完整矩阵 $A,B$、第 37 页两道填空原题、第 53 页原题设问、第 32–33 页等价问法与典型错答、赫尔维茨定理名称及例 17 红笔给分细则，修正第 1、5 章两处页码出处；在讲义首段增加 A4 与 iPad 双版本入口。
  - [A4 UI 重构]：重写 Typst 排版模板，改用「数学专著」视觉体系（Cobalt `#1B4596` / Plum `#7A284E` / Verdigris `#18634B` 三区功能色、矩阵括号标题、学术三线表、`Charter + Songti SC` 标题、`Optima + Hiragino Sans GB` 正文、`STIX Two Math` 公式及零延迟动态页眉），输出 23 页 A4 PDF。
  - [4:3 iPad 阅读版]：生成 30 页 768 × 576 pt 横屏 PDF，包含左侧常驻 11 区触控导航栏、双栏不对称封面总览、长章节逻辑分屏，以及自测 1–12、13–16、17–20、21–22 与对应解析页的一对一双向跳转按钮。
  - [测试/验证]：运行 5 套自动化校验脚本全部通过——来源校验（566 段连续录音、102 处时间标注、89 张照片）、SymPy 全量复算（65 处矩阵与方程组）、KaTeX/Pandoc 公式双向校验（707 处公式、0 警告）、双 PDF 程序化版面校验（A4 23 页 23 书签 146 跳转，iPad 30 页 23 书签 394 跳转，中文字形完全一致、0 处康熙部首与越界、10 项真实字体嵌入）；按仓库规则未执行人工截图视觉检查。

- **涉及文件**：
  - `Math/LinearAlgebra/期末复习.md` (+54 / -22)
  - `Math/LinearAlgebra/期末复习.pdf`
  - `Math/LinearAlgebra/期末复习-iPad.pdf`
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`

- **Git 提交**：`c136da5 docs(math): complete linear algebra examples, redesign PDF UI, and add 4:3 iPad edition`

---

## [2026-12-27 23:19] 改用 HTML + CSS + KaTeX 重做线性代数 A4 与 4:3 iPad 版 PDF

- **需求/问题描述**：
  > 弃用存在矢量穿页与视觉杂乱问题的 Typst 专著模板，重新设计并输出清爽现代的线性代数 A4 与 4:3 iPad 阅读版 PDF。

- **实际实现的功能与改动**：
  - [排版管线重构]：改用 `unified + remark-math + KaTeX 0.19.4 + puppeteer-core（Chrome Headless）` 渲染两版 PDF，并通过 PyMuPDF 修正 Chrome 康熙部首 ToUnicode 映射（A4 修正 180 处、iPad 修正 181 处，残留 0 处）和重写 23 项书签。
  - [视觉与版面设计]：统一采用 `Avenir Next + PingFang SC` 与 KaTeX 数学字体，搭配低饱和五色章节体系（`#385898` / `#1b786c` / `#a56219` / `#7c3b6e` / `#2b6f52`）；封面增加 100 分 5 题型比例色条与彩色圆点索引；行间公式使用柔和圆角底卡，选项使用圆形编号网格，自测页配独立作答槽与五栏计分卡片；表格内链接改为细下划线深色文字。
  - [双端版式]：A4 版输出 23 页（每节独立成页，595.0 × 841.9 pt，54 处内部链接）；4:3 iPad 版输出 33 页（768 × 576 pt），配备双栏封面、第 2–33 页右侧 8 个彩色可点击章节标签（256 处标签链接）及自测—解析一对一跳转胶囊（总计 319 处链接）。
  - [测试/验证]：核查 A4 与 iPad 共 10 张关键页渲染预览确认无穿插与跨页孤行；运行双 PDF 程序化校验（页数、尺寸、书签、链接、0 处康熙部首、中文关键词检索命中）及来源、SymPy（65 处矩阵与方程组）、KaTeX/Pandoc（707 处公式）全套脚本全部通过。

- **涉及文件**：
  - `Math/LinearAlgebra/期末复习.pdf`
  - `Math/LinearAlgebra/期末复习-iPad.pdf`
  - `memory/agents.md`、`memory/gotchas.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`

- **Git 提交**：`be2d591 docs(math): rebuild linear algebra A4 and 4:3 iPad PDFs with HTML/CSS and KaTeX`

---

## [2026-12-31 11:44] 积分技巧题 4:3 iPad 版 PDF

- **需求/问题描述**：
  > 把真题复习卷里的积分技巧题整理成一份 4:3、适合 iPad 阅读的 PDF。

- **实际实现的功能与改动**：
  - [内容]：从 `Math/Calculus/261231/` 的 14 份复习卷中选出 45 题，按 8 类技巧编排。题目页在前，每题一页解析，标出原积分、所用技巧和变形结果，注明年份与原卷页码。
  - [版式]：63 页，768 × 576 pt，含 55 个书签、右侧章节标签、题目与解析互跳，用 HTML + CSS + KaTeX 与 Chrome 生成。
  - [测试/验证]：45 题的答案与主要变形经 69 项数值检验通过；查看渲染页面，检查溢出、链接目标和中文检索。

- **涉及文件**：
  - `Math/Calculus/积分技巧题-iPad.pdf`
  - `docs/CHANGELOG.md`

- **Git 提交**：`cf8c7ce docs(math): add 4:3 iPad PDF of 45 integration technique problems`

---
