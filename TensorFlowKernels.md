In the [previous article](TensorFlow-Ops), we discussed TensorFlow ops.  In this article we review kernels.

## Kernels

Again, let us start from a real example, the [Abs kernel](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/kernels/cwise_op_abs.cc.html#31):

```cpp
REGISTER5(UnaryOp, CPU, "Abs", functor::abs, float, Eigen::half, double, int32,
          int64);
```

where macro [`REGISTER5`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/kernels/cwise_ops_common.h.html#440) means calling [`REGISTER`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/kernels/cwise_ops_common.h.html#_M/REGISTER) for 5 times. And `REGISTER` calls [`REGISTER_KERNEL_BUILDER`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/op_kernel.h.html#_M/REGISTER_KERNEL_BUILDER):

```cpp
#define REGISTER(OP, D, N, F, T)                                             \
  REGISTER_KERNEL_BUILDER(Name(N).Device(DEVICE_##D).TypeConstraint<T>("T"), \
                          OP<D##Device, F<T>>);
```

So above call to `REGISTER5` expands to

```cpp
REGISTER_KERNEL_BUILDER(Name("Abs").Device(DEVICE_CPU).TypeConstraint<float>("float"), UnaryOp<CPUDevice, functor::abs<float>>);
REGISTER_KERNEL_BUILDER(Name("Abs").Device(DEVICE_CPU).TypeConstraint<Eigen::half>("Eigen::half"), UnaryOp<CPUDevice, functor::abs<Eigen::half>>);
REGISTER_KERNEL_BUILDER(Name("Abs").Device(DEVICE_CPU).TypeConstraint<double>("double"), UnaryOp<CPUDevice, functor::abs<double>>);
REGISTER_KERNEL_BUILDER(Name("Abs").Device(DEVICE_CPU).TypeConstraint<int32>("int32"), UnaryOp<CPUDevice, functor::abs<int32>>);
REGISTER_KERNEL_BUILDER(Name("Abs").Device(DEVICE_CPU).TypeConstraint<int64>("int64"), UnaryOp<CPUDevice, functor::abs<int64>>);
```

There is another macro invocation for registering  GPU versions of Abs:

```cpp
REGISTER4(UnaryOp, GPU, "Abs", functor::abs, float, Eigen::half, double, int64);
```

which expands to:

```cpp
REGISTER_KERNEL_BUILDER(Name("Abs").Device(DEVICE_GPU).TypeConstraint<float>("float"), UnaryOp<GPUDevice, functor::abs<float>>);
REGISTER_KERNEL_BUILDER(Name("Abs").Device(DEVICE_GPU).TypeConstraint<Eigen::half>("Eigen::half"), UnaryOp<GPUDevice, functor::abs<Eigen::half>>);
REGISTER_KERNEL_BUILDER(Name("Abs").Device(DEVICE_GPU).TypeConstraint<double>("double"), UnaryOp<GPUDevice, functor::abs<double>>);
REGISTER_KERNEL_BUILDER(Name("Abs").Device(DEVICE_GPU).TypeConstraint<int64>("int64"), UnaryOp<GPUDevice, functor::abs<int64>>);
```

Each line registers a specialization of class template `UnaryOp` as a kernel version for a specified device and numeric type.

### `REGISTER_KERNEL_BUILDER`

[`REGISTER_KERNEL_BUILDER`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/op_kernel.h.html#_M/REGISTER_KERNEL_BUILDER) is defined as:

```cpp
#define REGISTER_KERNEL_BUILDER(kernel_builder, ...) \
  REGISTER_KERNEL_BUILDER_UNIQ_HELPER(__COUNTER__, kernel_builder, __VA_ARGS__)

#define REGISTER_KERNEL_BUILDER_UNIQ_HELPER(ctr, kernel_builder, ...) \
  REGISTER_KERNEL_BUILDER_UNIQ(ctr, kernel_builder, __VA_ARGS__)

#define REGISTER_KERNEL_BUILDER_UNIQ(ctr, kernel_builder, ...)          \
  static ::tensorflow::kernel_factory::OpKernelRegistrar                \
      registrar__body__##ctr##__object(                                 \
          SHOULD_REGISTER_OP_KERNEL(#__VA_ARGS__)                       \
              ? ::tensorflow::register_kernel::kernel_builder.Build()   \
              : nullptr,                                                \
          #__VA_ARGS__, [](::tensorflow::OpKernelConstruction* context) \
                            -> ::tensorflow::OpKernel* {                \
                              return new __VA_ARGS__(context);          \
                            });
```

The introduction of `REGISTER_KERNEL_BUILDER_UNIQ_HELPER` and `REGISTER_KERNEL_BUILDER_UNIQ` are to use `__COUNTER__`, a pre-defined macro provided by [GCC](https://gcc.gnu.org/onlinedocs/cpp/Common-Predefined-Macros.html) and Visual C++:

> This macro expands to sequential integral values starting from 0. In conjunction with the ## operator, this provides a convenient means to generate unique identifiers. Care must be taken to ensure that __COUNTER__ is not expanded prior to inclusion of precompiled headers which use it. Otherwise, the precompiled headers will not be used.

From above macro definitions, we see that it's the constructor of [`::tensorflow::kernel_factory::OpKernelRegistrar`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/op_kernel.h.html#tensorflow::kernel_factory::OpKernelRegistrar) who registers a kernel.  This constructor's definition is:

```cpp
  typedef OpKernel* (*Factory)(OpKernelConstruction*);
  OpKernelRegistrar(const KernelDef* kernel_def, StringPiece kernel_class_name,
                    Factory factory) {
```

And one of above variant of Abs expands to 

```cpp
static ::tensorflow::kernel_factory::OpKernelRegistrar registrar__body__4__object(
    true ?
    ::tensorflow::register_kernel::Name("Abs").Device(DEVICE_CPU).TypeConstraint<int64>("T").Build() :
    nullptr,
    "UnaryOp< CPUDevice, functor::abs<int64>>",
    [](::tensorflow::OpKernelConstruction* context) -> ::tensorflow::OpKernel* {
      return new UnaryOp< CPUDevice, functor::abs<int64>>(context);
    });
```

### `KernelDef` and `KernelDefBuilder`

Above Abs example creates the first parameter of type `KernelDef` by calling the constructor of [`Name`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/op_kernel.h.html#_ZN10tensorflow15register_kernel4NameC1EPKc).  `Name` is a sub-class of [`KernelDefBuilder`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/kernel_def_builder.h.html#tensorflow::KernelDefBuilder), whose [`Build` method](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/kernel_def_builder.h.html#_ZN10tensorflow16KernelDefBuilder5BuildEv) returns the address of data member [`KernelDef KernelDefBuilder::kernel_def_`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/kernel_def_builder.h.html#tensorflow::KernelDefBuilder::kernel_def_).  [`KernelDef`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/contrib/cmake/tensorflow/core/framework/kernel_def.pb.h.html#tensorflow::KernelDef) is a protobuf message.

[`KernelDefBuilder`'s constructor](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/kernel_def_builder.cc.html#_ZN10tensorflow16KernelDefBuilderC1EPKc) fills in `KernelDef::op_name`.

[`KernelDefBuilder::Device`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/kernel_def_builder.cc.html#_ZN10tensorflow16KernelDefBuilder6DeviceEPKc) fills in `KernelDef::device_type`.

[`KernelDefBuilder::TypeConstraint`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/kernel_def_builder.h.html#_ZN10tensorflow16KernelDefBuilder14TypeConstraintEPKc) is a method template, whose definition is as follows:

```cpp
template <class T>
KernelDefBuilder& KernelDefBuilder::TypeConstraint(const char* attr_name) {
  return this->TypeConstraint(attr_name, DataTypeToEnum<T>::v());
}
```

where [`DataTypeToEnum`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/types.h.html#tensorflow::DataTypeToEnum) is a class template, whose each specialization maps a C++ type to an enum ID.

`OpKernelRegistrar`'s constructor calls [`OpKernelRegistrar::InitInternal`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/op_kernel.cc.html#tensorflow::KernelRegistration) to register its three parameters to a [singleton registry](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/op_kernel.cc.html#tensorflow::KernelRegistration).  The third parameter is a C++ lambda, which, if called, allocates and returns a kernel object.

### Selective Registration

Note that [`SHOULD_REGISTER_OP_KERNEL`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/selective_registration.h.html#40) defines a selective registration mechanism like [`SHOULD_REGISTER_OP`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/selective_registration.h.html#44) does, as we explained in the previous article.  `SHOULD_REGISTER_OP_KERNEL` defaults to `true`, unless `-DSELECTIVE_REGISTRATION` is given to GCC, where only classes whose names are listed in variable `kNecessaryOpKernelClasses` in header file `ops_to_register.h` would be registered.

### UnaryOp

The definition of a kernel includes a `KernelDef` protobuf message, the kernel class's name, and a lambda which allocates a kernel object.  Please be aware that kernels must be derived from [`OpKernel`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/op_kernel.h.html#tensorflow::OpKernel).  We will go on reviewing the definition and creation of kernels in following articles.
