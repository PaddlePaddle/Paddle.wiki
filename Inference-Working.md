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

# Weekly status
- [2018-5](https://github.com/PaddlePaddle/Paddle/wiki/Inference-2018-5)

# Projects
- [Inference on Engine](https://github.com/PaddlePaddle/Paddle/projects/59)
- [Intel Optimization on Fluid](https://github.com/PaddlePaddle/Paddle/projects/34)

# Reference
- [Model optimization before July 5, Internal Agroup](http://agroup.baidu.com/paddlepaddle/md/article/917068)