# OP Test Specification：Gradient check is required for Op test 

***

[单测规范：反向Op必须调用check_grad (中文版)]())

***

> Specification summary：：
>
> - Section 1, Background
> - Section 2, Details of The Specification
> - Section 2, Instructions of CI
> - Section 2, Suggestions Of Check Failure
>
> Supplementary Note：
>
> You may find some aspects that are not taken into account in the existing specifications, which need to be continuously supplemented and improved during the implementation process. Please feel free to give your feedback.

## 1. Background
At present, there is a problem in the OP unit tests that the gradient check is not performed or is disabled. In order to ensure the correct implementation of all Grad Ops, this specification is proposed, and corresponding checks are added in CI. Except for special cases, all Op unit tests need to call the check_grad method.


## 2. Details of The Specification

In Op's unit test, all cases that inherit OpTest need to call the check_grad method for gradient checking except for some special cases.

**special cases**：

|number|case| reason | 
|---|---|---|
|1|Grad Op is not registered |grad check is meaningless| 
|2|Python API test | grad checking is not required | 
|3|other cases|grad check required for specific reasons|

- 对于情况1：监控机制会通过白名单EMPTY_GRAD_OP_LIST将其豁免
- 对于情况2：单测需继承unittest.TestCase
- 对于情况3：使用skip_check_grad_ci装饰器，描述需跳过check_grad监控的原因。

除特殊情况外，其他的单测均被要求进行梯度检查。

## 3. CI检查方法
当单测被skip_check_grad_ci装饰时，会为测试样例增加no_need_check_grad成员变量。当单测调用check_grad或check_grad_with_place方法时，会为测试样例增加成员变量exist_check_grad。在单测执行结束后，以下情况，check_grad的监控会被豁免：

- 如果单测有成员变量no_need_check_grad，或者op_type在EMPTY_GRAD_OP_LIST白名单中
- 输入为int8、bool类型时

## 4. 未通过检查的修改建议
当单测未通过check_grad的监控，可以参考以下建议进行修改：

- 如果是非Op单测，例如：Python API测试，相应单测需继承unittest.TestCase
- 如果有特殊原因不需要进行梯度检查，需使用skip_check_grad_ci装饰器，并描述原因。使用该装饰器需要特定人员审核。

若遇到其他问题，请联系 @[zhangting2020](https://github.com/zhangting2020)