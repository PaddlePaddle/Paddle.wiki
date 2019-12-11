# The default value (atol, rtol, eps, max_relative_error) of accuracy test is not allowed to be modified.
1.1 For forward check, float and double can be used: 
* Float: atol = 0.0, rtol = 1e-5.
* Double, atol = 0.0, rtol = 10e-16.
* Because of float16 or Int8 accuracy issues require specific review of Xreki (Recommend), luotao1, lanxianghit or phlrain.

1.2 Grad check must use double:
* eps = 1e-6, atol = 0.0, rtol = 1e-6, max_relative_error = 0.
* The default value is not allowed to be modified. 
* Due to the accuracy of float32, float16 or int8, require specific review of Xreki (Recommend), luotao1, lanxianghit or phlrain.

1.3 functions and parameters:
* check_output or check_output_with_place functions: 'atol'.
* check_grad or check_grad_with_place functions: 'max_relative_error'.
* grad_check or double_grad_check functions: 'ato, rtol, eps'.