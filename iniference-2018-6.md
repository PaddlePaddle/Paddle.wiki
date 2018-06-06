# 6/6

## Need discussion this week
- inference lib自动部署时，选择MKL静态库进行编译。（Intel已经复现问题，但短期内mklml库修不好）
- 多线程预测的示例，如何在线程间share全局model。目前的示例是[单测形式](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/inference/tests/test_multi_thread_helper.h)，还需要增强。@NLP-dongdaxiang etc咨询过。

## 整体进展

- 高层API 60%
  - DONE 确定高层接口
  - DONE 原生实现
  - DOING 阿拉金
- 子图 30%
  - DOING framework
  - DOING TRT 支持
- MKLDNN 30%
- CPU核心模型优化 70%
  - DOING OCR CPU
  - DOING 情感分类 CPU
- 文档 && CI 40%
  - DONE 旧接口文档初步
  - TODO 新接口文档

## 本周进展
  
### MKLDNN
- [Merge] add ParallelDo CPU multi-thread training example for benchmark/fluid, fix test and flower dataset error and refine the codes: @luotao
     - https://github.com/PaddlePaddle/Paddle/pull/11158
     - https://github.com/PaddlePaddle/Paddle/pull/11184
     - https://github.com/PaddlePaddle/Paddle/pull/11199
     - https://github.com/PaddlePaddle/Paddle/pull/11204 
- [Merge] rename Mkldnn to MKLDNN: https://github.com/PaddlePaddle/Paddle/pull/11147 @tangjian 
- layout related PR: @intel-team
  - [review] MKLDNN layout support: https://github.com/PaddlePaddle/Paddle/pull/11040
  - Support for sum operator: https://github.com/PaddlePaddle/Paddle/pull/11102
  - Support for pool operator: https://github.com/PaddlePaddle/Paddle/pull/11101
  - Support for convolution operator: https://github.com/PaddlePaddle/Paddle/pull/11099
  - Support for batch norm operator: https://github.com/PaddlePaddle/Paddle/pull/11098
  - Support for activation operator: https://github.com/PaddlePaddle/Paddle/pull/11124
  

### 高层API
- rewrite unittest of trt_activation_op: https://github.com/PaddlePaddle/Paddle/pull/11222 

### CPU核心模型优化
- OCR: 
  - Newest MKLML library hang with the old static MKL library: Intel @ying.hu@intel.com reproduce the issue, and report to MKL interenal team.
  - provide cuda8+cudnn5+mkl version via paddlepaddle/paddle_manylinux_devel:cuda8.0_cudnn5 to @yangjingyuan

### 文档 && CI版本
- [Merge] dd build and install document of fluid inference library: https://github.com/PaddlePaddle/Paddle/pull/11090

## 下周计划

## release-note


