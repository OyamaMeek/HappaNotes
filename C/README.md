# C 语言笔记

## 目录

- [Notion 课堂笔记](#notion-课堂笔记)
  - [数值、数据类型、输入输出与常用函数](#character1)
  - [自增与自减](#递增)
  - [运算符和表达式](#character2)
- [2026-12-04 复习笔记](#c-语言复习笔记2026-12-04)

## Notion 课堂笔记

[Notion 原页](https://app.notion.com/p/39a867d026d98085bf78daf357a53c5a?pvs=204)

### character1

#### C语言程序设计笔记：数值、数据类型、输入输出与常用函数

根据 `261024` 中的课堂照片及 `printf scanf notes.md` 整理，补充理解方法、适用条件和小案例。各节案例相互独立，可以按节练习。

##### <b>阅读与运行</b>

- 数值表示 → 数据类型 → `printf` → `scanf` → 字符读写 → 库函数。
- 第3—5项为手算案例；其余每项提供完整C程序。程序统一采用 `int main(void)`，代码中的标点使用英文半角。
- 将某一个C代码块保存为 `example.c`，在支持C17的Clang或GCC环境中编译：

```txt
cc -std=c17 -Wall -Wextra -Wpedantic example.c -o example -lm
./example
```

使用数学函数时，部分系统需要把 `-lm` 放在源文件或目标文件后面；IDE中则选择C项目并配置相应数学库。不要把多个含 `main` 的代码块直接拼在一起。

输入案例默认使用题目所示、处于目标类型范围内的数据。`scanf` 的返回值检查能发现匹配失败，不能可靠处理所有数值越界；需要接受任意外部文本时，应使用 `fgets` 配合 `strtol`、`strtod` 等做完整校验。

文中标注“本机示例”的结果与当前macOS ARM64环境有关；类型大小、浮点尾数、指数位数和随机序列可能因实现而异。

##### <b>一、数值在计算机中的表示</b>

###### <b>01. 二进制、八进制、十进制与十六进制</b>

进制决定每一位的权值。例如二进制 `1101` 表示 `1×8 + 1×4 + 0×2 + 1 = 13`。

<b>进制可用数字C17整数常量写法表示的十进制值</b>十进制0—9`13`13八进制0—7`015`13十六进制0—9、a—f或A—F`0xD`13

<b>小案例：同一个数的三种写法。</b>

```txt
#include <stdio.h>
int main(void)
{
    printf("%d %d %d\n", 13, 015, 0xD);
    return 0;
}
```

<b>输出：</b>

```txt
13 13 13
```

以 `0` 开头的整数常量按八进制解释，因此不要把十进制8写成 `08`。这里使用的C17不包含标准的 `0b` 二进制常量语法。

###### <b>02. 定点与浮点</b>

定点表示约定小数点的位置；例如“以分为单位的整数”隐含两位小数。浮点表示通过有效数字和指数表达数值，适合表示较大范围的实数。

<b>小案例：同一价格的两种存法。</b>

```txt
#include <stdio.h>
int main(void)
{
    int cents = 1234;
    double price = 12.34;
    printf("%d.%02d\n", cents / 100, cents % 100);
    printf("%.2f\n", price);
    return 0;
}
```

<b>输出：</b>

```txt
12.34
12.34
```

`double` 通常不能精确存储 `12.34` 这样的十进制小数；`%.2f` 只控制显示的小数位数。这个整数案例限定为非负的分值。

###### <b>03. 原码：符号位与绝对值</b>

在课堂的8位原码模型中，最高位表示符号：0为正、1为负；其余7位表示绝对值。

<b>小案例：写出 +5、−5 和零的原码。</b>

<b>数值8位原码理解</b>+5`00000101`正号0，加上5的二进制−5`10000101`负号1，加上5的二进制+0`00000000`正零−0`10000000`负零

该模型范围为 −127—127，有两种零的编码。这里讨论的是整数编码模型，不是在说明C浮点数的位结构。

###### <b>04. 反码：负数的数值位取反</b>

正数反码与原码相同；负数保持符号位为1，把原码的其余位逐位取反。

<b>小案例：求 −5 的8位反码。</b>

<b>步骤结果</b>+5的原码`00000101`−5的原码`10000101`−5的反码`11111010`

原码的负零 `10000000` 对应反码 `11111111`，所以8位反码模型同样有两种零，范围同样为 −127—127。

###### <b>05. 补码：负数反码加1</b>

在8位补码模型中，正数编码不变；负数的反码加1。也可以把 −x 的编码理解为 `256 − x`，计算结果保留8位。

<b>小案例：求 −5、−1 和最小值的补码。</b>

<b>数值计算8位补码</b>−5`11111010 + 111111011`−1`11111110 + 111111111`−128`256 − 128 = 12810000000`0零只有一个编码`00000000`

8位补码的范围是 −128—127。一般n位补码范围为 <b>−2\^(n−1) 至 2\^(n−1)−1</b>。

现代常见机器的有符号整数使用补码；C17仍允许其他表示。讨论具体编码前要说明位数和模型。补码硬件也不意味着C中有符号整数溢出合法，例如不能用 `INT_MAX + 1` 推断标准C程序结果。

##### <b>二、数据类型与存储空间</b>

###### <b>06. 整型：short、int、long、long long</b>

整型存储整数，可加 `signed` 或 `unsigned`。`short` 等价于 `short int`，`long` 等价于 `long int`。未写符号修饰的 `int` 是有符号类型。

<b>小案例：选择类型并按对应格式输出。</b>

```txt
#include <stdio.h>
int main(void)
{
    short small = 12;
    int count = 100;
    long distance = 100000L;
    long long population = 8000000000LL;
    unsigned int score = 95U;
    printf("%hd %d %ld %lld %u\n", small, count, distance, population, score);
    return 0;
}
```

<b>输出：</b>

```txt
12 100 100000 8000000000 95
```

`L`、`LL`、`U` 是常量后缀。类型名表达范围和用途，具体占用字节数需要查询。

###### <b>07. sizeof：查询类型或对象的大小</b>

`sizeof` 是运算符，返回大小，单位为C的字节，结果类型是 `size_t`，使用 `%zu` 输出。写法包括 `sizeof(int)`、`sizeof a`。

<b>小案例：检查本机的类型大小。</b>

```txt
#include <stdio.h>
#include <limits.h>
int main(void)
{
    int a = 10;
    printf("%zu %zu %zu %zu\n", sizeof(char), sizeof(short), sizeof(int), sizeof(long));
    printf("%zu %zu %zu\n", sizeof a, sizeof(float), sizeof(double));
    printf("CHAR_BIT=%d\n", CHAR_BIT);
    return 0;
}
```

<b>本机输出示例：</b>

```txt
1 2 4 8
4 4 8
CHAR_BIT=8
```

标准保证 `sizeof(char) == 1`，一个C字节含多少位由 `CHAR_BIT` 给出。课件中VC++6.0的 `long` 为4字节；当前机器为8字节，不能把课件表格当作所有平台的规定。

###### <b>08. 整数范围与无符号整数</b>

用 `<limits.h>` 中的 `INT_MIN`、`INT_MAX`、`UINT_MAX` 查询实际范围。n个值位的无符号整数范围为0—2\^n−1。

<b>小案例：打印范围，观察无符号整数的循环运算。</b>

```txt
#include <stdio.h>
#include <limits.h>
int main(void)
{
    unsigned int u = UINT_MAX;
    printf("%d %d\n", INT_MIN, INT_MAX);
    printf("%u %u\n", u, u + 1U);
    return 0;
}
```

<b>本机输出示例：</b>

```txt
-2147483648 2147483647
4294967295 0
```

无符号运算按最大值加1取模；有符号整数超出范围属于未定义行为。不要混淆这两条规则。

###### <b>09. float与double：精度和显示</b>

`float` 是单精度浮点类型，`double` 是双精度浮点类型。常见实现分别约有6—7位、15—16位十进制有效数字；有效数字不同于小数位数。可用 `<float.h>` 中的宏查询实现特征。

<b>小案例：比较同一个十进制数的存储误差。</b>

```txt
#include <stdio.h>
int main(void)
{
    float f = 567.789f;
    double d = 567.789;
    printf("%.6f\n%.6f\n%.3f\n", f, d, f);
    return 0;
}
```

<b>本机输出示例：</b>

```txt
567.789001
567.789000
567.789
```

小数常量默认是 `double`，后缀 `f` 表示 `float`。增加输出位数不能增加原数的精度；改成 `double` 也不保证十进制小数精确存储。

###### <b>10. char与字符串</b>

`'A'` 是字符常量，`"A"` 是字符串字面量。字符串的末尾包含结束标记 `'\0'`，所以存储 `"ABC"` 至少需要4个 `char`。

<b>小案例：查看字符、编码值和字符串长度占位。</b>

```txt
#include <stdio.h>
int main(void)
{
    char c = 'A';
    char word[] = "ABC";
    printf("%c %d %s %zu\n", c, (unsigned char)c, word, sizeof word);
    return 0;
}
```

<b>ASCII兼容环境输出：</b>

```txt
A 65 ABC 4
```

`65` 来自ASCII兼容字符集，C标准不要求所有机器都采用ASCII。写字符时优先使用 `'A'`。一个 `char` 通常不能存放一个完整的UTF-8汉字。

###### <b>11. 数组、结构体、共用体、枚举、指针与void</b>

先认识课件列出的类型用途，后续课程再展开细节。

<b>类型用途案例中的写法</b>数组顺序保存多个同类型元素`int scores[2]`结构体把多个字段组合为一个对象`struct Student`共用体多个成员共享一块存储空间`union Value`枚举为整数值命名`enum State`指针保存对象或函数的地址`int *p`void表示不返回值等情形`void greet(void)`

<b>小案例：每种类型各用一次。</b>

```txt
#include <stdio.h>
struct Student { int score; };
union Value { int number; double real; };
enum State { REST, STUDY };
void greet(void) { puts("hello"); }
int main(void)
{
    int scores[2] = {80, 90};
    struct Student student = {95};
    union Value value = {.number = 7};
    enum State state = STUDY;
    int *p = &scores[0];
    greet();
    printf("%d %d %d %d %d\n", *p, scores[1], student.score, value.number, state);
    return 0;
}
```

<b>输出：</b>

```txt
hello
80 90 95 7 1
```

结构体成员各自保存值；共用体示例只写入并读取 `number` 成员。枚举默认从0依次增加。指针用 `&` 取得地址，用 `*` 访问指向的对象。

###### <b>12. 程序入口、头文件与返回值</b>

`#include <stdio.h>` 引入标准输入输出函数的声明。`main` 是常见宿主环境下的程序入口，返回0表示成功结束。`int main(void)` 中的 `void` 表示没有参数。

<b>小案例：输出一句话。</b>

```txt
#include <stdio.h>
int main(void)
{
    printf("Hello, C!\n");
    return 0;
}
```

<b>输出：</b>

```txt
Hello, C!
```

`\n` 表示换行。课堂照片中的 `void main()` 不作为本笔记的可移植程序入口写法。

##### <b>三、printf：格式化输出</b>

基本形式为 `printf("格式控制串", 表达式列表)`。格式说明必须匹配传入值的类型。普通文字原样输出，一个转换说明通常对应一个值；`%%` 不消耗参数。

###### <b>13. %d与%i：输出十进制整数</b>

在 `printf` 中，`%d` 和 `%i` 的作用相同，均输出 `int` 的十进制形式。

<b>小案例：输出正负整数。</b>

```txt
#include <stdio.h>
int main(void)
{
    printf("%d %i\n", 567, -42);
    return 0;
}
```

<b>输出：</b>

```txt
567 -42
```

###### <b>14. %u、%o、%x、%X：输出无符号整数</b>

这四种转换对应 `unsigned int`，分别输出十进制、八进制、小写十六进制和大写十六进制。

<b>小案例：同一个无符号整数换进制输出。</b>

```txt
#include <stdio.h>
int main(void)
{
    unsigned int n = 255U;
    printf("%u %o %x %X\n", n, n, n, n);
    return 0;
}
```

<b>输出：</b>

```txt
255 377 ff FF
```

变量中保存的值没有改变，改变的是输出形式。写示例时直接使用 `unsigned int`，保持类型与格式一致。

###### <b>15. %c与%s：字符与字符串输出</b>

`%c` 输出一个字符；`%s` 从字符指针指向的位置开始输出，直到遇到 `'\0'`。

<b>小案例：输出等级和姓名。</b>

```txt
#include <stdio.h>
int main(void)
{
    char grade = 'A';
    char name[] = "Alice";
    printf("%c %s\n", grade, name);
    return 0;
}
```

<b>输出：</b>

```txt
A Alice
```

`%s` 要求可读取且正确终止的字符串；不能把单个字符值作为字符串地址传入。

###### <b>16. %f、%e、%E：小数与科学计数法</b>

`%f` 默认输出6位小数；`%e`、`%E` 使用指数形式，默认在小数点后输出6位数字，指数标记分别为 `e`、`E`。

<b>小案例：同一实数的三种显示。</b>

```txt
#include <stdio.h>
int main(void)
{
    double x = 12.5;
    printf("%f\n%e\n%E\n", x, x, x);
    return 0;
}
```

<b>本机输出示例：</b>

```txt
12.500000
1.250000e+01
1.250000E+01
```

`float` 传给 `printf` 时会提升为 `double`，所以两者都用 `%f` 输出。指数 `e+01` 表示乘以10的一次方。

###### <b>17. %g：按有效数字选择表示形式</b>

`%g` 默认保留6位有效数字，并删除小数部分不必要的末尾零。它依据十进制指数和指定精度选择小数或指数形式，不能简单理解为比较两个字符串谁更短。

<b>小案例：观察有效数字与指数形式。</b>

```txt
#include <stdio.h>
int main(void)
{
    printf("%g\n%.4g\n%.4g\n", 12.5000, 12340.0, 0.00001234);
    return 0;
}
```

<b>本机输出示例：</b>

```txt
12.5
1.234e+04
1.234e-05
```

精度为P时，转换所用十进制指数小于−4或大于等于P时使用指数形式；否则使用小数形式。为避免临界舍入干扰，案例使用的指数切换值远离边界。

###### <b>18. %%：输出百分号</b>

格式串中的 `%` 有特殊含义，输出它本身要写 `%%`。

<b>小案例：输出完成比例。</b>

```txt
#include <stdio.h>
int main(void)
{
    printf("完成：%d%%\n", 80);
    return 0;
}
```

<b>输出：</b>

```txt
完成：80%
```

###### <b>19. 字段宽度、左对齐与补零</b>

`%5d` 指定最小字段宽度5，默认左侧补空格；`%-5d` 左对齐；`%05d` 左侧补零。宽度不足时会完整输出数值，不截断。

<b>小案例：用方括号看清填充位置。</b>

```txt
#include <stdio.h>
int main(void)
{
    printf("[%5d][%-5d][%05d][%2d]\n", 42, 42, 42, 1234);
    return 0;
}
```

<b>输出：</b>

```txt
[   42][42   ][00042][1234]
```

- 与 `0` 一起使用时，`0` 标志不起作用。字段宽度按输出内容计算，负号和小数点也占位置。

###### <b>20. 精度：小数位、有效数字与字符串上限</b>

精度的含义随转换符变化：`%.2f` 为两位小数，`%.3e` 为科学计数法小数点后3位，`%.4g` 为4位有效数字，`%.3s` 最多输出3字节，`%.4d` 至少输出4位数字。

<b>小案例：比较四种精度。</b>

```txt
#include <stdio.h>
int main(void)
{
    printf("%.2f %.3e %.4d %.3s\n", 3.14159, 12.5, 42, "ABCDE");
    return 0;
}
```

<b>本机输出示例：</b>

```txt
3.14 1.250e+01 0042 ABC
```

`%8.2f` 中8是最小总宽度，2是小数位数。字符串精度按字节限制，截断UTF-8文本时可能切断一个汉字；此处案例仅使用英文字符。

###### <b>21. +与#：显示正号和进制前缀</b>

`%+d` 给非负有符号数加上 `+`；`%#o` 使用八进制前导0；`%#x`、`%#X` 为非零十六进制数显示 `0x`、`0X` 前缀。

<b>小案例：让进制更容易辨认。</b>

```txt
#include <stdio.h>
int main(void)
{
    printf("%+d %+d %#o %#x %#X\n", 42, -42, 65U, 255U, 255U);
    return 0;
}
```

<b>输出：</b>

```txt
+42 -42 0101 0xff 0XFF
```

`#` 还有浮点输出方面的用途，例如 `%#g` 保留末尾零；本次进制案例关注课件中的八进制和十六进制用法。

###### <b>22. 长度修饰符：h、l、ll、L与z</b>

<b>对象类型输出示例格式</b>`short%hdlong` / `unsigned long%ld` / `%lulong long%llddouble`，以及提升后的 `float%flong double%Lfsize_t%zu`

<b>小案例：输出几种不同长度的值。</b>

```txt
#include <stdio.h>
int main(void)
{
    short a = 12;
    long b = 123456L;
    long long c = 8000000000LL;
    long double x = 1.25L;
    printf("%hd %ld %lld %.2Lf %zu\n", a, b, c, x, sizeof b);
    return 0;
}
```

<b>本机输出示例：</b>

```txt
12 123456 8000000000 1.25 8
```

在现代标准C的 `printf` 中，`%lf` 与 `%f` 作用相同；大写 `L` 才用于 `long double`。`scanf` 的 `%f` 与 `%lf` 必须严格区分，见第26项。

##### <b>四、scanf：格式化输入</b>

基本形式为 `scanf("格式控制串", 地址列表)`。它按格式从标准输入中读取文本，将转换结果写入指定对象，并返回成功赋值的项目数。交互式终端通常按回车后才送出一行，但 `scanf` 本身不保证读完整行，也可以从文件或管道读取。

###### <b>23. 地址参数与返回值检查</b>

普通标量变量通常用 `&` 传递地址。读取两个项目时，应检查返回值是否为2；匹配失败时不要继续使用尚未赋值的变量。

<b>小案例：读取年龄和分数。</b>

```txt
#include <stdio.h>
int main(void)
{
    int age;
    double score;
    int count = scanf("%d %lf", &age, &score);
    if (count != 2) {
        printf("输入失败，成功赋值%d项\n", count);
        return 1;
    }
    printf("%d %.1f\n", age, score);
    return 0;
}
```

<b>输入：</b> `18 95.5`

<b>输出：</b>

```txt
18 95.5
```

输入 `18 abc` 时返回1，输出“输入失败，成功赋值1项”。第一项就不匹配时返回0；在第一次转换完成前遇到输入结束或读取错误时返回 `EOF`。`EOF` 是负的宏值，不能把它固定写成−1。

###### <b>24. %d与%i：输入时的进制差别</b>

`%d` 按十进制读取；`%i` 自动识别十进制、前导0的八进制和前导 `0x` 的十六进制。

<b>小案例：三种写法读入相同的值。</b>

```txt
#include <stdio.h>
int main(void)
{
    int a, b, c, d;
    if (scanf("%d %i %i %i", &a, &b, &c, &d) != 4) return 1;
    printf("%d %d %d %d\n", a, b, c, d);
    return 0;
}
```

<b>输入：</b> `42 255 0377 0xff`

<b>输出：</b>

```txt
42 255 255 255
```

用 `%i` 读 `08` 时，会先读到合法的八进制0，字符 `8` 留给后续读取；不要认为一次转换成功就证明整个输入字段完全合法。

###### <b>25. %o、%x与%u：读取无符号整数</b>

`%o` 按八进制转换，`%x` 按十六进制转换，`%u` 按十进制转换；接收对象均为 `unsigned int`，参数类型为 `unsigned int *`。

<b>小案例：分别读取三种表示。</b>

```txt
#include <stdio.h>
int main(void)
{
    unsigned int o, x, u;
    if (scanf("%o %x %u", &o, &x, &u) != 3) return 1;
    printf("%u %u %u\n", o, x, u);
    return 0;
}
```

<b>输入：</b> `17 ff 567`

<b>输出：</b>

```txt
15 255 567
```

`%o` 输入的前导0可省略，`%x` 输入的 `0x` 可省略。`%u` 并不负责拒绝负号；要求输入非负时仍须另行验证文本与范围。

###### <b>26. %f、%lf与长度修饰：地址类型必须匹配</b>

<b>对象类型scanf格式参数类型</b>`short%hdshort *long%ldlong *long long%lldlong long *float%f`，也可用 `%e`、`%gfloat *double%lf`，也可用 `%le`、`%lgdouble *long double%Lflong double *`

<b>小案例：读入不同长度的整数与实数。</b>

```txt
#include <stdio.h>
int main(void)
{
    short a;
    long b;
    long long c;
    float f;
    double d;
    long double ld;
    if (scanf("%hd %ld %lld %f %lf %Lf", &a, &b, &c, &f, &d, &ld) != 6) return 1;
    printf("%hd %ld %lld %.2f %.2f %.2Lf\n", a, b, c, f, d, ld);
    return 0;
}
```

<b>输入：</b> `12 123456 8000000000 3.14 1.5e2 1.25`

<b>输出：</b>

```txt
12 123456 8000000000 3.14 150.00 1.25
```

输入浮点数时，`%f`、`%e`、`%g` 都能识别小数或指数形式。`scanf` 写入调用者的对象，地址不会因为可变参数而自动变成另一种指针类型。

###### <b>27. %c与前导空白：是否跳过空格和换行</b>

`%c` 默认读取一个字符，包括空格、TAB或换行。格式串中的空白表示跳过任意数量的输入空白，因此 `" %c"` 可以跳过前一次输入留下的换行。

<b>小案例：先读整数，再读一个非空白字符。</b>

```txt
#include <stdio.h>
int main(void)
{
    int n;
    char c;
    if (scanf("%d", &n) != 1) return 1;
    if (scanf(" %c", &c) != 1) return 1;
    printf("%d %c\n", n, c);
    return 0;
}
```

<b>输入：</b> `42`，按回车，再输入 `Z`。

<b>输出：</b>

```txt
42 Z
```

如果题目要求读取空格字符，就使用 `%c`。不要在交互输入格式末尾随手添加空格或 `\n`，例如 `"%d\n"` 可能继续等待下一个非空白字符。

###### <b>28. %s：读取一个单词并限制宽度</b>

`%s` 先跳过空白，再读取连续非空白字符，末尾自动添加 `'\0'`。字符数组作为参数时通常自动转换为首元素指针，无需再加 `&`。

<b>小案例：用8字节数组安全容纳最多7个输入字节。</b>

```txt
#include <stdio.h>
int main(void)
{
    char word[8];
    if (scanf("%7s", word) != 1) return 1;
    printf("%s\n", word);
    return 0;
}
```

<b>输入：</b> `hello world`

<b>输出：</b>

```txt
hello
```

`world` 仍留在输入流中。输入 `abcdefghij` 时，本次最多读走 `abcdefg`，其余字符留待后续读取。需要读取包含空格的一整行时，使用 `fgets`。

###### <b>29. 普通字符必须匹配，空白有特殊规则</b>

格式串中的逗号、连字符等普通字符必须与输入相同；格式串中的空白可以匹配输入中的零个或多个空白字符。`%d` 等大多数转换会自行跳过前导空白，`%c` 不会。

<b>小案例：用连字符读取日期。</b>

```txt
#include <stdio.h>
int main(void)
{
    int year, month, day;
    if (scanf("%d-%d-%d", &year, &month, &day) != 3) return 1;
    printf("%04d/%02d/%02d\n", year, month, day);
    return 0;
}
```

<b>输入：</b> `2026-10-24`

<b>输出：</b>

```txt
2026/10/24
```

输入 `2026/10/24` 时，第二个字符格式匹配失败，返回值为1。这个案例演示格式匹配，不验证日期在日历中是否存在。

###### <b>30. 输入宽度m：限制本次转换读取的字符数</b>

输入宽度指定最多读取的字符数，不是必须读取的位数；数值转换跳过的前导空白不计入宽度。符号、小数点等若属于转换字段，会计入宽度。

<b>小案例：拆开连续的年月日数字。</b>

```txt
#include <stdio.h>
int main(void)
{
    int year, month, day;
    if (scanf("%4d%2d%2d", &year, &month, &day) != 3) return 1;
    printf("%d %d %d\n", year, month, day);
    return 0;
}
```

<b>输入：</b> `20090308`

<b>输出：</b>

```txt
2009 3 8
```

输入 `2009 3 8` 也能得到同样结果。`%2d` 允许只读一个数字，因此这个格式不能独立保证输入恰好是8位日期。

###### <b>31. %\*：读取但不赋值</b>

`scanf` 中的 `*` 表示赋值抑制：按照转换要求读取并消耗字符，不需要对应的地址参数，也不计入返回的成功赋值项数。

<b>小案例：读取前三位，跳过四位，再读取六字符浮点字段。</b>

```txt
#include <stdio.h>
int main(void)
{
    int k;
    float f;
    int count = scanf("%3d%*4d%6f", &k, &f);
    if (count != 2) return 1;
    printf("%d %.1f %d\n", k, f, count);
    return 0;
}
```

<b>输入：</b> `12345678765.43`

<b>输出：</b>

```txt
123 8765.4 2
```

实际拆分为 `123`、被跳过的 `4567`、`8765.4`；最后的 `3` 尚未读取。注意 `printf` 的 `*` 表示动态宽度或精度，含义不同。

###### <b>32. 输入流残留：前一次读取不会自动清空整行</b>

`scanf` 只读取满足当前格式所需的字符；未读部分可被后续 `scanf` 或 `getchar` 取得。数值转换遇到不属于该数值的字符时，也可能在本次成功后把它留下。

<b>小案例：读取整数后观察留下的换行。</b>

```txt
#include <stdio.h>
int main(void)
{
    int n;
    if (scanf("%d", &n) != 1) return 1;
    int next = getchar();
    if (next == EOF) return 1;
    printf("%d %d\n", n, next == '\n');
    return 0;
}
```

<b>输入：</b> `42`，然后按回车。

<b>输出：</b>

```txt
42 1
```

第二个1表示随后读到的是换行。如果输入为 `42 Z`，下一个字符就是空格。标准C没有用 `fflush(stdin)` 清空键盘输入的可移植用法。

##### <b>五、字符输入输出与库函数使用</b>

###### <b>33. getchar与putchar：一次读取、写出一个字符</b>

原型为 `int getchar(void)` 与 `int putchar(int c)`，头文件为 `<stdio.h>`。`getchar` 返回读取的字节值，或在输入结束、出错时返回 `EOF`；应先用 `int` 保存并检查。

<b>小案例：按顺序读入并原样输出三个字符。</b>

```txt
#include <stdio.h>
int main(void)
{
    for (int i = 0; i < 3; ++i) {
        int c = getchar();
        if (c == EOF) return 1;
        if (putchar(c) == EOF) return 1;
    }
    if (putchar('\n') == EOF) return 1;
    return 0;
}
```

<b>输入：</b> `abc`

<b>输出：</b>

```txt
abc
```

输入 `a b` 时三个字符分别是 `'a'`、空格、`'b'`，输出也包含空格。交互输入通常需要按回车发送；读写UTF-8汉字时需要考虑多个字节，不能把一次 `getchar` 当作读取一个汉字。

###### <b>34. 库函数、头文件与函数原型</b>

函数原型说明参数类型和返回类型。例如 `double cos(double x)` 接收一个 `double` 并返回一个 `double`。使用标准库函数前包含对应头文件，由编译器检查调用；不需要手写库函数原型。

<b>头文件本次用到的功能</b>`<stdio.h>printf`、`scanf`、`getchar`、`putchar<math.h>sqrt`、`fabs`、`pow`、`exp`、`sin`、`cos<ctype.h>tolower`、`isalpha`、`isupper`、`isdigit`、`isalnum<stdlib.h>rand`、`srand`、`abs<time.h>time`、`time_t`

<b>小案例：包含声明后调用cos。</b>

```txt
#include <stdio.h>
#include <math.h>
int main(void)
{
    double result = cos(0.0);
    printf("%.1f\n", result);
    return 0;
}
```

<b>输出：</b>

```txt
1.0
```

函数名区分大小写，标准平方根函数写作 `sqrt`。头文件提供声明，链接步骤负责找到函数实现。

##### <b>六、常用数学函数</b>

本章函数使用 `<math.h>`。以下原型均是接收或返回 `double` 的版本；参数必须满足相应定义域，数值也可能超出可表示范围。

###### <b>35. sqrt：平方根</b>

原型：`double sqrt(double x)`。在实数范围内要求 `x >= 0`。

<b>小案例：计算25的平方根。</b>

```txt
#include <stdio.h>
#include <math.h>
int main(void)
{
    double x;
    if (scanf("%lf", &x) != 1 || !isfinite(x) || x < 0.0) {
        puts("请输入有限非负数");
        return 1;
    }
    printf("%.2f\n", sqrt(x));
    return 0;
}
```

<b>输入：</b> `25`

<b>输出：</b>

```txt
5.00
```

输入 `-1` 时会报告“请输入有限非负数”，不会把负数直接交给 `sqrt`。

###### <b>36. fabs：浮点数的绝对值</b>

原型：`double fabs(double x)`。整型绝对值用 `<stdlib.h>` 中的 `abs(int)`，不要把浮点数交给 `abs` 后期待保留小数。

<b>小案例：比较浮点与整数绝对值。</b>

```txt
#include <stdio.h>
#include <math.h>
#include <stdlib.h>
int main(void)
{
    printf("%.3f %d\n", fabs(-123.456), abs(-12));
    return 0;
}
```

<b>输出：</b>

```txt
123.456 12
```

`abs` 的结果也必须能由 `int` 表示，因此不能用它求 `INT_MIN` 的可表示正值。

###### <b>37. pow：幂运算</b>

原型：`double pow(double x, double y)`，计算 x\^y。C中的 `^` 表示按位异或，不表示乘方。负底数配非整数指数不在通常实数幂的定义域内。

<b>小案例：计算2的3次方与2.2的3.5次方。</b>

```txt
#include <stdio.h>
#include <math.h>
int main(void)
{
    printf("%.0f %.4f\n", pow(2.0, 3.0), pow(2.2, 3.5));
    return 0;
}
```

<b>输出：</b>

```txt
8 15.7935
```

`pow` 返回浮点近似值，不能把它无条件视为精确整数算法。底数为0且指数不正时还需要特别考虑定义域和错误处理。

###### <b>38. exp：自然指数函数</b>

原型：`double exp(double x)`，计算 e\^x，其中e约为2.71828。

<b>小案例：计算e的0次方与1次方。</b>

```txt
#include <stdio.h>
#include <math.h>
int main(void)
{
    printf("%.1f %.6f\n", exp(0.0), exp(1.0));
    return 0;
}
```

<b>输出：</b>

```txt
1.0 2.718282
```

`exp(x)` 表示自然指数，`pow(10.0, x)` 表示10的x次方。较大的正参数可能导致结果溢出。

###### <b>39. sin与cos：参数使用弧度</b>

原型：`double sin(double x)`、`double cos(double x)`。角度转换公式为 <b>弧度 = 角度 × π / 180</b>。

<b>小案例：计算60°的正弦和余弦。</b>

```txt
#include <stdio.h>
#include <math.h>
int main(void)
{
    const double pi = 3.14159265358979323846;
    double radians = 60.0 * pi / 180.0;
    printf("%.6f %.6f\n", sin(radians), cos(radians));
    return 0;
}
```

<b>输出：</b>

```txt
0.866025 0.500000
```

直接写 `sin(60.0)` 表示60弧度的正弦。C17不保证提供 `M_PI` 宏，因此案例显式给出π的近似值。

##### <b>七、常用字符处理函数</b>

这些函数位于 `<ctype.h>`。其参数类型为 `int`，值必须是 `EOF` 或可由 `unsigned char` 表示的值；普通 `char` 变量使用 `(unsigned char)c` 转换后传入。字符分类结果只保证“0表示假，非0表示真”，不保证真值为1。以下通过 `!= 0` 统一输出0或1。这些约束可核对 [WG14 N1570第7.4节](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)。

###### <b>40. tolower：大写字母转换为小写</b>

原型：`int tolower(int c)`。在当前区域设置中，能转换的大写字母变为对应小写；其他值保持不变。

<b>小案例：转换大写、小写和数字字符。</b>

```txt
#include <stdio.h>
#include <ctype.h>
int main(void)
{
    char c = 'B';
    printf("%c %c %c\n", tolower((unsigned char)c), tolower('b'), tolower('7'));
    return 0;
}
```

<b>输出：</b>

```txt
b b 7
```

不要把 `tolower` 的返回类型记成 `char`。对应的转大写函数是 `toupper`，用法相同。

###### <b>41. isalpha：判断字母</b>

原型：`int isalpha(int c)`。在默认的 `"C"` 区域设置中，判断英文字母A—Z、a—z。

<b>小案例：比较字母与数字。</b>

```txt
#include <stdio.h>
#include <ctype.h>
int main(void)
{
    printf("%d %d %d\n", isalpha('A') != 0, isalpha('z') != 0, isalpha('7') != 0);
    return 0;
}
```

<b>输出：</b>

```txt
1 1 0
```

不要用 `isalpha(c) == 1` 判断是否为字母；其他区域设置下，字母的识别范围可能变化。

###### <b>42. isupper：判断大写字母</b>

原型：`int isupper(int c)`。

<b>小案例：区分大写、小写和标点。</b>

```txt
#include <stdio.h>
#include <ctype.h>
int main(void)
{
    printf("%d %d %d\n", isupper('B') != 0, isupper('b') != 0, isupper('!') != 0);
    return 0;
}
```

<b>输出：</b>

```txt
1 0 0
```

###### <b>43. isdigit：判断数字字符</b>

原型：`int isdigit(int c)`。它判断字符 `'0'`—`'9'`，不判断一个整数值是否为数学上的数字。

<b>小案例：比较字符'7'与整数7。</b>

```txt
#include <stdio.h>
#include <ctype.h>
int main(void)
{
    printf("%d %d %d\n", isdigit('7') != 0, isdigit('A') != 0, isdigit(7) != 0);
    return 0;
}
```

<b>ASCII兼容环境输出：</b>

```txt
1 0 0
```

`'7'` 表示字符7的编码值；整数7在ASCII中是控制字符的编码值。不要传入 `"007"` 这样的字符串指针，函数只接受一个字符值。

###### <b>44. isalnum：判断字母或数字字符</b>

原型：`int isalnum(int c)`。字母或十进制数字字符判定为真，空格、下划线等不因此判定为真。

<b>小案例：检查四个字符。</b>

```txt
#include <stdio.h>
#include <ctype.h>
int main(void)
{
    printf("%d %d %d %d\n", isalnum('A') != 0, isalnum('7') != 0,
           isalnum('_') != 0, isalnum(' ') != 0);
    return 0;
}
```

<b>输出：</b>

```txt
1 1 0 0
```

`isalnum` 不能直接作为C标识符的完整判断规则，因为标识符允许下划线，首字符规则也不同。

##### <b>八、伪随机数与时间</b>

###### <b>45. rand：生成伪随机整数</b>

原型：`int rand(void)`，头文件为 `<stdlib.h>`。返回值在0—`RAND_MAX`之间，包含两端；`RAND_MAX` 由实现决定，不能固定认为上界总是32767。参见 [WG14 N1570第7.22.2节](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)。

<b>小案例：生成一个1—6之间的骰子点数。</b>

```txt
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    /* shortcut: 取模可能有偏差，需要严格均匀分布时改用拒绝采样。 */
    int dice = rand() % 6 + 1;
    printf("%d\n", dice);
    return 0;
}
```

<b>输出示例，具体值依实现而定：</b>

```txt
2
```

`rand() % 6` 得到0—5，再加1得到1—6。这个课堂写法可能存在取模偏差，适合基本范围转换演示；不要据此宣称严格均匀，也不要用于密码或安全令牌。

###### <b>46. srand：种子控制随机序列</b>

原型：`void srand(unsigned int seed)`，头文件为 `<stdlib.h>`。同一实现中，重新设置相同种子会重复相同序列。未显式调用 `srand` 时，效果相当于先用种子1初始化。

<b>小案例：验证相同种子可复现。</b>

```txt
#include <stdio.h>
#include <stdlib.h>
int main(void)
{
    srand(123U);
    int a = rand();
    srand(123U);
    int b = rand();
    printf("%d\n", a == b);
    return 0;
}
```

<b>输出：</b>

```txt
1
```

实际程序通常在启动时初始化一次，再连续调用 `rand`。不要在每次生成随机数前重复用相同种子初始化。

###### <b>47. time：用当前日历时间初始化种子</b>

原型：`time_t time(time_t *timer)`，头文件为 `<time.h>`。`time(NULL)` 获取当前日历时间，失败返回 `(time_t)-1`。时间的具体编码由实现决定，不应把标准C中的 `time_t` 一律解释为某个固定起点以来的秒数。

<b>小案例：检查时间获取成功后，初始化并生成骰子点数。</b>

```txt
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
int main(void)
{
    time_t now = time(NULL);
    if (now == (time_t)-1) {
        puts("无法获取时间");
        return 1;
    }
    srand((unsigned int)now);
    /* shortcut: 取模可能有偏差，需要严格均匀分布时改用拒绝采样。 */
    int dice = rand() % 6 + 1;
    printf("%d\n", dice);
    return 0;
}
```

<b>输出示例，具体值随时间和实现变化：</b>

```txt
4
```

常见系统中，短时间内多次启动程序可能取得相同种子，产生相同序列；时间种子不能保证每次结果都不同。该案例仍沿用第45项的取模偏差限制。

##### <b>资料对应与补充范围</b>

<b>原材料整理位置</b>`IMG_9480.HEIC`、`IMG_9482.HEIC`第1—5项：数值表示与原码、反码、补码`IMG_9495.HEIC`、`IMG_9938.HEIC`第6—11项：类型、存储大小、范围`IMG_9488.HEIC`、`IMG_9941.HEIC`第13—22项：printf及附加说明`IMG_9487.HEIC`、`IMG_9944.HEIC`—`IMG_9948.HEIC`第23—32项：scanf、宽度、抑制与输入残留`IMG_9950.heic`第33项：getchar与putchar`IMG_9951.HEIC`、`IMG_9952.HEIC`第34—39项：库函数、数学函数`IMG_9954.HEIC`、`IMG_9955.HEIC`第40—47项：字符处理、伪随机数和时间`printf scanf notes.md`第13—32项，合并重复内容并补充类型与边界说明

`IMG_9494.HEIC` 的文件列表与手写数字、`IMG_9626.PNG` 的插件介绍未提供本次可采用的C语言知识点，未编入正文；原图保持原样。

第12项程序骨架、类型可移植性、输入检查、字符串宽度、数学定义域和标准函数原型为理解课程而补充。个别课堂缩略图不适合逐字转写，相关内容按标准函数定义重新组织，不将模糊文字当作原句引用。

本笔记采用C17编译验证；附注所引的 [WG14 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 是公开的C11委员会草案，供核对共通的类型及库函数规则，不将其称作C17正式标准文本。

#### photo

![IMG_9480.heic](references/notion/001.jpg)

![IMG_9482.heic](references/notion/002.jpg)

![IMG_9487.heic](references/notion/003.jpg)

![IMG_9488.heic](references/notion/004.jpg)

![IMG_9494.heic](references/notion/005.jpg)

![IMG_9495.heic](references/notion/006.jpg)

![IMG_9938.heic](references/notion/007.jpg)

![IMG_9941.heic](references/notion/008.jpg)

![IMG_9944.heic](references/notion/009.jpg)

![IMG_9945.heic](references/notion/010.jpg)

![IMG_9946.heic](references/notion/011.jpg)

![IMG_9947.heic](references/notion/012.jpg)

![IMG_9948.heic](references/notion/013.jpg)

![IMG_9950.heic](references/notion/014.jpg)

![IMG_9951.heic](references/notion/015.jpg)

![IMG_9952.heic](references/notion/016.jpg)

![IMG_9954.heic](references/notion/017.jpg)

![IMG_9955.heic](references/notion/018.jpg)


### 递增

```c++
#include <stdio.h>
int main()
{
int a;
a = 10;
printf("a++=%d\n", a++);
printf("a=%d\n", a);

printf("++a=%d\n", ++a);

return 0;
}
```

a++=10<br />a=11<br />++a=12

| 表达式 | 运算 | 表达式的值 |
| --- | --- | --- |
| `count++` | 给 count 加 1 | count 原来的值 |
| `++count` | 给 count 加 1 | count+1 以后的值 |
| `count--` | 给 count 减 1 | count 原来的值 |
| `--count` | 给 count 减 1 | count-1 以后的值 |

### character2

#### photos

![IMG_0489.heic](references/notion/019.jpg)

![IMG_0492.heic](references/notion/020.jpg)

![IMG_0493.heic](references/notion/021.jpg)

![IMG_0494.heic](references/notion/022.jpg)

![IMG_0495.heic](references/notion/023.jpg)

![IMG_0496.heic](references/notion/024.jpg)

![IMG_0499.heic](references/notion/025.jpg)

![IMG_0504.heic](references/notion/026.jpg)

![IMG_0505.heic](references/notion/027.jpg)

![IMG_0506.heic](references/notion/028.jpg)


#### C语言 · 第3章 运算符和表达式 课堂笔记

> 📅 2026/10/31 ｜ 📎 课件：CYY2-09（printf 格式）、CYY3-09（运算符与表达式）｜ 🛠 环境：Dev-C++ 5.11<br />💡 红字 = 老师课上圈画/板书的重点；「小案例」均已编译运行验证过结果。

---

##### 一、printf() 附加说明符（CYY2-09 第28页）

格式：`%[修饰符][m][.n]类型`，老师板书强调了 `%md` 和 `%m.nf`。

| 修饰符 | 功能 | 小案例 | 输出 |
| --- | --- | --- | --- |
| `m` | 输出域宽；数据长度 \< m 时<b>左补空格</b>，否则按实际输出 | `printf("[%5d]", 42);` | `[   42]` |
| `.n` | 实数：小数点后 n 位（四舍五入）；字符串：只输出前 n 个字符 | `printf("[%.2f]", 3.14159);` | `[3.14]` |
| `-` | 域内<b>左对齐</b>（缺省右对齐） | `printf("[%-5d]", 42);` | `[42   ]` |
| `+` | 有符号数的正数前显示 `+` | `printf("[%+d]", 42);` | `[+42]` |
| `0` | 左边不用的空位自动填 0 | `printf("[%05d]", 42);` | `[00042]` |
| `#` | 八/十六进制前显示前导 `0` / `0x` | `printf("%#o %#x", 8, 255);` | `010 0xff` |
| `l` | 在 d,o,x,u 前表示 long；在 e,f,g 前表示 double | `printf("%ld", 123456789L);` | `123456789` |

###### 🔹 组合：`%m.nf` 与 `%m.ns`

```c
#include <stdio.h>
int main() {
    printf("[%8.3f]\n", 3.14159);   // [   3.142]  总宽8，小数3位，共5字符→左补3空格
    printf("[%.3s]\n", "abcdef");   // [abc]       字符串只取前3个字符
    printf("[%8.3s]\n", "abcdef");  // [     abc]
    return 0;
}
```

> ⚠️ <b>易错</b>：`m` 只是"最小宽度"，数据比 m 长时<b>不会截断</b>。<br />⚠️ `printf` 里 `%f` 本身就接收 double，`%lf` 与 `%f` 等价；<b>`scanf`</b><b> 读 double 才必须写 </b><b>`%lf`</b>。

---

##### 二、C 运算符总览（CYY3-09 第4页）

| 类别 | 运算符 | 课堂标注 |
| --- | --- | --- |
| 算术 | `+ - * / % ++ --` | `%` 读作"<b>模</b>"（求余） |
| 关系 | `< <= == > >= !=` |  |
| 逻辑 | `! && \|\|` |  |
| 位运算 | `<< >> \| ^ &` | <s>被划掉</s> |
| 赋值 | `=` 及其扩展 | 例：`i += 2` |
| 条件 | `?:` | 重点 |
| 逗号 | `,` | 重点 |
| 指针 | `* &` | 后面章节 |
| 求字节数 | `sizeof` | 重点 |
| 强制类型转换 | `(类型)` | 例：`(int)3.2` |
| 分量 | `. ->` | <s>被划掉</s> |
| 下标 | `[]` |  |
| 其它 | `( )` `-` |  |

###### 🔹 小案例：算术运算符的坑

```c
printf("%d %d %d\n", 7%3, -7%3, 7%-3);   // 1 -1 1   % 结果的符号跟被除数一致，且只能用于整数
printf("%d %.1f %d\n", 5/2, 5.0/2, 1/2); // 2 2.5 0  整数除整数 → 整数（舍去小数）

int i = 5;
int a = i++;   // a=5, i=6   先用后加
int b = ++i;   // b=7, i=7   先加后用
```

###### 🔹 小案例：赋值扩展、逗号、sizeof、强转

```c
int x = 10;
x += 2;            // 等价 x = x + 2   → 12
x *= 3 + 1;        // 等价 x = x * (3+1)  → 48（右边先整体算）

int c = (1, 2, 3); // 逗号表达式取最后一个值 → c = 3
int e;  e = 1, 2, 3;   // 赋值优先级高于逗号 → e = 1

printf("%zu %zu %zu", sizeof(int), sizeof(double), sizeof(char)); // 4 8 1（常见平台）

(int)3.2           // 3        只截断，不四舍五入
(double)7 / 2      // 3.5      先转型再除
(double)(7 / 2)    // 3.0      先整除得3，再转型
```

---

##### 三、优先级与结合性（表3.2）

| 优先级 | 运算符 | 名称 | 目数 | 结合方向 |
| --- | --- | --- | --- | --- |
| 1 | `()` | 圆括号 |  | 自左至右 |
| 2 | `! ++ -- + -(正负号) (类型) sizeof` | 单目运算符 | 1 | <b>自右至左</b> |
| 3 | `* / %` | 乘 除 求余 | 2 | 自左至右 |
| 4 | `+ -` | 加 减 | 2 | 自左至右 |
| 6 | `> < >= <=` | 大小比较 | 2 | 自左至右 |
| 7 | `== !=` | 等于 不等于 | 2 | 自左至右 |
| 11 | `&&` | 逻辑与 | 2 | 自左至右 |
| 12 | `\|\|` | 逻辑或 | 2 | 自左至右 |
| 13 | `?:` | 条件 | 3 | <b>自右至左</b> |
| 14 | `= += -= *= /= %=` | 赋值 | 2 | <b>自右至左</b> |
| 15 | `,` | 逗号 | 2 | 自左至右 |

> 🧠 <b>记忆口诀</b>：单目 > 算术 > 关系 > 相等 > `&&` > `||` > `?:` > 赋值 > 逗号。拿不准就<b>加括号</b>。<br />（表中 5、8、9、10 级是移位和位运算，本课暂不讲，所以编号不连续。）

###### 🔹 小案例：优先级 / 结合性陷阱

```c
int x = 20;
printf("%d %d\n", 0 < x < 10, x > 0 && x < 10);
// 1 0   ← 数学写法 0<x<10 在 C 里先算 (0<x)=1，再 1<10 恒为真！必须拆成 x>0 && x<10

int a, b, c;  a = b = c = 5;   // 赋值右结合：先 c=5，再 b=c，最后 a=b

// ?: 右结合：  p ? 1 : q ? 2 : 3   等价   p ? 1 : (q ? 2 : 3)
```

> ❗ <b>经典错误</b>：`if (x = 5)` 是<b>赋值</b>（恒为真），判断相等要用 `==`。

---

##### 四、算术表达式：数学式 → C 表达式（第7页）

<b>两个注意点</b>：① 乘号 `*` 不能省略；② 分数要用括号保证"分子/分母"整体，并注意<b>整数除法</b>。

| 数学式 | C 表达式 |
| --- | --- |
| ½ · ( a·x + (a+x) / (4x) ) | `1.0/2*(a*x+(a+x)/4/x)` |
| (a+b) / ( c + d·e / (f+g·h) ) | `(a+b)/(c+d*e/(f+g*h))` |

> ⚠️ 写成 `1/2*(...)` 会变成 `0`！用 `1.0` 强制实数运算。<br />⚠️ `(a+x)/4/x` ✅ 等价于 `(a+x)/(4x)`；写成 `(a+x)/4*x` ❌ 是乘 x。

```c
double a = 2, x = 4;
double r = 1.0/2*(a*x + (a+x)/4/x);   // 0.5 × (8 + 6/16) = 4.1875
```

---

##### 五、逻辑表达式（3.4）

- `&&` 两边都非 0 → 1，否则 0；`||` 两边都为 0 → 0，否则 1。
- <b>`&&`</b><b> 优先级高于 </b><b>`||`</b>。
- 判断字符：
  - 大写字母：`c >= 'A' && c <= 'Z'`
  - 字母（大小写）：`c >= 'A' && c <= 'Z' || c >= 'a' && c <= 'z'`（两段各自先算，再 `||`，老师在这里画了整行下划线）

###### 🔹 例 3.6：根据条件写逻辑表达式

| 条件 | 逻辑表达式 | 说明 |
| --- | --- | --- |
| (1) a、b、c 能组成三角形 | `a+b>c && a+c>b && b+c>a` | 任意两边之和大于第三边 |
| (2) \|x\| 是两位数 | `x>=10 && x<=99 \|\| x<=-10 && x>=-99` 或 `abs(x)>=10 && abs(x)<=99` | `abs` 需 `#include <stdlib.h>` |
| (3) y 年是闰年 | `(y%4==0 && y%100!=0) \|\| y%400==0` | 四年一闰、百年不闰、四百年再闰 |

```c
int y[] = {1900, 2000, 2024, 2023};
// 结果：    0     1     1     0
```

###### 🔹 短路求值（课件第23页）

```c
int p = 0, q = 0;
p && (q = 1);      // p 为 0，整个 && 已确定为 0，右边不再执行
printf("q=%d", q); // q=0
```

`a && b`：a 为假则不算 b；`a || b`：a 为真则不算 b。

---

##### 六、条件表达式 `?:`（3.5 / 例3.8）

<b>格式</b>：`表达式1 ? 表达式2 : 表达式3` —— 表达式1 为真取 2，否则取 3（相当于简写的 if-else）。

| 题目 | 写法 |
| --- | --- |
| (1) 求变量 t 的符号 | `s = t>0 ? 1 : (t<0 ? -1 : 0);` |
| (2) 求 x、y、z 的最大值 | `m = (x>y) ? x : y;`\<br>`m = (m>z) ? m : z;` |
| (3) 小写字母转大写，其余不变 | `ch = (ch>='a' && ch<='z') ? ch-'a'+'A' : ch;` |
| (4) 输出整型变量 x 的绝对值 | `x = (x>=0) ? x : -x;` |

```c
int X = 3, Y = 9, Z = 6, M;
M = (X > Y) ? X : Y;   // 先比较前两个 → 9
M = (M > Z) ? M : Z;   // 再和第三个比 → 9
```

> 🧠 <b>思路</b>：求三个数的最大值 = 「擂台法」——先让两个比，赢家再和第三个比（老师板书的两行 `m=...` 就是这个思路）。<br />⚠️ 大小写转换：`'a'-'A'` 恒为 32，`ch-'a'+'A'` 比直接写 `ch-32` 更易读。

---

##### 七、综合小案例：计算某年某月某日是当年第几天（Dev-C++ 演示）

课堂用 `switch` <b>故意不写 </b><b>`break`</b>（注释掉了 `//break;`），利用"贯穿（fall-through）"把前面各月天数依次累加。

```c
#include <stdio.h>
int main() {
    int y = 2024, m = 3, d = 15, sum = 0;
    int leap = (y%4==0 && y%100!=0) || y%400==0;   // 闰年判断

    switch (m) {
        case 12: sum += 30;            // 11月
        case 11: sum += 31;            // 10月
        case 10: sum += 30;            // 9月
        case 9:  sum += 31;            // 8月
        case 8:  sum += 31;            // 7月
        case 7:  sum += 30;            // 6月
        case 6:  sum += 31;            // 5月
        case 5:  sum += 30;            // 4月
        case 4:  sum += 31;            // 3月
        case 3:  sum += leap ? 29 : 28; // 2月：闰年29，平年28
        case 2:  sum += 31;            // 1月
        case 1:  sum += d;             // 本月已过天数
    }
    printf("sum=%d天\n", sum);          // 31+29+15 = 75
    return 0;
}
```

> ⚠️ <b>课堂屏幕上的两处笔误</b>（值得留意）：
>
> 1. `else sum=sum=28;` 应为 `sum = sum + 28;`（多写了一个 `=`）。
> 2. 把 if-else 改成条件表达式时写成了 `(…) ? sum=sum+29 : sum=sum+28;`。这在 C++（.cpp）里能过编译，但<b>纯 C 会报错</b>（`?:` 优先级高于 `=`）。更稳妥的写法是把赋值放到外面：`sum += leap ? 29 : 28;`

---

##### 八、强制类型转换（例3.10）

<b>格式</b>：`(类型名)表达式`。只对转换后的<b>值</b>生效，不改变变量本身的类型。

| 题目 | 写法 | 小案例 |
| --- | --- | --- |
| (1) x 的整数部分 + y 的小数部分 | `(int)x + (y - (int)y)` | x=3.7, y=5.25 → `3 + 0.25` = <b>3.25</b> |
| (2) 实型数据 d 保留 3 位小数（四舍五入） | `d = (int)(d*1000 + 0.5) / 1000.0;` | d=135.6789 → <b>135.679</b> |
| (3) 整型 k 的右边第 n 位数字 | `k / 10^(n-1) % 10` | k=12345, n=2 → <b>4</b> |

###### 🔹 (2) 的推导（对应老师板书 135678.9 → 135679）

```c
double d = 135.6789;
// d*1000       = 135678.9
// + 0.5        = 135679.4
// (int)        = 135679        ← 截断，等效于四舍五入
// / 1000.0     = 135.679       ← 必须除 1000.0，写 1000 会整除！
d = (int)(d*1000 + 0.5) / 1000.0;
```

> ⚠️ 这个技巧只适用于<b>非负数</b>；负数要用 `-0.5`。若只是<b>显示</b>到 3 位小数，直接 `printf("%.3f", d)` 即可（不改变 d 的值）。

###### 🔹 (3) 取第 n 位数字

```c
int k = 12345, n = 2, t = k;
for (int j = 1; j < n; j++) t /= 10;   // 去掉右边 n-1 位 → n=2 时 t = 1234
printf("digit=%d", t % 10);            // 取个位 → 4
```

> 过程：n=2 时循环 1 次，`t = 12345/10 = 1234`，`1234 % 10 = 4`。<br />也可以用 `(k / (int)pow(10, n-1)) % 10`（需 `#include <math.h>`）。

---

##### ✅ 课后自测（打勾复习）

- [ ] `7 % -3` 的结果是多少？（答案：1）
- [ ] `printf("[%8.3s]", "abcdef");` 输出什么？（答案：`[ abc]`）
- [ ] 为什么 `0 < x < 10` 不能用来判断 x 在区间内？
- [ ] `a = (1, 2, 3)` 与 `a = 1, 2, 3` 的 a 分别是多少？（答案：3 和 1）
- [ ] 写出判断闰年的逻辑表达式，并说明为什么要加括号。
- [ ] 用 `?:` 一行写出「三个数的最大值」。
- [ ] 为什么 `(double)(7/2)` 是 3.0 而不是 3.5？

---

##### 📝 速记小结

1. <b>`/`</b><b> 两边都是整数 → 整除</b>；要小数，至少一边写成 `1.0`/`(double)`。
2. <b>`&&`</b><b> 比 </b><b>`||`</b><b> 优先</b>；区间判断必须拆开写；`&&`/`||` 有<b>短路</b>。
3. <b>`?:`</b><b>、赋值、单目 是右结合</b>，其余多数左结合；拿不准就加括号。
4. <b>强转 </b><b>`(int)`</b><b> 只截断不四舍五入</b>；四舍五入用 `+0.5` 再转。
5. `printf` 的 `%m.nf`：m 总宽、n 小数位； 左对齐、`0` 补零、`+` 显示正号。

## C 语言复习笔记（2026-12-04）

根据 8 张手写扫描件按主题整理。扫描件夹有 10 月和 11 月的课堂记录，文件名使用整理日期。示例按 C17 编写，可以分别保存为 `example.c` 并运行。更早的课堂笔记见 [本页的 Notion 课堂笔记](#notion-课堂笔记)。

```sh
cc -std=c17 -Wall -Wextra -Wpedantic example.c -o example -lm
./example
```

| 复习主题 | 原始资料 |
| --- | --- |
| 进制、补码、浮点表示与常用类型 | [扫描 17](<references/261204/扫描 17.jpeg>)、[扫描 20](<references/261204/扫描 20.jpeg>) |
| 格式化输入输出与修饰符 | [扫描 18](<references/261204/扫描 18.jpeg>)、[扫描 21](<references/261204/扫描 21.jpeg>)、[扫描 22](<references/261204/扫描 22.jpeg>) |
| 运算符、判断条件与强制转换 | [扫描 22](<references/261204/扫描 22.jpeg>)、[扫描 23](<references/261204/扫描 23.jpeg>) |
| 循环、字符串、一维数组与库函数 | [扫描 19](<references/261204/扫描 19.jpeg>)、[扫描 20](<references/261204/扫描 20.jpeg>)、[扫描 21](<references/261204/扫描 21.jpeg>)、[数组扫描](references/261204/扫描.jpeg)、[扫描 23](<references/261204/扫描 23.jpeg>) |

### 1. 数值表示与数据类型

- C17 中，整数字面量 `123` 是十进制，`0123` 是八进制（十进制 83），`0x7b` 是十六进制（十进制 123）。笔记里二进制末尾的 `B` 是纸上记号。八进制只能使用数字 0 到 7。
- 单引号表示字符常量，双引号表示字符串字面量。以 ASCII 为例，`'A'`、`'\101'`、`'\x41'` 表示同一个字符，`"A"` 包含 `'A'` 和结尾的 `'\0'`。
- 浮点字面量 `1.25e-2` 表示 `1.25 × 10⁻²`，即 0.0125。`e` 或 `E` 前要有有效数字，后面是可带正负号的十进制整数。

#### 8 位有符号整数的原码、反码和补码

| 数值 | 原码 | 反码 | 补码 |
| --- | --- | --- | --- |
| +8 | `00001000` | `00001000` | `00001000` |
| −8 | `10001000` | `11110111` | `11111000` |

求 −8 的补码时，先取 +8 的 8 位二进制表示，将全部位取反得到 `11110111`，再加 1。8 位补码表示范围是 −128 到 127，0 只有 `00000000` 一种编码。

浮点数可以用“符号 × 有效数 × 基数的指数次幂”理解。常见的 IEEE 754 二进制浮点格式将符号位、指数字段和小数字段分别编码。课堂上的“阶符”和“阶码”用于理解指数的符号和大小。IEEE 754 的普通有限数使用加偏置的指数，不单设一个指数符号位。

#### 类型与 `sizeof`

| 写法 | 用途 |
| --- | --- |
| `short`、`int`、`long`、`long long` | 不同的整数类型。`short` 是 `short int` 的简写 |
| `unsigned int` | 无符号整数类型。类型上的 `unsigned` 也可以单独写 |
| `float`、`double`、`long double` | 浮点数类型。浮点数的有效精度有限，较大的整数也可能无法精确表示 |
| `const int limit = 100;` | 定义初始化后不能通过 `limit` 修改的对象 |
| `#define LIMIT 100` | 定义对象式宏，预处理时将 `LIMIT` 替换为 `100` |
| `sizeof(int)`、`sizeof value` | 得到类型或对象占用的 C 字节数，结果类型为 `size_t`，用 `%zu` 输出 |

`sizeof(char)` 恒为 1，其他类型的大小应在目标平台查询。一个 C 字节有多少位可看 `<limits.h>` 的 `CHAR_BIT`。

### 2. 格式化输入与输出

#### `scanf` 读取并赋值

| 转换说明 | 目的值 | 参数示例 |
| --- | --- | --- |
| `%d` | 十进制有符号整数 | `&n`，类型为 `int *` |
| `%i` | 按前缀识别整数进制。前导 `0` 读八进制，`0x` 或 `0X` 读十六进制 | `&n`，类型为 `int *` |
| `%u`、`%o`、`%x` | 分别按十、八、十六进制转换为无符号整数 | `&u`，类型为 `unsigned int *` |
| `%f`、`%lf`、`%Lf` | 分别读取 `float`、`double`、`long double`，均可读常见的指数形式 | 对应类型变量的地址 |
| `%c` | 读取一个字符，默认保留空格、换行等空白字符 | `&ch`，类型为 `char *` |
| `%4s` | 跳过前导空白，最多读取 4 个非空白字符，最后补 `'\0'` | `word`，例如 `char word[5]` |

- 返回值表示成功赋值的个数。先检查返回值，再使用读入的变量。
- 格式串里的 `a=`、逗号等普通字符要与输入逐字匹配。格式字符串中的空白可以匹配零个或多个空白字符。因此，`" %c"` 可跳过前导空白，`"%c"` 会读到它。
- `%*d` 读取一个整数并丢弃，不传地址参数，也不计入成功赋值的个数。
- 读取过长的单词时，超出宽度的部分留在输入流中。需要带空格的整行时用 `fgets`。本页整数示例使用在目标类型可表示范围内的输入。

```c
#include <stdio.h>

int main(void)
{
    int a, b;
    char word[5];
    if (scanf("a=%i,b=%d %*d %4s", &a, &b, word) != 3) {
        return 1;
    }
    printf("%d %d %s\n", a, b, word);
    return 0;
}
```

输入 `a=0x10,b=012 99 abcdef`，输出 `16 12 abcd`。整数 99 被跳过，`ef` 仍留在输入流中。输入 `a=0x10;b=012 99 abcdef` 会在逗号处匹配失败，程序返回 1。

#### `printf` 格式化显示

| 格式 | 含义 |
| --- | --- |
| `%d`、`%u`、`%o`、`%x`、`%X` | 有符号十进制、无符号十进制、八进制、十六进制小写和大写 |
| `%c`、`%s` | 输出单个字符、以 `'\0'` 结尾的字符串 |
| `%f`、`%e`、`%E` | 输出小数或科学计数法。对应参数为 `double`，传入 `float` 时会自动提升 |
| `%hd`、`%ld`、`%lld`、`%Lf`、`%zu` | 对应 `short`、`long`、`long long`、`long double`、`size_t` |
| `%%` | 输出一个百分号 |

以 `%8.2f` 为例，8 是最小字段宽度，2 是小数位数。`%-8.2f` 左对齐，`%05d` 在左边补零，`%+d` 给非负整数加正号。`%#o` 可补八进制前导零，`%#x`、`%#X` 给非零值加 `0x`、`0X`。对 `%s` 指定精度可以限制输出的字节数。

```c
#include <stdio.h>

int main(void)
{
    printf("[%8.2f] [%-8.2f]\n", 153.4523, 153.4523);
    printf("[%05d] [%+d] [%8.3s]\n", 42, 42, "abcdef");
    printf("%c %#o %#X\n", 98, 98u, 98u);
    printf("%.2e 50%%\n", 1.25);
    return 0;
}
```

在 ASCII 兼容环境中的输出

```text
[  153.45] [153.45  ]
[00042] [+42] [     abc]
b 0142 0X62
1.25e+00 50%
```

`printf` 的 `%f` 与 `%lf` 在 C17 中等效。`scanf` 的 `%f` 和 `%lf` 分别需要 `float *` 和 `double *`。实参与格式要求不匹配，例如用 `%d` 输出浮点值，会产生未定义行为。

### 3. 运算符、判断条件与强制转换

#### 自增、优先级与逻辑判断

| 表达式 | 以 `a = 10` 为各行起点时，表达式的值 | 执行后 `a` 的值 |
| --- | --- | --- |
| `a++` | 10 | 11 |
| `++a` | 11 | 11 |
| `a--` | 10 | 9 |
| `--a` | 9 | 9 |

常见运算符按优先级从高到低为后缀自增、单目运算、乘除取余、加减、关系比较、相等比较、`&&`、`||`、`?:`、赋值、逗号。优先级决定表达式怎样分组。把对同一变量的多次自增拆到不同语句，避免 `i++ + ++i` 这样的未定义行为。

| 条件 | 写法 | 要点 |
| --- | --- | --- |
| `x` 在 0 和 10 之间 | `x > 0 && x < 10` | 将区间拆成两次比较 |
| `x` 非零 | `if (x)` | 0 为假，非零为真 |
| `ch` 是字母 | `isalpha((unsigned char)ch) != 0` | 由 `<ctype.h>` 声明，按当前 locale 分类 |
| 三个正边长能组成三角形 | `a + b > c && a + c > b && b + c > a` | 各边之和严格大于第三边。用整型时还要保证加法不溢出 |

`&&` 的左侧为假或 `||` 的左侧为真时，右侧不会求值。比较相等用 `==`，赋值用 `=`。

#### 截断、舍入与取位

- `(int)x` 在结果可由 `int` 表示时向零截断。`(double)7 / 2` 得到 3.5，`(double)(7 / 2)` 得到 3.0。
- 取 `x` 的整数部分加上 `y` 的小数部分，可以写 `(int)x + (y - (int)y)`。这个公式里的小数部分保留 `y` 的符号。
- 只需显示到三位小数时用 `%.3f`。若要把舍入后的近似值用于后续计算，在适合做缩放的数值范围内使用 `round(d * 1000.0) / 1000.0`。二进制浮点在某些十进制舍入边界附近会有表示误差。
- 手写笔记中的 `(int)(d * 1000.0 + 0.5) / 1000.0` 适用于非负的 `d`，并且截断后的缩放值须能由 `int` 表示。例如 135.6789 得到约 135.679。
- 取非负整数从右数第 `n` 位（`n` 从 1 起），先整除 10 共 `n - 1` 次，再对 10 取余。个位直接取余，超出最高位得到 0。

```c
#include <math.h>
#include <stdio.h>

int main(void)
{
    int a = 10;
    printf("%d\n", a++);
    printf("%d\n", a);
    printf("%d\n", ++a);

    double x = 3.7, y = 5.25, d = -135.6789;
    double part_sum = (int)x + (y - (int)y);
    double rounded = round(d * 1000.0) / 1000.0;
    printf("%.2f %.3f\n", part_sum, rounded);

    int value = 12345;
    int position = 2;
    for (int i = 1; i < position; ++i) {
        value /= 10;
    }
    printf("%d\n", value % 10);
    return 0;
}
```

```text
10
11
12
3.25 -135.679
4
```

### 4. 循环、一维数组与字符串

#### 循环怎么选

| 已知条件 | 常用写法 |
| --- | --- |
| 循环次数或下标范围明确 | `for`，例如 `for (size_t i = 0; i < count; ++i)` |
| 先检查条件，可能一次也不执行 | `while`，例如读字符直到 `EOF` |
| 先执行一轮，再决定是否继续 | `do { ... } while (condition);` |

#### 用 `sizeof` 求数组元素个数

`int values[4] = {7, 9};` 定义四个连续存放的 `int`，后两个元素由初始化规则置为 0。`int values[] = {7, 9};` 则由初始化值推导出数组长度为 2。局部数组若省略初始化器，须先给元素赋值，再读取。

数组名在多数表达式中转换为指向首元素的指针。原始扫描件使用了 `cout`，这里用 C 的 `printf("%p", (void *)values)` 打印首元素地址。同一位置也可以用 `&values[0]` 表示。`sizeof values` 是整个数组的大小，`sizeof values / sizeof values[0]` 是数组长度。函数参数 `int values[]` 会调整为 `int *`，调用时应另外传入长度。

```c
#include <stdio.h>

int main(void)
{
    int values[4] = {7, 9};
    size_t count = sizeof values / sizeof values[0];
    printf("%zu %d\n", count, values == &values[0]);
    for (size_t i = 0; i < count; ++i) {
        printf("%s%d", i == 0 ? "" : " ", values[i]);
    }
    putchar('\n');
    return 0;
}
```

```text
4 1
7 9 0 0
```

#### 字符串容量要留出终止符

`char word[5]` 最多容纳 4 字节的字符串内容，剩余 1 字节存 `'\0'`。`strlen(word)` 返回终止符前的字节数，`sizeof word` 返回整个数组占用的字节数。

| 函数 | 用法 |
| --- | --- |
| `snprintf`（`<stdio.h>`） | 按格式写入缓冲区，例如把整数转成字符串。传入数组容量，返回值为负数表示错误，大于等于容量表示截断 |
| `strlen`（`<string.h>`） | 计算 C 字符串的字节长度，参数须指向含终止符的字符串 |
| `strcpy`（`<string.h>`） | 复制内容和结束符。调用方保证目标空间足够，源和目标不重叠 |

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char word[5];
    int written = snprintf(word, sizeof word, "%d", 10);
    if (written < 0 || (size_t)written >= sizeof word) {
        return 1;
    }
    printf("%s %zu %zu\n", word, strlen(word), sizeof word);
    strcpy(word, "12");
    puts(word);
    if (scanf("%4s", word) != 1) {
        return 1;
    }
    puts(word);
    return 0;
}
```

输入 `hello world` 后的完整输出

```text
10 2 5
12
hell
```

### 5. 常用库函数速查

| 头文件 | 函数 | 复习要点 |
| --- | --- | --- |
| `<stdio.h>` | `getchar`、`putchar` | 单字符读写。用 `int` 接收 `getchar()` 的结果，先与 `EOF` 比较 |
| `<ctype.h>` | `isdigit`、`isalpha` | 判断数字字符、字母。参数应为 `EOF` 或可表示为 `unsigned char` 的值 |
| `<math.h>` | `sqrt`、`fabs` | 平方根、浮点绝对值。求实数平方根时，输入应为非负数 |
| `<math.h>` | `pow`、`exp`、`sin`、`round` | 分别计算幂、以 e 为底的指数、正弦和舍入到整数值。正弦参数用弧度，`round` 遇到正好一半时向远离零的方向舍入 |
| `<stdlib.h>` | `rand`、`srand` | `rand()` 生成 0 到 `RAND_MAX` 的伪随机整数。用相同种子初始化，同一实现会产生相同的序列 |

从标准输入逐字符读入时，可以写 `int ch = getchar();`，先判定 `ch != EOF`，再调用 `isdigit(ch)`。若变量原本存的是普通 `char`，调用字符分类函数时先转换成 `unsigned char`。
