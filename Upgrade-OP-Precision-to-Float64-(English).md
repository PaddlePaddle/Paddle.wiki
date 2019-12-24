# Upgrade the precision of op test from float32 to float64 (English Version)

***

[单测规范：OP单测精度升级到float64 (中文版)](https://github.com/PaddlePaddle/Paddle/wiki/Upgrade-OP-Precision-to-Float64)

***

> Specification summary:
>
> - Section 1, Details of the Specification
> - Section 2, Instructions of CI Check
> - Section 3, Suggestions for CI Check Failure
>
> Supplementary Note:
>
> You may find some aspects that are not taken into account in the existing specifications, which need to be continuously supplemented and improved during the implementation process. Please feel free to give your feedback.

## 1. Details of the Specification

At present, the precision of most of op tests is float32, and the threshold is not unified. In order to guarantee the correctness of all op, we propose the specification of upgrading the precision of op test to float64.

All op tests inherited from OpTest will infer the precision from the inputs. If the precision is float32, the op test should upgrade the precison to float64, and passes the forward and backward check with the unified threshold.

Generally, the inputs of op test always contain serveal elements. Therefore, the the highest precision of all elements will be set as the precision of the op test. This is, float64>float32>float16>int64>int32>int16>int8>bool.
When the precision of op test is upgraded to float64, the absolute error threshold (atol) will be set to 0 in forward check, and the relative error threshold (max_relative_error) will be set to 1e-7 in backward check.

## 2. Instructions of CI Check

All op tests inherited from OpTest will infer the precision from inputs. If the precision of op test is float32, it will raise an error for no check_grad with precision of float64. If the precision of op test is float64, all error threshold will be unified in the forward and backward check. When the check can no meet the unified error threshold, the CI will fail. 

All ops saved in EMPTY_GRAD_OP_LIST does not have backwark propagation, so the CI will skip the check_grad with precision of float64 by the white list.
When the op test is decorated by skip_check_grad_ci, the CI will also skip the check_grad with precision of float64.

## 3. Suggestions for CI Check Failure

If the op test does no meet the specification of upgrading the precision to float64, you can refer to the following suggestions for modification:

- If the op test does not call the functions that owned by the parent class of OpTest, it should use unittest.TestCase as the parent class.
- If the op does not have backwark propagation, it is not necessary to perform the gradient check. Therefore, you can add the op into the EMPTY_GRAD_OP_LIST to skip the gradient check, which requires specific review. 
- If the data type of inputs is float32 in the op test, you should change the data type of inputs to float64. Once upgrading the precision to float64, run the op test to check whether it meets the specification.
- If the op test cannot meet the pecification after upgrading the precision to float64, it is necessary to fix the error of op and kernel. 
- If the op is unable to perform gradient check or meet the standard error threshold due to special reasons, use the decorator of skip_check_grad_ci, which also requires specific review.

If you have other problems, please contact @[juncaipeng](https://github.com/juncaipeng)