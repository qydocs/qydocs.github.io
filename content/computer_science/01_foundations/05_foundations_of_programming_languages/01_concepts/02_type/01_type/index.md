+++
title = "Type"
date = 2026-12-23
draft = false
weight = 1
bookCollapseSection = false
bookHidden = false
+++

## Type 是什么 {#type-是什么}

在思考这个之前, 先看一个例子: <br/>

```C++
a + b
```

如果没有 Type, 我们就无法判断 `a` `b` 代表什么, 也无法判断 `+` 是否合法, 以及 `+` 具体执行什么操作. <br/>
当我们知道 `a` 和 `b` 的 Type 是 `int` 时, 就可以根据语言的类型规则理解这个表达式. <br/>

Type 描述 `值、对象或表达式` 的性质, 例如数据类型、允许的操作及其语义. <br/>

---


## 演进 {#演进}

以 C++ 为例, 展示演进历程. <br/>

{{% steps %}}
1.  C++98/C++03: 继承并扩充 C 的类型体系 <br/>
    1.  基本类型 <br/>
        -   Void           : `void` <br/>
        -   Boolean        : `bool` <br/>
        -   Character      : `char`, `wchar_t` <br/>
        -   Integer        : (Type Specifier) `short`, `int`, `long`, `signed`, `unsigned` <br/>
        -   Floating-point : `float`, `double` <br/>
    2.  复合类型 <br/>
        -   Enumeration    : `enum` <br/>
        -   Pointer        : `int*`, `Persion*` <br/>
        -   Array          : `int[10]` <br/>
        -   Function       : `int()` <br/>
        -   REference      : `T&` <br/>
        -   Class/Union    : `Persion` <br/>
2.  C++11: 类型推导 <br/>
    新增/扩充类型: <br/>
    
    1.  Integer            : `long long` <br/>
    2.  Null Pointer       : `std::nullptr_t` <br/>
    3.  Scoped Enumeration : `enum class` <br/>
    
    类型推导: <br/>
    
    1.  auto: 根据初始化表达式推导类型 <br/>
    2.  decltype: 获取表达式的类型 <br/>
3.  C++14/C++17: 完善类型推导 <br/>
4.  C++20: Concepts <br/>
{{% /steps %}}

---


## 演进观察 {#演进观察}

1.  C++ 语言本身新增的类型很少; C++ std 中, 增加了很多代表性的类型: <br/>
    1.  智能指针: std::unique_ptr, std::shared_ptr <br/>
    2.  结果: std::optional, std::expected <br/>
2.  C++ 后面重点在演进 `类型推导` <br/>

---


## 对比其他语言 C、Rust、Go {#对比其他语言-c-rust-go}

不看语法差异(Type Specifier), 只去看语言中对Type 的设计. <br/>

语言的类型体系, 体现了语言设计的思想. <br/>

-   C++ 的类型体系丰富(臃肿), 既有底层内存相关, 也有类、引用等抽象机制, 还包括了一些语言本身的补丁类型(比如 Null Pointer) <br/>
-   C 的类型体系非常精简, 重点在数据表示、内存访问和函数操作. 没有C++的类类型和引用类型; <br/>
-   Rust 的类型体系强调所有权, 以及通过枚举和Trait 表达抽象 <br/>

<!--listend-->

1.  对于基础类型(Boolean, Integer, Floating-point, Character, String) 都有支持 <br/>
    C 需要自己构造; C++ 需要借助std <br/>
2.  对于基础复合类型(Array, Enumeration, Pointer, Function) 都有支持 <br/>
3.  对于引用类型, C 没有提供支持 <br/>
4.  对于类类型, C, Rust, Go 都没有提供支持 <br/>

