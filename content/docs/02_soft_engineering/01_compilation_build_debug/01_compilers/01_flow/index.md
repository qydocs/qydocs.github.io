+++
title = "编译流程"
draft = false
weight = 1
bookCollapseSection = false
bookHidden = false
+++

## 编译流程 {#编译流程}

从源代码到可执行文件, 通常会经历 `预处理、编译、汇编` 和 `链接` 四个阶段. <br/>

用下面的 C++ 代码举例: <br/>

```C++
#include <iostream>

int main(int argc, char *argv[]) {
  return 0;
}
```

编译流程: <br/>

{{% steps %}}
1.  预处理 <br/>
    ```shell
    clang++ -E main.cc -o main.ii
    ```
    main.cc(204B) -&gt; main.ii(2.8M!) <br/>
    头文件递归展开, 导致main.ii 巨大. <br/>

2.  编译 <br/>
    ```shell
    clang++ -S main.ii -o main.s
    ```
    main.ii -&gt; main.s(12KB) <br/>
    main.s 只包含了main.cc 代码 <br/>

3.  汇编 <br/>
    ```shell
    clang++ -c main.s -o main.o
    ```
    main.s -&gt; main.o(5.2KB) <br/>
    main.o 包含了main.cc 的机器码和链接需要的信息 <br/>

4.  链接 <br/>
    ```shell
    clang++ main.o -o main
    ```
    main.o -&gt; main(1.2M!) <br/>
    main 中包含了main.cc 的代码、动态连接信息、启动所需的代码、静态库代码 <br/>
{{% /steps %}}

