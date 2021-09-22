# 前言

本笔记来自学习候捷老师的《C++面向对象高级开发》课程。该课程在B站上就有，B站果然是一个学习的网站。

以下内容会尽量按照课程对应的章节做一些学习心得、或者笔记。由于时间有限，可能不会每一个章节都涉及，但会尽量做全，把一些想法及时记录下来。

引用一句候老师的话来自勉：
> 希望学完这个课程，可以一出手就有大家风范，是一个受过良好训练的程序员。

# C++面向对象高级开发

## 复习String类的实现过程


这是类的两种经典写法之一的————class with pointer。 最大的特点就是类的数据包含指针。
指针指向的是heap的内存，并不是类的stack内存空间。所以这种类的`析构函数`必须实现，并且是使用array delete来把heap的内存空间释放。
如果没有使用array delete，而是只使用了delete，那只会调用一次delete函数，并不会把指针指向的数组空间都释放，这时就会引起memery leak（内存泄漏）。

这时的memery leak，是由指针指向的heap空间没有被释放引起的，并不是由于类的指针所在空间引起的。

Big Three中的析构函数讲完后，还有copy ctor和copy assigment operator。
`copy cotr`是一个构造函数，特点是参数类型与类的类型一样，就是说把与当前类相同的参数传入，再创建一个新的对象。
这是与普通的构造函数不同的地方。

`copy assigmen oprator`是一个赋值操作，函数名是`operator=`。这是把一个对象赋值给另一个对象。要注意的是，当赋值给自己时，要做判断，如果不判断，不仅是做了多余的动作，还是错误的。因为这个操作，第一步就是把原来的指针释放掉，再去申请空间，把另一个指针内容进行赋值。如果赋值给自己，没有做判断，在第一次就把自己释放了，第二步就不知道申请多大的空间了，第三步更没有内容进行复制了。所以一定要做指针对自己赋值的判断。

另外，还有一个小细节, `operator=(const String& str)`就是在参数里的&，是typename &，是pass by referece(引用)。而在赋值中的`this == &str`，这是& object, 是指address of(取地址)。要分清楚变量是object还是pointer，当需要把一个obect赋值给一个pointer时，就要使用address of。


# C++新标准

## 语言

### Header files

- 新式的不再带`.h`，并且开头加了一个`c`，如`#include <cstdio>`
- 旧式的依然有效，如：`#include <stdio.h>`

### 确认C++的版本

`cout<<__cplusplus<<endl;`， 当输出是201103时，才是支持C++2.0的编译器。

### variadic Templates

可变长参数，参数个数可变，并且参数类型也是可变的。

```c++
void print() {}

template <typename T, typename... Types>
void print(const T& firstArg, const Types&... args) {
    cout<<firstArg<<endl;
    print(args...);
}
```

可以很方便地实现递归，要注意结束条件，结束条件可以是只有一个参数，或者没有参数。另一个再加实用的例子是`hash_val`，详细见课程视频。

这个`原子弹`真的太强了，特别是第三个例子中的`tuple`的递归继承，真是意想不到。

- 第二个hash的例子中，为什么结束条件是包含一个参数的呢？而在第一个print的例子中，结束条件是空的。这里不同的结束条件，编译器是怎样处理的？

编译器是找到最符合条件的函数去执行。

## STL标准库与泛型编程

### STL体系结构基础介绍

介绍了STL中的6大部件：容器、分配器、适匹器、仿函数、迭代器、算法。并展示了一段很小的很简单的代码，使用到了这6个部件，简单地说明了不同部件的用法。

### 容器之分类与各种测试（一）

详细介绍了各种容器，大致可以分为两类：

- 序列容器（Sequence Containers）
   - Array：定长、连续空间
   - Vector：可从尾部扩展，连续空间
   - Dequeue：可从两端扩展，连续空间
   - List：双向链表
   - ForwardList：单向链表
- 关联容器（Associative Containers）
    - Set：每个节点只有一个值
    - Map：每个节点由key-value构成
    - Unordered Set：用Hash Table实现
    - Unordered Map

并详细讲解了对Array的性能测试用例。