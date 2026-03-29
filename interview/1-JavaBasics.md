# Java 基础

> xiaorui，自己结合经历进行面试常见知识点的简要归纳与总结。

## Java 基本数据结构

byte, short, int ,long, float, double, char, boolean

## Java 参数传递方式

只有“按值传递”
- 基本数据类型，传递数值本身
- 引用数据类型：传递引用的内存地址

详解：https://javaguide.cn/java/basis/why-there-only-value-passing-in-java.html

## Java 21 新特性

聚焦于：并发编程革新、代码简洁性提升和垃圾回收优化
- Virtual Threads 虚拟线程
- Record 模式
- Switch 模式匹配
- 分代 ZGC

更多内容：https://javaguide.cn/java/new-features/java21.html

## 接口和抽象类

1. 设计动机：接口是自上而下的；抽象类是自下而上的
2. 方法实现：接口中的方法默认是 public、abstract、default 或静态方法；抽象类可以包含 abstract 方法（没有实现）和具体方法（有实现）
3. 字段定义：接口只能定义常量；抽象类可以定义各种类型的字段（普通变量、静态变量、常量等）
4. 其他：抽象类只能单继承；接口可以有多个实现。

## final、finally 和 finalize

- final：修饰符，修饰类、方法或变量，类不能被继承、方法不能被重写、变量不能被重新赋值
- finally：异常处理的一部分，和 try-catch 配合使用，通常用于释放资源、关闭连接等操作
- finalize：Object 类的方法，JVM 在回收对象前调用，但已标记为废弃，JDK 18 直接 forRemoval


