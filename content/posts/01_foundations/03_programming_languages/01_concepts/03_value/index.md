+++
title = "C++ 值类别"
draft = false
weight = 3
bookCollapseSection = false
bookHidden = false
+++

## C++ 值类别演进 {#c-plus-plus-值类别演进}

{{% steps %}}
1.  C++98/C++03: C 概念中的值类别: `lvalue`, `rvalue` <br/>
    lvalue: 可以在表达式左侧的值; <br/>
    rvalue: no-lvalue <br/>
2.  C++11: 值类别重构: `lvalue`, `xvalue`, `prvalue` <br/>
    C++11 引入了移动语义: 可以移动对象, 而不必拷贝 <br/>
    为了实现, 需要让构造函数可以区分是在拷贝构造, 还是移动构造 <br/>
    
    拷贝构造函数如下: <br/>
    ```C++
    T (const T&);
    ```
    如何设计移动构造函数呢? <br/>
    C++ 的选择是创建一个接受 `右值引用` 的构造函数, 用来表示移动构造. <br/>
    ```C++
    T (T&&);
    ```
    左值引用T&amp;, 允许接受左值表达式. <br/>
    右值引用T&amp;&amp;, 也是引用, 需要接受一个表达式. <br/>
    
    ---
    
    什么样的表达式允许绑定到右值引用? 或者更准确的说, 移动语义应该要支持哪些表达式? <br/>
    C++11 中对以下表达式进行了支持: <br/>
    
    1.  对于已经存在的对象, 允许通过一种方案, 把左值表达式转为 `可以绑定右值引用的` 表达式 <br/>
    2.  对于纯右值表达式, 也允许绑定到右值引用 <br/>
    
    C++11 对上述的实现非常粗暴直接: <br/>
    
    1.  提供std::move(T), 把左值表达式转为右值类型(xvalue) <br/>
        C++ 将这种 `具有对象身份`, `同时属于右值的` 表达式称为 `xvalue (Expiring Value)` <br/>
    2.  保留不具有对象身份的纯右值表达式 <br/>
        C++ 将这种 `没有对象身份的, 同时属于右值的` 表达式成为 prvalue (Pure RValue) <br/>
    
    因此, 右值 `rvalue` = xvalue ∪ prvalue <br/>
    
    ---
    
    对于有对象身份的表达式, 统称为 `glvalue (Generalized Lvalue)` <br/>
    glvalue = lvalue ∪ xvalue <br/>
3.  C++17: prvalue 语义修改 <br/>
    
    > C++17 允许 prvalue 直接初始化最终的目标对象. <br/>
    > 不再先产生一个临时对象, 再进行对象转移, 而是直接合并了临时对象、目标对象. <br/>
{{% /steps %}}

---


## C++ Auto 值推导 {#c-plus-plus-auto-值推导}

1.  Auto: 按值推导表达式, 忽略引用、 const 等属性 <br/>
2.  Auto&amp;: 按引用推导 <br/>
3.  Auto&amp;&amp;: 如果传入的是左值, 就是左值引用; 如果是右值, 就是右值引用 <br/>
    Auto&amp;&amp; 主要是为了完美转发. 使用场景基本在模板中. <br/>
    比如下面的例子: <br/>
    ```C++
    template<typename T>
    void wrapper(T&& value) {
      process(std::forward<T>(value));
    }
    ```
    
    1.  如果没有T&amp;&amp;, 传入的时候会丢失 T 的左值右值属性. <br/>
        但现在可以获得 T 的真实值属性 <br/>
    2.  value 是左值, 直接传递给函数, 仍然会丢失 T 的属性. <br/>
        std::forward&lt;T&gt; 可以在传递的时候, 保留 T 的属性 <br/>

