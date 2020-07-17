## Paddle API 开发注意事项

当您的PR是修改Paddle的API时，您需要注意以下内容：

## 1. 建议组网类API使用动态图分支的专门写法
为了提升Paddle动态图的性能，我们建议在组网类API的代码开始位置加入如下判断：
```python
if in_dygraph_mode():
    # use core.ops for better performance
```
当该API在动态图运行时，使用`core.ops`来获得较好的性能。

具体代码示例，可参考`paddle.fluid.layers.stack`的改动，详见[paddle.fluid.layers.stack](https://github.com/PaddlePaddle/Paddle/pull/25305/commits/d3b0b748d73c32162588c997633df3dfaf37c45e)