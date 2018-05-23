# 5-16 会议纪要
## 计划讨论
- Refactor inference documentation and deploy on the official website
- tracking the status of different branches
- tracking the status of deployment seven models
- the plan of MKLDNN, more clear milestones
- refine the GitHub/projects
- determine the date of the internal weekly meeting
- have a GitHub wiki for tracking the common questions and bugs
- Release the Inference Lib with a document containing version details such as the following information so that users can reproduce it
  - commit id
  - the compilation commands and flags
  - a performance report (QA provides)
- Higher API to hide the underlying details (including concepts, third-party symbols)

## 文档方面
建立文档机制，初期可以让 shanyi 帮把现有文档迁移到 `paddle/doc`，同时开始跑通部署到 official site 的流程

## 周会机制
每周三晚上 6:30~7:30，Inference内部讨论，增加远程协同的信息带宽

周会目的是，回顾过去一周的工作，讨论共享信息，以及确定下周大概的工作目标和方向

其中，会有如下流程

- 将需要讨论的内容汇总到 [Need Discussion](https://github.com/PaddlePaddle/Paddle/wiki/Inference-Working#need-discussion-this-week)
- 讨论完，将会议纪要总结到 [Weekly Status](https://github.com/PaddlePaddle/Paddle/wiki/Inference-Working#weekly-status)

## 面向 7 个上线模型的优化

- 明确上线的目标性能
- 确定模型优先级
- 每个模型，有沟通好完整的测试性能的方法，对应的测试数据等，自己可以复现业务线的指标
- 分析瓶颈，逐步优化

## Inference 框架
- 优化框架，Kernel 的重复创建可以cache下，这点在 cudnn和 mkldnn上比较明显，具体收益不太确定
- 高层API，与图像沟通，他们会按照我们现在的高层API，先将他们的接口实现贡献过来，上层用很薄一层封装；未来我们的版本发布需要对性能问题负责

## CPU 方向
- MKLDNN需要用单线程测试结果
- MKLML 对比 Openblas 有明显性能增益，可以考虑先替代 openblas 拿到 CPU的第一步收益
- 对于MKLDNN还未支持，但又是特定模型瓶颈的 OP，可以自己使用类似MKLDNN的方式优化（这点可能sys也是这么做的）

## GPU 方向
- 尽早完成子图测试验证

# 5-23 周报
## MKLDNN 进展
## CPU核心模型优化
## 子图Engine进展
- framework
  - Merged [inference/analysis/data flow graph](https://github.com/PaddlePaddle/Paddle/pull/10776)
  - PR [refine/data flow graph](https://github.com/PaddlePaddle/Paddle/pull/10867)
- subgraph test
  - PR [feature/mul converter](https://github.com/PaddlePaddle/Paddle/pull/10841)

## 高层接口封装
- Merged [Move contrib to paddle/](https://github.com/PaddlePaddle/Paddle/pull/10815)
- PR [feature/inference api demo impl](https://github.com/PaddlePaddle/Paddle/pull/10825)

## 版本发布 & 文档

### CI 编译
- [add version and cmakecache in inference_lib](https://github.com/PaddlePaddle/Paddle/pull/10807)
- [change CMAKE_INSTALL_PREFIX in inference_lib_dist to FLUID_INSTALL_DIR](https://github.com/PaddlePaddle/Paddle/pull/10827)
- auto build and deploy fluid.tgz on TeamCity(cuda8.0_cudnn5_avx_mkl) with @yanxu

存在问题：1）包路径为paddle/build/fluid_install_dir，需要更新 2）GIT COMMIT ID在CI中没有打出来

### 文档
- Merged [Add Inference doc for fluid](https://github.com/PaddlePaddle/Paddle/pull/10858) @weixing [官网展示](http://www.paddlepaddle.org/docs/develop/documentation/fluid/zh/howto/inference/inference_support_in_fluid.html)

## Bug fix

  