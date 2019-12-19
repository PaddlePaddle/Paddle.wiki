# 单测被临时禁用名单

|单测|负责人|禁用理由|修复进度|备注|
|---|---|---|---|---|
|reduce_op_handle_test| | | |全平台|
|test_sync_batch_norm_pass||||Win|
|rw_lock_test||||Win|
|device_code_test||||Mac Win|
|test_io_converter|邢召龙||||
|test_trt_mul_op|邢召龙||||
|test_trt_fc_op|邢召龙||||
|test_trt_activation_op|邢召龙||||
|test_trt_conv_op|邢召龙||||
|test_trt_pool2d_op|邢召龙||||
|test_trt_elementwise_op|邢召龙||||
|test_trt_softmax_op|邢召龙||||
|test_trt_batch_norm_op|邢召龙||||
|test_trt_concat_op|邢召龙||||
|test_trt_dropout_op|邢召龙||||
|test_trt_pad_op|邢召龙||||
|test_trt_split_op|邢召龙||||
|test_trt_prelu_op|邢召龙||||
|test_trt_leaky_relu_op|邢召龙||||
|test_shuffle_channel_op|邢召龙||||
|test_swish_op|邢召龙||||
|pinned_memory_test|邢召龙||||
|nccl_op_test||||Win|
|fit_a_line||||预测|
|rnn_encoder_decoder||||预测|
|understand_sentiment||||预测|
|test_analyzer_rnn1||||预测|
|test_analyzer_seq_pool1||||预测|

### 注：所有单测原则上都应该被修复，仅用于临时禁用！