
### docker 使用
```shell
# CPU
docker run -it --name xxx paddlepaddle/book:latest /bin/bash
# GPU
nvidia-docker run -it --name xxx paddlepaddle/book:latest-gpu /bin/bash
```


|model|tester|测试结果|
| --- | --- | --- |
|Linear Regression|jacquesqiao||
|Recognize Digits|dzhwinter||
|Image Classification|canpio||
|Word2Vec|jacquesqiao||
|Personalized Recommendation|superjom||
|Sentiment Analysis|canpio||
|Semantic Role Labeling|dzhwinter||
|Machine Translation|superjom||

## 目标
1. 保证CPU/GPU训练都是可用的。
1. 一个统一的docker image(CI自动编译出来的)
1. 训练几个模型放到某个地方提供下载

## 问题
1. 数据很小，训练出的模型没有可用性