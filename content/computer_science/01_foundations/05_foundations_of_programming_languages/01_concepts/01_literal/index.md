+++
title = "Literal"
date = 2026-12-23
draft = false
weight = 1
bookCollapseSection = false
bookHidden = false
+++

## 演进 {#演进}

以 C++ 为例, 展示演进历程. <br/>

{{% steps %}}
1.  C++98/C++03: 基础Literal 体系 <br/>
    基本是照抄的 C 中的Literal 体系 <br/>
    1.  Integer Literal: `42`, `0xFF`, `42U` <br/>
    2.  Floating-point Literal: `3.14`, `3.14f`, `1.2e3` <br/>
    3.  Character Literal: `'A'`, `L'A'` <br/>
    4.  String Literal: `"hello"`, `L"hello"`, `"\n"` <br/>
    5.  Boolean Literal: `true`, `false` <br/>
2.  C++11: 扩展 <br/>
    1.  新增 `nullptr`, 表示空指针字面量, 代替了之前 C 中的宏定义 `NULL` <br/>
    2.  新增 Raw String, `R"(Hello\nWorld)`" <br/>
    3.  新增 Unicode 字符和字符串 <br/>
    4.  新增 用户自定义literal 接口 <br/>
3.  C++14: 扩充 Integer Literal <br/>
    1.  Binary Integer literal: `0b1010` <br/>
    2.  Digit separators 数字分割符: `1'000'000`, `0b0011'1011` <br/>
4.  C++20: UTF-8 类型完善 <br/>
5.  C++23: 扩充 Integer Literal <br/>
    1.  新增 z 后缀: `42z`, `42uz` <br/>
{{% /steps %}}

---


## 演进观察 {#演进观察}

1.  Literal 长期稳定, 演进缓慢 <br/>
2.  不同编程语言的 Literal 语法非常相似 <br/>

---


## Literal {#literal}

Literal 不仅表示一个值, 当其作为表达式出现时, 还具有 `类型(Type)` 和 `值类别(Value Category)` <br/>

