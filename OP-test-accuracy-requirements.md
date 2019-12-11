# OP单测规范：单测精度中atol, rtol, eps, max_relative_error, 不允许自行放大阈值
[OP test accuracy requirements(English)](https://github.com/PaddlePaddle/Paddle/wiki/OP-test-accuracy-requirements-(English))
> 规范概要：
> 
> - 第1节，本规范说明
> - 第2节，本规范检查内容
> - 第3节，CI检查方法
> - 第4节，未通过检查的修改建议
> 
> 补充说明：
> 
> 1. 规范在执行过程中，可能会发现现有规范未考虑到的方面，需要在实施过程中不断补充与完善，也请大家积极反馈意见。

## 1. 本规范说明
目前，OP单测中检查前向输出和反向梯度精度时，存在放大阈值通过单测的问题。为了更好得保证Op质量，提出了本条规范，并在CI中添加了相应的检查方法。

要求：在设置OP单测检查输出函数的参数默认值后，不允许各个OP单测中自行修改默认值，放大阈值通过单测测试。

## 2. 本规范检查内容
- 前向输出检查
  * 单测接口函数`check_output`，`check_output_with_place`中: 参数`atol`的默认值不允许修改
- 反向梯度检查
  * 单测接口函数`check_grad`，`check_grad_with_place`中: 参数`max_relative_error`的默认值不允许修改 
  * 单测接口函数`grad_check`,`double_grad_check`: 参数`eps`，`atol`，`rtol`的默认值不允许修改

## 3. CI检查方法
* OP单测文件的增加内容中，只要扫描到如上参数关键字修改了默认值，即会报错。
* 报错内容：
```
[Step 1/1] ****************
[09:25:32]	[Step 1/1] 0. Please use the default precision parameters of 'atol, rtol, eps, max_relative_error'. If you don't use the default value, you must have one RD (Xreki (Recommend), luotao1, lanxianghit or phlrain) approval for the usage of other values. The detailed information is in the link: https://github.com/PaddlePaddle/Paddle/wiki/OP-test-accuracy-requirements. The error line is
[09:25:32]	[Step 1/1] +        self.check_output(atol=1).
[09:25:32]	[Step 1/1] 
[09:25:32]	[Step 1/1] There are 1 approved errors.
[09:25:32]	[Step 1/1] ****************
```
## 4. 未通过检查的修改建议
建议使用函数默认值，如有特殊需求，需要特定人员审核。

若遇到其他问题，请联系 @[GaoWei8](https://github.com/GaoWei8)。
