# OP Specification: Disabeling unit test is forbidden (including but not limited to deletion and comment unit test)

***

[**OP Specification: Disabeling unit test is forbidden (including but not limited to deletion and comment unit test) (English Version)**](https://github.com/PaddlePaddle/Paddle/wiki/Paddle-Error-Message-Writing-Specification-(English-Verison))

***

> Summary:
> 
> - Section 1: Instructions
> - Section 2: The inspection method of this specification
> - Section 3: Methods if inspection is failed
>
> supplementary instruction:
> 
> The unit test in current white list needs to confirm the reasons for the failure, futherly. For those that can be solved by modifying the OP code, corresponding modifications should be made.

## Instructions

* Some op have bugs, which are easy to fail in unit test. For various reasons, the bug has not been fixed but just removed the unit test, which is not allowed。

* Requirements: the number of unit tests is not allowed to decrease, only to increase.

* Therefore, in order to protect the existing unit tests and gradually improve the coverage of unit tests, this Specification is proposed, and the corresponding detection mechanism is set on CI.

### The inspection method of this specification

1. ``PR_CI_Coverage`` ``MAC_PR_CI_python35`` wilee checks approval firstly, and if there is an approval from the specified person (the corresponding approver will be prompted in CI), the check will be automatically exempted;

2. If there is no approval, CI begins to check the current PR: cmake, build, and run the single test in turn;

3. Gets names of all unit tests for the current PR;

4. Gets names of all unit tests for develop branch in PaddlePaddle repository;

5. Compare unit test of the two versions. Intercept if the number of unit tests decreases;

6. Only unit test that fail to run (see step 2) can be added to whitelist, and you should provide sufficient reason;

7. If one unit test is added to the whitelist, do not resubmit the code, and just rerun CI directly to trigger the exemption check。

### Methods if inspection is failed

This specification is currently enabled in ``PR_CI_Coverage`` ``MAC_PR_CI_python35``. Stock issues have been fixed or added to the white list. Disabling the unit test will fail to run CI, and these message will appear in build_log:

```
************************************
There are one approved errors.

You must have one RD (zhouwei25 (recommended) or luotao1 or XiaoguangHu01 or phlrain or lanxianghit) approval for the deletion of unit tests.

If you have any problems about deleting unit test, please read the specification [https://github.com/PaddlePaddle/Paddle/wiki/OP-Should-Not-Have-Unused-Input].

You have deleted these unit tests :
test_1
test_2
test_3
...
test_n

************************************
```

- The corresponding solutions are as follows:
  1. Modify the code by yourself until the unit test passes. Do not disable the test;
  2. For those who need to be added to the white list, approval of specific person is required (the corresponding approver will be prompted in CI).

- Please don't re-submit the code after approval, and just directly re-run CI. CI will be exempted according to the approval. The following message will appear in build_log:

```
===================================

current pr ${GIT_PR_ID} has got approvals. So, Pass CI directly!

===================================
```

- Passed！

If you have any other questions, please contact us @[zhouwei25](https://github.com/zhouwei25)。
