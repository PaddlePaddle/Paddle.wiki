# 单测精度中atol, rtol, eps, max_relative_error, 不允许自行放大阈值
 
## 前向的检查的时候，可以使用float和double:
* float时 atol=0.0, rtol=1e-5
* double时，atol=0.0， rtol=10e-16 
* atol, rtol的值不允许修改，由于float16或者int8的精度问题，需要Xreki (Recommend), luotao1, lanxianghit or phlrain review；

## Grad check 必须使用double:
* eps = 1e-6， atol=0.0, rtol=1e-6，max_relative_error=0, 
* 默认值不允许修改，由于float32，float16或者int8的精度问题，需要Xreki (Recommend), luotao1, lanxianghit or phlrain review;

* check_output, check_output_with_place 函数: 'atol'.
* check_grad, check_grad_with_place 函数: 'max_relative_error'.
* grad_check, double_grad_check 函数: 'ato, rtol, eps'.


# The default value of atol, rtol, eps, max_relative_error is not allowed to be modified.
## For forward check, float and double can be used: 
* Float: atol = 0.0, rtol = 1e-5.
* Double, atol = 0.0, rtol = 10e-16.
* Because of float16 or Int8 accuracy issues require specific review of Xreki (Recommend), luotao1, lanxianghit or phlrain.

## Grad check must use double:
* eps = 1e-6, atol = 0.0, rtol = 1e-6, max_relative_error = 0.
* The default value is not allowed to be modified. 
* Due to the accuracy of float32, float16 or int8, require specific review of Xreki (Recommend), luotao1, lanxianghit or phlrain.

* check_output or check_output_with_place functions: 'atol'.
* check_grad or check_grad_with_place functions: 'max_relative_error'.
* grad_check or double_grad_check functions: 'ato, rtol, eps'.