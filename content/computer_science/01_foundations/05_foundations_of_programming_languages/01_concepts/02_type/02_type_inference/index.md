+++
title = "类型推导"
date = 2026-12-23
draft = false
weight = 2
bookCollapseSection = false
bookHidden = false
+++

## C++ 类型推导 {#c-plus-plus-类型推导}

---


### Auto {#auto}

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

---


### decltype {#decltype}

```C++
int value = 10;
decltype(value) a = 20;  // 返回int
decltype((value)) b = a; // 返回int&
```

1.  规则一: 不带括号的变量名, 直接返回变量的声明类型. <br/>
2.  规则二: 其他表达式, 根据 Value Category 决定类型: <br/>
    
    -   lvalue  -&gt; T&amp; <br/>
    -   xvalue  -&gt; T&amp;&amp; <br/>
    -   prvalue -&gt; T <br/>
    
    > [!NOTE] <br/>
    > 这里的 T 是表达式的类型 <br/>

---


## 对比其他语言 C、Rust、Go {#对比其他语言-c-rust-go}

除了C, 其他语言都需要类型推导. <br/>
为什么都需要类型推导呢? <br/>

类型推导应该是现代语言的标配: <br/>

1.  类型推导, 可以减少重复描述, 对于程序员友好 <br/>
2.  泛型编程需要类型推导 <br/>

