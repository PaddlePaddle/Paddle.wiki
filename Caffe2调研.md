
### Context


`Context`是与特定设备相关的操作的封装，其中包含了在具体设备上运行Operator所必须的各种内容。它作为Tensor和Operator的模板参数，用于特化出不同设备上的Tensor和Operator。

```c++
template <class Context> class Tensor {};

template <class Context>
class Operartor : public OperarorBase {};
```
根据具体设备的不同，Context可以有各种各样的类型，例如CPUContext，CUDAContext等。所有的Context都必须实现以下几个函数：

- `static void* New(size_t nbytes)`设备上的内存申请
- `static void* Delete(void* data)`设备上的内存释放
- `void SwitchToDevice()`实现切换设备的方法
- `bool FinishDeviceComputation()`Operator在设备上运行结束后的收尾工作
- `template <class SrcContext, class DstContext> void CopyBytes(...)`实现不同设备之间相互拷贝的方法
- `template <typename T, class SrcContext, class DstContext> void Copy(...)`对`void CopyBytes(...)`的封装

当然，在这些必须的函数基础上，Context可以根据自己的实际情况包含一些自己独有的函数，例如：
- 负责特定设备上的资源管理，比如CUDAContext包含的stream，cublasHandle等
- 负责随机数的生成

在Tensor和Operator中，包含一个Context类型的成员变量`context_`。当Tensor和Operator需要执行与设备相关的操作时，就调用`context_`中的对应函数来实现。

### Tensor

对特定设备上一段连续内存的View，包含一个指向内存块的std::shared_ptr<void>指针

```c++
typedef int64_t TIndex;
template <class Context>
class Tensor {
protected:
  vector<TIndex> dims_;
  TypeMeta meta_;
  std::shared_ptr<void> data_;
};
```

`data_`指向一块连续的内存，```meta_```中存储了该块内存的数据类型信息。

### Blob
Blob是一个通用的放置一个有类型指针的容器，通常情况下放置的是Tensor。 Blob负责管理存放的指针。

```c++
class Blob {
public:
  Blob() : meta_(), pointer_(nullptr) {}
  ~Blob() { Reset(); }
private:
  TypeMeta meta_;
  void* pointer_ = nullptr;  
};
```

### Operator

Operator在特定设备上执行，所有的派生类必须实现RunOnDevice的方法，用于描述在特定设备上执行的计算。


```c++
class OperatorBase {
private:
  OperatorDef operator_def_;
  vector<const Blob*> inputs_;
  vector<Blob*> outputs_;
}


template <class Context>
class Operator : public OperatorBase {
public:
  virtual bool RunOnDevice() = 0;
protected:
  Context context_;  
};
```

描述神经网络forward与backward计算的Operator是分开的，Caffe2实现了一套注册机制，用于方便的增加新的Operator。

在Caffe2中所有计算都使用Operator进行表示，包括optimizer，多GPU通信，多机通信，数据载入等。下面举例进行说明：

```c++
template <typename T, class Context>
class AdagradOp final : public Operator<Context> {};


class NCCLAllreduceOp final : public Operator<CUDAContext> {};
class NCCLBroadcastOp final : public Operator<CUDAContext> {};


template <class Context>
class AllreduceOp final : public Operator<Context> {};

template <class Context>
class BroadcastOp final : public Operator<Context> {}; 


template <class Context>
class CreateDBOp final : Operator<Context> {
public:
  bool RunOnDevice() final {
    OperatorBase::Output<db::DBReader>(0)->Open(
        db_type_, db_name_, num_shards_, shard_id_);
    return true;
  }
};
```


### Net

Net中包含了一系列Operator。Caffe2中基于NetBase，派生出了SimpleNet。


```c++
class NetBase {
public:
  virtual bool Run() = 0;
};


class SimpleNet : public NetBase {
protected:
  vector<unique_ptr<OperatorBase>> operarors_;
};

```

SimpleNet会依次执行所包含的Operator。同时，为了进一步的优化神经网络的执行过程，Caffe2也提供了DAGNetBase。DAGNetBase要较为复杂，同时需要实现自己的执行引擎。

```c++
namespace internal {
struct OperatorNode {
  unique_ptr<OperatorBase> operator_;
  vector<int> children_;
  vector<int> parents_;
  std::atomic<int> runtime_parent_count_;
  bool is_chain_statr_ = false;
};

struct OpGraphNode {
  vector<int> children_;
  vector<int> parents_;
  int visited_inputs = 0;
  int num_orig_parents_;
};
}

class DAGNetBase : public NetBase {

protected:
  virtual bool RunAt(const std::vector<int>& chain) = 0;
  
  std::vector<internal::OperatorNode> operator_nodes_;
  ExecutionChains execution_chains_;
  std::vector<std::thread> workers_;
};


class DAGNet : public DAGNetBase {};

class AsyncDAGNet : public DAGNetBase {
protected:
  std::vector<int32_t> eventRecorded_;
  std::vector<std::unique_ptr<internal::Event>> events_;  
};
```

### Workspace

Workspace中包含了一切运行时创建的对象，包括所有的Blob，以及Net等。

```c++
class Workspace {
private:
  BlobMap blob_map_;
  NetMap net_map_;
};
```

### 总结
Caffe2的一些有待考虑的设计如下：

- 不支持multi-thread训练
- 通过NCCL库支持multi-GPU训练；在C++端封装NCCL相关的allreduce，gather等op；然后在Python端实现parallize_model，调用NCCL的相关op
- 与Python强绑定；使用pybind11库来直接暴露C++的API；没有实现C-API，无法增加多语言的绑定

Caffe2的优点：

- CPU代码和GPU代码组织清晰，编译简洁
- 所有的操作都抽象为Operator，接口统一
- 提供了顺序执行的SimpleNet，以及可以并行执行的DAGNet



