# Html

[Notion 原页](https://app.notion.com/p/39a867d026d98085bf78daf357a53c5a?pvs=204)

依据本地 `WebDesignCourse` 课程讲义、课堂练习、菊展作业与登录注册作业整理。各节日期对应课程目录或提交记录；“补充”用于说明现代写法和实践知识。代码块标注“片段”的内容放入相应 HTML 文档或 CSS 文件；完整页面可以单独保存为 `.html`。

## 课程索引

| 日期 | 内容 | 对应材料 |
| --- | --- | --- |
| 261012 | 网页基础、HTML 结构、文字与段落 | `character0/261012`；`character2`、`character3` |
| 261019 | 无序、有序、描述列表与嵌套 | `character0/261019`；菊展列表案例 |
| 261102 | 超链接、相对路径、图片链接与锚点 | `character0/261102`；`character5`；`assignments/261103` |
| 261109 | 表格、合并单元格与表单 | `character0/261109`；`character6`、`character7` |
| 261116 | CSS 引用、选择器、继承、列表和链接样式 | `character0/261116`；`character8/section1/subsection2` |
| 261123 | 盒模型、背景、文档流、浮动、定位与 Flex 布局 | `character0/261123` |
| 261130 | 盒模型重置与后台两栏布局实践复盘 | `character8/section7`（含 261207 续写） |
| 261207 | 登录与注册双页面：背景居中、表单布局、原生校验与事件 | `assignments/261207` |
| 261208 | [登录与注册页面从零练习](261208.md) | 作业截图及 `assignments/261207` |

## 261012 · 网页基础、文字与段落

### 1. 网页由什么组成

- <b>HTML</b>：超文本标记语言，描述内容和结构，例如标题、段落、链接、表格。
- <b>CSS</b>：层叠样式表，控制字体、颜色、间距和布局。
- <b>JavaScript</b>：处理交互和数据，例如检查两次密码是否相同、把表单内容加入表格。
- <b>URL</b>：资源地址；<b>HTTP/HTTPS</b>：浏览器与服务器传输资源时使用的协议。HTTPS 在 HTTP 通信基础上提供加密等保护。
- 网站由相互关联的页面及资源组成。浏览器解析 HTML 形成 DOM，结合 CSS 显示页面；源码缩进方便阅读，不会自动成为页面排版。

### 2. 建议记住的完整页面骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>我的课程笔记</title>
</head>
<body>
  <h1>网页设计与开发</h1>
  <p>这是我的第一个页面。</p>
</body>
</html>
```

- `<!DOCTYPE html>`：让现代浏览器采用标准模式；它是文档声明，不是普通元素。
- `lang="zh-CN"`：声明主要语言，有助于读屏等工具理解内容。
- `charset="UTF-8"`：声明编码；文件本身也应以 UTF-8 保存。
- `viewport`：让移动设备使用合适的布局视口；不必禁止用户缩放。
- `title`：浏览器标签页标题；正文标题使用 `h1` 等元素。
- `head` 保存元数据、样式及资源引用；`body` 放主要可见内容。

### 3. 元素、属性、注释与嵌套

```html
<p class="intro">欢迎学习 <strong>HTML</strong>。</p>
<!-- 这是一条源码注释 -->
<img src="images/flower.jpg" alt="一朵紫色菊花">
```

`class`、`src`、`alt` 都是属性。建议标签名小写、属性值加引号、成对元素显式结束。`img`、`br`、`hr`、`input`、`meta`、`link` 是空元素，不写结束标签。普通元素的开始和结束要按嵌套顺序匹配。

<b>补充</b>：浏览器会修复部分不合法结构，因此“能显示”不能证明 HTML 正确。段落 `p` 内不要放列表或其他段落；链接 `a` 不嵌套另一个链接。

### 4. 文字和段落速查

| 写法 | 用途与注意点 |
| --- | --- |
| `h1`—`h6` | 表示标题层级；根据内容层次选择，字号交给 CSS |
| `p` | 一个段落；多个段落分别使用 `p` |
| `br` | 内容中的换行，适合诗句；页面间距使用 CSS |
| `hr` | 话题分隔；外观可通过 CSS 改变 |
| `strong` / `em` | 表示重要性 / 强调，通常显示为粗体 / 斜体 |
| `b` / `i` | 分别用于吸引注意及区分语态等语义；纯外观可以使用 CSS |
| `ins` / `del` | 表示插入 / 删除内容；`ins` 默认常显示下划线 |
| `sup` / `sub` | 上标 / 下标，例如平方和化学式 |
| `pre` / `code` | 保留空白的文本 / 代码语义，经常组合使用 |
| `blockquote` | 块级引用；段落缩进使用 `text-indent` 或 `margin` |
| `ruby` / `rt` | 注音或旁注；`address` 表示相关内容的联系信息 |
| `kbd` / `samp` | 用户输入 / 程序输出 |

普通文本在默认空白处理下，连续空格和换行通常折叠。`pre` 会保留空白。`wbr` 提供允许断行的位置，不保证立即换行。

| 字符引用 | 显示结果 | 常见用途 |
| --- | --- | --- |
| `&lt;`、`&gt;` | 小于号、大于号 | 在正文或代码展示中写出标签字符 |
| `&amp;` | & | 表示与号 |
| `&copy;` | © | 版权符号 |
| `&nbsp;` | 不换行空格 | 需要避免此处换行时使用；页面布局使用 CSS |

HTML 中展示源码可以写 `&lt;p&gt;段落&lt;/p&gt;`。在 Notion 的代码块中直接写标签即可。

### 5. 课堂旧式写法的现代对应

| 课堂中可能出现的写法 | 新页面建议 |
| --- | --- |
| `font` 的 `face`、`size`、`color` | `font-family`、`font-size`、`color` |
| `center`、`align="center"` | 文字使用 `text-align: center`；盒子居中根据布局处理 |
| `tt` | 代码用 `code`；纯字体外观用 `font-family: monospace` |
| `nobr` | `white-space: nowrap` |
| `hr` 的 `width`、`size`、`color` | CSS 的宽度、边框和颜色 |

<b>补充</b>：`font`、`center`、`tt` 属于过时元素；不要从课件复制到新页面。`font size="3"` 使用旧式等级，不等于 `3px`。缓存和 Cookie 等功能也不应仅凭课件中的旧式 `meta http-equiv` 示例实现，应按实际 HTTP 响应头或平台 API 配置。[MDN：HTML 元素参考](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)

### 6. 练习：诗歌内容片段

```html
<article class="poem">
  <h1>静夜思</h1>
  <p>李白</p>
  <p>床前明月光，<br>疑是地上霜。<br>举头望明月，<br>低头思故乡。</p>
</article>
```

```css
.poem { text-align: center; line-height: 1.8; }
.poem h1 { font-size: 1.5rem; }
```

## 261019 · 三种列表与嵌套

### 1. 根据内容关系选择列表

| 列表 | 结构 | 适用内容 |
| --- | --- | --- |
| 无序列表 | `ul` → `li` | 并列项目，如热门品种、导航项 |
| 有序列表 | `ol` → `li` | 有顺序的步骤、排名 |
| 描述列表 | `dl` → `dt` 和 `dd` | 名称与说明，如品种档案、术语解释 |

描述列表也常被课堂称为“定义列表”。一个术语可以对应多条说明。`ul`、`ol` 中的普通内容项使用 `li`；列表标题放在列表外。

```html
<h2>热门品种</h2>
<ul>
  <li>汴梁紫玉</li>
  <li>墨荷</li>
</ul>

<h2>制作步骤</h2>
<ol>
  <li>编写 HTML</li>
  <li>添加 CSS</li>
  <li>检查页面</li>
</ol>

<dl>
  <dt>HTML</dt>
  <dd>描述页面内容和结构。</dd>
  <dt>CSS</dt>
  <dd>控制页面样式和布局。</dd>
</dl>
```

### 2. 有序列表编号

- `ol type="1"`、`"a"`、`"A"`、`"i"`、`"I"`：分别使用数字、字母或罗马数字。
- `start`：列表起始序号，始终写整数，如 `start="3"`。
- `li value`：指定该项序号，并改变后续编号。
- <b>补充</b>：`reversed` 表示倒序。有序列表的 `type`、`start`、`value` 与无序列表的旧式 `type` 属性要分别记忆；无序列表符号通常使用 CSS 设置。

```html
<ol type="A" start="3">
  <li>结构</li>
  <li value="6">样式</li>
  <li>交互</li>
</ol>
```

结果依次为 <b>C、F、G</b>。

### 3. 嵌套列表放在所属的 li 内

```html
<ol>
  <li>准备材料
    <ul>
      <li>文字</li>
      <li>图片</li>
    </ul>
  </li>
  <li>制作网页</li>
</ol>
```

子列表属于“准备材料”这一项，应在这一项结束之前出现。菊展案例中的“注意事项”也可以用这种结构表达。

### 4. 列表样式

```css
.varieties { list-style-type: circle; }
.steps { list-style-type: lower-roman; }
.menu { list-style: none; margin: 0; padding: 0; }
```

`list-style-position` 可取 `outside` 或 `inside`；`list-style-image` 可以指定图片标记。自己添加 `::before` 装饰时，检查原生项目符号是否需要关闭，避免出现两套标记。

<b>补充</b>：`dir` 已过时。`menu` 在现代 HTML 中仍有列表语义，但普通站点导航通常写成 `nav` 包含 `ul` 和链接。描述列表表达名称—值关系；数据行列关系使用 `table`。

## 261102 · 超链接、图片与路径

### 1. 链接的基本写法

```html
<a href="https://developer.mozilla.org/zh-CN/" target="_blank" rel="noopener">MDN Web 文档</a>
<a href="../index.html">返回首页</a>
```

`href` 指向资源；链接文字说明目的；`title` 可以提供补充提示。`target="_self"` 为默认当前浏览上下文，`_blank` 通常打开新标签页，`_parent` 指向父级上下文，`_top` 指向顶层；命名目标可以对应 `iframe` 的 `name`。新标签页链接可显式写 `rel="noopener"`。

### 2. 相对路径先确定“当前文件所在目录”

| 写法 | 含义 |
| --- | --- |
| `detail.html` 或 `./detail.html` | 当前目录下的文件 |
| `MH/index.html` | 当前目录的 MH 子目录中的文件 |
| `../index.html` | 上一级目录中的文件 |
| `../../index.html` | 上两级目录中的文件 |
| `/images/flower.jpg` | 当前站点根路径中的资源 |
| `https://example.com/images/flower.jpg` | 完整 URL |

<b>结合实际作业</b>：`assignments/261103/index.html` 中的 `MH/index.html` 指向详情页；详情页 `assignments/261103/MH/index.html` 中的 `../index.html` 返回上级页面。两份文件的返回路径各自从所在目录计算。

<b>补充</b>：HTML 相对 URL 通常以文档 URL 为基准；页面设置 `base` 时会改变解析基准。外部 CSS 中 `url(...)` 以 CSS 文件 URL 为基准。`/` 在 HTTP 站点中表示站点根路径，直接用 `file://` 打开时可能指向文件系统根目录。[MDN：链接与相对路径](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links)

### 3. 图片与图片链接

```html
<a href="MH/index.html">
  <img src="images/flower.jpg" alt="查看墨荷品种介绍" width="600" height="400">
</a>
```

`src` 是图片地址，`href` 是点击后的目标，两者各司其职。`alt` 描述图片的信息或链接用途；装饰图片可用空 `alt`。实际图片的宽高比例应与声明一致。

```css
img { max-width: 100%; height: auto; }
```

这段 CSS 让图片在窄容器内缩小并保持比例。部署后若图片失效，检查相对层级、文件名大小写、扩展名和请求状态；在大小写敏感的服务器上，`.JPG` 和 `.jpg` 可能对应不同地址。

### 4. 页面内锚点和跨页锚点

```html
<a href="#profile">品种档案</a>
<a href="MH/index.html#profile">查看详情页档案</a>
<h2 id="profile">品种档案</h2>
```

`id` 在同一文档内唯一，链接中的片段名与它一致。新代码使用 `id` 定义目标。`href=""` 会指向当前文档地址，`href="#"` 通常跳到页首，不能代表“暂时没有功能”的按钮。

### 5. 下载、邮件与其他链接

```html
<a href="files/notes.zip" download>下载课程笔记</a>
<a href="mailto:student@example.com">发送邮件</a>
```

下载是否发生还受资源来源、响应头和浏览器行为影响；`download` 不能保证任意跨站链接强制下载。`mailto:` 请求邮件客户端处理，不会直接发送邮件。课件提到 FTP 链接，现代浏览器通常不直接浏览 FTP，实际使用专门客户端。

### 6. 路径自测

1. 从 `character5/section1/index.html` 到根目录的列表案例：`../../character0/261019/liDemo%20copy.html`。
2. 从 `character8/section1/subsection2/index.html` 到 `character5/section1/261102.JPG`：`../../../character5/section1/261102.JPG`。
3. 从菊展详情页到它的父目录首页：`../index.html`。

文件名中的空格在 URL 中可以编码为 `%20`；新文件命名尽量使用清楚的英文名称及连字符。

## 261109 · 表格与表单

### 1. 表格结构与单元格合并

`table` 是表格，`caption` 是标题，`tr` 是行，`th` 是表头，`td` 是数据格。补充的 `thead`、`tbody`、`tfoot` 用于组织行组，`scope="col"` 或 `"row"` 帮助表达表头与数据的关联。

HTML 片段：

```html
<table class="schedule">
  <caption>学习安排</caption>
  <thead>
    <tr><th scope="col">日期</th><th scope="col">上午</th><th scope="col">下午</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row" rowspan="2">周一</th><td>HTML</td><td>CSS</td></tr>
    <tr><td colspan="2">综合练习</td></tr>
  </tbody>
</table>
```

```css
.schedule { border-collapse: collapse; }
.schedule th, .schedule td {
  border: 1px solid #999;
  padding: 8px 12px;
  text-align: center;
}
```

- `rowspan="2"`：占当前行及下一行的同一列；下一行不再补同位置的格子。
- `colspan="2"`：当前单元格横跨两列。
- 按“占据多少逻辑列”计数。上例第一行 1+1+1=3；第二行已有跨行格占1列，再加跨列格占2列，总计3列。
- 嵌套表格需要放进外层 `td` 或 `th` 内。站点布局一般使用 CSS，表格保留给行列数据。

### 2. 旧表格属性的 CSS 对应

| 课堂属性 | CSS 对应 |
| --- | --- |
| `border`、`bordercolor` | 对表格和单元格设置 `border` |
| `cellpadding` | 单元格的 `padding` |
| `cellspacing` | `border-spacing`；相邻边框合并可用 `border-collapse: collapse` |
| `bgcolor`、`background` | `background-color`、`background-image` |
| `align`、`valign` | 内容用 `text-align`、`vertical-align`；表格盒子居中可用 `margin-inline: auto` |

### 3. 表单的三个关键问题

- <b>提交到哪里</b>：`action` 指定处理地址。`/userinfo` 是本站根路径；完整地址需要协议。字符串 `127.0.0.1/userinfo` 没有协议，会被当成相对 URL。
- <b>怎样提交</b>：GET 通常把数据编码进 URL 查询串；POST 通常放在请求体。POST 本身不提供加密，敏感数据传输仍需 HTTPS。
- <b>提交什么</b>：控件 `name` 是字段名，`value` 或当前输入值是字段值；`id` 用于标识元素和关联标签。

上传文件通常使用 `method="post"` 和 `enctype="multipart/form-data"`，并由真实服务器接收。[MDN：form](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/form)

### 4. 输入控件速查

| 控件 | 重点 |
| --- | --- |
| `input type="text"` | `minlength`、`maxlength` 限制长度；`size` 主要影响显示宽度 |
| `password` | 遮蔽显示，不自动加密或确认密码一致 |
| `email`、`tel` | email 有基本格式检查；tel 不自动限定为某国手机号 |
| `radio` | 同组使用相同 `name`，各项 `value` 区分选项 |
| `checkbox` | 允许多选；同类项目可以使用相同 `name` 提交多个值 |
| `file` | 选择文件；仅选择文件不会自动上传 |
| `hidden` | 不显示，但可被用户修改，不能作为授权依据 |
| `submit`、`image` | 触发表单提交；image 是图像提交按钮 |
| `reset` | 恢复默认值，默认选中的项也恢复；不会保证全部清空 |
| `button` | 普通按钮，需脚本定义动作 |
| `textarea` | 多行文本，默认内容放在开始和结束标签之间 |
| `select` / `option` | 下拉选择，option 的 `value` 是提交值，`selected` 表示默认选中 |

`required` 表示必填；`placeholder` 是提示，不能替代 `label`。`label for` 对应控件的 `id`。`fieldset` 和 `legend` 为一组控件提供共同标题。

<b>补充：提交细节</b>

- 普通输入框缺少 `name` 时，其输入值通常不参与原生表单提交。
- 未勾选的单选和复选框不提交；`disabled` 控件不参与提交；允许 `readonly` 的控件即使只读，通常仍会提交。
- `required="false"` 仍表示存在这个布尔属性；取消必填应移除属性。
- 单选组互斥由同一个 `name` 决定；`id` 应各自唯一。
- 浏览器端校验可被绕过，服务器需要再次校验。密码一致性需要脚本或服务器额外检查。[MDN：input](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input)
- `input` 的 `type` 省略时默认 text；控件也可以通过 `form` 属性关联到不在其祖先链中的表单。

### 5. 完整示例：使用 GET 观察提交字段

保存为 `form-demo.html` 后打开。填写并提交，可观察地址栏查询参数；此例用于学习字段编码，不包含后端保存。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>学习计划表单</title>
</head>
<body>
  <h1>学习计划</h1>
  <form method="get">
    <p>
      <label for="nickname">学习昵称</label>
      <input id="nickname" name="nickname" minlength="2" maxlength="16" required>
    </p>
    <fieldset>
      <legend>学习方式</legend>
      <label><input type="radio" name="mode" value="read" checked>阅读</label>
      <label><input type="radio" name="mode" value="practice">练习</label>
    </fieldset>
    <fieldset>
      <legend>感兴趣的主题</legend>
      <label><input type="checkbox" name="topic" value="html">HTML</label>
      <label><input type="checkbox" name="topic" value="css">CSS</label>
    </fieldset>
    <p>
      <label for="level">当前阶段</label>
      <select id="level" name="level">
        <option value="basic" selected>基础</option>
        <option value="layout">布局</option>
      </select>
    </p>
    <p>
      <label for="goal">学习目标</label>
      <textarea id="goal" name="goal" rows="3" cols="30"></textarea>
    </p>
    <button type="submit">提交</button>
    <button type="reset">恢复默认值</button>
  </form>
</body>
</html>
```

同选 HTML、CSS 后，查询串会包含两个 `topic` 字段；只勾选一个时只出现一个。不要在 GET 练习中填写真实密码等敏感信息。

### 6. 结合仓库综合案例理解 JavaScript

`表格表单综合案例.html` 的脚本调用 `preventDefault()`，读取输入、检查密码，再把一行数据加入页面表格。因此“表格出现数据”仅说明本页 DOM 被更新，不能证明服务器已保存。页面刷新后是否保留数据，需要看是否另有存储实现。

<b>补充</b>：把外部输入拼接到 `innerHTML` 会引入内容被当作 HTML 解析的问题。展示普通文字时，可以用 `textContent`；真实注册功能还需要服务器校验、存储和合适的密码处理。

## 261116 · CSS 基础、选择器与链接样式

### 1. 规则和四种引用方式

```css
p { color: #333; font-size: 16px; }
```

`p` 是选择器，大括号中是声明；冒号分隔属性和值，分号分隔声明。CSS 注释使用 `/* ... */`。

| 方式 | 示例 | 使用范围 |
| --- | --- | --- |
| 行内样式 | `style="color: red"` | 当前元素 |
| 内部样式 | HTML head 中的 `style` 元素 | 当前页面 |
| 外部链接 | `link rel="stylesheet" href="style.css"` | 多个页面共享 |
| 导入 | CSS 中的 `@import url("base.css");` | 引入另一份样式；注意放置规则 |

外部 CSS 文件直接写 CSS，不包含 `style` 标签。新项目通常优先使用 `link` 加载共享样式；HTML 中内部样式直接写 `<style>` 即可。

### 2. 选择器速查

| 选择器 | 含义 |
| --- | --- |
| `*` | 所有元素，权重不因这个符号增加 |
| `p` | 所有 p 元素 |
| `.note` | class 中包含 note 的元素 |
| `#profile` | id 为 profile 的元素 |
| `nav a` | nav 的任意后代链接 |
| `nav > a` | nav 的直接子元素链接 |
| `h2 + p` | 紧接 h2 后的同级 p |
| `input[required]` | 带 required 属性的 input |
| `h1, h2` | 分别选择 h1 和 h2 |

<b>补充</b>：`.card.note` 表示同一个元素同时具备两个类，`.card .note` 表示后代关系。HTML 中的 `class="card note"` 可以包含多个类；同一文档内 `id` 保持唯一。

### 3. 继承与层叠

文字颜色、字体等属性常可以继承，`margin`、`padding`、`border` 通常不继承。元素自身有匹配声明时，不会简单因为父元素选择器权重高就采用父元素的继承值。

<b>补充：课堂范围内的判断步骤</b>

1. 检查声明是否合法、选择器是否匹配。
2. 在来源、重要性及层等层叠条件相同的情况下比较选择器权重。
3. 权重按 <b>ID → 类、属性、伪类 → 元素、伪元素</b> 逐列比较；不是十进制相加进位。
4. 仍相同时，后出现的声明覆盖前面的同一属性。

```html
<p id="intro" class="note">课程笔记</p>
```

```css
p { color: green; }
.note { color: blue; }
#intro { color: purple; }
```

此例颜色为紫色。普通行内声明通常高于普通选择器声明，但可以被相应的 `!important` 声明覆盖；`!important` 改变重要性，不是增加选择器权重。内部样式与外部样式没有固定的高低关系。[MDN：选择器权重](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascade/Specificity)

### 4. 字体、段落与单位

```css
body {
  font-family: system-ui, "PingFang SC", "Microsoft YaHei", sans-serif;
  font-size: 16px;
  color: #333;
  line-height: 1.7;
}
.article p { text-indent: 2em; }
.article h1 { text-align: center; font-size: 2rem; }
```

- `font-family` 从前到后寻找可用字体；末尾使用通用字体类别。
- `font-weight: bold` 或 `700` 表示粗细；合法相对值包括 `bolder`。
- `em` 的参照与属性有关，`text-indent: 2em` 通常表达当前字号的两倍；`font-size` 使用 em 时参照父元素字号。`rem` 参照根元素字号。
- 无单位的 `line-height` 使用倍率，有利于不同字号继承。
- `text-align` 处理容器中的行内内容；盒子本身水平居中还要看宽度和布局。

### 5. 伪类与伪元素

```css
a:link { color: #2457b5; }
a:visited { color: #70449c; }
a:hover { color: #b42318; }
a:active { color: #12643b; }
a:focus-visible { outline: 2px solid currentColor; outline-offset: 3px; }
.menu li::before { content: "✦ "; }
```

- <b>伪类</b>用单冒号表达状态或条件，例如 `:hover`、`:focus-visible`。
- <b>伪元素</b>通常用双冒号表达元素的一部分或生成内容，例如 `::before`、`::after`。
- LVHA 顺序有助于避免同权重链接状态规则互相覆盖；`active` 表示激活期间，不等于“当前页面”。
- `::before`、`::after` 常需 `content` 才能显示；重要信息放在 HTML 正文中。
- 补充键盘焦点样式，保留可辨认的操作状态；浏览器对 `:visited` 可使用的样式有限制。

### 6. 仓库练习中需要记住的检查点

- `style` 的开始标签先闭合再写 CSS；属性需要写在标签内部，不能成为样式文本的一部分。
- `font-weight` 拼写使用 `bold` 或 `bolder` 等合法值。
- `::before`、`::after` 归入伪元素；自定义符号与原生列表标记需要协调。
- `.link`、`#aPage` 等规则只有命中实际元素时才产生效果；修改前先核对 HTML 的 class 和 id。
- `ul` 的菜单标题放在列表外；列表中的各项使用 `li`。

## 261123 · 盒模型、背景与布局

### 1. 盒子的四部分

由内向外依次为 <b>content → padding → border → margin</b>。padding 位于边框内，margin 位于边框外。

```css
.card {
  width: 200px;
  padding: 20px;
  border: 2px solid #999;
  margin: 10px;
}
```

按左右两侧计算：

| 盒模型 | 内容宽 | 边框外沿宽 | 连同左右 margin 的算术合计 |
| --- | --- | --- | --- |
| `content-box` | 200px | 200+40+4=244px | 264px |
| `border-box` | 200−40−4=156px | 200px | 220px |

`box-sizing: border-box` 是现代 CSS 支持的计算方式，与浏览器是否进入怪异模式应区分。margin 不计入 border-box 指定的宽度。[MDN：盒模型](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model)

### 2. 四边缩写和居中

| 值的个数 | 顺序 |
| --- | --- |
| 1 个 | 四边相同 |
| 2 个 | 上下、左右 |
| 3 个 | 上、左右、下 |
| 4 个 | 上、右、下、左 |

```css
*, *::before, *::after { box-sizing: border-box; }
.container {
  width: 90%;
  max-width: 960px;
  margin: 24px auto;
  padding: 16px 24px;
}
```

上例在正常流中为容器设置宽度，并把剩余水平空间分给两侧自动外边距。`padding` 不接受负值；`margin` 可以为负值。补充：普通块布局中，部分相邻垂直 margin 会合并，不能一律直接相加；Flex、Grid 中使用 `gap` 表达项目间距更直观。

### 3. 背景与颜色

```css
.hero {
  color: #fff;
  background-color: #334155;
  background-image: url("images/banner.jpg");
  background-repeat: no-repeat;
  background-position: center;
  background-size: cover;
}
```

颜色可以使用关键字、十六进制、`rgb()` 等。`cover` 保持图片比例并覆盖背景区域，可能裁切；`contain` 保证整张图片放入，可能留白。背景图不提供 `alt`，有信息意义的图片优先使用 HTML 图片元素。

### 4. 文档流、display 和浮动

- 默认块级盒子通常另起一行，行内盒子参与文本行布局；具体行为由 `display` 等属性决定。
- 普通非替换行内元素如 `span`，不能像块盒子一样直接使用 width、height 控制尺寸；图片等替换元素要分别考虑。
- `display: inline-block` 可以参与行内排列并设置宽高；`display: none` 移除布局中的盒子。
- `float: left/right` 让盒子浮动，周围行内内容可绕排。浮动不参与正常块布局，父容器可能无法按预期包住它。
- <b>补充</b>：图文绕排可以使用 float；需要容器包住内部浮动时可考虑 `display: flow-root`，需要后续内容避开浮动时可使用 `clear`。页面多栏可使用 Flex 或 Grid。

### 5. position 速查

| 值 | 行为 |
| --- | --- |
| `static` | 默认正常布局，top 等定位偏移不生效 |
| `relative` | 保留原来占位，再相对原位置偏移 |
| `absolute` | 脱离正常流，按包含块定位 |
| `fixed` | 脱离正常流，通常相对视口定位 |
| `sticky` | 补充：在滚动条件下达到阈值后吸附，仍参与布局 |

```css
.card { position: relative; }
.badge { position: absolute; top: 8px; right: 8px; }
```

本例徽标相对 `.card` 定位。入门场景中 absolute 通常寻找最近的非 static 定位祖先；transform 等属性也可能影响包含块。fixed 在某些祖先属性作用下也会改变参照。sticky 通常要设置如 `top: 0` 的阈值，并检查祖先滚动及可移动空间。[MDN：position](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position)

### 6. Flex 布局与课堂后台案例

- `display: flex` 设置在父容器上，直接子元素成为 flex 项。
- `flex-direction` 决定主轴方向；`justify-content` 沿主轴分配空间，`align-items` 沿交叉轴对齐。
- `gap` 设置项目间距；`flex-wrap: wrap` 允许换行。
- 侧边栏可给定宽度，主内容使用 `flex: 1` 占据剩余空间；必要时设置 `min-width: 0` 允许内容收缩。
- <b>补充</b>：Flex 常用于一维排列，Grid 常用于同时控制行列的二维布局；媒体查询根据可用视口空间调整布局。

下面给出与课堂后台结构对应的完整练习页面，不依赖外部图片或第三方库：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>课程学习中心</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; }
    body { margin: 0; font-family: system-ui, sans-serif; color: #243247; }
    .layout { min-height: 100vh; display: flex; flex-direction: column; }
    .header, .footer { padding: 16px 24px; background: #243247; color: white; }
    .body { display: flex; flex: 1; }
    .sidebar { flex: 0 0 200px; padding: 20px; background: #f1f5f9; }
    .menu { list-style: none; margin: 0; padding: 0; }
    .menu a { display: block; padding: 10px; color: #243247; }
    .menu a:hover, .menu a:focus-visible { background: #dce6f2; }
    .main { flex: 1; min-width: 0; padding: 24px; }
    .card { position: relative; padding: 48px 20px 20px; border: 1px solid #ccd5df; }
    .badge { position: absolute; top: 12px; right: 12px; }
    @media (max-width: 600px) {
      .body { flex-direction: column; }
      .sidebar { flex: auto; }
    }
  </style>
</head>
<body>
  <div class="layout">
    <header class="header">课程学习中心</header>
    <div class="body">
      <nav class="sidebar" aria-label="课程目录">
        <ul class="menu">
          <li><a href="#html">HTML 基础</a></li>
          <li><a href="#css">CSS 布局</a></li>
        </ul>
      </nav>
      <main class="main">
        <h1>学习笔记</h1>
        <section class="card" id="html">
          <span class="badge">基础</span>
          <h2>HTML</h2>
          <p>用元素组织标题、段落、列表和表格。</p>
        </section>
        <section id="css">
          <h2>CSS</h2>
          <p>用盒模型、Flex 和媒体查询组织页面。</p>
        </section>
      </main>
    </div>
    <footer class="footer">网页设计与开发练习</footer>
  </div>
</body>
</html>
```

## 261130 · 盒模型与后台布局实践复盘

本节依据 `character8/section7/index.html` 及 `character8/section7/subsection/`（11 月 30 日创建、12 月 7 日课堂续写）整理，聚焦上手复现盒模型与后台两栏布局时最容易踩坑的结构和样式问题。

### 1. 全局重置与文档结构放置

- 通配符重置 `* { margin: 0; padding: 0; }` 常用于清除浏览器默认边距；在多栏和定宽布局中，建议同时加上 `box-sizing: border-box;`，让宽度包含 `padding` 和 `border`。
- `padding: 20px 0 0 2px;` 为四值缩写，依次对应上、右、下、左。
- <b>检查点</b>：`character8/section7/index.html` 中把 `<p>这是一个段落</p>` 写在了 `<head>` 内，而 `character8/section7/subsection/index.html` 把 `<link rel="stylesheet" href="css.css">` 写在了 `<head>` 之前。`<link>`、`<meta>`、`<style>` 属于文档元数据，应放在 `<head>` 中；可见内容应放在 `<body>` 中。

### 2. HTML 结构与 CSS 选择器对应关系

样式写了却没生效，常见原因是 HTML 缺少对应的类名或嵌套层级与选择器不匹配：

- `subsection/index.html` 中的 `<header>` 未添加 `class="demo-header"`，导致 CSS 里的 `.demo-header` 和 `.demo-header nav` 都不会命中。
- `subsection/index.html` 把菜单直接放在 `.demo-body` 下，没有单独的 `.demo-sidebar` 包裹层，同时把 `.demo-main` 放在了 `.demo-body` 外面；因此 `.demo-sidebar` 相关规则未生效，侧边栏和主内容区也不在同一父容器里。
- 群组选择器 `.demo-sidebar, .demo-main` 会把公共属性一并作用到两者。如果 `.demo-main` 后续只覆盖了 `width` 和 `padding`，仍会保留该组中设置的 `background` 与 `border-right`。

### 3. `inline-block` 百分比两栏为什么会折行

课堂练习中给 `.demo-sidebar` 和 `.demo-main` 设置了 `display: inline-block`，宽度分别为 `26%` 与 `74%`。这种写法在浏览器里通常会发生折行或错位，原因有三点：

1. <b>盒模型超出 100%</b>：默认 `content-box` 下，`26% + 74%` 之外还会叠加左右的 `padding` 和 `border-right`，总宽度大于父容器宽度。
2. <b>行内空白占宽</b>：`inline-block` 按行内方式排版，HTML 标签之间的换行和缩进会渲染成一个空白字符宽度，使 `26% + 74% + 空白` 超过 `100%`。
3. <b>基线对齐错位</b>：`inline-block` 默认 `vertical-align: baseline`，左右两栏文字行数不同时顶部无法对齐，需要显式设置 `vertical-align: top`。

<b>补充</b>：构建顶栏 + 侧边栏 + 主内容区 + 底栏的后台结构，用 `display: flex` 搭配 `box-sizing: border-box` 更稳定，既没有行内空白间隙，也不需要清除浮动。

### 4. 单位、固定高度与不完整声明

| 课堂源码写法 | 实际表现 | 修正方式 |
| --- | --- | --- |
| `.demo-main h4 { margin-bottom: 6rem; }` | 按默认根字号 16px 计算约为 96px，下方出现大段空白 | 改为 `margin-bottom: 6px;` |
| `.demo-main p { height: 32px; line-height: 1.5; }` | 文字在窄容器里折行时会超出 32px 固定高度 | 去掉固定 `height`，使用 `margin-bottom` 控制段距 |
| `.demo-body { max-height: 200px; }` | 内容多于 200px 时会溢出父容器 | 去掉硬编码 `max-height`，或改用 `min-height` |
| 行内样式 `margin-top:` 缺少值 | 该条声明语法无效，被浏览器直接忽略 | 补全合法数值（如 `margin-top: 8px;`）并移入外部样式表 |
| `.demo-header nav { float: right; }` | 浮动脱离正常流，高度与垂直居中不好控制 | 给 `.demo-header` 使用 `display: flex; justify-content: space-between; align-items: center;` |

### 5. 修正后的后台布局骨架（片段）

```html
<header class="demo-header">
  <span>后台管理系统</span>
  <nav aria-label="顶部导航">
    <a href="#home">首页</a>
    <a href="#users">用户</a>
    <a href="#settings">设置</a>
  </nav>
</header>
<div class="demo-body">
  <aside class="demo-sidebar">
    <p>菜单</p>
    <ul>
      <li>首页</li>
      <li>用户</li>
      <li>设置</li>
    </ul>
  </aside>
  <main class="demo-main">
    <h4>欢迎页</h4>
    <p>这里是内容区域，用于放置数据统计与表格。</p>
  </main>
</div>
<footer class="demo-footer">
  <p>&copy; 2026 后台管理系统</p>
</footer>
```

```css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
.demo-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  background: #1e293b;
  color: #ffffff;
}
.demo-body { display: flex; min-height: 240px; }
.demo-sidebar { width: 26%; min-width: 160px; padding: 12px; background: #f8fafc; border-right: 1px solid #e2e8f0; }
.demo-main { flex: 1; min-width: 0; padding: 12px 14px; color: #334155; }
.demo-main h4 { font-size: 0.9rem; margin-bottom: 6px; color: #0f172a; }
.demo-main p { font-size: 0.75rem; line-height: 1.5; margin-bottom: 8px; }
```

## 261207 · 登录与注册页面综合实践

本节依据 `assignments/261207` 的用户登录页（`index.html`、`css/login.css`）与新用户注册页（`register.html`、`css/register.css`）整理，涵盖多文件资源路径、全屏背景居中、两种表单布局方案、原生表单约束校验以及基础 DOM 事件交互。

### 1. 多文件目录结构与 CSS 中的相对路径

作业目录将 HTML、样式表和图片拆分管理：

- 页面文件：`assignments/261207/index.html`、`register.html`，通过 `<a href="register.html">` 与 `<a href="index.html">` 实现双页面互跳。
- 样式文件：`assignments/261207/css/login.css`、`css/register.css`。
- 图片资源：`assignments/261207/reference/bg.jpg`、`ma.jpg`、`zhuce.jpeg`。

<b>关键区别</b>：HTML 标签里的路径（如 `register.html` 中的 `<img src="reference/ma.jpg">`）以当前 HTML 文件所在目录为基准；CSS 文件里的 `url(...)`（如 `css/login.css` 中的 `url("../reference/bg.jpg")`）以 <b>CSS 文件自身所在目录</b>为基准，因此需要先通过 `../` 回到上一级目录，再进入 `reference/`。

### 2. 整页居中、全屏背景图与毛玻璃卡片

```css
body {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 20px;
  background: #b7d7f0 url("../reference/bg.jpg") no-repeat center center fixed;
  background-size: cover;
}
.login-box {
  width: 440px;
  max-width: 100%;
  background-color: rgba(255, 255, 255, 0.22);
  backdrop-filter: blur(4px);
  box-shadow: 0 8px 24px rgba(34, 66, 98, 0.12);
}
```

- `min-height: 100vh` 搭配 `display: flex; justify-content: center; align-items: center;` 可以让卡片在视口内水平垂直居中；相比写死 `height: 100vh`，窗口变矮时内容仍可滚动而不被裁切。
- `background` 同时指定兜底底色 `#b7d7f0` 和图片，图片加载前或失败时文字仍有对比度；`background-size: cover` 保持图片比例铺满容器。
- 卡片使用 `width: 440px; max-width: 100%;` 兼顾桌面参考宽度与窄屏不溢出。
- <b>补充</b>：使用 `backdrop-filter: blur()` 制作半透明毛玻璃背景时，应检查文字与背景图在亮暗区域的对比度，必要时提高白色半透明层不透明度。

### 3. 两种表单布局与窄屏收拢

| 页面 | 布局方式 | 关键 CSS 与特点 |
| --- | --- | --- |
| 登录页 `index.html` | Flex 表单行 | `.form-row` 设为 `display: flex; align-items: center;`，`label` 设固定宽度和 `flex-shrink: 0` 防止文字被挤压，`input` 设 `flex: 1` 填满剩余宽度；选项行 `.form-options` 用 `justify-content: space-between` 左右排布 |
| 注册页 `register.html` | 三栏卡片 + 表格对齐表单 | `.register-card` 用 Flex 分为左侧标题 `aside.rg-left`、中间表单 `section.rg-center`（`flex: 1`）和右侧登录引导 `aside.rg-right`；表内使用 `border-collapse: separate; border-spacing: 0 12px;` 控制表单行距 |

- 窄屏响应：注册页通过 `@media (max-width: 760px)` 把 `.register-card` 切为 `flex-direction: column; align-items: center;`，同时放宽左右栏宽度并缩小输入框宽度。
- <b>补充</b>：除表格对齐外，多字段表单也可以直接用 CSS Grid（如 `grid-template-columns: 86px 1fr`）实现标签右对齐、输入框自适应的效果，HTML 语义更简洁。

### 4. 表单控件、原生校验属性与焦点无障碍

- <b>按钮类型区分</b>：表单内普通交互按钮（如“忘记密码?”）必须写 `type="button"`，因为 `<button>` 在表单内默认 `type="submit"`，省略类型会导致点击时误触发表单提交。
- <b>原生约束与提示</b>：
  - `required` 限制必填，`maxlength="6"` 限制输入长度。
  - `type="email"` 校验邮箱格式，`type="date"` 调用日期选择器。
  - `type="tel"` 搭配 `pattern="1[3-9]\d{9}"` 与 `title="请输入有效的11位中国大陆手机号"`，在提交前进行正则匹配并在失败时提示格式要求。
  - `autocomplete`（`username`、`current-password`、`new-password`、`email`、`name`、`tel`）协助浏览器与密码管理器准确填充字段。
- <b>单选、复选与状态反馈</b>：
  - 性别单选框共用 `name="gender"`，设置 `value="male"` / `value="female"` 和默认 `checked`，可用 `accent-color` 调整控件强调色。
  - 提示区使用 `<p id="loginMessage" class="form-message" aria-live="polite"></p>`，配合 `min-height: 20px` 预留空间，避免出现提示语时表单高度突然跳动。
- <b>焦点样式</b>：作业样式中对输入框设置了 `outline: none`，同时在 `:focus` 下补充了高对比度 `border-color` 和 `box-shadow` 焦点环。去掉默认 `outline` 时务必保留清晰可见的替代焦点态，确保键盘用户能够辨认当前焦点位置。

### 5. 客户端提交拦截与基础 JavaScript 校验

```js
const loginForm = document.getElementById("loginForm");
const loginMessage = document.getElementById("loginMessage");

loginForm.addEventListener("submit", function (event) {
  event.preventDefault();
  const username = document.getElementById("username").value.trim();
  const password = document.getElementById("password").value.trim();
  if (!username || !password) {
    loginMessage.textContent = "请输入完整的用户名和密码。";
    loginMessage.className = "form-message error";
    return;
  }
  loginMessage.textContent = "欢迎回来，" + username + "！登录成功。";
  loginMessage.className = "form-message success";
});
```

- `event.preventDefault()` 阻止表单默认提交跳转，使静态页面可以在当前页展示校验结果。
- `.value.trim()` 用于去掉用户输入的首尾空格，避免纯空格绕过非空判断。
- 写入反馈信息时使用 `textContent` 保存纯文本，不把用户输入拼接到 `innerHTML`，可避免脚本注入（XSS）风险。
- <b>补充（安全边界）</b>：静态作业中将验证码固定比对 `'5374'`、在前端直接提示登录或注册成功，仅用于练习 DOM 事件与交互状态。实际系统中，验证码生成与校验、账号认证及密码哈希都必须在服务端完成，前端校验仅用于提升输入体验。

### 6. 可独立运行的最小登录与校验练习页

下面给出不依赖外部图片文件的单文件练习页，保存为 `.html` 后即可在浏览器中直接体验居中卡片、Flex 表单行、焦点态和提交拦截：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>登录表单练习</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
      font-family: system-ui, -apple-system, sans-serif;
      background: linear-gradient(135deg, #c9e4f6, #e8f1fa);
      color: #243447;
    }
    .login-box {
      width: 420px;
      max-width: 100%;
      padding: 28px 36px;
      border: 1px solid rgba(78, 102, 126, 0.35);
      border-radius: 6px;
      background: rgba(255, 255, 255, 0.72);
      backdrop-filter: blur(4px);
      box-shadow: 0 8px 24px rgba(34, 66, 98, 0.12);
    }
    .login-title { text-align: center; font-size: 20px; margin-bottom: 20px; }
    .form-row { display: flex; align-items: center; margin-bottom: 16px; }
    .form-row label { width: 64px; flex-shrink: 0; text-align: right; margin-right: 10px; }
    .form-row input {
      flex: 1;
      height: 36px;
      padding: 0 10px;
      border: 1px solid #8fa4b8;
      border-radius: 4px;
    }
    .form-row input:focus {
      outline: 2px solid #2b6cb0;
      outline-offset: 1px;
    }
    .form-actions { display: flex; justify-content: center; gap: 12px; margin-top: 8px; }
    .form-actions button { padding: 8px 20px; cursor: pointer; }
    .form-message { min-height: 20px; margin-top: 12px; text-align: center; font-size: 13px; }
    .form-message.error { color: #c62828; }
    .form-message.success { color: #1b6e35; }
    .form-message.info { color: #1f568d; }
  </style>
</head>
<body>
  <main class="login-box">
    <h1 class="login-title">用户登录</h1>
    <form id="loginForm" action="#" method="post">
      <div class="form-row">
        <label for="username">姓名：</label>
        <input type="text" id="username" name="username" autocomplete="username" required>
      </div>
      <div class="form-row">
        <label for="password">密码：</label>
        <input type="password" id="password" name="password" autocomplete="current-password" required>
      </div>
      <div class="form-actions">
        <button type="submit">登录</button>
        <button type="button" id="forgotBtn">忘记密码</button>
      </div>
      <p id="loginMessage" class="form-message" aria-live="polite"></p>
    </form>
  </main>
  <script>
    const loginForm = document.getElementById("loginForm");
    const forgotBtn = document.getElementById("forgotBtn");
    const loginMessage = document.getElementById("loginMessage");

    loginForm.addEventListener("submit", function (event) {
      event.preventDefault();
      const username = document.getElementById("username").value.trim();
      const password = document.getElementById("password").value.trim();
      if (!username || !password) {
        loginMessage.textContent = "请输入完整的用户名和密码。";
        loginMessage.className = "form-message error";
        return;
      }
      loginMessage.textContent = "欢迎回来，" + username + "！";
      loginMessage.className = "form-message success";
    });

    forgotBtn.addEventListener("click", function () {
      loginMessage.textContent = "请通过注册邮箱重置密码。";
      loginMessage.className = "form-message info";
    });
  </script>
</body>
</html>
```

## 复习自测与常见问题

### 1. 先独立回答，再展开核对

1. `title` 与 `h1` 分别显示在哪里？
2. 如何让列表从 C 开始，下一项跳到 F？
3. 从 `MH/index.html` 返回父目录首页，href 怎样写？
4. 一张四列表格里，第一列跨两行，第二行剩余内容合并为一格，colspan 应是多少？
5. 输入框有 id，为什么服务器仍收不到这个字段？
6. 同组选项的 radio 使用不同 name，会发生什么？
7. `required="false"` 是否取消必填？reset 是否清空所有字段？
8. `.card p` 与 `.card > p` 有什么区别？
9. 200px 内容宽、左右 padding 各20px、border 各2px，content-box 的边框外沿宽是多少？
10. absolute 徽标如何相对卡片定位？
11. 两个 `inline-block` 元素分别设 `width: 26%` 和 `74%`，为什么仍可能发生折行？
12. `css/login.css` 中引用 `assignments/261207/reference/bg.jpg`，`url()` 路径为什么写成 `../reference/bg.jpg`？
13. 表单里的“忘记密码”按钮为什么应写 `type="button"`？前端 JavaScript 校验能替代服务端校验吗？

### 参考答案

1. title 是浏览器标签页标题，h1 是正文一级标题。
2. `ol type="A" start="3"`，下一项设置 `li value="6"`。
3. `../index.html`。
4. 3；跨行格已经占据1列。
5. 检查是否缺少 name、是否 disabled、是否关联正确表单，以及提交是否被脚本拦截。
6. 不能组成预期的互斥组，可能同时选中。
7. 不能；布尔属性存在即生效。reset 恢复默认值。
8. 前者选择任意层级的后代 p，后者仅选择直接子元素 p。
9. 244px；加上左右各10px margin 的算术合计为264px。
10. 卡片设 `position: relative`，徽标设 `position: absolute` 并指定偏移。
11. 默认 `content-box` 下 `padding` 和 `border` 会使总宽超过 100%，且 HTML 标签之间的换行空白也会占宽；多栏布局建议使用 `box-sizing: border-box` 搭配 Flex。
12. CSS 中的相对路径以 CSS 文件所在目录（`css/`）为基准，需要先用 `../` 返回上一级再进入 `reference/`。
13. 表单内 `<button>` 默认 `type="submit"`，不写 `type="button"` 会误触发提交；前端校验容易被绕过，只能提升输入体验，真实业务必须在服务端再次校验。

### 2. 调试顺序

- 链接或图片失败：先看实际 URL，再检查目录层级、大小写、文件是否存在和请求状态。
- HTML 层级异常：检查结束标签、列表子项、表格的行列及浏览器修复后的 DOM。
- CSS 没生效：检查文件加载、选择器是否匹配、语法是否合法，再看层叠与计算样式。
- 表单没数据：核对 name、选中状态、disabled、action、method，以及脚本是否阻止默认提交。
- 布局溢出：检查盒模型、固定宽度、padding、长文本和 Flex 子项的最小宽度。

### 3. 练习建议

- [ ] 不参考资料写出完整 HTML 骨架。
- [ ] 用三种列表重写菊展的品种、步骤和档案。
- [ ] 给菊展首页和详情页添加往返链接与页内锚点。
- [ ] 画出合并单元格的逻辑列数，再写 HTML。
- [ ] 提交学习计划表单，观察重复 name 和未勾选项。
- [ ] 计算两种盒模型宽度，再用浏览器计算样式核对。
- [ ] 练习用 Tab 移动焦点，缩窄窗口检查布局。
- [ ] 修复 `character8/section7/subsection` 的 `<link>` 位置、类名匹配与两栏 Flex 布局。
- [ ] 对比登录页 Flex 表单行与注册页三栏响应式卡片，检查空格输入、手机号格式与键盘焦点态。

## 材料来源与补充阅读

- 主要材料：本地 `/Users/oyamahappa/Documents/GitHub/labs/WebDesignCourse`。读取 `261012` 至 `261123` 六次课共 7 份讲义/综合课件，文字、列表、链接、表格、表单、CSS 练习与菊展作业，以及 `261130`、`261207` 新增的 `character8/section7` 课堂布局实践与 `assignments/261207` 登录注册双页面作业。
- 日期编号沿用课程目录或提交记录；目录中包含的空白页面（如 `assignments/261207/login/` 下的空文件）不作为教学示例。
- 笔记保留课程知识范围，代码采用清楚的现代写法；课堂源文件保持原样。
- [MDN：HTML 元素参考](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- [MDN：链接与路径](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links)
- [MDN：表单提交](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/form)
- [MDN：客户端表单校验](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation)
- [MDN：选择器权重](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascade/Specificity)
- [MDN：盒模型](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model)
- [MDN：backdrop-filter](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter)

验证范围：核对课程源码与官方资料，检查示例 HTML/CSS/JavaScript 语法、标识符、锚点和相对路径；未执行浏览器交互或视觉检查，也未验证后端提交。
