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
For a one-dimensional LOD, the number of LODs can be understood as the value of batch size. Therefore, the unit test of sequence OPs must include the case of batch size = 1, otherwise, bugs may occur during actual operation.

## 2. Details of the Specification

**Inspection Scope**: In sequence OP's unit test, it is required to call `Class OpTest`'s `get_sequence_batch_size_1_input` method at least once to get LoDTensor input with batch size = 1.

**Special Cases**：

- You can exempt it by describing the reason for skipping this check and add it to whitelist `NEED_TO_FIX_OP_LIST`.
- White list location: [python/paddle/fluid/tests/unittests/white_list/check_op_sequence_batch_1_input_white_list.py](https://github.com/PaddlePaddle/Paddle/tree/develop/python/paddle/fluid/tests/unittests/white_list/check_op_sequence_batch_1_input_white_list.py)
, you can skip this check by adding the OP's name to the `NEED_TO_FIX_OP_LIST`.
Except for special cases, other unit tests are required to carry out this inspection.

## 3. Instructions of CI
- When the white list file `check_op_sequence_batch_1_input_white_list.py` is modified, CI incremental detection will be triggered, you need to describe the reason for skipping this check and ask for specific personnel to review 

## 4. Suggestions For Check Failure
When the check fails, you can modify the unit test by referring to the following suggestions:

- Check if the OP has a unit test file named "python/paddle/fluid/tests/unittests/sequence/test_${op_name}.py"
- Check if the unit test has `Class OpTest`'s `get_sequence_batch_size_1_input` function call at least once to get LoDTensor input with batch size 1.

If you encounter other problems, please contact @[songyouwei](https://github.com/songyouwei)