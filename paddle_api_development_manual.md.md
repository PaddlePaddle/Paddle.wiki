## Paddle API 开发注意事项

当您的PR是修改Paddle的API时，您需要注意以下内容：

## 建议组网类API使用动态图分支的专门写法

可参考`paddle.fluid.layers.stack`的改动，详见[paddle.fluid.layers.stack](https://github.com/PaddlePaddle/Paddle/pull/25305/commits/d3b0b748d73c32162588c997633df3dfaf37c45e)