# 单测被临时禁用名单

### 负责人请填写GithubID，切勿直接填写姓名！

|单测 (Unit-test)|负责人 (GithubID)|禁用理由 (Disable Reason)|修复PR (Repair PR)|日期 (Date)|备注 (Notes)|
|---|---|---|---|---|---|
|reduce_op_handle_test|reyoung| | |2018.3.24 [PR10744](https://github.com/PaddlePaddle/Paddle/pull/10744)|Linux/Mac/Win|
|test_sync_batch_norm_pass|qingqing01|sync_batch是多卡运行，Windows不支持nccl|无需修复|2019.3.16 [PR16230](https://github.com/PaddlePaddle/Paddle/pull/16230)|Win|
|rw_lock_test|jacquesqiao|||2018.8.17 [PR12752](https://github.com/PaddlePaddle/Paddle/pull/12752)|Win|
|device_code_test|Xreki|引入nvrtc在运行时编译代码，提升运行速度，在linux上还不确定是否有效果，因此未迁移到mac/linux||2019.9.5 [PR19422](https://github.com/PaddlePaddle/Paddle/pull/19422)|Mac/Win|
|test_io_converter|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_mul_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_fc_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_activation_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_conv_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_pool2d_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_elementwise_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_softmax_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_batch_norm_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_concat_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_dropout_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_pad_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_split_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_prelu_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_trt_leaky_relu_op|nhzlx|多卡无法运行||2019.5.23 [PR17565](https://github.com/PaddlePaddle/Paddle/pull/17565)||
|test_shuffle_channel_op|nhzlx|多卡无法运行||2019.7.24 [PR18645](https://github.com/PaddlePaddle/Paddle/pull/18645)||
|test_swish_op|nhzlx|多卡无法运行||2019.7.24 [PR18645](https://github.com/PaddlePaddle/Paddle/pull/18645)||
|pinned_memory_test|chengduoZH（离职）|||2019.4.4 [PR9380](https://github.com/PaddlePaddle/Paddle/pull/9380)||
|nccl_op_test|chengduoZH（离职）|||2018.11.16[PR14413](https://github.com/PaddlePaddle/Paddle/pull/14413)|Win|
|fit_a_line|reyoung|||2018.4.11[PR9847](https://github.com/PaddlePaddle/Paddle/pull/9847)|Linux Inference|
|rnn_encoder_decoder|reyoung|||2018.2.12[PR8377](https://github.com/PaddlePaddle/Paddle/pull/8377)|Linux Inference|
|understand_sentiment|chengduoZH（离职）|||2018.3.8[PR10480](https://github.com/PaddlePaddle/Paddle/pull/10480)|Linux Inference|
|test_analyzer_dam|luotao01 Superjom|禁用DAM，临时修复issue https://github.com/PaddlePaddle/Paddle/issues/15032#issuecomment-455990914 等预测框架重构后修复单测||2019.5.21[PR17500](https://github.com/PaddlePaddle/Paddle/pull/17500)|Inference|
|test_dist_mnist|wangxicoding|||2019.12.21[PR21874](https://github.com/PaddlePaddle/Paddle/pull/21874)|更名为test_dist_mnist_train|
|||||||
|||||||
|||||||

 **注：所有单测原则上都应该被修复，仅用于临时禁用！**