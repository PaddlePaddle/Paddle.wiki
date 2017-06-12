## 2017-06-12

Caretaker : @qiaolongfei @dangqingqing
* [issue 2443](https://github.com/PaddlePaddle/Paddle/issues/2443) 
  - 问题描述: paddle_trainer.INFO里auc的计算机制.
  - 跟进情况: @qiaoglongfei 和 @caoying 解释了log中的auc信息 

* [issue 2441](https://github.com/PaddlePaddle/Paddle/issues/2441)
  - 问题描述：训练序列标注模型用于预测新数据，发现预测结果都是空
  - 跟进情况：Hi讨论组私聊 @qinglongfei @qingqing @caoying,  @caoying在issue中提出建议。

## 2017-06-11

Caretaker : @hedaoyuan @pkuyym (yangyaming) 
* v1 **outputs** layer exception  
  - problem description : In v1 configuration, user tries to print result of **auc_evaluator** using **outputs** and PaddlePaddle throws an fatal exception in type checking.
  - fix : Suggest that he should print loss only using **outputs** and upgrade the configuration to v2 api. The usr asks how to print precision metric and we assign @luotao1 for following up.


## 2017-06-10

Caretaker : @gongweibao @dzhwinter(dongzhihong) 
* v1 slot configuration error
  - problem description : user config model in v1 API, when the data format cannot match slot config, paddle will crash and throw slot shape exception.
  - fix : suggest him upgrade configuration with V2, and assign@dzhwinter @lcy-seso for follow up. thanks @lcy-seso explains the error reason.
  

## 2017-06-09

Caretaker : @typhoonzer(wuyi) @wanghaoshuang

* receiver down
    - @typhoonzer(wuyi) and @yancey1989(yanxu) fixed.

* slurm cluster submit fails
    - @typhoonzer(wuyi) work in progress.

* [issue 2431](https://github.com/PaddlePaddle/Paddle/issues/2431)
    - assign @lcy-seso

## 2017-06-08

Caretaker : @qijun @sunxinghai

* [issue 2421](https://github.com/PaddlePaddle/Paddle/issues/2421) 

  - 问题描述：想利用PADDLE的训练程序对训练数据进行预测，为加快预测速度，对训练数据按照图片的宽度进行排序，batch_size=32, 然后在network.conf里面增加对输出层的信息输出，在程序运行完成后，发现log里面的输出信息有丢失。


  - 跟进情况：**@qijun 待进一步跟进解决**

* [issue 2422](https://github.com/PaddlePaddle/Paddle/issues/2422)

  - 问题描述：Error : Wrong number or type of arguments for overloaded function 'IVector_create'

  - 跟进情况：**@lcy-seso 已解决**，是用户配置网络不当造成的

## 2017-06-07

Caretaker : @gangliao @guosheng

* [issue 2405](https://github.com/PaddlePaddle/Paddle/issues/2405) 

  - 问题描述：没有定义prelu的接口，activation func只定义了brelu，softrelu和relu函数，而且好像也没有完整的说明文档。请教一下如果想用prelu的话需要怎么修改接口呢。

  - 跟进情况：**@lcy-seso 正在解决**

* [issue 2409](https://github.com/PaddlePaddle/Paddle/issues/2409)

  - 问题描述：The documentation of building doc is not consistent with the code. 

  - 跟进情况：**@luotao1 答疑中**

* [issue 2404](https://github.com/PaddlePaddle/Paddle/issues/2404)

  - 问题描述： semantic_role_labeling demo中预测predict.sh无法跑通

  - 跟进情况：**@lcy-seso 已解决** ：建议使用 paddle book 下 SRL 相关的代码。demo 目录下旧版本的 paddle 例子目前已经被移除。

* [issue 2397](https://github.com/PaddlePaddle/Paddle/issues/2397)
 
  - 问题描述：Is cuDNN/BLAS, MKL, Neon all BLAS compatible?

  - 跟进情况：**@gangliao 答疑中**

* [issue 2402](https://github.com/PaddlePaddle/Paddle/issues/2402)

  - 问题描述： Markdown documents can not use Chinese link

  - 跟进情况： **@luotao @Qijun 待跟进**

* 总结： **5个issue中，其中有三个与代码文档的一致性有关，建议开展文档梳理工作。**

## 2017-06-05

Caretaker: @luotao @fengjiayi

### Github Issue

* Threaded MKL for paddle #2379 

   问题描述：在Intel Xeon Phi上跑Paddle，启动10个trainer。用多线程的MKL库libmkl_intel_thread.so，比使用单线程的MKL库libmkl_sequential.so，来的慢。

  - 跟进情况：**@liuyiqun01** 排查中。

### paddle用户交流群

* FC等layer的序列信息在哪里被保存下来？ 

  - 跟进情况：已引导提问到 Issue #2377，并完成解决。

* book里面对于image的输入都是flatten成一维vector以后读入的，data layer也没有指定width和height，那是如何实现convolution的呢？ 

  - 跟进情况：已引导提问到 Issue #2380，并完成解决（**@dangqingqing** 帮忙）。

* 按照示例脚本提交任务至MPI集群，训练完成后模型参数没有上传到HDFS。

  - 跟进情况：升级示例脚本，已经解决。

* MPI集群任务，修改MPI集群后提交失败 

  - 跟进情况：武毅（**@wuyi**）排查中。

* 相关性问题如何处理 
 
  - 跟进情况：已引导提问到 Issue #2382，排查中。