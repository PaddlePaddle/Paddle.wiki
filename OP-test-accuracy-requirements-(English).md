# OP Test Specification：The default accuracy value (atol, rtol, eps or max_relative_error) in op test is not allowed to be modified.
> Specification summary：
> 
> - Section 1, Explanations Of This Specification
> - Section 2, This specification checks the default values ​​of the following parameters, which cannot be modified in principle.
> - Section 3, CI Method
> - Section 4, Suggestions Of Check Failure
> 
> Supplementary note：
> 
> 1. During the implementation of the specification, you may find aspects that are not taken into account in the existing specifications, which need to be continuously supplemented and improved during the implementation process. Please also give your feedback.

## 1. Explanations Of This Specification

At present, there is a problem in the OP single tests that the thresholds are enlarged to pass the tests, when checking the accuracy of forward and reverse gradient outputs. 
In order to ensure the quality of Ops, this specification is proposed and corresponding inspection methods are added in CI.

Requirement: After setting the default value of parameters in the outputs check functions, it is not allowed to modify the default values in each OP single test.

## 2. This specification checks the default values ​​of the following parameters, which cannot be modified in principle.
- Forward output check
  * Single test interface function `check_output`，`check_output_with_place`: 
parameter `atol`
- Reverse gradient check
  * Single test interface function `check_grad`，`check_grad_with_place`: 
parameter `max_relative_error`
  * Single test interface function `grad_check`，`double_grad_check`: 
parameters `eps`，`atol`，`rtol`

## 3. CI Method
* In the addition / modification content of the OP single test files, as long as the above parameter keywords are scanned to modify the default values, errors will be reported.

## 4. Suggestions Of Check Failure
It is recommended to use the default value of the function. If there are special requirements, it needs to be reviewed by specific personnel.

If you encounter other problems, please contact @[GaoWei8](https://github.com/GaoWei8)。