# Op开发手册(Operator Development Manual)
- 报错信息优化规范(Error Message Optimization Standard)
  * [报错信息文案书写规范（Error Message Writing Specification）](https://github.com/PaddlePaddle/Paddle/wiki/Paddle-Error-Message-Writing-Specification)
  * [PADDLE_ENFORCE 改写规范（PADDLE_ENFORCE Rewriting Specification）](https://github.com/PaddlePaddle/Paddle/wiki/PADDLE_ENFORCE-Rewriting-Specification)

- Op精度规范（Operator Accuracy Standard）
  * [OP单测必须含有大尺寸输入的测试用例 （OP test must include the test case with large size input）](https://github.com/PaddlePaddle/Paddle/wiki/OP-test-input-shape-requirements)
  * [Op单测必须调用check_grad （Gradient check is required for OP test）](https://github.com/PaddlePaddle/Paddle/wiki/Gradient-Check-Is-Required-for-Op-Test)
  * [OP单测中精度不容许自行放大阈值 (Default Threshold Value Of Accuracy Test Should Not Modified)](https://github.com/PaddlePaddle/Paddle/wiki/OP-test-accuracy-requirements)
  * [单测精度升级到float64  (Upgrade the precision of OP test from float32 to float64) ](https://github.com/PaddlePaddle/Paddle/wiki/Upgrade-OP-Precision-to-Float64)

- Op开发规范(Operator Development Standard)
  * [不允许注册未使用的输入（OP Should Not Have Unused Input）](https://github.com/PaddlePaddle/Paddle/wiki/OP-Should-Not-Have-Unused-Input)
  * [Input/Output/Attribute只能做兼容修改 (OP Input/Output/Attribute Compatibility Modification)](https://github.com/PaddlePaddle/Paddle/wiki/OP-Input-Output-Attribute-Compatibility-Modification)
  * [Op禁止调用ShareDataWith和ShareBufferWith方法 (ShareDataWith/ShareBufferWith are prohibited in OP)](https://github.com/PaddlePaddle/Paddle/wiki/ShareDataWith-and-ShareBufferWith-are-prohibited-in-OP)
  * [通用类Op数据类型须注册完整（Data types of generic OP must be fully registered）](https://github.com/PaddlePaddle/Paddle/wiki/Data-types-of-generic-Op-must-be-fully-registered)

- Op单测规范(Operator Unit-test Standard)
  * [不允许禁用单测（Deleting-unit-test-is-forbidden）](https://github.com/PaddlePaddle/Paddle/wiki/Deleting-unit-test-is-forbidden)
  * [OP单测不运行禁用compile/runtime一致性检测方法（It's forbidden to disable compile_vs_runtime check in OP test）](https://github.com/PaddlePaddle/Paddle/wiki/Compile_vs_Runtime-Check-Specification)
  * [Sequence相关Op单测中必须包含batch size为1的LoDTensor输入](https://github.com/PaddlePaddle/Paddle/wiki/It-is-required-to-include-LoDTensor-input-with-batch_size=1-in-sequence-OP-test)
  * [Sequence相关Op单测中必须包含instance size为0的LoDTensor输入](https://github.com/PaddlePaddle/Paddle/wiki/It-is-required-to-include-LoDTensor-input-with-instance_size=0-in-sequence-OP-test)