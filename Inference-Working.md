In this wiki, we will keep updating the latest works on Paddle Inference.

# Plan
## Inference Analysis
## GPU acceleration
### Support TensorRT by sub-graph engines
### Support third-party engines like Anakin
## CPU acceleration
### MKLDNN

# Milestones
- [Inference Sub-graph Tester](https://github.com/PaddlePaddle/Paddle/milestone/10)
- [Inference on Engine](https://github.com/PaddlePaddle/Paddle/milestone/9)

# Need discussion this week
- how to sync the status, using Omniplan one by one?
- MKLDNN bi-weekly time
- when @guochaorong or someone others could take over the CI deployment?
- Is the name of `make inference_lib_dist` suitable? since train in C++ end also use this commend: [Add cpp trainer lib and demo](https://github.com/PaddlePaddle/Paddle/pull/10681)
- how about the application status of 6148 CPU?
- issue:
  - what `save_inference_model` should do: https://github.com/PaddlePaddle/Paddle/issues/10803
  - op clip in `save_inference_model` https://github.com/PaddlePaddle/Paddle/issues/10811
  - global mkldnn flag: https://github.com/PaddlePaddle/Paddle/issues/10765

# Weekly status
- [2018-5](https://github.com/PaddlePaddle/Paddle/wiki/Inference-2018-5)

# Projects
- [Inference on Engine](https://github.com/PaddlePaddle/Paddle/projects/59)
- [Intel Optimization on Fluid](https://github.com/PaddlePaddle/Paddle/projects/34)

# Reference
- [Model optimization before July 5, Internal Agroup](http://agroup.baidu.com/paddlepaddle/md/article/917068)