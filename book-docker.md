### checklist
1. Inference service.
2. Mnist web server demo.
3. [pretrained model](https://github.com/PaddlePaddle/book/wiki/PaddlePaddle-Book-pretrained-model)
3. Amazon GPU Instance.

### docker 使用
```shell
# CPU
docker run -it -v $HOME/.cache:/root/.cache --name xxx paddlepaddle/book:latest /bin/bash
# GPU
nvidia-docker run -it -v $HOME/.cache:/root/.cache --name xxx paddlepaddle/book:latest-gpu /bin/bash
```


|model|tester|测试结果|
| --- | --- | --- |
|Linear Regression|jacquesqiao||
|Recognize Digits|dzhwinter||
|Image Classification|canpio||
|Word2Vec|jacquesqiao||
|Personalized Recommendation|superjom||
|Sentiment Analysis|canpio||
|Semantic Role Labeling|dzhwinter|chinese example, deleted|
|Machine Translation|superjom||

## 目标
1. 保证CPU/GPU训练都是可用的。
1. 一个统一的docker image(CI自动编译出来的)
1. 训练几个模型放到某个地方提供下载

## 问题
1. 数据很小，训练出的模型没有可用性

## 方案
经过讨论，决定：
1. 发布一个只包含book内容的，可用的docker image
1. 训练好的模型直接通过链接放到某个 [wiki 页面](https://github.com/PaddlePaddle/book/wiki/PaddlePaddle-Book-pretrained-model)上。
