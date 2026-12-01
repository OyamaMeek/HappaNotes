# Html

[Notion 原页](https://app.notion.com/p/39a867d026d98085bf78daf357a53c5a?pvs=204)

依据本地 `WebDesignCourse` 课程讲义、课堂练习与菊展作业整理。六次课对应目录日期；“补充”用于说明现代写法和实践知识。代码块标注“片段”的内容放入相应 HTML 文档或 CSS 文件；完整页面可以单独保存为 `.html`。

## 课程索引

| 日期 | 内容 | 对应材料 |
| --- | --- | --- |
| 261012 | 网页基础、HTML 结构、文字与段落 | `character0/261012`；`character2`、`character3` |
| 261019 | 无序、有序、描述列表与嵌套 | `character0/261019`；菊展列表案例 |
| 261102 | 超链接、相对路径、图片链接与锚点 | `character0/261102`；`character5`；`assignments/261103` |
| 261109 | 表格、合并单元格与表单 | `character0/261109`；`character6`、`character7` |
| 261116 | CSS 引用、选择器、继承、列表和链接样式 | `character0/261116`；`character8/section1/subsection2` |
| 261123 | 盒模型、背景、文档流、浮动、定位与 Flex 布局 | `character0/261123` |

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

## 材料来源与补充阅读

- 主要材料：本地 `/Users/oyamahappa/Documents/GitHub/labs/WebDesignCourse`。读取六次课共7份讲义/综合课件，以及文字、列表、链接、表格、表单、CSS 练习和菊展作业。
- 日期编号沿用课程目录；目录包含的空白页面不作为教学示例。
- 笔记保留课程知识范围，代码采用清楚的现代写法；课堂源文件保持原样。
- [MDN：HTML 元素参考](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
- [MDN：链接与路径](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links)
- [MDN：表单提交](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/form)
- [MDN：选择器权重](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascade/Specificity)
- [MDN：盒模型](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model)

验证范围：核对课程源码与官方资料，检查示例 HTML/CSS 语法、标识符、锚点和相对路径；未执行浏览器交互或视觉检查，也未验证后端提交。
