# Python

[Notion 原页](https://app.notion.com/p/39a867d026d98085bf78daf357a53c5a?pvs=204)

## character3

### format格式化

根据原图整理 `%` 格式化、宽度与精度、f-string 和表达式；补充 `str.format()`。以下代码块彼此独立，均可复制到 Python 3.9 及以上版本运行。`# 输出：` 后为实际打印结果。

#### 一、格式化的作用与 `%s`、`%d`、`%f`

格式化用于把数据放进文本，得到一个字符串。基本写法为 `"格式字符串" % 数据`；多个数据按占位符顺序写入元组。

- `%s`：使用字符串形式表示对象，可以接收字符串、数字等。
- `%d`：按十进制整数形式输出。传入浮点数时截去小数部分；数字字符串需要先转换。
- `%f`：按定点小数形式输出，默认显示6位小数。

```py
name = "传智播客"
setup_year = 2006
stock_price = 19.99
message = "%s，成立于：%d，示例股价：%f" % (name, setup_year, stock_price)
print(message)                   # 输出：传智播客，成立于：2006，示例股价：19.990000
print("%s" % 123)                # 输出：123
print("%d" % 12.9)               # 输出：12
print("%d" % int("12"))          # 输出：12
print(type(message).__name__)    # 输出：str
```

这里的股价是练习数据。`%d`、`%f` 不会把变量本身变成另一个类型；不合适的参数可能抛出 `TypeError`。占位符与数据数量需要对应。

#### 二、宽度与精度：`%m.nf`

`m` 为最小显示宽度，包含符号、小数点和小数部分；不足时默认左侧补空格。内容比宽度长时完整显示。`.n` 在 `%f` 中控制小数位数，格式化时进行舍入。

```py
num1 = 11
num2 = 11.345
print("[%5d]" % num1)       # 输出：[   11]
print("[%1d]" % num1)       # 输出：[11]
print("[%7.2f]" % num2)     # 输出：[  11.35]
print("[%.2f]" % num2)      # 输出：[11.35]
print("[%7.2f]" % -11.345)  # 输出：[ -11.35]
```

方括号用于看清补入的空格。可以省略宽度或精度，例如 `%f`、`%7f`、`%.2f`。不同格式类型对精度的解释可能不同，这里的小数位规则针对 `f`。

#### 三、补充：补零、左对齐与百分号

`%05d` 在宽度不足时补零；`%-5d` 左对齐，右侧补空格；`%%` 输出字面的百分号。

```py
print("%05d" % 23)          # 输出：00023
print("[%-5d]" % 23)       # 输出：[23   ]
print("完成：%d%%" % 80)    # 输出：完成：80%
```

#### 四、f-string：把变量直接写进花括号

在字符串前加 `f`，使用 `{变量}` 插入值。下面的代码不指定格式说明符，使用默认显示形式。

```py
name = "传智播客"
setup_year = 2006
stock_price = 19.99
print(f"我是{name}，成立于{setup_year}年，示例股价{stock_price}")  # 输出：我是传智播客，成立于2006年，示例股价19.99
```

#### 五、补充：f-string 也能控制宽度与精度

语法为 `f"{表达式:格式说明符}"`。冒号后不加 `%`：`.2f` 表示2位小数，`7.2f` 表示最小宽度7且保留2位小数。

```py
price = 11.345
print(f"{price:.2f}")     # 输出：11.35
print(f"[{price:7.2f}]")  # 输出：[  11.35]
print(f"{23:05d}")       # 输出：00023
print(f"{0.256:.1%}")    # 输出：25.6%
print(f"{1234567:,}")    # 输出：1,234,567
print(f"[{'Hi':<6}]")    # 输出：[Hi    ]
print(f"[{'Hi':>6}]")    # 输出：[    Hi]
print(f"[{'Hi':^6}]")    # 输出：[  Hi  ]
```

`<`、`>`、`^` 分别为左对齐、右对齐、居中。百分比格式会先乘以100再显示；千位分隔符只影响显示。

#### 六、表达式可以直接参与格式化

表达式是能够计算得到值的代码，例如 `1 + 1`、`price * quantity`、`type("字符串")`。赋值语句 `age = 11 + 11` 中，右侧是表达式。

```py
print("1 * 1 的结果是：%d" % (1 * 1))       # 输出：1 * 1 的结果是：1
print(f"1 * 2 的结果是：{1 * 2}")          # 输出：1 * 2 的结果是：2
print("字符串的类型是：%s" % type("字符串"))  # 输出：字符串的类型是：<class 'str'>
price = 12.5
quantity = 3
print(f"总价：{price * quantity:.2f}元")    # 输出：总价：37.50元
```

#### 七、补充：`str.format()` 与内置 `format()`

`str.format()` 通过占位符顺序、编号或名字接收参数；内置 `format(值, 格式说明符)` 直接格式化单个值。它们与 f-string 使用相同的常见格式说明符。

```py
print("{}考了{}分".format("小林", 95))                  # 输出：小林考了95分
print("{1} / {0}".format("Python", "学习"))            # 输出：学习 / Python
print("{name}：{score:.1f}".format(name="小林", score=95))  # 输出：小林：95.0
print(format(12.345, ".2f"))                           # 输出：12.35
```

自动编号 `{}` 与手动编号 `{0}` 不要混用。普通变量插入可以直接使用 f-string；已有模板使用 `.format()` 时按其占位符传参。

#### 八、补充：字面花括号与查看不可见字符

f-string 和 `.format()` 中，`{{`、`}}` 表示字面的 `{`、`}`。`!r` 使用 `repr()` 的表示形式，可以看清引号、空格和换行转义。

```py
name = "小林"
text = " hi\n"
print(f"{{姓名}}：{name}")          # 输出：{姓名}：小林
print("{{姓名}}：{}".format(name))  # 输出：{姓名}：小林
print(f"{text!r}")                # 输出：' hi\n'
```

#### 九、精度易错点：显示、舍入与浮点误差

格式化返回字符串，保留两位小数只控制显示。`float` 常常不能精确表示十进制小数，所以不能一律按手算的“遇5进1”预测结果。

```py
value = 2.675
formatted = f"{value:.2f}"
print(formatted)                 # 输出：2.67
print(value)                     # 输出：2.675
print(type(formatted).__name__)  # 输出：str
print(f"{2.5:.0f} / {3.5:.0f}")  # 输出：2 / 4
```

精确的中点按最接近偶数舍入。练习明确要求十进制“遇5进1”时，可以从字符串构造 `Decimal`，并指定 `ROUND_HALF_UP`。

```py
from decimal import Decimal, ROUND_HALF_UP

value = Decimal("2.675")
result = value.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
print(result)    # 输出：2.68
```

格式规则可查阅 [Python 官方格式说明](https://docs.python.org/zh-cn/3/library/string.html#format-specification-mini-language)。

### f-string详细笔记（18节与自测）

本笔记结合商品信息输出练习，示例适用于 Python 3.9.6。标有 `>>>` 的内容表示交互式输入，不需要把 `>>>` 一起复制到 `.py` 文件；后面的行是实际输出。

#### 1. f-string 的作用

f-string 的全称是 formatted string literal，即“格式化字符串字面量”。在字符串引号前加 `f`，就可以在 `{}` 中放入变量或表达式，并控制显示格式。基本语法可参阅 [Python 官方教程](https://docs.python.org/3.9/tutorial/inputoutput.html#formatted-string-literals)。

```javascript
>>> name = "小明"
>>> age = 18
>>> print(f"我叫{name}，今年{age}岁。")
我叫小明，今年18岁。

```

`f` 和 `F` 都可以，通常使用小写 `f`；单双引号都可以。

f-string 的结果是字符串，`print()` 负责把它输出。也可以先把结果保存到变量中：

```javascript
>>> message = f"姓名：{name}，年龄：{age}"
>>> print(message)
姓名：小明，年龄：18
>>> type(message)
<class 'str'>

```

不加 `f` 时，花括号和变量名会按原样显示：

```javascript
>>> print("姓名：{name}")
姓名：{name}

```

#### 2. 从当前题目理解完整写法

原代码：

```py
name = input()
price = float(input())
quantity = int(input())
print(f"{name:<10} {price:>8.2f} {quantity:>3}")
```

`input()` 返回字符串，因此单价先转成 `float`，数量先转成 `int`。

| 部分 | 含义 |
| --- | --- |
| 引号前的 `f` | 启用 f-string，计算 `{}` 中的内容 |
| `{name:<10}` | 名称左对齐，最小宽度为 10，不足补空格 |
| `{price:>8.2f}` | 单价右对齐，最小宽度为 8，保留两位小数 |
| `{quantity:>3}` | 数量右对齐，最小宽度为 3 |
| 两组花括号之间的空格 | 额外输出一个分隔空格 |

用英文名称观察空格更直观：

```javascript
>>> name, price, quantity = "Apple", 5.5, 3
>>> print(f"{name:<10} {price:>8.2f} {quantity:>3}")
Apple          5.50   3
>>> row = f"{name:<10} {price:>8.2f} {quantity:>3}"
>>> len(row)
23
>>> print(row.replace(" ", "·"))
Apple··········5.50···3

```

最后一行把实际空格替换成 `·`，方便数空格。原输出中没有这些圆点。

这一行在内容没有超出列宽时，长度为 `10 + 1 + 8 + 1 + 3 = 23`。`print()` 还会在末尾输出换行符，这个换行符不属于变量 `row`。

\*\*两个 `f` 的作用不同：\*\*引号前的 `f` 标记字符串；`.2f` 中的 `f` 指定定点小数格式。

#### 3. 花括号中的基本结构

常见写法是 `{表达式:格式说明}`；不需要设置格式时，省略冒号及其后面的内容。

```javascript
>>> price = 5.5
>>> print(f"{price}")
5.5
>>> print(f"{price:.2f}")
5.50

```

读 `{price:>8.2f}` 时，按下面的顺序理解：

1. `price`：需要显示的值。
2. `:`：开始指定格式。
3. `>`：右对齐。
4. `8`：整个格式化结果至少占 8 个字符位置。
5. `.2`：小数点后显示 2 位。
6. `f`：按定点小数格式显示。

对于这里的字符串和数字，冒号后常用选项的顺序是“填充与对齐、符号、进制前缀、补零、宽度、分组、精度、类型”；每项按需使用。完整规则见 [Python 格式说明文档](https://docs.python.org/3.9/library/string.html#format-specification-mini-language)。

#### 4. 对齐：`<`、`>`、`^`

| 符号 | 含义 | 空余位置在哪里 |
| --- | --- | --- |
| `<` | 左对齐 | 右边 |
| `>` | 右对齐 | 左边 |
| `^` | 居中对齐 | 两边 |

示例中的竖线是主动加上的边界标记，用于观察空格：

```javascript
>>> word = "cat"
>>> print(f"|{word:<7}|")
|cat    |
>>> print(f"|{word:>7}|")
|    cat|
>>> print(f"|{word:^7}|")
|  cat  |

```

这些符号位于冒号之后时表示格式对齐；放在普通 Python 表达式里时，`<`、`>` 仍然可以表示大小比较：

```javascript
>>> print(f"{3 > 2}")
True

```

#### 5. 宽度是最小宽度

宽度不足时补字符；内容过长时完整显示，不会自动截断。

```javascript
>>> print(f"|{123:>5}|")
|  123|
>>> print(f"|{123456:>5}|")
|123456|

```

数字的宽度包含负号、小数点、分隔符和进制前缀等。例如 `-5.50` 本身有 5 个字符：

```javascript
>>> print(f"|{-5.5:>8.2f}|")
|   -5.50|

```

省略对齐符号时，字符串通常默认左对齐，数字通常默认右对齐。初学时明确写出 `<` 或 `>` 更容易阅读。

```javascript
>>> print(f"|{'cat':7}|")
|cat    |
>>> print(f"|{12:7}|")
|     12|

```

#### 6. 自定义填充字符

在对齐符号前写一个填充字符，替代默认空格。例如 `*<7` 表示“用 `*` 填充、左对齐、最小宽度为 7”。

```javascript
>>> print(f"{'cat':*<7}")
cat****
>>> print(f"{'cat':->7}")
----cat
>>> print(f"{'cat':_^7}")
__cat__

```

填充字符通常只写一个，并且紧挨对齐符号。

#### 7. 小数：`.2f`

`.nf` 表示按定点小数格式显示，小数点后保留 `n` 位；不足补零，超过时进行舍入。

```javascript
>>> number = 12.3456
>>> print(f"{number:.0f}")
12
>>> print(f"{number:.1f}")
12.3
>>> print(f"{number:.2f}")
12.35
>>> print(f"{5:.2f}")
5.00
>>> print(f"{5.5:f}")
5.500000

```

对于 `float`，只写 `f` 默认显示 6 位小数。`.2f` 指小数点后的位数，不表示整个数字只占两位。

格式化得到新的字符串，原数值保持不变：

```javascript
>>> value = 3.14159
>>> text = f"{value:.2f}"
>>> print(text)
3.14
>>> print(value)
3.14159

```

<b>舍入注意：</b>`float` 使用二进制近似表示很多十进制小数，不应把格式化理解为总能得到十进制手算的“四舍五入”结果。

```javascript
>>> print(f"{2.675:.2f}")
2.67
>>> print(f"{2.5:.0f}")
2
>>> print(f"{3.5:.0f}")
4

```

后两例展示恰好处于中点时取偶数的舍入结果。严格的十进制金额计算需要根据业务规则使用 `Decimal`；加 `.2f` 只改变显示，不能修正之前的计算误差。

#### 8. 整数、补零和正负号

##### 8.1 `d`：十进制整数

```javascript
>>> count = 23
>>> print(f"{count:d}")
23
>>> print(f"|{count:5d}|")
|   23|

```

##### 8.2 `05d`：补零到至少 5 位

```javascript
>>> print(f"{23:05d}")
00023
>>> print(f"{-23:05d}")
-0023
>>> print(f"{123456:05d}")
123456

```

`0` 指定数字的符号感知补零：负号保留在最前面，零补在负号和数字之间。宽度 5 包含负号。

##### 8.3 `+`：正数也显示符号

```javascript
>>> print(f"{12:+d}")
+12
>>> print(f"{-12:+d}")
-12
>>> print(f"{12:+06d}")
+00012
>>> print(f"|{12: d}|")
| 12|

```

`+` 表示正负数都显示符号；空格符号选项表示正数前留一个空格、负数前显示负号。默认只显示负号。

#### 9. 千位分隔符和百分比

##### 9.1 `,` 与 `_`：数字分组

```javascript
>>> print(f"{1234567:,}")
1,234,567
>>> print(f"{1234567.8:,.2f}")
1,234,567.80
>>> print(f"{1234567:_}")
1_234_567

```

`,` 放在宽度之后、精度之前。例如 `>15,.2f` 表示右对齐、最小宽度 15、千位逗号分组、两位小数。

##### 9.2 `%`：乘以 100 并显示百分号

```javascript
>>> ratio = 0.856
>>> print(f"{ratio:.1%}")
85.6%
>>> print(f"{ratio:.2%}")
85.60%
>>> print(f"{85.6:.1%}")
8560.0%

```

如果原值已经是 `85.6`，只需在普通小数格式之后添加字面百分号：

```javascript
>>> print(f"{85.6:.1f}%")
85.6%

```

#### 10. 科学计数法、有效数字和进制

##### 10.1 `e` 与 `g`

```javascript
>>> print(f"{12345.678:.2e}")
1.23e+04
>>> print(f"{12345.678:.4g}")
1.235e+04
>>> print(f"{12.3456:.4g}")
12.35

```

`.2e` 表示科学计数法中小数点后 2 位；`.4g` 表示 4 位有效数字，并根据数值大小选择普通小数或科学计数法。它们与 `.4f` 的含义不同。

##### 10.2 `b`、`o`、`x`、`X`

```javascript
>>> number = 255
>>> print(f"{number:b}")
11111111
>>> print(f"{number:o}")
377
>>> print(f"{number:x}")
ff
>>> print(f"{number:X}")
FF
>>> print(f"{number:#x}")
0xff
>>> print(f"{number:#b}")
0b11111111

```

`b` 是二进制，`o` 是八进制，`x` 和 `X` 是十六进制。`#` 在这些进制格式中添加相应前缀。

#### 11. 花括号中可以写表达式

可以进行运算、调用函数、访问列表和字典，也可以使用条件表达式。

```javascript
>>> price, quantity = 5.5, 3
>>> print(f"总价：{price * quantity:.2f}")
总价：16.50
>>> print(f"名字长度：{len('Apple')}")
名字长度：5
>>> items = ["苹果", "香蕉"]
>>> print(f"第一项：{items[0]}")
第一项：苹果
>>> student = {"name": "小明", "score": 86}
>>> print(f"{student['name']}：{student['score']}分")
小明：86分
>>> score = 86
>>> print(f"结果：{'及格' if score >= 60 else '不及格'}")
结果：及格

```

Python 3.9 中，表达式里的引号要避免与最外层引号冲突；例如外层双引号、字典键使用单引号。复杂计算可以提前放到变量中，让输出语句保持清楚。

#### 12. 花括号、换行和多行字符串

##### 12.1 输出花括号本身

在 f-string 的普通文本部分，用 `{{` 输出 `{`，用 `}}` 输出 `}`。

```javascript
>>> print(f"集合写法：{{1, 2, 3}}")
集合写法：{1, 2, 3}
>>> name = "小明"
>>> print(f"{{{name}}}")
{小明}

```

`{{{name}}}` 中，外面的 `{{` 和 `}}` 输出花括号，中间的 `{name}` 替换变量。

##### 12.2 换行与多行

```javascript
>>> print(f"姓名：{name}\n年龄：{18}")
姓名：小明
年龄：18
>>> message = f"""姓名：{name}
... 年龄：{18}"""
>>> print(message)
姓名：小明
年龄：18

```

`\n` 是换行；三引号允许直接保留换行。多行字符串中写进去的缩进也可能成为实际内容。

#### 13. 调试写法：`=`、`!s`、`!r`、`!a`

##### 13.1 `{变量=}`

Python 3.8 起支持同时显示表达式文本和结果，项目 Python 3.9 可以使用。

```javascript
>>> quantity = 3
>>> price = 5.5
>>> print(f"{quantity=}")
quantity=3
>>> print(f"{price * quantity=}")
price * quantity=16.5
>>> print(f"{price=:.2f}")
price=5.50

```

调试输出会保留表达式附近的空格；有固定输出要求的练习只在题目需要时使用它。

##### 13.2 `!s`、`!r`、`!a`

| 写法 | 对应转换 | 常见用途 |
| --- | --- | --- |
| `{value!s}` | `str(value)` | 转成普通可读字符串 |
| `{value!r}` | `repr(value)` | 查看引号、换行和其他转义细节 |
| `{value!a}` | `ascii(value)` | 用转义形式表示非 ASCII 字符 |

```javascript
>>> text = "A\nB"
>>> print(f"{text!s}")
A
B
>>> print(f"{text!r}")
'A\nB'
>>> print(f"{'中'!a}")
'\u4e2d'

```

可以继续添加格式说明，例如 `{text!r:>12}`：先转换，再按字符串进行对齐。转换字段和调试语法详见 [f-string 语言参考](https://docs.python.org/3.9/reference/lexical_analysis.html#formatted-string-literals)。

#### 14. 动态指定宽度与精度

格式说明中还可以引用变量：

```javascript
>>> value = 12.3456
>>> width = 10
>>> precision = 2
>>> print(f"|{value:>{width}.{precision}f}|")
|     12.35|

```

这里 `{width}` 替换为 `10`，`{precision}` 替换为 `2`，最终采用 `>10.2f`。普通练习宽度固定时，直接写数字即可。

#### 15. 日期也可以格式化

日期对象的冒号后采用日期格式规则：

```javascript
>>> from datetime import datetime
>>> moment = datetime(2026, 11, 3, 9, 5, 7)
>>> print(f"{moment:%Y-%m-%d %H:%M:%S}")
2026-11-03 09:05:07

```

这里 `%Y`、`%m`、`%d` 分别表示年、月、日，`%H`、`%M`、`%S` 分别表示时、分、秒。日期规则由日期对象解释，不同类型的格式说明可以不同。

#### 16. 常见错误与边界情况

##### 16.1 把字符串当作数字格式化

```javascript
>>> price = "5.5"
>>> print(f"{price:.2f}")
Traceback (most recent call last):
...
ValueError: Unknown format code 'f' for object of type 'str'
>>> print(f"{float(price):.2f}")
5.50

```

来自 `input()` 的内容需要先按题意转换类型。

##### 16.2 给浮点数使用整数格式 `d`

```javascript
>>> print(f"{3.5:d}")
Traceback (most recent call last):
...
ValueError: Unknown format code 'd' for object of type 'float'

```

需要显示零位小数时可以用 `.0f`。只有题目确实要求转换为整数时才使用 `int()`，因为转换会截去小数部分。

##### 16.3 混淆宽度与精度

| 写法 | 含义 |
| --- | --- |
| `{value:8}` | 最小宽度 8 |
| `{value:.2f}` | 小数点后 2 位 |
| `{value:8.2f}` | 最小宽度 8，小数点后 2 位 |
| `{value:08.2f}` | 最小宽度 8，数字补零，小数点后 2 位 |

```javascript
>>> print(f"{5.5:08.2f}")
00005.50

```

##### 16.4 字符串精度表示截取长度

```javascript
>>> title = "Python"
>>> print(f"{title:.3s}")
Pyt
>>> print(f"|{title:>8.3s}|")
|     Pyt|

```

对字符串使用 `.3s` 会最多保留前 3 个字符；对整数使用 `.2d` 则是无效格式。

##### 16.5 中文字符与屏幕宽度

```javascript
>>> name = "苹果"
>>> len(name)
2
>>> print(f"{name:<10}".replace(" ", "·"))
苹果········

```

这里补 8 个空格。对字符串，Python 根据 Unicode 码点数量计算这种格式宽度；中文在很多终端中每个字显示为两列，emoji、组合字符和字体也会影响显示。因此中英文混排时，屏幕上不一定整齐。当前题目按要求使用 `<10` 即可，不能把显示列宽直接当作格式宽度。

##### 16.6 f-string 创建后不会自动更新

```javascript
>>> count = 1
>>> message = f"数量：{count}"
>>> count = 2
>>> print(message)
数量：1

```

表达式在执行到 f-string 时计算，生成的字符串保存当时的结果。

##### 16.7 括号和变量名

- `{}` 中不能留空，花括号需要配对，否则会出现 `SyntaxError`。
- 使用尚未定义的变量会出现 `NameError`。
- Python 3.9 不支持在替换表达式内部写反斜杠或注释；需要换行分隔符时，先将它保存为变量再引用。字符串普通文本中的 `\n` 可以正常使用。

#### 17. 常用写法速查

表中的 `x` 分别取“示例值”，各行独立理解。

| 写法 | 示例值 | 结果 | 用途 |
| --- | --- | --- | --- |
| `f"{x}"` | `23` | `23` | 直接插入 |
| `f"{x:<6}"` | `"cat"` | `cat` 后补 3 个空格 | 左对齐 |
| `f"{x:>6}"` | `"cat"` | 前补 3 个空格，再输出 `cat` | 右对齐 |
| `f"{x:^7}"` | `"cat"` | 两边各补 2 个空格 | 居中 |
| `f"{x:.2f}"` | `5.5` | `5.50` | 两位小数 |
| `f"{x:08.2f}"` | `5.5` | `00005.50` | 数字补零 |
| `f"{x:05d}"` | `23` | `00023` | 整数编号 |
| `f"{x:+d}"` | `23` | `+23` | 显示正号 |
| `f"{x:,}"` | `1234567` | `1,234,567` | 千位分组 |
| `f"{x:.1%}"` | `0.856` | `85.6%` | 百分比 |
| `f"{x:.2e}"` | `12345` | `1.23e+04` | 科学计数法 |
| `f"{x:.4g}"` | `12.3456` | `12.35` | 有效数字 |
| `f"{x:#x}"` | `255` | `0xff` | 十六进制 |
| `f"{x=}"` | `23` | `x=23` | 调试 |

#### 18. 自测练习与答案

先独立写出表达式，再运行核对。

1. `name = "Bob"`，左对齐到宽度 8，用 `-` 填充。
2. `price = 9.5`，右对齐到宽度 8，保留两位小数。
3. `number = 42`，显示为四位编号，不足补零。
4. `ratio = 0.875`，显示为带一位小数的百分比。
5. `price = 3.5`、`quantity = 4`，输出 `总价：14.00元`。
6. `name = "Bob"`，输出 `{Bob}`，保留两侧花括号。

参考答案：

```javascript
>>> name = "Bob"
>>> print(f"{name:-<8}")
Bob-----
>>> price = 9.5
>>> print(f"|{price:>8.2f}|")
|    9.50|
>>> number = 42
>>> print(f"{number:04d}")
0042
>>> ratio = 0.875
>>> print(f"{ratio:.1%}")
87.5%
>>> price, quantity = 3.5, 4
>>> print(f"总价：{price * quantity:.2f}元")
总价：14.00元
>>> print(f"{{{name}}}")
{Bob}

```

第二题答案中的竖线用于观察边界，实际题目没有要求时可以去掉。

下方保留课堂原图，便于核对。

![image.png](references/notion/001.png)

![image.png](references/notion/002.png)

![image.png](references/notion/003.png)

![image.png](references/notion/004.png)

![image.png](references/notion/005.png)

![image.png](references/notion/006.png)

![image.png](references/notion/007.png)

![image.png](references/notion/008.png)

![image.png](references/notion/009.png)

### section3字符串

根据原图整理字符串的下标、查找、替换、切分、清理、统计与遍历；补充常用边界和小案例。代码块彼此独立，注释标明输出。

#### 一、字符串的特点与下标访问

`str` 是不可变的 Unicode 文本序列，允许字符重复，支持下标、切片和遍历。正下标从0开始，负下标 `-1` 表示最后一个字符。

```py
text = "Python"
print(text[0])   # 输出：P
print(text[-1])  # 输出：n
print(text[1:4]) # 输出：yth
print(text)      # 输出：Python
```

`text[0] = "p"` 会抛出 `TypeError`；单字符访问越界会抛出 `IndexError`。字符串内容无法原地修改；可以把变量重新赋值给处理后的字符串。长度受实现和可用内存限制。

#### 二、`index()`、`find()` 与 `in`：查找和判断

`s.index(sub)` 返回第一次匹配的起始下标，找不到时抛出 `ValueError`。补充的 `find()` 找不到时返回 `-1`；只需判断是否包含时使用 `in` 或 `not in`。

```py
text = "itheima and itcast"
print(text.index("it"))        # 输出：0
print(text.index("it", 1))     # 输出：12
print(text.find("python"))     # 输出：-1
print("it" in text)            # 输出：True
print("python" not in text)    # 输出：True
```

可传入 `start`、`end` 限定查找范围，包含起点、不包含终点；返回的下标仍相对于完整字符串。不要把 `find()` 直接当作布尔条件：找到下标0会被判断为假，未找到的 `-1` 会被判断为真。

#### 三、`replace()`：替换子串

语法为 `s.replace(old, new, count)`，`count` 可省略。默认替换所有匹配；指定非负 `count` 时最多替换该次数。返回处理后的字符串，原变量中的内容保持不变。

```py
text = "hello python, hello world"
print(text.replace("hello", "你好"))      # 输出：你好 python, 你好 world
print(text.replace("hello", "你好", 1))   # 输出：你好 python, hello world
print(text.replace("hello", ""))         # 输出： python,  world
print(text)                             # 输出：hello python, hello world
text = text.replace("hello", "你好")
print(text)                             # 输出：你好 python, 你好 world
```

#### 四、`split()`：把字符串切分成列表

语法为 `s.split(sep, maxsplit)`，两个参数均可省略。返回字符串列表；`maxsplit` 限制切分次数，未切分的剩余部分保留为最后一个元素。

```py
my_str = "hello python itheima itcast"
my_str_list = my_str.split(" ")
print(my_str_list)          # 输出：['hello', 'python', 'itheima', 'itcast']
print("a|b|c".split("|"))   # 输出：['a', 'b', 'c']
print("a|b|c".split("|", 1)) # 输出：['a', 'b|c']
```

省略 `sep` 时，连续空白被视为一个分隔位置，首尾空白被忽略；指定 `" "` 时按每一个空格切分，连续空格会产生空字符串。

```py
text = "  a  b\tc  "
print(text.split())              # 输出：['a', 'b', 'c']
print(" a  b ".split(" "))      # 输出：['', 'a', '', 'b', '']
print("a,,b,".split(","))        # 输出：['a', '', 'b', '']
print("".split())                # 输出：[]
print("".split(","))             # 输出：['']
```

分隔符可以有多个字符，例如 `"a--b".split("--")`。空字符串不能用作分隔符，`split("")` 会抛出 `ValueError`。

#### 五、`strip()`：清理两端字符

`s.strip()` 清理两端的空白字符，包括空格、换行和制表符；字符串中间的空白保留。`strip(chars)` 把参数里的每个字符当成可移除字符，从两端连续清理。

```py
my_str = "  itheima and itcast \n"
print(repr(my_str.strip()))     # 输出：'itheima and itcast'
print("abbaPythonba".strip("ab")) # 输出：Python
print("abcXcab".strip("abc"))   # 输出：X
```

`strip("abc")` 不表示仅删除完整的 `"abc"` 前后缀。它会清理两端连续出现的 `a`、`b`、`c`，顺序和重复次数不限。

补充：`lstrip()` 只清理左端，`rstrip()` 只清理右端。要删除确定的完整前后缀，Python 3.9及以上可使用 `removeprefix()`、`removesuffix()`。

```py
print(repr("  hi  ".lstrip()))       # 输出：'hi  '
print(repr("  hi  ".rstrip()))       # 输出：'  hi'
print("prefix_name".removeprefix("prefix_")) # 输出：name
print("report.txt".removesuffix(".txt"))    # 输出：report
print("report.txt".removesuffix(".csv"))    # 输出：report.txt
```

#### 六、`count()`：统计子串出现次数

`s.count(sub)` 统计不重叠的匹配次数。未出现返回0；还可传 `start`、`end` 限定范围。

```py
my_str = "itheima and itcast"
print(my_str.count("it"))  # 输出：2
print(my_str.count("z"))   # 输出：0
print("aaaa".count("aa"))  # 输出：2
print(my_str.count("it", 1)) # 输出：1
```

`"aaaa"` 中 `"aa"` 的计数为2，匹配区域不重叠。空子串有特殊规则，例如 `"abc".count("")` 为4。

#### 七、`len()`：统计长度

函数名为小写的 `len`。对 `str`，它返回 Unicode 码点数量；对列表，返回当前层的元素数量。

```py
my_str = "itheima and itcast"
print(len(my_str))             # 输出：18
print(len("你好，Python"))      # 输出：9
print(len(""))                 # 输出：0
print(len("你好".encode("utf-8"))) # 输出：6
```

UTF-8字节数与字符串长度不同。组合字符或某些 emoji 可能由多个码点构成，所以 `len()` 也不保证等于屏幕上看到的字形数量。

#### 八、`for` 与 `while`：遍历字符

`for` 可以直接逐个取字符；字符串有下标，也可以使用 `while` 按下标访问。以下用列表收集结果，方便一次看清输出。

```py
text = "Py"
chars = []
for char in text:
    chars.append(char)
print(chars)    # 输出：['P', 'y']

chars = []
index = 0
while index < len(text):
    chars.append(text[index])
    index += 1
print(chars)    # 输出：['P', 'y']
```

#### 九、补充：`join()` 把字符串列表连接起来

语法为 `分隔字符串.join(可迭代对象)`。其中每个元素都必须是字符串；需要连接数字时先转为字符串。

```py
words = ["hello", "python", "itheima", "itcast"]
print(" ".join(words))           # 输出：hello python itheima itcast
print("|".join(["a", "b", "c"])) # 输出：a|b|c
print("-".join(map(str, [1, 2, 3]))) # 输出：1-2-3
```

#### 十、综合案例：清理文本后替换、统计和切分

结合原图的 `strip()`、`replace()`、`count()`、`split("|")`：先去除两端空白，再替换文本，最后统计和切分。每一步使用上一步返回的结果。

```py
my_str = "  itheima|itcast|python  \n"
new_my_str = my_str.strip().replace("python", "Python")
print(new_my_str)                  # 输出：itheima|itcast|Python
print(new_my_str.count("it"))      # 输出：2
my_str_list = new_my_str.split("|")
print(my_str_list)                 # 输出：['itheima', 'itcast', 'Python']
print(len(my_str_list))            # 输出：3
```

字符串方法及边界可查阅 [Python 官方字符串文档](https://docs.python.org/zh-cn/3/library/stdtypes.html#text-sequence-type-str)。下方保留课堂原图。

![image.png](references/notion/010.png)

字符串的切分

![image.png](references/notion/011.png)

![image.png](references/notion/012.png)

![image.png](references/notion/013.png)

![image.png](references/notion/014.png)

![image.png](references/notion/015.png)

![image.png](references/notion/016.png)

![image.png](references/notion/017.png)


## character5

### 容器通用操作

遍历字典时，`for item in d` 逐个得到键。`len(d)` 统计键值对，`max(d)`、`min(d)`、`sorted(d)` 使用键。需要比较成绩时，把 `d.values()` 传给相应函数。

| 操作 | 作用 |
| --- | --- |
| `list(x)`、`tuple(x)` | 按迭代顺序收集元素，得到列表或元组 |
| `set(x)` | 收集可哈希的元素并去重 |
| `str(x)` | 生成对象的字符串表示 |
| `sorted(x, reverse=True)` | 将可比较的元素从大到小排列，返回列表 |

```py
print(list("abc"), tuple("abc"))                # 输出：['a', 'b', 'c'] ('a', 'b', 'c')
print(tuple([1, 2, 3]))                         # 输出：(1, 2, 3)
print(sorted(set([3, 1, 3, 2])))                # 输出：[1, 2, 3]
print(str([1, 2, 3]))                           # 输出：[1, 2, 3]
print(str((1, 2, 3)))                           # 输出：(1, 2, 3)
print(str("abc"))                               # 输出：abc
print(str({"key1": 1, "key2": 2}))              # 输出：{'key1': 1, 'key2': 2}
print(sorted("cab", reverse=True))              # 输出：['c', 'b', 'a']
```

```py
d = {"key1": 3, "key2": 1, "key3": 2}
print(tuple(d))                                # 输出：('key1', 'key2', 'key3')
print(list(d.values()))                         # 输出：[3, 1, 2]
print(list(d.items()))                          # 输出：[('key1', 3), ('key2', 1), ('key3', 2)]
print(len(d), max(d), min(d))                   # 输出：3 key3 key1
print(sorted(d.values(), reverse=True))         # 输出：[3, 2, 1]
```

`str(container)` 适合查看对象，其中可能包含括号、逗号和引号。要把若干字符串拼接起来，可以用 `"".join(words)`。把集合转成列表或元组时，元素齐全，顺序取决于集合当时的迭代顺序；需要固定顺序时先排序。

### 函数补充 · 多返回值

`return 2, "hello", True` 返回一个三元素元组。调用时可以把整个元组赋给一个变量，也可以写 `x, y, z = test_return()` 按位置解包。普通解包要求变量数与元素数相等，否则抛出 `ValueError`。

```py
def test_return():
    return 2, "hello", True

result = test_return()
print(result)  # 输出：(2, 'hello', True)
x, y, z = result
print(x)       # 输出：2
print(y)       # 输出：hello
print(z)       # 输出：True
```

### section2列表

#### 一、列表的特点与下标访问

列表 `list` 是有序、可变的序列，允许重复元素，也能同时存放不同类型的数据。“有序”表示元素保留所在位置，可以通过下标访问，并不表示自动按大小排序。

下标从 `0` 开始；`-1` 表示最后一个元素。嵌套访问时，从左到右逐层取值。代码中的字符串使用英文引号。

```py
list1 = [1, 2, 3, "abc"]
print(list1[0])       # 输出：1
print(list1[-1])      # 输出：abc
print(list1[3][2])    # 输出：c

list1[0] = 100
print(list1)         # 输出：[100, 2, 3, 'abc']
```

`list1[3]` 先取出字符串 `"abc"`，再用 `[2]` 取出其中第三个字符。单元素访问的下标超出范围会抛出 `IndexError`。

列表长度受解释器、平台和可用内存限制，不能统一记成最多 `2**63 - 1` 个元素。常见64位CPython的 `sys.maxsize` 是 `2**63 - 1`，这是长度表示所用整数的上限，实际能分配的列表通常远小于它。参见 [sys.maxsize 官方说明](https://docs.python.org/3/library/sys.html#sys.maxsize)。

#### 二、查询元素：index 与 in

`列表.index(元素)` 返回第一个匹配元素的下标；未找到会抛出 `ValueError`。如果只想判断是否存在，使用 `in` 或 `not in`。

```py
my_list = [1, 2, 3, 2, 3]
print(my_list.index(2))       # 输出：1
print(my_list.index(2, 2))    # 输出：3
print(2 in my_list)           # 输出：True
print(9 not in my_list)       # 输出：True
```

`index(2, 2)` 从下标2开始查找，返回值仍是原列表中的下标。还可以写成 `index(元素, start, stop)`，搜索范围包含 `start`，不包含 `stop`。注意：这里说的“返回”是方法调用的结果，不需要在调用前写 `return`。

#### 三、添加元素：insert、append、extend

<b>1. insert：在指定位置插入一个元素</b>

语法为 `列表.insert(下标, 元素)`。新元素占据该位置，原来位于该位置及后面的元素向后移动。

```py
my_list = [1, 2, 3]
my_list.insert(1, "itheima")
print(my_list)    # 输出：[1, 'itheima', 2, 3]
```

插入不会替换原元素。`insert(0, x)` 在开头插入；下标过大时插入末尾，负下标按相对末尾的位置计算，过小时插入开头。

<b>2. append：向末尾追加一个元素</b>

语法为 `列表.append(元素)`。无论传入的是数字、字符串还是另一个列表，都会把整个对象作为一个元素追加。

```py
my_list = [1, 2, 3]
my_list.append(4)
print(my_list)    # 输出：[1, 2, 3, 4]

my_list.append([5, 6])
print(my_list)    # 输出：[1, 2, 3, 4, [5, 6]]
```

<b>3. extend：把可迭代对象中的元素依次追加到末尾</b>

语法为 `列表.extend(可迭代对象)`。可传入列表、元组、字符串等；传入字符串时会逐个追加字符。

```py
mylist = [4, 5]
mylist2 = [1, 2, 3]
mylist.extend(mylist2)
print(mylist)     # 输出：[4, 5, 1, 2, 3]
print(mylist2)    # 输出：[1, 2, 3]
```

<b>补充理解：区分追加一个对象与追加其中的元素。</b>

```py
a = [1, 2, 3]
b = [1, 2, 3]
a.append([4, 5])
b.extend([4, 5])
print(a)    # 输出：[1, 2, 3, [4, 5]]
print(b)    # 输出：[1, 2, 3, 4, 5]

c = []
c.extend("ab")
print(c)    # 输出：['a', 'b']
```

#### 四、按下标删除：del 与 pop

<b>1. del：删除指定位置的元素</b>

语法为 `del 列表[下标]`。`del` 是语句，不能用赋值接收“删除结果”。

```py
my_list = [1, 2, 3]
del my_list[0]
print(my_list)    # 输出：[2, 3]
```

<b>2. pop：删除并返回指定位置的元素</b>

语法为 `列表.pop(下标)`；省略下标时删除最后一个元素。

```py
my_list = [1, 2, 3]
removed = my_list.pop(0)
print(removed)    # 输出：1
print(my_list)    # 输出：[2, 3]

last = my_list.pop()
print(last)       # 输出：3
print(my_list)    # 输出：[2]
```

删除后，后面的元素会重新编号。上面两种方法分别从 `[1, 2, 3]` 开始；如果对同一个列表连续执行 `del my_list[0]` 和 `my_list.pop(0)`，最终会得到 `[3]`。`del 列表[下标]` 和 `pop(下标)` 的下标越界时都会抛出 `IndexError`，空列表调用 `pop()` 也一样。

#### 五、按值删除：remove

语法为 `列表.remove(元素)`，从前向后删除第一个匹配项，后续重复项保留。未找到该元素时抛出 `ValueError`。

```py
my_list = [1, 2, 3, 2, 3]
my_list.remove(2)
print(my_list)    # 输出：[1, 3, 2, 3]
```

<b>补充理解：</b> `pop(2)` 根据下标删除第三个元素；`remove(2)` 根据元素值删除第一个值为2的元素。

#### 六、清空列表：clear

语法为 `列表.clear()`，删除所有元素，列表对象仍然存在，长度变为0。

```py
my_list = [1, 2, 3]
my_list.clear()
print(my_list)         # 输出：[]
print(len(my_list))    # 输出：0
```

<b>补充理解：</b> `clear()` 修改当前列表，所有指向同一列表的变量都会看到变化。`my_list = []` 会把变量重新绑定到新列表，其他变量仍然指向原列表。

```py
my_list = [1, 2, 3]
other = my_list
my_list.clear()
print(other)    # 输出：[]

my_list = [1, 2, 3]
other = my_list
my_list = []
print(other)    # 输出：[1, 2, 3]
```

#### 七、统计：count 与 len

`列表.count(元素)` 统计该元素出现多少次，未出现返回0；`len(列表)` 返回列表的元素总数。两者都返回整数，且不会修改列表。

```py
my_list = [1, 1, 1, 2, 3]
print(my_list.count(1))    # 输出：3
print(my_list.count(9))    # 输出：0
print(len(my_list))        # 输出：5

nested = [1, [2, 3], "abc"]
print(len(nested))         # 输出：3
```

`len` 只统计当前这一层的元素个数。上面的嵌套列表 `[2, 3]` 和字符串 `"abc"` 各占一个元素，不会自动展开统计。

#### 八、方法返回值与常见错误

`insert`、`append`、`extend`、`remove`、`clear` 都直接修改原列表，返回 `None`；`pop` 返回被删除的元素；`index`、`count`、`len` 返回整数。

```py
my_list = [1, 2, 3]
result = my_list.append(4)
print(result)     # 输出：None
print(my_list)    # 输出：[1, 2, 3, 4]
```

需要保留列表变量时，直接调用 `my_list.append(4)`。如果写成 `my_list = my_list.append(4)`，变量最终会被赋值为 `None`。

元素可能不存在时，可以先用 `in` 判断再调用 `index` 或 `remove`；需要取出末尾元素时，可以先判断列表是否非空。

```py
my_list = [1, 2, 3]
if 9 in my_list:
    my_list.remove(9)
print(my_list)    # 输出：[1, 2, 3]

empty = []
if empty:
    empty.pop()
print(empty)     # 输出：[]
```

#### 九、常用操作速查

以下代码把原图表格中的10种操作放在同一条可运行流程中，注意每一步都会使用上一步的列表状态。

```py
items = [1, 2, 3]
items.append(4)             # 末尾追加一个元素
items.extend([5, 6])        # 逐个追加可迭代对象中的元素
items.insert(0, 0)          # 在指定位置插入
del items[0]               # 按下标删除
removed = items.pop()      # 删除并返回末尾元素
items.remove(2)            # 按值删除第一个匹配项
print(items)               # 输出：[1, 3, 4, 5]
print(removed)             # 输出：6
print(items.count(3))      # 输出：1
print(items.index(3))      # 输出：1
print(len(items))          # 输出：4
items.clear()              # 清空列表
print(items)               # 输出：[]
```

#### 十、序列切片：列表、元组与字符串通用

语法为 `序列[start:stop:step]`：从 `start` 开始，到 `stop` 之前结束，按 `step` 取元素；默认步长为1。切片返回一个序列，以下操作均保留原序列内容。

```py
items = [0, 1, 2, 3, 4, 5]
print(items[1:4])    # 输出：[1, 2, 3]
print(items[:3])     # 输出：[0, 1, 2]
print(items[3:])     # 输出：[3, 4, 5]
print(items[::2])    # 输出：[0, 2, 4]
print(items[-3:])    # 输出：[3, 4, 5]
print(items[:])      # 输出：[0, 1, 2, 3, 4, 5]
print(items)         # 输出：[0, 1, 2, 3, 4, 5]
```

步长为负数时从右向左取，省略的边界也随方向改变。`[::-1]` 表示反转；显式写 `-1` 会表示末尾元素位置，与反向切片中省略终点的含义不同。

```py
items = [0, 1, 2, 3, 4, 5]
print(items[::-1])    # 输出：[5, 4, 3, 2, 1, 0]
print(items[4:1:-1])  # 输出：[4, 3, 2]
print(items[4::-1])   # 输出：[4, 3, 2, 1, 0]
print(items[4:-1:-1]) # 输出：[]
print(items[1:4:-1])  # 输出：[]
```

切片允许边界超出范围，会自动截取到有效区域；单元素索引越界仍会抛出 `IndexError`。步长为0会抛出 `ValueError`。元组切片得到元组，字符串切片得到字符串。

```py
print([1, 2, 3][1:99])    # 输出：[2, 3]
print([1, 2, 3][99:])     # 输出：[]
print((1, 2, 3, 4)[1:3])  # 输出：(2, 3)
print("Python"[1:4])      # 输出：yth
print("Python"[::-1])     # 输出：nohtyP
```

补充：列表切片是浅拷贝，外层列表独立，内层可变对象仍可共享。

```py
original = [[1], [2]]
copied = original[:]
copied.append([3])
copied[0].append(9)
print(original)  # 输出：[[1, 9], [2]]
print(copied)    # 输出：[[1, 9], [2], [3]]
```

以上为下方切片原图的文字整理与补充案例。

#### 十一、排序、反转与复制（课件 5.2.6）

| 写法 | 作用 | 返回值 |
| --- | --- | --- |
| `a.sort()` | 原地升序排列 | `None` |
| `a.sort(reverse=True)` | 原地降序排列 | `None` |
| `sorted(a)` | 保留原列表，生成按升序排列的新列表 | 新列表 |
| `a.reverse()` | 原地反转当前顺序 | `None` |
| `a.copy()` | 浅拷贝列表 | 新列表 |

```py
a = [3, 1, 2]
print(sorted(a), a)                     # 输出：[1, 2, 3] [3, 1, 2]
print(a.sort(), a)                       # 输出：None [1, 2, 3]
print(a.sort(reverse=True), a)           # 输出：None [3, 2, 1]

b = [3, 1, 2]
print(b.reverse(), b)                    # 输出：None [2, 1, 3]
copied = b.copy()
copied.append(4)
print(b, copied)                        # 输出：[2, 1, 3] [2, 1, 3, 4]
```

`reverse()` 调换现有次序。`sort(reverse=True)` 按值从大到小排列。`a.copy()` 与 `a[:]` 都只复制列表的外层。

#### 十二、长度、总和、最大值与最小值（课件 5.2.7）

```py
scores = [92, 85, 78]
print(len(scores))                      # 输出：3
print(sum(scores))                      # 输出：255
print(max(scores), min(scores))         # 输出：92 78
print(sum(scores) / len(scores))         # 输出：85.0
```

这四个都是内置函数，直接写 `len(scores)`、`sum(scores)`、`max(scores)`、`min(scores)`。`sum()` 的常见输入是数字元素，`max()` 与 `min()` 需要可相互比较的元素。空列表的 `len([])` 和 `sum([])` 都是 `0`。空列表求平均值前要检查是否有数据，求极值可用 `max(scores, default=None)` 或 `min(scores, default=None)`。

本节已将列表与切片图片中的内容转为可编辑文字与Python代码块，重复截图合并。补充了边界、返回值与浅拷贝说明。方法定义可核对 [Python官方列表教程](https://docs.python.org/zh-cn/3/tutorial/datastructures.html)。

![image.png](references/notion/018.png)

### section5集合

根据原图整理集合的增删、差集、合并、长度与遍历；补充创建集合、存在性判断及常用集合运算。代码块彼此独立。

#### 一、集合的特点与创建

`set` 是可变、元素不重复的集合，不保证插入顺序，不支持下标和切片。元素必须可哈希：数字、字符串及元素均可哈希的元组可以作为元素，列表、字典和可变集合不能直接作为元素。

```py
numbers = {1, 2, 2, 3}
print(sorted(numbers))            # 输出：[1, 2, 3]
print(len(numbers))               # 输出：3
print(type(set()).__name__)        # 输出：set
print(type({}).__name__)           # 输出：dict
print(sorted(set([3, 1, 3, 2])))    # 输出：[1, 2, 3]
print(sorted(set("hello")))        # 输出：['e', 'h', 'l', 'o']
```

空集合使用 `set()`，`{}` 创建空字典。案例用 `sorted()` 转为有序列表展示结果，集合本身仍没有顺序保证；不同类型混合时可能无法排序。

#### 二、`add()`：添加一个元素

语法为 `s.add(element)`，直接修改集合，返回 `None`。添加已有元素时，集合不增加重复项。

```py
my_set = {"Hello", "world"}
result = my_set.add("itheima")
my_set.add("itheima")
print(sorted(my_set))  # 输出：['Hello', 'itheima', 'world']
print(result)          # 输出：None
```

补充：`update()` 可以逐个加入可迭代对象里的元素。`add()` 添加整个对象，`update()` 逐个读取其中的元素。

```py
numbers = {1}
numbers.update([2, 3, 3])
print(sorted(numbers))  # 输出：[1, 2, 3]
letters = {"x"}
letters.update("ab")
print(sorted(letters))  # 输出：['a', 'b', 'x']
words = {"x"}
words.add("ab")
print(sorted(words))    # 输出：['ab', 'x']
```

#### 三、`remove()` 与 `discard()`：删除指定元素

`remove(x)` 删除已有元素；不存在时抛出 `KeyError`。补充的 `discard(x)` 在元素不存在时保持集合不变，不抛出该异常。两者都修改原集合并返回 `None`。

```py
my_set = {"Hello", "world", "itheima"}
my_set.remove("Hello")
print(sorted(my_set))   # 输出：['itheima', 'world']
my_set.discard("missing")
print(sorted(my_set))   # 输出：['itheima', 'world']
try:
    my_set.remove("missing")
except KeyError as error:
    print(type(error).__name__)  # 输出：KeyError
```

#### 四、`pop()`：移除并返回任意一个元素

`s.pop()` 不接收下标。它返回并移除任意一个元素，没有随机抽样的保证；空集合调用会抛出 `KeyError`。多元素集合不能预先写死取出的值。

```py
numbers = {10, 20, 30}
before = numbers.copy()
removed = numbers.pop()
print(removed in before)   # 输出：True
print(removed in numbers)  # 输出：False
print(len(numbers))       # 输出：2
print(numbers == before - {removed})  # 输出：True
```

#### 五、`clear()`：清空集合

`s.clear()` 删除全部元素，返回 `None`。清空后的集合显示为 `set()`。

```py
my_set = {1, 2, 3}
result = my_set.clear()
print(my_set)       # 输出：set()
print(len(my_set))  # 输出：0
print(result)       # 输出：None
```

#### 六、`difference()`：得到差集

`a.difference(b)` 或 `a - b` 返回“在a中且不在b中”的新集合，a、b均保持不变。差集有方向，交换两侧通常会改变结果。

```py
set1 = {1, 2, 3}
set2 = {1, 5, 6}
set3 = set1.difference(set2)
print(sorted(set3))         # 输出：[2, 3]
print(sorted(set1))         # 输出：[1, 2, 3]
print(sorted(set2))         # 输出：[1, 5, 6]
print(sorted(set2 - set1))  # 输出：[5, 6]
```

#### 七、`difference_update()`：在原集合中删除交叠元素

`a.difference_update(b)` 在a中移除也出现在b中的元素；a变为原来的 `a - b`，b保持不变，返回值为 `None`。集合运算符写法为 `a -= b`。

```py
set1 = {1, 2, 3}
set2 = {1, 5, 6}
result = set1.difference_update(set2)
print(sorted(set1))  # 输出：[2, 3]
print(sorted(set2))  # 输出：[1, 5, 6]
print(result)        # 输出：None
```

#### 八、`union()`：得到并集

`a.union(b)` 或 `a | b` 得到包含两侧所有元素的新集合，重复元素只保留一个，原集合保持不变。补充的 `update()` 将合并结果直接写回原集合。

```py
set1 = {1, 2, 3}
set2 = {1, 5, 6}
merged = set1.union(set2)
print(sorted(merged))   # 输出：[1, 2, 3, 5, 6]
print(sorted(set1))     # 输出：[1, 2, 3]
print(sorted(set2))     # 输出：[1, 5, 6]
set1.update(set2)
print(sorted(set1))     # 输出：[1, 2, 3, 5, 6]
```

#### 九、`len()`、`in` 与遍历

`len(s)` 返回去重后的元素数量；`x in s`、`x not in s` 判断是否存在。`for` 可直接遍历集合；需要固定展示顺序时先排序。

```py
numbers = {3, 1, 2, 2}
print(len(numbers))       # 输出：3
print(2 in numbers)       # 输出：True
print(9 not in numbers)   # 输出：True
visited = []
for element in sorted(numbers):
    visited.append(element)
print(visited)            # 输出：[1, 2, 3]
```

集合不能用 `s[i]` 按下标遍历。`while` 仍可配合非空判断与 `pop()` 使用，但会消耗集合内容。

```py
numbers = {1, 2, 3}
taken = []
while numbers:
    taken.append(numbers.pop())
print(sorted(taken))  # 输出：[1, 2, 3]
print(numbers)        # 输出：set()
```

#### 十、补充：交集、对称差、子集与互斥

交集为双方共有元素；对称差为仅在其中一方出现的元素；子集表示一方所有元素都包含在另一方中；互斥表示没有公共元素。

```py
a = {1, 2, 3}
b = {3, 4}
print(sorted(a.intersection(b)))          # 输出：[3]
print(sorted(a & b))                      # 输出：[3]
print(sorted(a.symmetric_difference(b)))  # 输出：[1, 2, 4]
print(sorted(a ^ b))                      # 输出：[1, 2, 4]
print({1, 2}.issubset(a))                  # 输出：True
print(a.issuperset({1, 2}))                # 输出：True
print(a.isdisjoint({8, 9}))                # 输出：True
```

#### 十一、综合案例：课程选课名单

同名字符串在此练习中表示同一个人，用集合去重后，求共同选课、全部选课和只选Python的人。

```py
python_students = {"小林", "小王", "小林", "小陈"}
c_students = {"小王", "小李"}
print(len(python_students))              # 输出：3
print(sorted(python_students & c_students)) # 输出：['小王']
print(len(python_students | c_students)) # 输出：4
print(sorted(python_students - c_students)) # 输出：['小林', '小陈']
```

`add`、`update`、`remove`、`discard`、`clear`、`difference_update` 直接修改集合并返回 `None`；`pop` 修改集合并返回取出的元素；`difference`、`union`、`intersection`、`symmetric_difference` 返回新集合。

#### 十二、四种集合运算（课件 5.5.4）

用 `A = {1, 2, 3}` 与 `B = {3, 4}` 演示。下表用花括号表示集合，元素的显示顺序可能变化。

| 运算 | 写法 | 保留哪些元素 | 示例结果 |
| --- | --- | --- | --- |
| 交集 | `A & B` | 两边都有 | `{3}` |
| 并集 | `A \| B` | 至少一边有 | `{1, 2, 3, 4}` |
| 差集 | `A - B` | `A` 有且 `B` 没有 | `{1, 2}` |
| 对称差 | `A ^ B` | 恰好一边有 | `{1, 2, 4}` |

```py
A = {1, 2, 3}
B = {3, 4}
print(sorted(A & B))  # 输出：[3]
print(sorted(A | B))  # 输出：[1, 2, 3, 4]
print(sorted(A - B))  # 输出：[1, 2]
print(sorted(B - A))  # 输出：[4]
print(sorted(A ^ B))  # 输出：[1, 2, 4]
```

差集要看左右顺序。四个运算符都生成新集合。示例用 `sorted()` 将结果转成有序列表，方便核对。

集合语义可查阅 [Python 官方集合文档](https://docs.python.org/zh-cn/3/library/stdtypes.html#set-types-set-frozenset)。下方保留课堂原图。

![image.png](references/notion/019.png)

![image.png](references/notion/020.png)

![image.png](references/notion/021.png)

![image.png](references/notion/022.png)

![image.png](references/notion/023.png)

![image.png](references/notion/024.png)

![image.png](references/notion/025.png)

![image.png](references/notion/026.png)

![image.png](references/notion/027.png)

### 字典

#### 一、键值对与嵌套字典

字典用键查找值。键唯一且需要可哈希，例如字符串、整数。值可使用不同类型，也可以是另一个字典。整数键按键值查找，例如 `{10: "A"}[10]` 得到 `"A"`。

```py
stu_score_dict = {
    "王力鸿": {"语文": 77, "数学": 66, "英语": 33},
    "周杰轮": {"语文": 88, "数学": 86, "英语": 55},
    "林俊节": {"语文": 99, "数学": 96, "英语": 66},
}
print(stu_score_dict["周杰轮"])            # 输出：{'语文': 88, '数学': 86, '英语': 55}
print(stu_score_dict["周杰轮"]["数学"])     # 输出：86
print(len(stu_score_dict))                # 输出：3
```

`len()` 只统计当前这层的键值对。`d[key]` 查找不存在的键会抛出 `KeyError`；允许缺失时可用 `d.get(key, 默认值)`。

#### 二、新增、更新、删除和清空

`d[key] = value` 会写入键值对，已有键的值会被覆盖。`d.pop(key)` 删除指定键并返回原值；键缺失且没有提供默认值时会抛出 `KeyError`。`d.clear()` 清空字典并返回 `None`。

```py
my_dict = {"周杰轮": 99, "林俊节": 88, "张学油": 77}
my_dict["张信哲"] = 66
print(my_dict)                              # 输出：{'周杰轮': 99, '林俊节': 88, '张学油': 77, '张信哲': 66}
my_dict["周杰轮"] = 33
print(my_dict["周杰轮"])                    # 输出：33
score = my_dict.pop("周杰轮")
print(score, my_dict)                       # 输出：33 {'林俊节': 88, '张学油': 77, '张信哲': 66}
print(my_dict.get("周杰轮", "缺考"))        # 输出：缺考
print(my_dict.pop("不存在", None))          # 输出：None
print(my_dict.clear(), my_dict)             # 输出：None {}
```

#### 三、遍历字典与统计键值对

`d.keys()` 返回键的视图。直接遍历 `d` 也逐个得到键；同时需要键与值时，用 `d.items()` 解包。字典按插入顺序迭代。`while` 也可配合迭代器使用；按 `d[i]` 递增索引只会查找整数键。

```py
my_dict = {"周杰轮": 99, "林俊节": 88, "张学油": 77}
print(list(my_dict.keys()))                 # 输出：['周杰轮', '林俊节', '张学油']
print(list(my_dict))                        # 输出：['周杰轮', '林俊节', '张学油']
print([my_dict[key] for key in my_dict])     # 输出：[99, 88, 77]
print(len(my_dict))                         # 输出：3
for name, score in my_dict.items():
    print(name, score)
# 输出：周杰轮 99
# 输出：林俊节 88
# 输出：张学油 77
```

![image.png](references/notion/028.png)

![image.png](references/notion/029.png)

![image.png](references/notion/030.png)

![image.png](references/notion/031.png)

![image.png](references/notion/032.png)

![image.png](references/notion/033.png)

![IMG_1518.heic](references/notion/034.jpg)

![IMG_1517.heic](references/notion/035.jpg)

![IMG_1516.heic](references/notion/036.jpg)

![image.png](references/notion/037.png)

![image.png](references/notion/038.png)

![image.png](references/notion/039.png)

![image.png](references/notion/040.png)
