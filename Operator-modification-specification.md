# Op修改规范：Input/Output/Attr只能做兼容修改

> 规范概要：
> 
> - 第1节，背景说明
> - 第2节，如何做到Input/Output/Attr兼容性修改
> 
> 补充说明：
> 
> 1. 规范在执行过程中，可能会发现现有规范未考虑到的方面，需要在实施过程中不断补充与完善，也请大家积极反馈意见。
> 2. 

## 背景说明
目前，可能有用户使用新版本的Paddle预测库加载旧版本训练出的模型。为了保证模型被顺利加载，开发者在开发过程中需要保证Op的Input、Output、Attribute不能够被修改或者删除，可以新增Input、Output和Attribute，但是新增input，output的必须设置为AsDispensable，新增的attribute必须设置默认值。下面是详细说明。
