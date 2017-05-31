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

Paddle中Matrix和Vector相关模块整体结构图如下:

![alt](http://api.paddlepaddle.org/graphviz?dot=https://gist.githubusercontent.com/reyoung/132c11fb589c414fd35ec366fe70c433/raw/d79c584f734c0603901287f25cb2220d929dd117/vec_mat.dot)

### BaseMatrixT

Paddle中所有矩阵与向量相关的类型，都继承自`BaseMatrixT`。BaseMatrixT是一个模板类型，T为可以接受的数据类型。在这个`BaseMatrixT`中并没有维护内存如何申请，而是直接使用了裸指针访问数据。

```cpp
template <typename T>
class BaseMatrixT {
public:
  T* data_;
  bool useGPU_;
  ...
};
```

BaseMatrixT抹平了CPU和GPU实现差异，实现了一些计算函数。在BaseMatrixT中实现可以用同样的代码同时实现CPU和GPU函数。譬如对于Relu函数，BaseMatrixT中的实现为:

```cpp
DEFINE_MATRIX_BINARY_OP(Relu, b = a > 0.0f ? a : 0.0f);
template <typename T>
void BaseMatrixT<T>::relu(BaseMatrixT& b) {
  applyBinary(binary::Relu<T>(), b);
}
```

同时，BaseMatrixT并不是支持所有的计算类型，而是将需要使用的类型在BaseMatrix.cu中进行了特化。这样避免了代码膨胀。

```cpp
template class BaseMatrixT<real>;
template class BaseMatrixT<int>;
```

### VectorT

在BaseMatrix之上，Paddle的向量`VectorT`继承了`BaseMatrixT`，进而继承了BaseMatrix中实现的一些计算函数。在`VectorT`中实现了一些向量独有的函数，并且使用MemoryHandle作为成员变量来管理内存。VectorT的两个子类分别是`CpuVectorT`和`GpuVectorT`，分别实现了CPU和GPU相关的特殊操作。在Vector中，typedef出了两大类型。

```cpp
template <typename T>
class VectorT: public BaseMatrixT<T> {
public:
  MemoryHandlePtr mem;
  VectorT(): BaseMatrixT<T>(data=mem.data_) {}
  ...
};

typedef VectorT<int> IVector;
typedef VectorT<real> Vector;
```

### Matrix

Matrix支持的数据类型就比较简单，不像Vector支持float和int两种数据类型，Matrix只支持float，也就是直接继承自`BaseMatrix<float>`。当矩阵支持的稀疏/稠密类型比较多，他们的类型分别是:

* CpuMatrix: CPU稠密类型的矩阵，即所有的元素在内存中是稠密排布的，中间没有间隔。(没有补零等等)。
* GpuMatrix: GPU稠密类型的矩阵，所有元素在显存中是稠密排布的，中间没有间隔。
* CpuSparseMatrix: CPU稀疏类型矩阵。内部存储三段内存，两组整数数组和一组浮点数数组。CpuSparseMatrix支持两种稀疏表示方式，即CSR和CSC两种稀疏格式。具体参考[wiki](https://en.wikipedia.org/wiki/Sparse_matrix)。无论以何种方式表示稀疏矩阵，两个整数数组表示这个矩阵中哪一个元素非0，浮点数组表示这个非零元素的值。 稀疏矩阵可以不显示的设置稀疏元素值，即浮点数数组可以为NULL。如果为NULL则表示，非零值元素的值为1.
* GpuSparseMatrix: 与CpuSparseMatrix类似，只是计算操作位于GPU设备中。
* SparseRowMatrix: SparseRowMatrix是Paddle为了实现神经网络稀疏更新而特殊创造的Matrix。他往往是一个神经网络的参数矩阵。而这个参数矩阵并不包含全量的参数，而是只包含这个参数某些行的稀疏矩阵。但是，这个稀疏矩阵的粒度是行，即要么某一行全为0，要么某一行全有值。并且，使用连续的内存表示所有非稀疏的矩阵行，再加上一个`index`对象表示哪行是空。