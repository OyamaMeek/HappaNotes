# C++

[Notion 原页](https://app.notion.com/p/39a867d026d98085bf78daf357a53c5a?pvs=204)

## character10数组与指针

### section1数组

#### 二维数组的四种定义方式

以下为语法示意，中文表示需要替换的类型、名称、维度和数据。

```txt
数据类型 数组名[行数][列数];
数据类型 数组名[行数][列数] = {{数据1, 数据2}, {数据3, 数据4}};
数据类型 数组名[行数][列数] = {数据1, 数据2, 数据3, 数据4};
数据类型 数组名[][列数] = {数据1, 数据2, 数据3, 数据4};
```

第二种方式按行分组，更加直观，可以提高代码的可读性。省略行数时，需要提供初始化数据，列数仍需明确。

#### 示例数组

后续代码均以原图中的 2 行 3 列数组为例：

```c++
int arr[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};
```

#### 查看内存大小

```c++
cout << "二维数组占用内存空间为：" << sizeof(arr) << endl;
cout << "二维数组第一行占用内存为：" << sizeof(arr[0]) << endl;
cout << "二维数组第一个元素占用内存为：" << sizeof(arr[0][0]) << endl;
```

- `sizeof(arr)`：整个二维数组占用的字节数。
- `sizeof(arr[0])`：第一行占用的字节数。
- `sizeof(arr[0][0])`：一个元素占用的字节数。

#### 计算行数和列数

```c++
cout << "二维数组行数为：" << sizeof(arr) / sizeof(arr[0]) << endl;
cout << "二维数组列数为：" << sizeof(arr[0]) / sizeof(arr[0][0]) << endl;
```

本例行数为 2，列数为 3。上述计算适用于这里的数组本体；数组作为函数参数退化为指针后，不能用指针大小计算数组行数。

#### 查看数组、各行与元素的地址

```c++
cout << "二维数组首地址为：" << arr << endl;
cout << "二维数组第一行首地址为：" << arr[0] << endl;
cout << "二维数组第二行首地址为：" << arr[1] << endl;
cout << "二维数组第一个元素首地址：" << &arr[0][0] << endl;
cout << "二维数组第二个元素首地址：" << &arr[0][1] << endl;
```

地址可直接通过 `cout` 输出，无需转换为 `int`，避免地址截断。`arr`、`arr[0]` 和 `&arr[0][0]` 输出的起始地址相同；它们的类型和指针运算步长需要分别理解。

#### 原始图片

以下保留本节全部 5 张原图，便于对照。

![image.png](references/notion/001.png)

![image.png](references/notion/002.png)

![image.png](references/notion/003.png)

![image.png](references/notion/004.png)

![image.png](references/notion/005.png)
