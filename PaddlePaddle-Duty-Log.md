## 7, June, 2017

Caretaker : @gangliao @guosheng


## 5, June, 2017

Caretaker: @luotao @fengjiayi

### Github Issue

1. Threaded MKL for paddle #2379 

* 问题描述：在Intel Xeon Phi上跑Paddle，启动10个trainer。用多线程的MKL库libmkl_intel_thread.so，比使用单线程的MKL库libmkl_sequential.so，来的慢。

  - 跟进情况：**@liuyiqun01** 排查中。

2. paddle用户交流群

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

