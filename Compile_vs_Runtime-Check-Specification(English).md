# OP Test Specification：Compile_vs_runtime Check is required for Op test 
***

[单测规范：Op单测必须通过“编译时/运行时一致性检查”](https://github.com/PaddlePaddle/Paddle/wiki/Compile_vs_Runtime-Check-Specification))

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

You can exempt it by describing the reason for skipping compile_vs_runtime check and add it to whitelist `EMPTY_GRAD_OP_LIST`.
 White list location: `python/paddle/fluid/tests/unittests/white_list/compile_vs_runtime_white_list.py`

## 3. Instructions of CI
- When the white list file 'compile_vs_runtime_white_list.py' is modified, CI incremental detection will be triggered, you need to describe the reason for skipping compile_vs_runtime check and ask for specific personnel to review 

## 4. Suggestions Of Check Failure
When the check fails, you can modify unit test by referring to the following suggestions:

- Lod level need to be set in Op->InferShape()

If you encounter other problems, please contact @[DannyIsFunny](https://github.com/DannyIsFunny)