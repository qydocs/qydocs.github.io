+++
title = "return 模型"
draft = false
weight = 4
bookCollapseSection = false
bookHidden = false
+++

## C++ 返回值演进 {#c-plus-plus-返回值演进}

```C++
#include <iostream>

struct A {
  A() { std::cout << "Constructor "; }
  A(const A&) { std::cout << "Copy "; }
  A(A&&) noexcept { std::cout << "Move "; }
};
A create() {
  A a;
  return a;
}
int main() {
  A b = create();
}
```

上面输出的内容, 取决于C++版本和编译器. 看一下C++对return T 的演进: <br/>

{{% steps %}}
1.  C++98/C++03: 拷贝构造 <br/>
    如果 NRVO 没有发生, 上面的输出是 "Constructor Copy Copy", 逻辑流程为: <br/>
    1.  创建局部对象a <br/>
    2.  Copy a 到函数返回结果中 <br/>
    3.  Copy 函数返回结果到局部对象b 中 <br/>
2.  C++11: 移动语义 <br/>
    如果 NRVO 没有发生, 上面的输出是 "Constructor Move Move", 逻辑流程为: <br/>
    1.  创建局部对象a <br/>
    2.  Move a 到函数返回结果中 <br/>
    3.  Move 函数返回结果到局部对象b 中 <br/>
3.  C++17: return prvalue 语义修改 <br/>
    C++17 中修改 `return prvalue` 的语义为: <br/>
    
    > 直接在调用位置构造对象, 不再产生临时对象. <br/>
    
    以前RVO, NRVO 是编译器优化项, C++17 直接修改了对象模型, 使过去依赖 RVO 才能实现的效果, 变为了语言本身规定的行为. <br/>
    
    比如, 下面的代码只会输出 "Constructor", 不再产生临时对象 <br/>
    ```C++
    #include <iostream>
    
    struct A {
      A() { std::cout << "Constructor "; }
      A(const A&) { std::cout << "Copy "; }
      A(A&&) noexcept { std::cout << "Move "; }
    };
    A create() {
      return A{};
    }
    int main() {
      A b = create();
    }
    ```
4.  C++20: 扩大隐式移动: 允许 `右值引用类型的局部变量` 和 `参数` 参与隐式移动 <br/>
    比如下面的代码, a 也会默认使用隐式移动. 但是实现机制不统一: <br/>
    
    1.  将 a 当作右值进行重载决议 <br/>
    2.  如果上面的失败, 再将 a 当作左值进行重载决议 <br/>
    
    <!--listend-->
    
    ```C++
    struct A {
      A(A&&);
    };
    A create(A&& a) {
      return a;
    }
    ```
5.  C++23: 修改C++20 的隐式移动规则 <br/>
    C++23 中规定: <br/>
    
    > 符合条件的move-eligible expression, 在return 中直接按照 xvalue 处理. <br/>
    
    C++20 中的隐式移动有两方面限制: <br/>
    
    1.  围绕 `初始化返回对象` 时的 `构造函数` 重载决议设计 <br/>
    2.  两次重载决议, 先尝试右值, 再尝试左值 <br/>
    
    <!--listend-->
    
    ```C++
    A&& create(A&& a) {
      return a;
    }
    ```
    C++20 中无法把 a 绑定到返回函数结果中 (C++20限制条件1, 需要构造, 而A&amp;&amp; 只是引用绑定) <br/>
    C++23 起开始支持 <br/>
{{% /steps %}}

---


## 从演进看 C++ 在做什么 {#从演进看-c-plus-plus-在做什么}

C++17 之前, `RVO、` `NRVO` 都是编译器优化, 不是语言语义, 是可选项. <br/>
此时的C++ 对象模型非常的自然: 构造、拷贝、移动、析构, 有非常自然的语义. <br/>
虽然因为 RVO, NRVO 的存在, 临时对象可能实际不会生成, 但在语义上, C++ 是通顺的. <br/>

C++17, 修改了return prvalue 语义. 这时候就产生了语义上的分歧: <br/>

-   return prvalue: 直接合并了临时对象、函数返回结果和目标对象 <br/>
-   other: 语义上还是临时对象 -&gt; 函数返回结果 -&gt; 目标对象 <br/>

C++17 确实解决了 prvalue 时的 `对象转移` 问题. <br/>
但非 prvalue, 还依赖 `编译器的NRVO`, 依赖 `构造重载决议`. <br/>
C++20, C++23 没有解决 `非prvalue` 时, 如何合并临时对象、函数返回结果和目标对象. 而是尝试优化 `构造重载决议`. <br/>

这就是现在C++ return 割裂的原因, 还处在尝试阶段, 没有完成return模型统一. <br/>

---


## C++ 对象模型 {#c-plus-plus-对象模型}

为什么一个简单的 `return T` 会让C++ 设计如此多的规则? <br/>
不得不对比一下Rust 的return. <br/>

```Rust
struct A {
    value: String,
}
fn create() -> A {
    let a = A {
        value: String::from("hello"),
    };
    a
}
fn main() {
    let b = create();
}
```

流程逻辑: <br/>

1.  创建 a, 它拥有这个对象 <br/>
2.  return a, 将 a 的所有权转移给调用者. <br/>
3.  调用者获得返回值b <br/>

这里不需要考虑 a 是lvalue, rvalue, prvalue, xvalue, 也不需要考虑选择移动构造函数, 拷贝构造函数. <br/>
Rust 的语言规则直接定义了所有权转移. <br/>

---

而C++ 中不是在转移所有权, 而是在进行对象转移, 对象如何转移? <br/>
C++17 之前只有拷贝构造、移动构造. 都是构造一个新的对象, 然后进行内部数据转移; <br/>
C++17 开始, 对于return prvalue 规定: 不转移了, 直接合并对象. <br/>

---

C++ 没有所有权转移吗? 实际也有, 例如 <br/>

```C++
A a{};
auto b = std::move(a);
```

C++ 中的移动语义也是在进行所有权转移, 但与Rust 的所有权转移又不一样. <br/>

1.  调用方法不同 <br/>
    C++  中的 Move 是一种构造操作, 是在调用 A 的 `移动构造函数`; <br/>
    Rust 中的 Move 是一种语言级语义, 不需要调用移动构造函数 <br/>
2.  Move 之后源对象处理不同 <br/>
    C++  中 Move 之后, 原对象没有销毁, 只是内部状态改变了; <br/>
    Rust 中 Move 之后, 原对象不再是一个可以使用的有效绑定, 也不再负责释放原来的资源. <br/>
3.  Move 结果不同 <br/>
    C++  中 Move 是从一个仍然存在的对象构造另一个对象; <br/>
    Rust 中 Move 是转移一个值的所有权, 并不需要构造一个新的对象. <br/>

Rust 的对象模型保证了其不需要考虑构造新对象作为返回值, 也就不需要处理复杂的return 逻辑. <br/>
而C++ 本质还是在构造并转移新对象. <br/>

