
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