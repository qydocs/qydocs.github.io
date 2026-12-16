+++
title = "值类型"
draft = false
weight = 3
bookCollapseSection = false
+++

## 演进 {#演进}

{{% steps %}}
1.  C++98/C++03: C 概念中的值模型: `lvalue`, `rvalue` <br/>
    lvalue: 可以在表达式左侧的值; <br/>
    rvalue: no-lvalue <br/>
2.  C++11: 值模型重构 <br/>
    
    C++ 为了适配移动语义, 需要知道这个 `值` 是否可以移动. <br/>
    rvalue: <br/>
{{% /steps %}}

