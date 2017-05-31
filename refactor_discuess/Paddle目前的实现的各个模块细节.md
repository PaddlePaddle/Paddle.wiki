Paddle的整体模块如下图所示:

![alt](http://api.paddlepaddle.org/graphviz?dot=https://gist.githubusercontent.com/reyoung/40d26306f4c06311401d0d14b17479fb/raw/60da6a0e9ece909a2d78a56a65b8ac05ad208f70/PaddleArchiGlobal)

*  Math中有各种矩阵和向量的实现，矩阵和向量基类是BaseMatrix。
* 矩阵和向量组成了神经网络的参数Parameter和神经网络层的输入和输出Arguments。
* Layer使用Argument和Parameter完成计算。
* GradientMachine是一个把神经网络各个层组合在一起调用的类型。这是个基类，具有神经网络常见的`forward`,`backward`函数，并且处理了单机多线程和多显卡的功能。
* Trainer调用`GradientMachine`计算出参数的梯度。
* ParameterUpdater将梯度优化到参数值上。
* Trainer优化的拓扑结构是Python端的config_parser.py程序生成的。


# Math

Math模块是Paddle的数学计算模块。这个模块里主体分为两个部分。

* MemoryHandle: 申请，管理内存和显存的模块。Paddle中的所有计算都是对MemoryHandle的操作。
* Matrix/Vector: Paddle中实现计算逻辑的类型。本质上是MemoryHandle的一个view。

简单的说，这段代码的逻辑为:

```cpp
class MemoryHandle {
public:
   void* buffer;
   size_t size;
   ...
};

class Matrix {
public:
  MemoryHandlePtr memory;
  
  void do_XXX(...);
  void add(...);
  void mul(...);
}
```

下面分子模块介绍Math的细节。

## MemoryHandle

MemoryHandle本质上是对一段内存的抽象。包括这段内存的地址和大小。这段内存可以是申请在普通内存上，也可以是申请在GPU设备上。

![alt](http://api.paddlepaddle.org/graphviz?dot=https://gist.githubusercontent.com/reyoung/34f01e4ca2aa11b286f5c58f626b8f6c/raw/d71086662337b450ecf42d2c628c092e1ef355b0/)

MemoryHandle实际上被Matrix与Vector使用，而Matrix实际上是作为MemoryHandle的view，其中的操作都是直接对这段内存的修改。

值得注意的是，MemoryHandle本身申请的内存是无类型的，这段内存具体是整数，还是浮点数，都由上层的使用者决定。甚至一个MemoryHandle可能会被多个内存解释。譬如稀疏矩阵中，三个数组(两个整数数组做index，一个浮点数数组表示数据)，都使用同一个MemoryHandle申请。

而在MemoryHandle之下，使用了一些工具类帮助申请内存/显存，他们是`StorageEngine`,`PoolAllocator`,`Allocator`。这些类只被MemoryHandle使用。

## Matrix/Vector
