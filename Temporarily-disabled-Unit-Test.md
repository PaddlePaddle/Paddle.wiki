# 单测被临时禁用名单

### 负责人请填写GithubID，切勿直接填写姓名！

|单测 (Unit-test)|负责人 (GithubID)|禁用理由 (Disable Reason)|修复PR (Repair PR)|日期 (Date)|备注 (Notes)|
|---|---|---|---|---|---|
|reduce_op_handle_test| | | ||Linux/Mac/Win|
|test_sync_batch_norm_pass|||||Win|
|rw_lock_test|||||Win|
|device_code_test|||||Mac/Win|
|test_io_converter|nhzlx|多卡无法运行||||
|test_trt_mul_op|nhzlx|多卡无法运行||||
|test_trt_fc_op|nhzlx|多卡无法运行||||
|test_trt_activation_op|nhzlx|多卡无法运行||||
|test_trt_conv_op|nhzlx|多卡无法运行||||
|test_trt_pool2d_op|nhzlx|多卡无法运行||||
|test_trt_elementwise_op|nhzlx|多卡无法运行||||
|test_trt_softmax_op|nhzlx|多卡无法运行||||
|test_trt_batch_norm_op|nhzlx|多卡无法运行||||
|test_trt_concat_op|nhzlx|多卡无法运行||||
|test_trt_dropout_op|nhzlx|多卡无法运行||||
|test_trt_pad_op|nhzlx|多卡无法运行||||
|test_trt_split_op|nhzlx|多卡无法运行||||
|test_trt_prelu_op|nhzlx|多卡无法运行||||
|test_trt_leaky_relu_op|nhzlx|多卡无法运行||||
|test_shuffle_channel_op|nhzlx|多卡无法运行||||
|test_swish_op|nhzlx|多卡无法运行||||
|pinned_memory_test|nhzlx|多卡无法运行||||
|nccl_op_test|||||Win|
|fit_a_line|||||Linux Inference|
|rnn_encoder_decoder|||||Linux Inference|
|understand_sentiment|||||Linux Inference|
|test_analyzer_rnn1|||||Linux Inference|
|test_analyzer_seq_pool1|||||Linux Inference|
|||||||
|||||||
|||||||
|||||||
|||||||

### 注：所有单测原则上都应该被修复，仅用于临时禁用！