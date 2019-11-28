# OP规范：OP中不允许注册未使用的Input

> 规范概要：
> 
> - 第1节，本规范说明
> - 第2节，本规范的检查方法
> - 第3节，未通过检查的修改建议
> 
> 补充说明：
> 
> 1. 规范在执行过程中，可能会发现现有规范未考虑到的方面，需要在实施过程中不断补充与完善，也请大家积极反馈意见。
> 2. 当前白名单中的OP需要进一步确认未通过的原因，对于可通过修改OP代码解决的，需要进行相应的修改。

## 本规范说明
目前，Paddle中OP的input是通过`OpMaker/GradOpMaker`中注册的。然而，部分OP存在着注册了一些input，单实际kernel计算中未使用该input的问题。该问题会导致:

* 显存（内存）浪费。在显存回收（GC）策略中，需要计算引用计数，如果某个variable被设置OP的input，则引用计数会+1，如果该input实际上并未使用，则会导致该input的存活时间变长，不能及时回收。

* 代码前后不一致。注册Input说明是需要使用的，但是实际上却并未使用。

因此，为了检查提高Paddle的显存性能，减少OP中未使用的input，提出了本条规范，并在CI中添加了相应的检查方法。

## 本规范的检查方法
* 在OpKernel运行前，初始化一个`ThreadLocal set`，用于记录该使用的input。
在调用`ExecutionContext`的`Input / MultiInputVar / MultiInput / Inputs`等接口的时候记录使用的input的name，加入set中。
* 在OpKernel运行后，将OP的inputs与set进行比较，找出未使用的input。
  * 跳过使用`mkldnn`的OP，因为`mkldnn`使用特殊的内存复用方法且运行在CPU，不影响显存。
  * 跳过注册过`NoNeedBufferVarsInference`的input，因为这些input不占用显存。
  * 跳过未初始化tensor的input，因为这些input不占用显存。
* 设置`FLAGS_enable_unused_var_check`控制该检查的开启和关闭，目前只在PR_CI_Coverage中开启，因为该CI运行的单测较全。

## 未通过检查的修改建议
