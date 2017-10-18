Just copy the source file to graph.dot, and use the following command to compile it.

```bash
dot -Tpng graph.dot > graph.png
```


```dot
digraph G {
   rankdir=LR
   optimizer [label="Optimizer [Draft Merged]", style=filled, fillcolor=green]
   momentum [label="[Python] Momentum Optimizer", style=filled, fillcolor=gray]
   adam [label="[Python] Adam optimizer", style=filled, fillcolor=gray]
   adagrad [label="[Python] Adagrad optimizer", style=filled, fillcolor=gray]

   optimizer -> momentum
   optimizer -> adam
   optimizer -> adagrad

   model_average [label="Model Average",  label="Model Average", shape=box, style=filled, fillcolor=gray]
   optimizer -> model_average

   regular [label="Regularization", shape=box, style=filled, fillcolor=green]

   l1_op [label="[C++] l1 regularization"]
   l2_op [label="[C++] l2 regularization"]

   l1 [label="[Python] l1 regularization"]
   l2 [label="[Python] l2 regularization"]

   regular -> l1_op -> l1
   regular -> l2_op -> l2

   multi_gpu [label="[C++] NCCL GPU [2Days]", style=filled, fillcolor=gray]

   selected_rows_design [label="SelectedRows Design", shape=box, style=filled, fillcolor=green]
   selected_rows_cpp_class [label="SelectedRows C++ class", style=filled, fillcolor=green]
   selected_rows_math_functions [label="SelectedRows Math Function", style=filled, fillcolor=green]
   selected_rows_python_wrapper [label="SelectedRows Python Get/Set", style=filled, fillcolor=green]
   selected_rows_infer_shape [label="[C++] SelectedRows InferShape", style=filled, fillcolor=gray]

   selected_rows_sum_op [label="SelectedRows Sum Op"]
   selected_rows_sgd [label="SelectedRows SGD Op", style=filled, fillcolor=green]
   selected_rows_lookup_grad_op [label="SelectedRows Lookup table Grad Op"]

   selected_rows_design -> selected_rows_cpp_class
   selected_rows_cpp_class -> selected_rows_math_functions
   selected_rows_cpp_class -> selected_rows_python_wrapper
   selected_rows_cpp_class -> selected_rows_infer_shape

   selected_rows_infer_shape -> selected_rows_sum_op
   selected_rows_math_functions -> selected_rows_sum_op

   selected_rows_infer_shape -> selected_rows_sgd
   selected_rows_math_functions -> selected_rows_sgd

   selected_rows_infer_shape -> selected_rows_lookup_grad_op
   selected_rows_math_functions -> selected_rows_lookup_grad_op

   change_rnn_by_executor [label="[C++] Change Static RNN to use Executor", style=filled, fillcolor=gray]
   executor_test [label="[Python] Test Executor in Python", style=filled, fillcolor=gray]
   update_unittest_framework_by_compile_time [label="[Python] Update unittest framework to compile time"]
   update_unittest_framework_by_compile_time -> change_rnn_by_executor
   update_unittest_framework_by_compile_time -> selected_rows_lookup_grad_op
   update_unittest_framework_by_compile_time -> selected_rows_sgd
   update_unittest_framework_by_compile_time -> selected_rows_sum_op

   remove_deprecated_backward [label="Remove backward in runtime"]
   remove_netop [label="Remove netop"]

   update_unittest_framework_by_compile_time -> remove_deprecated_backward
   update_unittest_framework_by_compile_time -> remove_netop


   executor_test -> update_unittest_framework_by_compile_time
   executor_rnn [label="[Python] Executor RNN Support"]
   basic_executor [label="Basic Executor", style=filled, fillcolor=green]
   python_executor [label="Expose Executor in Python", style=filled, fillcolor=green]

   change_rnn_by_executor -> executor_rnn

   basic_executor -> python_executor
   basic_executor -> change_rnn_by_executor
   python_executor -> executor_test

   dynamic_rnn_design [label="Dynamic RNN Code Implementation [DESIGN]", shape=box, style=filled, fillcolor=green]
   dynamic_rnn_implementation [label="[C++] Dynamic RNN implementation", style=filled, fillcolor=green]

   dynamic_rnn_python_test [label="[Python] Dynamic RNN python test"]
   dynamic_rnn_decoder_design [label="Dynamic RNN decoder [DESIGN]", shape=box, style=filled, fillcolor=gray]
   dynamic_rnn_decoder_impl [label="[Python/C++] Dynamic RNN decoder"]

   dynamic_rnn_design -> dynamic_rnn_implementation
   dynamic_rnn_implementation -> dynamic_rnn_python_test
   dynamic_rnn_design -> dynamic_rnn_decoder_design
   dynamic_rnn_decoder_design -> dynamic_rnn_decoder_impl
   dynamic_rnn_implementation ->  dynamic_rnn_decoder_impl
   dynamic_rnn_decoder_impl -> dynamic_rnn_python_test

   batch_norm [label="[C++] Batch Norm", style=filled, fillcolor=gray]

   backward [ label="Basic Backward", style=filled, fillcolor=green]
   backward_sync [ label="Sync C++/Python ops", style=filled, fillcolor=green]

   multi_block_backward_test [label="[C++/Python] Test of multi-block backward"]
   change_rnn_by_executor -> multi_block_backward_test
   backward -> multi_block_backward_test
   backward -> backward_sync

   python_layer_design [ label="Python layer function design", shape=box, style=filled, fillcolor=green]
   python_layer_helper_impl [ label="Python layer helper impl", style=filled, fillcolor=green]
   python_layer_design -> python_layer_helper_impl


   set_data_in_python [label="Get/Set Numpy Matrix To FeedVar", style=filled, fillcolor=green]

   set_data_in_python -> executor_test

   book_chapter_1_layer_test [label="[book.1] Fit a line, layer tests", style=filled, fillcolor=green]
   book_chapter_1_layer_run [label="[book.1] Run Fit a line"]
   python_layer_helper_impl -> book_chapter_1_layer_test

   book_chapter_1_layer_test -> book_chapter_1_layer_run
   set_data_in_python -> book_chapter_1_layer_run
   backward_sync -> book_chapter_1_layer_run
   executor_test -> book_chapter_1_layer_run
   momentum -> book_chapter_1_layer_run

   book_chapter_2_layer_test [label="[book.2] MNIST layer tests", style=filled, fillcolor=gray]
   book_chapter_2_layer_run [label="[book.2] Run MNIST"]

   python_layer_helper_impl -> book_chapter_2_layer_test
   l2 -> book_chapter_2_layer_test
   book_chapter_2_layer_test -> book_chapter_2_layer_run
   momentum -> book_chapter_2_layer_run

   book_chapter_3_layer_test [label="[book.3] Image Classification Layers"]
   book_chapter_3_layer_run [label="[book.3] Run Image Classification"]
   batch_norm -> book_chapter_3_layer_test
   l2 -> book_chapter_3_layer_test
   momentum -> book_chapter_3_layer_run
   book_chapter_3_layer_test -> book_chapter_3_layer_run

   book_chapter_4_layer_test [label="[book.4] Word2Vec Layers"]
   book_chapter_4_layer_run [label="[book.4] Run Word2Vec"]

   selected_rows_lookup_grad_op -> book_chapter_4_layer_test
   selected_rows_sum_op -> book_chapter_4_layer_test
   selected_rows_sgd -> book_chapter_4_layer_test
   adagrad -> book_chapter_4_layer_test
   l2 -> book_chapter_4_layer_test

   book_chapter_4_layer_test -> book_chapter_4_layer_run

   book_chapter_5_layer_test [label="[book.5] Recommender_sys layers"]
   book_chapter_5_layer_run [label="[book.5]Recommender Run"]
   adam -> book_chapter_5_layer_test
   sequence_conv [label="[C++] Sequence Convolution Op"]
   sequence_pooling [label="[C++] Sequence Pooling Op"]
   sequence_conv -> book_chapter_5_layer_test
   sequence_pooling -> book_chapter_5_layer_test
   book_chapter_5_layer_test -> book_chapter_5_layer_run

   book_chapter_6_layer_test [label="[book.6] understand sentiment layers"]
   book_chapter_6_layer_run [label="[book.6] run sentiment layers"]

   lstm_op [label="[C++] lstm operator"]
   stack_lstm [label="[Python] Stack lstm layer"]
   bi_lstm [label="[Python] bidirectional lstm"]

   gru_op [label="[C++] gru operator"]
   stack_gru [label="[Python] stack gru"]
   bi_gru [label="[Python] bidirectional gru"]

   lstm_op -> book_chapter_6_layer_test
   stack_lstm -> book_chapter_6_layer_test
   bi_lstm -> book_chapter_6_layer_test
   gru_op -> book_chapter_6_layer_test
   stack_gru -> book_chapter_6_layer_test
   bi_gru -> book_chapter_6_layer_test
   adam -> book_chapter_6_layer_test
   l2 -> book_chapter_6_layer_test
   model_average -> book_chapter_6_layer_test
   sequence_pooling -> book_chapter_6_layer_test
   sequence_conv -> book_chapter_6_layer_test
   book_chapter_6_layer_test -> book_chapter_6_layer_run


   performance_profile [label="[C++/Python] performance profile and tuning"]
   book_chapter_1_layer_run -> performance_profile
   book_chapter_2_layer_run -> performance_profile
   book_chapter_3_layer_run -> performance_profile
   book_chapter_4_layer_run -> performance_profile
   book_chapter_5_layer_run -> performance_profile
   book_chapter_6_layer_run -> performance_profile

   multi_gpu -> book_chapter_3_layer_run
   multi_gpu -> performance_profile

   {
      book_chapter_1_layer_run
      book_chapter_2_layer_run
      book_chapter_3_layer_run
      book_chapter_4_layer_run
      book_chapter_5_layer_run
      book_chapter_6_layer_run
      rank=same;
   }

   {
     book_chapter_1_layer_test
     book_chapter_2_layer_test
     book_chapter_3_layer_test
     book_chapter_4_layer_test
     book_chapter_5_layer_test
     book_chapter_6_layer_test
     rank=same;
   }
}
```