# OP Test Specification：The default accuracy value (atol, rtol, eps or max_relative_error) in op test is not allowed to be modified.
> Specification summary：
> 
> - Section 1, Specification
> - Section 2, Inspections of this Code
> - Section 3, CI Inspection Methods
> - Section 4, Proposed amendments that failed inspection
> 
> Supplementary note：
> 
> 1. During the implementation of the specification, you may find aspects that are not taken into account in the existing specifications, which need to be continuously supplemented and improved during the implementation process. Please also give your feedback.

## 1. This specification explains

At present, in the OP single test, when the forward output and reverse gradient accuracy are checked, there is a problem that the amplification threshold passes the single test. In order to better ensure the quality of Op, this specification is proposed, and corresponding inspection methods are added in CI.

Requirement: After setting the default value of the parameter of the OP single test check output function, it is not allowed to modify the default value in each OP single test.

## 2. This specification checks the default values ​​of the following parameters, which cannot be modified in principle.
- Forward output check
  * Single test interface function `check_output`，`check_output_with_place`: 
parameter `atol`
- Reverse gradient check
  * Single test interface function `check_grad`，`check_grad_with_place`中: 
parameters `max_relative_error`
  * Single test interface function `grad_check`，`double_grad_check`: 
parameters `eps`，`atol`，`rtol`

## 3. CI inspection method
* In the addition / modification content of the OP single test files, as long as the above parameter keywords are scanned to modify the default values, errors will be reported.

## 4. Suggestions of the check failure.
It is recommended to use the default value of the function. If there are special requirements, it needs to be reviewed by specific personnel.

If you encounter other problems, please contact @[GaoWei8](https://github.com/GaoWei8)。



1.2 Grad check must use double:
* eps = 1e-6, atol = 0.0, rtol = 1e-6, max_relative_error = 0.
* The default value is not allowed to be modified. 
* Due to the accuracy of float32, float16 or int8, require specific review of Xreki (Recommend), luotao1, lanxianghit or phlrain.

1.3 functions and parameters:
* check_output or check_output_with_place functions: 'atol'.
* check_grad or check_grad_with_place functions: 'max_relative_error'.
* grad_check or double_grad_check functions: 'ato, rtol, eps'.