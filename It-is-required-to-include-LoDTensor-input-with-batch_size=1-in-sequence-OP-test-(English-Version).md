# It is required to include batch size 1 LoDTensor input in sequence OP test
***

[Sequence相关Op单测中必须包含batch size为1的LoDTensor输入](https://github.com/PaddlePaddle/Paddle/wiki/It-is-required-to-include-LoDTensor-input-with-batch_size=1-in-sequence-OP-test)

***

> Specification summary：：
>
> - Section 1, Background
> - Section 2, Details of The Specification
> - Section 3, Instructions of CI
> - Section 4, Suggestions Of Check Failure
>
> Supplementary Note：
>
> You may find some aspects that are not taken into account in the existing specifications, which need to be continuously supplemented and improved during the implementation process. Please feel free to give your feedback.

## 1. Background
There is no restriction on the input specification of LoDTensor in the sequence related OP, which may lead to the situation of batch size = 1 in LoDTensor. It is required to include at least one LoDTensor input with batch size = 1 in all sequence related OP unit tests.

## 2. Details of The Specification

In Op's unit test, it is required to call OpTest's get_sequence_batch_size_1_input method at least once to get LoDTensor input with batch size 1.

**special cases**：

You can exempt it by describing the reason for skipping this check and add it to whitelist `NEED_TO_FIX_OP_LIST `.
 White list location: [python/paddle/fluid/tests/unittests/white_list/check_op_sequence_batch_1_input_white_list.py](https://github.com/PaddlePaddle/Paddle/tree/develop/python/paddle/fluid/tests/unittests/white_list/check_op_sequence_batch_1_input_white_list.py)

## 3. Instructions of CI
- When the white list file `check_op_sequence_batch_1_input_white_list.py` is modified, CI incremental detection will be triggered, you need to describe the reason for skipping this check and ask for specific personnel to review 

## 4. Suggestions Of Check Failure
When the check fails, you can modify unit test by referring to the following suggestions:

- check if this op has a unittest file named "python/paddle/fluid/tests/unittests/sequence/test_${op_name}.py"
- check if the unittest has get_sequence_batch_size_1_input function call at least once to get LoDTensor input with batch size 1.

If you encounter other problems, please contact @[songyouwei](https://github.com/songyouwei)