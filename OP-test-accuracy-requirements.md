# OP单测规范：单测精度中atol, rtol, eps, max_relative_error, 不允许自行放大阈值
[OP test accuracy requirements(English)](https://github.com/PaddlePaddle/Paddle/wiki/OP-test-accuracy-requirements-(English))
> 规范概要：
> 
> - 第1节，本规范说明
> - 第2节，本规范的检查内容
> - 第3节，本规范的检查方法
> - 第4节，未通过检查的修改建议
> 
> 补充说明：
> 
> 1. 规范在执行过程中，可能会发现现有规范未考虑到的方面，需要在实施过程中不断补充与完善，也请大家积极反馈意见。

## 1. 本规范说明
目前，OP单测中检查前向输出和反向梯度输出设置的参数并不统一。

因此，为了保证OP单测的输出检查标准统一 ，提出了本条规范，并在CI中添加了相应的检查方法。

要求：在设置OP单测检查输出函数的参数默认值后，不允许各个OP单测中自行修改默认值，放大阈值通过单测测试。
## 2. CI检查内容
2.1 前向输出检查
* 函数`check_output`,`check_output_with_place`: 参数`atol`
* `atol`的默认值不允许修改，由于float16或者int8的精度问题，需要特定人员审核。

2.2反向梯度检查
* 函数`check_grad`,`check_grad_with_place`: 参数`max_relative_error` 
* 函数`grad_check`,`double_grad_check`: 参数`eps`, `atol`, `rtol`
* `max_relative_error`, `eps`, `atol`, `rtol`默认值不允许修改，由于float32，float16或者int8的精度问题，需要特定人员审核。

## 3. 本规范的检查方法
* OP单测文件的增加内容中，只要扫描到参数关键字或修改默认值，即会报错。
报错内容：
```
[Step 1/1] ****************
[09:25:32]	[Step 1/1] 0. Please use the default precision parameters of 'atol, rtol, eps, max_relative_error'. If you don't use the default value, you must have one RD (Xreki (Recommend), luotao1, lanxianghit or phlrain) approval for the usage of other values. The detailed information is in the link: https://github.cor/PaddlePaddle/Paddle/wiki/OP-test-accuracy-requirements.
[09:25:32]	[Step 1/1]  The error line is '+        self.check_output(atol=1).
[09:25:32]	[Step 1/1] 
[09:25:32]	[Step 1/1] There are 1 approved errors.
[09:25:32]	[Step 1/1] ****************
```
## 4. 未通过检查的修改建议
建议使用函数默认值，如有特殊特殊需求，需要特定人员审核。



若遇到其他问题，请联系 @[GaoWei8](https://github.com/GaoWei8)。
