# OP规范：不允许减少单测（包括但不限于删除、注释单测）

> 规范概要：
> 
> - 第1节，本规范说明
> - 第2节，本规范的检查方法
> - 第3节，未通过检查的方法
>
> 补充说明：
> 
> 当前白名单中单测需要进一步确认无法成功的原因，对于可通过修改OP代码解决的，需要进行相应的修改.

## 本规范说明

* 有些op存在一些bug，在单测中容易挂掉，由于种种原因，bug没有被修复，只是将其移除，这是不被允许的行为。

* 要求：在特定平台与编译配置下，单测的数量不允许减少，只允许增多。

* 因此，为了保护已存在的单测，不断地逐步提高单测覆盖率，提出了本条规范，并在CI中设置了相应的检测机制。

### 本规范检查方法

1. `PR_CI_Coverage` `MAC_PR_CI_python35`先检查当前的approval情况，如果有指定人员（CI中会提示相应审批人）的approve，则自动豁免本次检查（一般适用于第二次加入单测白名单时的触发）；

2. 如果没有approve，则CI开始进行检查当前PR，会依次进行cmake、编译构建、运行单测；

3. 获取当前PR的所有单测名称；

4. 获取Paddle的develop分支的所有单测名称；

5. 将两个版本的所有单测名称进行对比，如果检测到单测数量减少，拦截；

6. 仅限于禁用运行会失败的单测（参考第2步骤），另外需要提供充分理由加入白名单；

7. 如加入白名单（获得approve），请勿重新提交代码，直接rerun CI以触发豁免检查。

- 注：该检查是全平台的，因此在任何操作系统（mac/linux/windows）上禁用单测都会触发检查。

### 未通过检查的修改建议
目前已在`PR_CI_Coverage` `MAC_PR_CI_python35`中开启本规范的检查，在任何操作系统上的单测减少，都将触发CI拦截。存量问题已经修复或加入白名单。若减少单测导致CI检查不过，build_log中会出现类似如下记录：

```
************************************
There are one approved errors.

You must have one RD (zhouwei25 (recommended) or luotao1 or XiaoguangHu01 or phlrain or lanxianghit) approval for the deletion of unit tests.

If you have any problems about deleting unit test, please read the specification [https://github.com/PaddlePaddle/Paddle/wiki/OP-Should-Not-Have-Unused-Input].

You have deleted these unit tests :
test_1
test_2
test_3
...
test_n

************************************
```

- 出现问题的原因为删除或者注释了单测，相应解决方法如下：
  1. 自行修改单测直至通过，请勿禁用单测
  2. 需要进入白名单的，需要特定人员的approval（CI中会提示相应审批人）

- approve后请勿重新提交代码，直接re-run CI，CI会根据approve情况进行豁免，build_log中会出现类似如下记录：

```
===================================

current pr ${GIT_PR_ID} has got approvals. So, Pass CI directly!

===================================
```

- 检测通过！

若遇到其他问题，请联系 @[zhouwei25](https://github.com/zhouwei25)。
