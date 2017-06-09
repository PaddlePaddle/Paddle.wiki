## Register Ops and Kernels

Let's take the Abs Op as an example.

The [Op definition](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/ops/math_ops.cc.html#152) is as follows:

```cpp
REGISTER_OP("Abs")
    .Input("x: T")
    .Output("y: T")
    .Attr("T: {half, float, double, int32, int64}")
    .SetShapeFn(shape_inference::UnchangedShape)
    .Doc(R"doc(
Computes the absolute value of a tensor.

Given a tensor `x`, this operation returns a tensor containing the absolute
value of each element in `x`. For example, if x is an input element and y is
an output element, this operation computes \\(y = |x|\\).
)doc");
```

### `REGISTER_OP`

`REGISTER_OP`  is a macro defined at [here](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/op.h.html#294):

```cpp
#define REGISTER_OP(name) REGISTER_OP_UNIQ_HELPER(__COUNTER__, name)
#define REGISTER_OP_UNIQ_HELPER(ctr, name) REGISTER_OP_UNIQ(ctr, name)
#define REGISTER_OP_UNIQ(ctr, name)                                          \
  static ::tensorflow::register_op::OpDefBuilderReceiver register_op##ctr    \
      TF_ATTRIBUTE_UNUSED =                                                  \
          ::tensorflow::register_op::OpDefBuilderWrapper<SHOULD_REGISTER_OP( \
              name)>(name)
```

It calls `OpDefBuilderWrapper`'s constructor.  Then all subsequent calls to `.Input(...)`, `.Output(...)`, etc just calls `OpDefBuilder`'s corresponding methods and return `*this`.  These methods parses Op definitions into a `OpDefBuilder` typed variable. When this variable is assigned to `OpDefBuilderReceiver` type, the latter's constructor registers the definition.


### Selective Registration

In above code snippet, [`SHOULD_REGISTER_OP(name)`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/selective_registration.h.html) is `true` by default.  However, if we pass `-DSELECTIVE_RGISTRATION` to GCC, only Ops declared in an `ops_to_register.h` file are registered and will be linked.  This limits the size of the generated binary file.

The class template [`OpDefBuilderWrapper`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/op.h.html#tensorflow::register_op::OpDefBuilderWrapper) accepts a template parameter `should_register`.  The specialization with `should_register=true` contains a data member of type `OpDefBuilder`, and all its methods calls methods of `OpDefBuiilder`.  The specialization with `should_register=false` has the same set of methods but defined as no-ops.

### `OpDefBuilder`

`OpDefBuilder`'s methods process their inputs into data member [`OpRegistrationData OpDefBuilderWrapper::op_reg_data_;`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/op_def_builder.h.html#tensorflow::OpDefBuilder::op_reg_data_).

[`OpRegistrationData`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/op_def_builder.h.html#tensorflow::OpRegistrationData) is a C++ struct:

```cpp
struct OpRegistrationData {
 public:
  OpRegistrationData() {}
  OpRegistrationData(const OpDef& def) : op_def(def) {}

  OpDef op_def;
  OpShapeInferenceFn shape_inference_fn;
};
```

where [`OpDef`](https://github.com/tensorflow/tensorflow/blob/master/tensorflow/core/framework/op_def.proto) is a proto message of

```proto
optional string name = 1;
repeated .tensorflow.OpDef.ArgDef input_arg = 2;
repeated .tensorflow.OpDef.ArgDef output_arg = 3;
repeated .tensorflow.OpDef.AttrDef attr = 4;
...
```

[`OpShapeInferenceFn`](http://yangff.coding.me/tf-doc/codebrowser/codebrowser/tensorflow/core/framework/op_def_builder.h.html#tensorflow::OpShapeInferenceFn) is defined as:

```cpp
typedef std::function<Status(shape_inference::InferenceContext* c)> OpShapeInferenceFn;
```