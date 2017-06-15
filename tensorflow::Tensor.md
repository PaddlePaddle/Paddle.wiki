# TenorFlow's Tensor

[`tensorflow::Tensor`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/tensor.h.html#tensorflow::Tensor) represents a n-dimensional array of values, like `caffe2::Tensor`.

Different from `caffe2::Tensor<Context>`, which is a template, `tesnorflow::Tensor` is a class.

`caffe2::Tensor<Context>`'s constructor doesn't allocate memory; instead, memory allocate is delayed till the `mutable_data` is called.  Whereas `tensorflow::Tensor` [allocates the memory](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/tensor.cc.html#321).

`caffe2::Tensor<Context>`'s template methods `data<T>` and `mutalbe_data<T>` can return an array of any typed elements -- `caffe2::Tensor::meta_` records the most recently returned (and allocated) element type.  Whereas `tensorflow::Tensor`'s constructor accepts a [`DataType`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/contrib/cmake/tensorflow/core/framework/types.pb.h.html#tensorflow::DataType) typed parameter that specifies the element type.

`caffe2::Tensor<Context>` supports only numerical typed elements.  Whereas `tensorflow::Tensor` supports [`string`-typed elements](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/tensor.cc.html#tensorflow::(anonymousnamespace)::Helper).

`caffe2::Tensor<Context>` doesn't support accessing data in protobuf messages.  Whereas `tensorflow::Tensor` [does](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/tensor.cc.html#tensorflow::(anonymousnamespace)::ProtoHelper).

`caffe2::Tensor<Context>`'s destructor doesn't free memory; instead, its data member `shared_ptr<T> data_` does.  Whereas `tensorflow::Tensor`'s destructor takes the responsibility to free memory.   In addition, `tensorflow::Tensor` counts the reference of the memory by itself, whereas `caffe2::Tensor<Context>` utilizes `shared_ptr` for that.

## `TensorShape`

The shape of a tensor is represented by [`tensorflow::TensorShape`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/tensor_shape.h.html#tensorflow::TensorShape), which can be constructed from a list of `int64` values, or from a protobuf message [`TensorShapeProto`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/contrib/cmake/tensorflow/core/framework/tensor_shape.pb.h.html#tensorflow::TensorShapeProto).

`TensorShape` supports various representations of a shape because most tensors are low dimensional.  This brings more complexity than Caffe2's `vector<int64_t>`.  Indeed, `tensor_shape.h` and `tensor_shape.cc` take 759 lines of C++ code in total -- more than the very candy `majel::Dim` that takes 498 lines.
