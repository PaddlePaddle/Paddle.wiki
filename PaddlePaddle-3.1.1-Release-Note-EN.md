# Key Updates
---
PaddlePaddle Framework Version 3.1.1 delivers systematic enhancements across the entire large-scale model training pipeline. By addressing fundamental stability issues including operator numerical precision and functionality in large-scale model scenarios, combined with standardized API logging and comprehensive unit test coverage, this release significantly improves training correctness and stability. Performance-wise, while improving key framework API efficiency and quantization computation under FP8, it enhances FP8 quantization efficiency in distributed training and pipeline parallelism, substantially boosting training throughput. The deduction coverage of automatic parallel architecture partitioning has been expanded. For inference deployment, compatibility is improved while further enhancing EP parallel inference capabilities. Overall, it builds a more robust and efficient foundation for large-scale model development while maintaining full API compatibility.

**Enhanced Operator & Execution System Correctness and Stability**: Systematically resolved 0-size Tensor, large-shape Tensor, and CPU/GPU precision consistency issues to ensure training correctness and stability.  
**FP8 Operator Optimizations**: Further improved performance of FP8-related quantization and computational fusion operators while optimizing SM usage for certain operators, enhancing FP8 mixed-precision training efficiency.  
**More Stable and Faster Large-Scale Model Training**: Systematically optimized execution efficiency in slice-related scenarios for significant performance gains; fixed parameter synchronization issues in pipelines, added FP8 parameter quantization capability under Sharding parallelism and extreme communication-computation overlap in DualPipe, ensuring stable and efficient parallel training. Simultaneously enhanced partitioning deduction capabilities in automatic parallel architecture to improve partitioning efficiency.  
**Inference Deployment**: Added support for safetensors loading. Enhanced internode_ll_two_stage functionality in EP parallelism to further boost inference efficiency.


## 1. User Experience Upgrade
---
In version 3.1, we supplemented multiple APIs commonly used in large-scale model scenarios and systematically fixed API documentation and implementation issues.

### New Features
- Added `paddle.device.device_guard` API for dynamic graph device switching context management. [#73964](https://github.com/PaddlePaddle/Paddle/pull/73964)
- Added dtype conversion APIs: `paddle.Tensor.bool`, `float16`, `half`, `bfloat16`, `float32`, `float`, `float64`, `double`, `int8`, `char`, `uint8`, `byte`, `int16`, `short`, `int32`, `int`, `int64`, `long`, `complex64`, `complex128`, `cfloat`, `cdouble`. [#74416](https://github.com/PaddlePaddle/Paddle/pull/74416)
- Added `paddle.msort` for multi-dimensional array sorting. [#74421](https://github.com/PaddlePaddle/Paddle/pull/74421)
- Added `paddle.ravel` & `paddle.Tensor.ravel` for tensor flattening. [#74439](https://github.com/PaddlePaddle/Paddle/pull/74439), [#74454](https://github.com/PaddlePaddle/Paddle/pull/74454)
- Added `F.dropout1d` for dimension-wise random dropping. [#74444](https://github.com/PaddlePaddle/Paddle/pull/74444)
- Added `paddle.Tensor.type_as` for type casting. [#74459](https://github.com/PaddlePaddle/Paddle/pull/74459)
- Added `paddle.Tensor.mul_`, `paddle.autograd.Function`, `paddle.argwhere`. [#74493](https://github.com/PaddlePaddle/Paddle/pull/74493)
- Added `paddle.nn.MultiLabelMarginLoss` loss function. [#73538](https://github.com/PaddlePaddle/Paddle/pull/73538)
- Added autocast APIs: `paddle.is_autocast_enabled`, `paddle.get_autocast_gpu_dtype`. [#74441](https://github.com/PaddlePaddle/Paddle/pull/74441)
- Added `requires_grad` property to Tensor. [#74491](https://github.com/PaddlePaddle/Paddle/pull/74491)

### Bug Fixes
- Fixed `Tensor.place` comparison logic. [#73532](https://github.com/PaddlePaddle/Paddle/pull/73532)
- Fixed `F.adaptive_log_softmax_with_loss` calculation. [#73554](https://github.com/PaddlePaddle/Paddle/pull/73554)
- Fixed `Tensor.__radd__` and `Tensor.__rmul__` issues. [#73833](https://github.com/PaddlePaddle/Paddle/pull/73833)
- Fixed 0-size API boundary issues. [#73874](https://github.com/PaddlePaddle/Paddle/pull/73874)
- Fixed `_DataLoaderIter` multi-process handling. [#73931](https://github.com/PaddlePaddle/Paddle/pull/73931)
- Fixed `paddle.nanmedian` handling of empty inputs. [#74263](https://github.com/PaddlePaddle/Paddle/pull/74263)
- Fixed `paddle.eigh` computation errors. [#73349](https://github.com/PaddlePaddle/Paddle/pull/73349)
- Fixed `paddle.arange` issues. [#74159](https://github.com/PaddlePaddle/Paddle/pull/74159)

### Enhancements
- `paddle.cumprod` supports dim=None for global computation. [#74106](https://github.com/PaddlePaddle/Paddle/pull/74106)
- Initialization APIs (`zeros/ones/eye` etc.) support device/dtype parameters. [#74477](https://github.com/PaddlePaddle/Paddle/pull/74477)
- `paddle.ones` supports variable-length shape parameters. [#74494](https://github.com/PaddlePaddle/Paddle/pull/74494)
- `F.gelu` supports string format for approximate parameter. [#74485](https://github.com/PaddlePaddle/Paddle/pull/74485)
- `F.scaled_dot_product_attention` supports 3D inputs. [#73804](https://github.com/PaddlePaddle/Paddle/pull/73804)

### Documentation
- Fixed documentation issues. [#73640](https://github.com/PaddlePaddle/Paddle/pull/73640), [#74356](https://github.com/PaddlePaddle/Paddle/pull/74356)

### Others
- Code style optimizations. [#73659](https://github.com/PaddlePaddle/Paddle/pull/73659), [#73661](https://github.com/PaddlePaddle/Paddle/pull/73661), [#73660](https://github.com/PaddlePaddle/Paddle/pull/73660), [#74001](https://github.com/PaddlePaddle/Paddle/pull/74001), [#74145](https://github.com/PaddlePaddle/Paddle/pull/74145), [#73863](https://github.com/PaddlePaddle/Paddle/pull/73863), [#73655](https://github.com/PaddlePaddle/Paddle/pull/73655), [#73724](https://github.com/PaddlePaddle/Paddle/pull/73724), [#73764](https://github.com/PaddlePaddle/Paddle/pull/73764), [#73849](https://github.com/PaddlePaddle/Paddle/pull/73849)
- Implementation optimizations: file naming, typo fixes, MKLDNN improvements. 
[#74132](https://github.com/PaddlePaddle/Paddle/pull/74132),[#73626](https://github.com/PaddlePaddle/Paddle/pull/73626),[#73641](https://github.com/PaddlePaddle/Paddle/pull/73641),[#73587](https://github.com/PaddlePaddle/Paddle/pull/73587),[#73801](https://github.com/PaddlePaddle/Paddle/pull/73801),[#73812](https://github.com/PaddlePaddle/Paddle/pull/73812),[#73827](https://github.com/PaddlePaddle/Paddle/pull/73827),[#73845](https://github.com/PaddlePaddle/Paddle/pull/73845),[#73841](https://github.com/PaddlePaddle/Paddle/pull/73841),[#73859](https://github.com/PaddlePaddle/Paddle/pull/73859),[#73858](https://github.com/PaddlePaddle/Paddle/pull/73858),[#73840](https://github.com/PaddlePaddle/Paddle/pull/73840),[#73826](https://github.com/PaddlePaddle/Paddle/pull/73826),[#73825](https://github.com/PaddlePaddle/Paddle/pull/73825),[#73824](https://github.com/PaddlePaddle/Paddle/pull/73824),[#73887](https://github.com/PaddlePaddle/Paddle/pull/73887),[#73949](https://github.com/PaddlePaddle/Paddle/pull/73949),[#73823](https://github.com/PaddlePaddle/Paddle/pull/73823),[#73218](https://github.com/PaddlePaddle/Paddle/pull/73218),[#73948](https://github.com/PaddlePaddle/Paddle/pull/73948),[#74479](https://github.com/PaddlePaddle/Paddle/pull/74479),[#74233](https://github.com/PaddlePaddle/Paddle/pull/74233),[#74513](https://github.com/PaddlePaddle/Paddle/pull/74513),[#74518](https://github.com/PaddlePaddle/Paddle/pull/74518),[#74516](https://github.com/PaddlePaddle/Paddle/pull/74516),[#74178](https://github.com/PaddlePaddle/Paddle/pull/74178),[#74166](https://github.com/PaddlePaddle/Paddle/pull/74166),[#74165](https://github.com/PaddlePaddle/Paddle/pull/74165),[#74163](https://github.com/PaddlePaddle/Paddle/pull/74163),[#74174](https://github.com/PaddlePaddle/Paddle/pull/74174),[#74164](https://github.com/PaddlePaddle/Paddle/pull/74164),[#74162](https://github.com/PaddlePaddle/Paddle/pull/74162),[#74208](https://github.com/PaddlePaddle/Paddle/pull/74208),[#74180](https://github.com/PaddlePaddle/Paddle/pull/74180),[#74205](https://github.com/PaddlePaddle/Paddle/pull/74205),[#74288](https://github.com/PaddlePaddle/Paddle/pull/74288),[#74232](https://github.com/PaddlePaddle/Paddle/pull/74232),[#74299](https://github.com/PaddlePaddle/Paddle/pull/74299),[#74244](https://github.com/PaddlePaddle/Paddle/pull/74244),[#74230](https://github.com/PaddlePaddle/Paddle/pull/74230),[#74314](https://github.com/PaddlePaddle/Paddle/pull/74314),[#74392](https://github.com/PaddlePaddle/Paddle/pull/74392),[#74424](https://github.com/PaddlePaddle/Paddle/pull/74424),[#74417](https://github.com/PaddlePaddle/Paddle/pull/74417),[#74536](https://github.com/PaddlePaddle/Paddle/pull/74536),[#74473](https://github.com/PaddlePaddle/Paddle/pull/74473),[#74135](https://github.com/PaddlePaddle/Paddle/pull/74135),[#74245](https://github.com/PaddlePaddle/Paddle/pull/74245),[#74327](https://github.com/PaddlePaddle/Paddle/pull/74327),[#74325](https://github.com/PaddlePaddle/Paddle/pull/74325),[#74326](https://github.com/PaddlePaddle/Paddle/pull/74326),[#74315](https://github.com/PaddlePaddle/Paddle/pull/74315),[#74385](https://github.com/PaddlePaddle/Paddle/pull/74385),[#74395](https://github.com/PaddlePaddle/Paddle/pull/74395),[#74398](https://github.com/PaddlePaddle/Paddle/pull/74398),[#74393](https://github.com/PaddlePaddle/Paddle/pull/74393),[#74367](https://github.com/PaddlePaddle/Paddle/pull/74367),[#74391](https://github.com/PaddlePaddle/Paddle/pull/74391),[#74436](https://github.com/PaddlePaddle/Paddle/pull/74436),[#74410](https://github.com/PaddlePaddle/Paddle/pull/74410),[#74475](https://github.com/PaddlePaddle/Paddle/pull/74475),[#74517](https://github.com/PaddlePaddle/Paddle/pull/74517)
- Unit test optimizations and fixes. 
[#73664](https://github.com/PaddlePaddle/Paddle/pull/73664),[#73723](https://github.com/PaddlePaddle/Paddle/pull/73723),[#73725](https://github.com/PaddlePaddle/Paddle/pull/73725),[#73728](https://github.com/PaddlePaddle/Paddle/pull/73728),[#73731](https://github.com/PaddlePaddle/Paddle/pull/73731),[#73726](https://github.com/PaddlePaddle/Paddle/pull/73726),[#73786](https://github.com/PaddlePaddle/Paddle/pull/73786),[#73727](https://github.com/PaddlePaddle/Paddle/pull/73727),[#73721](https://github.com/PaddlePaddle/Paddle/pull/73721),[#73798](https://github.com/PaddlePaddle/Paddle/pull/73798),[#73791](https://github.com/PaddlePaddle/Paddle/pull/73791),[#73784](https://github.com/PaddlePaddle/Paddle/pull/73784),[#73788](https://github.com/PaddlePaddle/Paddle/pull/73788),[#73794](https://github.com/PaddlePaddle/Paddle/pull/73794),[#73822](https://github.com/PaddlePaddle/Paddle/pull/73822),[#73839](https://github.com/PaddlePaddle/Paddle/pull/73839),[#73843](https://github.com/PaddlePaddle/Paddle/pull/73843),[#73790](https://github.com/PaddlePaddle/Paddle/pull/73790),[#73905](https://github.com/PaddlePaddle/Paddle/pull/73905),[#73903](https://github.com/PaddlePaddle/Paddle/pull/73903),[#73902](https://github.com/PaddlePaddle/Paddle/pull/73902),[#73900](https://github.com/PaddlePaddle/Paddle/pull/73900),[#73909](https://github.com/PaddlePaddle/Paddle/pull/73909),[#73917](https://github.com/PaddlePaddle/Paddle/pull/73917),[#73906](https://github.com/PaddlePaddle/Paddle/pull/73906),[#73904](https://github.com/PaddlePaddle/Paddle/pull/73904),[#73947](https://github.com/PaddlePaddle/Paddle/pull/73947),[#73944](https://github.com/PaddlePaddle/Paddle/pull/73944),[#73945](https://github.com/PaddlePaddle/Paddle/pull/73945),[#73969](https://github.com/PaddlePaddle/Paddle/pull/73969),[#74068](https://github.com/PaddlePaddle/Paddle/pull/74068),[#74082](https://github.com/PaddlePaddle/Paddle/pull/74082),[#74399](https://github.com/PaddlePaddle/Paddle/pull/74399),[#74423](https://github.com/PaddlePaddle/Paddle/pull/74423),[#74458](https://github.com/PaddlePaddle/Paddle/pull/74458),[#74501](https://github.com/PaddlePaddle/Paddle/pull/74501),[#74487](https://github.com/PaddlePaddle/Paddle/pull/74487),[#74502](https://github.com/PaddlePaddle/Paddle/pull/74502),[#74507](https://github.com/PaddlePaddle/Paddle/pull/74507),[#74504](https://github.com/PaddlePaddle/Paddle/pull/74504),[#74505](https://github.com/PaddlePaddle/Paddle/pull/74505),[#74509](https://github.com/PaddlePaddle/Paddle/pull/74509),[#74535](https://github.com/PaddlePaddle/Paddle/pull/74535),[#74503](https://github.com/PaddlePaddle/Paddle/pull/74503),[#74142](https://github.com/PaddlePaddle/Paddle/pull/74142),[#74287](https://github.com/PaddlePaddle/Paddle/pull/74287)
- Build/CI fixes and warning optimizations. [#73581](https://github.com/PaddlePaddle/Paddle/pull/73581), [#73984](https://github.com/PaddlePaddle/Paddle/pull/73984), [#74104](https://github.com/PaddlePaddle/Paddle/pull/74104), [#74376](https://github.com/PaddlePaddle/Paddle/pull/74376), [#74468](https://github.com/PaddlePaddle/Paddle/pull/74468)
- Improved debugging messages and error reporting. [#73783](https://github.com/PaddlePaddle/Paddle/pull/73783),[#73886](https://github.com/PaddlePaddle/Paddle/pull/73886),[#74188](https://github.com/PaddlePaddle/Paddle/pull/74188),[#73720](https://github.com/PaddlePaddle/Paddle/pull/73720),[#73857](https://github.com/PaddlePaddle/Paddle/pull/73857),[#74519](https://github.com/PaddlePaddle/Paddle/pull/74519),[#74520](https://github.com/PaddlePaddle/Paddle/pull/74520),[#74384](https://github.com/PaddlePaddle/Paddle/pull/74384),[#74386](https://github.com/PaddlePaddle/Paddle/pull/74386),[#74387](https://github.com/PaddlePaddle/Paddle/pull/74387),[#74383](https://github.com/PaddlePaddle/Paddle/pull/74383),[#74381](https://github.com/PaddlePaddle/Paddle/pull/74381),[#73830](https://github.com/PaddlePaddle/Paddle/pull/73830),[#74128](https://github.com/PaddlePaddle/Paddle/pull/74128),[#74203](https://github.com/PaddlePaddle/Paddle/pull/74203)
- Added pybind API `get_event_handle_from_custom_stream`. [#73918](https://github.com/PaddlePaddle/Paddle/pull/73918)
- Execution mechanism improvements. [#74015](https://github.com/PaddlePaddle/Paddle/pull/74015)

## 2. Parallel Strategy Optimization
---
Version 3.1 delivers multiple parallel training optimizations: added forward state annotation and bubble hook for VPP pipelines, fixed parameter synchronization in pipeline parallelism, resolved training hang caused by Sharding dimension conflicts, corrected event management in DualPipe, enhanced FP8 quantization support under Sharding strategy, and improved communication-computation overlap in DualPipe pipelines.

### New Features
- Added forward state annotation for VPP pipeline scheduling. [#74187](https://github.com/PaddlePaddle/Paddle/pull/74187)
- Added bubble hook for VPP memory balancing. [#74100](https://github.com/PaddlePaddle/Paddle/pull/74100)

### Bug Fixes
- Fixed shared parameter synchronization in pipeline parallelism. [#74047](https://github.com/PaddlePaddle/Paddle/pull/74047), [#74087](https://github.com/PaddlePaddle/Paddle/pull/74087), [#73913](https://github.com/PaddlePaddle/Paddle/pull/73913)
- Fixed training hang when EP and Sharding dimensions conflict. [#74268](https://github.com/PaddlePaddle/Paddle/pull/74268)
- Fixed event management in DualPipe scheduling. [#74158](https://github.com/PaddlePaddle/Paddle/pull/74158)

### Performance Improvements
- Added FP8 parameter quantization support for Sharding strategy. [#73690](https://github.com/PaddlePaddle/Paddle/p pull/73690)
- Enabled communication-computation overlap in DualPipe pipelines. [#73690](https://github.com/PaddlePaddle/Paddle/pull/73690), [#74527](https://github.com/PaddlePaddle/Paddle/pull/74527)

## 3. Communication Library
---
Enhanced communication library with new features and performance optimizations: added stream interface support, fixed memory waste caused by redundant comm contexts, improved communication efficiency through new initialization switches, multicast=2 support for DeepEP operators, and TMA-optimized internode implementation.

### New Features
- Added stream interface for communication library. [#74016](https://github.com/PaddlePaddle/Paddle/pull/74016)

### Bug Fixes
- Removed redundant comm contexts to save memory. [#73297](https://github.com/PaddlePaddle/Paddle/pull/73297)

### Performance Improvements
- Added initialization switches for communication library. [#73297](https://github.com/PaddlePaddle/Paddle/pull/73297)
- DeepEP operators support multicast=2. [#74144](https://github.com/PaddlePaddle/Paddle/pull/74144)
- Added TMA-optimized internode support for DeepEP. [#74284](https://github.com/PaddlePaddle/Paddle/pull/74284)

## 4. Basic Execution Architecture
---
Systematically upgraded slice-related operators for significant efficiency improvements and fixed key issues in large-scale model training.

### Bug Fixes
- Fixed large-tensor APIs. [#73283](https://github.com/PaddlePaddle/Paddle/pull/73283), [#74120](https://github.com/PaddlePaddle/Paddle/pull/74120), [#73657](https://github.com/PaddlePaddle/Paddle/pull/73657), [#73654](https://github.com/PaddlePaddle/Paddle/pull/73654), [#73559](https://github.com/PaddlePaddle/Paddle/pull/73559)
- Fixed dynamic-to-static conversion issues. [#71520](https://github.com/PaddlePaddle/Paddle/pull/71520)
- Fixed CUDA multi-stream issues. [#74011](https://github.com/PaddlePaddle/Paddle/pull/74011)
- Other critical fixes. [#74378](https://github.com/PaddlePaddle/Paddle/pull/74378)

### Enhancements
- Enhanced slice functionality. [#74038](https://github.com/PaddlePaddle/Paddle/pull/74038), [#74147](https://github.com/PaddlePaddle/Paddle/pull/74147), [#74344](https://github.com/PaddlePaddle/Paddle/pull/74344)

## 5. Automatic Parallel Architecture
---
Enhanced sharding deduction rules and resolved key usability/correctness issues.

### Improvements
- Optimized sharding rules for `reshape` supporting multi-mesh dimension partitioning. [#74352](https://github.com/PaddlePaddle/Paddle/pull/74352)
- Added default deduction rules for distributed tensor multi-mesh partitioning. [#74396](https://github.com/PaddlePaddle/Paddle/pull/74396)

Added sharding rules for:
- `take_along_axis` [#72063](https://github.com/PaddlePaddle/Paddle/pull/72063)
- `index_put`, `index_put_grad` [#73486](https://github.com/PaddlePaddle/Paddle/pull/73486)
- `conv3d`, `conv3d_grad` [#72882](https://github.com/PaddlePaddle/Paddle/pull/72882)
- `depthwise_conv2d`, `depthwise_conv2d_grad` [#73134](https://github.com/PaddlePaddle/Paddle/pull/73134)
- `conv2d_transpose`, `conv2d_transpose_grad` [#73188](https://github.com/PaddlePaddle/Paddle/pull/73188)
- `einsum` [#73753](https://github.com/PaddlePaddle/Paddle/pull/73753)
- MoE operators [#74215](https://github.com/PaddlePaddle/Paddle/pull/74215)

### Bug Fixes
- Fixed long-sequence parallel strategy. [#73735](https://github.com/PaddlePaddle/Paddle/pull/73735)
- Fixed save/load in pipeline parallelism. [#73749](https://github.com/PaddlePaddle/Paddle/pull/73749)
- Fixed overlap strategy in grouped tensor parallelism. [#73717](https://github.com/PaddlePaddle/Paddle/pull/73717)
- Fixed `reshape` inplace mechanism. [#73836](https://github.com/PaddlePaddle/Paddle/pull/73836)
- Fixed all2all in MoE scenarios. [#73894](https://github.com/PaddlePaddle/Paddle/pull/73894)
- Fixed communication fusion in grouped tensor parallelism. [#73997](https://github.com/PaddlePaddle/Paddle/pull/73997)
- Fixed recomputation strategy in dynamic graph mode. [#74075](https://github.com/PaddlePaddle/Paddle/pull/74075)
- Fixed `group_norm` and `layer_norm` sharding deduction. [#74139](https://github.com/PaddlePaddle/Paddle/pull/74139)
- Fixed duplicate group creation in `ProcessMesh.get_group`. [#73099](https://github.com/PaddlePaddle/Paddle/pull/73099)
- Fixed gradient clipping precision in pipeline parallelism. [#74409](https://github.com/PaddlePaddle/Paddle/pull/74409)
- Fixed pipeline strategy bugs. [#73615](https://github.com/PaddlePaddle/Paddle/pull/73615)
- Fixed stop_gradient parameter passing across pipeline stages. [#73459](https://github.com/PaddlePaddle/Paddle/pull/73459)

### Performance Optimization
- Optimized parameter sharing and communication in pipeline parallelism. [#73733](https://github.com/PaddlePaddle/Paddle/pull/73733)

### Others
- Cleaned deprecated code. [#73967](https://github.com/PaddlePaddle/Paddle/pull/73967), [#73744](https://github.com/PaddlePaddle/Paddle/pull/73744)
- Aligned manual vs automatic parallel precision. [#73941](https://github.com/PaddlePaddle/Paddle/pull/73941)

## 6. Operator Mechanism
---
Systematically resolved large-shape tensor, 0-size tensor, and kernel precision issues for large-model training reliability.

### New Features
- MoE (Mixture of Experts) optimizations. [#73592](https://github.com/PaddlePaddle/Paddle/pull/73592), [#73763](https://github.com/PaddlePaddle/Paddle/pull/73763)
- Enhanced complex number operations. [#73674](https://github.com/PaddlePaddle/Paddle/pull/73674)
- Dynamic graph & autograd enhancements. [#73622](https://github.com/PaddlePaddle/Paddle/pull/73622), [#73601](https://github.com/Paddle極Paddle/Paddle/pull/73601), [#73737](https://github.com/PaddlePaddle/Paddle/pull/73737), [#73747](https://github.com/PaddlePaddle/Paddle/pull/73747), [#73761](https://github.com/PaddlePaddle/Paddle/pull/73761), [#74137](https://github.com/PaddlePaddle/Paddle/pull/74137)
- Composite operator optimizations. [#73923](https://github.com/PaddlePaddle/Paddle/pull/73923)
- Improved API compatibility. [#74449](https://github.com/PaddlePaddle/Paddle/pull/74449)
- Added `pd.rint` operator. [#74012](https://github.com/PaddlePaddle/Paddle/pull/74012)

### Bug Fixes
- Fixed 100+ 0-size tensor issues. [#73680](https://github.com/PaddlePaddle/Paddle/pull/73680),[#73715](https://github.com/PaddlePaddle/Paddle/pull/73715),[#73702](https://github.com/PaddlePaddle/Paddle/pull/73702),[#73550](https://github.com/PaddlePaddle/Paddle/pull/73550),[#73736](https://github.com/PaddlePaddle/Paddle/pull/73736),[#72986](https://github.com/PaddlePaddle/Paddle/pull/72986),[#73740](https://github.com/PaddlePaddle/Paddle/pull/73740),[#73821](https://github.com/PaddlePaddle/Paddle/pull/73821),[#73889](https://github.com/PaddlePaddle/Paddle/pull/73889),[#73882](https://github.com/PaddlePaddle/Paddle/pull/73882),[#73962](https://github.com/PaddlePaddle/Paddle/pull/73962),[#73998](https://github.com/PaddlePaddle/Paddle/pull/73998),[#73040](https://github.com/PaddlePaddle/Paddle/pull/73040),[#73853](https://github.com/PaddlePaddle/Paddle/pull/73853),[#74046](https://github.com/PaddlePaddle/Paddle/pull/74046),[#74006](https://github.com/PaddlePaddle/Paddle/pull/74006),[#73848](https://github.com/PaddlePaddle/Paddle/pull/73848),[#73806](https://github.com/PaddlePaddle/Paddle/pull/73806),[#74022](https://github.com/PaddlePaddle/Paddle/pull/74022),[#73933](https://github.com/PaddlePaddle/Paddle/pull/73933),[#74057](https://github.com/PaddlePaddle/Paddle/pull/74057),[#74042](https://github.com/PaddlePaddle/Paddle/pull/74042),[#73832](https://github.com/PaddlePaddle/Paddle/pull/73832),[#73844](https://github.com/PaddlePaddle/Paddle/pull/73844),[#73854](https://github.com/PaddlePaddle/Paddle/pull/73854),[#74153](https://github.com/PaddlePaddle/Paddle/pull/74153),[#74131](https://github.com/PaddlePaddle/Paddle/pull/74131),[#74129](https://github.com/PaddlePaddle/Paddle/pull/74129),[#74119](https://github.com/PaddlePaddle/Paddle/pull/74119),[#74143](https://github.com/PaddlePaddle/Paddle/pull/74143),[#74152](https://github.com/PaddlePaddle/Paddle/pull/74152),[#74175](https://github.com/PaddlePaddle/Paddle/pull/74175),[#74112](https://github.com/PaddlePaddle/Paddle/pull/74112),[#74185](https://github.com/PaddlePaddle/Paddle/pull/74185),[#74184](https://github.com/PaddlePaddle/Paddle/pull/74184),[#74200](https://github.com/PaddlePaddle/Paddle/pull/74200),[#74150](https://github.com/PaddlePaddle/Paddle/pull/74150),[#74157](https://github.com/PaddlePaddle/Paddle/pull/74157),[#74229](https://github.com/PaddlePaddle/Paddle/pull/74229),[#73986](https://github.com/PaddlePaddle/Paddle/pull/73986),[#74261](https://github.com/PaddlePaddle/Paddle/pull/74261),[#74259](https://github.com/PaddlePaddle/Paddle/pull/74259),[#74295](https://github.com/PaddlePaddle/Paddle/pull/74295),[#74305](https://github.com/PaddlePaddle/Paddle/pull/74305),[#74323](https://github.com/PaddlePaddle/Paddle/pull/74323),[#74354](https://github.com/PaddlePaddle/Paddle/pull/74354)
- Fixed 50+ large-tensor handling problems.  [#73380](https://github.com/PaddlePaddle/Paddle/pull/73380),[#73635](https://github.com/PaddlePaddle/Paddle/pull/73635),[#73706](https://github.com/PaddlePaddle/Paddle/pull/73706),[#73712](https://github.com/PaddlePaddle/Paddle/pull/73712),[#73745](https://github.com/PaddlePaddle/Paddle/pull/73745),[#73738](https://github.com/PaddlePaddle/Paddle/pull/73738),[#73802](https://github.com/PaddlePaddle/Paddle/pull/73802),[#73899](https://github.com/PaddlePaddle/Paddle/pull/73899),[#73895](https://github.com/PaddlePaddle/Paddle/pull/73895),[#74019](https://github.com/PaddlePaddle/Paddle/pull/74019),[#73996](https://github.com/PaddlePaddle/Paddle/pull/73996),[#73979](https://github.com/PaddlePaddle/Paddle/pull/73979),[#74063](https://github.com/PaddlePaddle/Paddle/pull/74063),[#74213](https://github.com/PaddlePaddle/Paddle/pull/74213),[#74061](https://github.com/PaddlePaddle/Paddle/pull/74061),[#74070](https://github.com/PaddlePaddle/Paddle/pull/74070),[#74155](https://github.com/PaddlePaddle/Paddle/pull/74155),[#74062](https://github.com/PaddlePaddle/Paddle/pull/74062),[#74089](https://github.com/PaddlePaddle/Paddle/pull/74089),[#74134](https://github.com/PaddlePaddle/Paddle/pull/74134),[#74058](https://github.com/PaddlePaddle/Paddle/pull/74058),[#74183](https://github.com/PaddlePaddle/Paddle/pull/74183),[#74196](https://github.com/PaddlePaddle/Paddle/pull/74196),[#74223](https://github.com/PaddlePaddle/Paddle/pull/74223),[#74252](https://github.com/PaddlePaddle/Paddle/pull/74252),[#74060](https://github.com/PaddlePaddle/Paddle/pull/74060),[#74273](https://github.com/PaddlePaddle/Paddle/pull/74273),[#74211](https://github.com/PaddlePaddle/Paddle/pull/74211),[#74055](https://github.com/PaddlePaddle/Paddle/pull/74055),[#74242](https://github.com/PaddlePaddle/Paddle/pull/74242),[#74058](https://github.com/PaddlePaddle/Paddle/pull/74058),[#74293](https://github.com/PaddlePaddle/Paddle/pull/74293),[#74289](https://github.com/PaddlePaddle/Paddle/pull/74289),[#74172](https://github.com/PaddlePaddle/Paddle/pull/74172),[#74330](https://github.com/PaddlePaddle/Paddle/pull/74330),[#74329](https://github.com/PaddlePaddle/Paddle/pull/74329),[#74342](https://github.com/PaddlePaddle/Paddle/pull/74342),[#74369](https://github.com/PaddlePaddle/Paddle/pull/74369),[#74279](https://github.com/PaddlePaddle/Paddle/pull/74279),[#74370](https://github.com/PaddlePaddle/Paddle/pull/74370),[#74404](https://github.com/PaddlePaddle/Paddle/pull/74404),[#74451](https://github.com/PaddlePaddle/Paddle/pull/74451),[#74537](https://github.com/PaddlePaddle/Paddle/pull/74537),[#74324](https://github.com/PaddlePaddle/Paddle/pull/74324),[#74254](https://github.com/PaddlePaddle/Paddle/pull/74254),[#74360](https://github.com/PaddlePaddle/Paddle/pull/74360)

- Resolved 20+ precision issues across CPU/GPU kernels.  [#73562](https://github.com/PaddlePaddle/Paddle/pull/73562),[#73739](https://github.com/PaddlePaddle/Paddle/pull/73739),[#74009](https://github.com/PaddlePaddle/Paddle/pull/74009),[#74081](https://github.com/PaddlePaddle/Paddle/pull/74081),[#74160](https://github.com/PaddlePaddle/Paddle/pull/74160),[#74077](https://github.com/PaddlePaddle/Paddle/pull/74077),[#74102](https://github.com/PaddlePaddle/Paddle/pull/74102),[#74219](https://github.com/PaddlePaddle/Paddle/pull/74219),[#74257](https://github.com/PaddlePaddle/Paddle/pull/74257),[#74198](https://github.com/PaddlePaddle/Paddle/pull/74198),[#74182](https://github.com/PaddlePaddle/Paddle/pull/74182)

- Other critical fixes. [#73670](https://github.com/PaddlePaddle/Paddle/pull/73670),[#73774](https://github.com/PaddlePaddle/Paddle/pull/73774),[#73877](https://github.com/PaddlePaddle/Paddle/pull/73877),[#73993](https://github.com/PaddlePaddle/Paddle/pull/73993),[#74032](https://github.com/PaddlePaddle/Paddle/pull/74032),[#74034](https://github.com/PaddlePaddle/Paddle/pull/74034),[#74073](https://github.com/PaddlePaddle/Paddle/pull/74073),[#74096](https://github.com/PaddlePaddle/Paddle/pull/74096),[#74065](https://github.com/PaddlePaddle/Paddle/pull/74065),[#74002](https://github.com/PaddlePaddle/Paddle/pull/74002),[#74282](https://github.com/PaddlePaddle/Paddle/pull/74282),[#74313](https://github.com/PaddlePaddle/Paddle/pull/74313),[#74303](https://github.com/PaddlePaddle/Paddle/pull/74303),[#74306](https://github.com/PaddlePaddle/Paddle/pull/74306),[#74298](https://github.com/PaddlePaddle/Paddle/pull/74298),[#74044](https://github.com/PaddlePaddle/Paddle/pull/74044),[#74149](https://github.com/PaddlePaddle/Paddle/pull/74149),[#74290](https://github.com/PaddlePaddle/Paddle/pull/74290),[#74348](https://github.com/PaddlePaddle/Paddle/pull/74348),[#74364](https://github.com/PaddlePaddle/Paddle/pull/74364),[#74332](https://github.com/PaddlePaddle/Paddle/pull/74332),[#74224](https://github.com/PaddlePaddle/Paddle/pull/74224),[#74382](https://github.com/PaddlePaddle/Paddle/pull/74382),[#74406](https://github.com/PaddlePaddle/Paddle/pull/74406),[#74434](https://github.com/PaddlePaddle/Paddle/pull/74434),[#74448](https://github.com/PaddlePaddle/Paddle/pull/74448),[#74457](https://github.com/PaddlePaddle/Paddle/pull/74457),[#74322](https://github.com/PaddlePaddle/Paddle/pull/74322),[#74530](https://github.com/PaddlePaddle/Paddle/pull/74530),[#74442](https://github.com/PaddlePaddle/Paddle/pull/74442),[#74123](https://github.com/PaddlePaddle/Paddle/pull/74123),[#73892](https://github.com/PaddlePaddle/Paddle/pull/73892),[#74025](https://github.com/PaddlePaddle/Paddle/pull/74025)

### Enhancements
- Optimized FP8 operator performance. [#73564](https://github.com/PaddlePaddle/Paddle/pull/73564), [#73370](https://github.com/PaddlePaddle/Paddle/pull/73370), [#73881](https://github.com/PaddlePaddle/Paddle/pull/73881), [#73644](https://github.com/PaddlePaddle/Paddle/pull/73644), [#73639](https://github.com/PaddlePaddle/Paddle/pull/73639), [#73777](https://github.com/PaddlePaddle/Paddle/pull/73777), [#74173](https://github.com/PaddlePaddle/Paddle/pull/74173), [#74471](https://github.com/PaddlePaddle/Paddle/pull/74471)
- Enhanced `linalg.lu` functionality. [#73885](https://github.com/PaddlePaddle/Paddle/pull/73885), [#74130](https://github.com/PaddlePaddle/Paddle/pull/74130), [#74258](https://github.com/PaddlePaddle/Paddle/pull/74258), [#74456](https://github.com/PaddlePaddle/Paddle/pull/74456)
- Improved API compatibility. [#74480](https://github.com/PaddlePaddle/Paddle/pull/74480),[#74523](https://github.com/PaddlePaddle/Paddle/pull/74523),[#74490](https://github.com/PaddlePaddle/Paddle/pull/74490),[#74548](https://github.com/PaddlePaddle/Paddle/pull/74548)
- Other significant optimizations. [#73815](https://github.com/PaddlePaddle/Paddle/pull/73815), [#74372](https://github.com/PaddlePaddle/Paddle/pull/74372)

### Performance Optimization
- Memory optimization. [#73803](https://github.com/PaddlePaddle/Paddle/pull/73803)

### Others
- Added CPU support for operators. [#73872](https://github.com/PaddlePaddle/Paddle/pull/73872)

## 7. Framework Performance Optimization
---
### Enhancements
- Enhanced slice performance. [#73247](https://github.com/PaddlePaddle/Paddle/pull/73247), [#73628](https://github.com/PaddlePaddle/Paddle/pull/73628), [#73834](https://github.com/PaddlePaddle/Paddle/pull/73834), [#73971](https://github.com/PaddlePaddle/Paddle/pull/73971)

### Others
- Added slice-related checks. [#74103](https://github.com/PaddlePaddle/Paddle/pull/74103)

## 8. Compiler

### Enhancements
1. Added support for float8e4m3 data type ([#74111](https://github.com/PaddlePaddle/Paddle/pull/74111))
2. Newly supported rint operator and optimized arange operator performance ([#74013](https://github.com/PaddlePaddle/Paddle/pull/74013), [#74209](https://github.com/PaddlePaddle/Paddle/pull/74209))
3. Enhanced expression simplification capabilities ([#74292](https://github.com/PaddlePaddle/Paddle/pull/74292))

### Bug Fixes
Fixed various processing logic bugs across multiple scenarios. ([#73940](https://github.com/PaddlePaddle/Paddle/pull/73940), [#74050](https://github.com/PaddlePaddle/Paddle/pull/74050), [#73929](https://github.com/PaddlePaddle/Paddle/pull/73929), [#74040](https://github.com/PaddlePaddle/Paddle/pull/74040), [#74240](https://github.com/PaddlePaddle/Paddle/pull/74240), [#74316](https://github.com/PaddlePaddle/Paddle/pull/74316), [#74328](https://github.com/PaddlePaddle/Paddle/pull/74328), [#74412](https://github.com/PaddlePaddle/Paddle/pull/74412), [#74432](https://github.com/PaddlePaddle/Paddle/pull/74432), [#74450](https://github.com/PaddlePaddle/Paddle/pull/74450), [#74461](https://github.com/PaddlePaddle/Paddle/pull/74461), [#74462](https://github.com/PaddlePaddle/Paddle/pull/74462))

## 9. Hardware Adaptation
---
### New Features
- Added zero-dim support for concat_grad OP on XPU [#73808](https://github.com/PaddlePaddle/Paddle/pull/73808)
- Added fp16 weight_scale support for weight_only_linear on XPU [#73963](https://github.com/PaddlePaddle/Paddle/pull/73963)
- Upgraded Python memory API on XPU [#73189](https://github.com/PaddlePaddle/Paddle/pull/73189)
- Upgraded Python streams API on XPU [#73924](https://github.com/PaddlePaddle/Paddle/pull/73924)

### Bug Fixes
- Fixed FFT operator on XPU [#73785](https://github.com/PaddlePaddle/Paddle/pull/73785)
- Fixed data_size parameter in XPU strided_copy [#74225](https://github.com/PaddlePaddle/Paddle/pull/74225)

### Others
- Upgraded XHPC version to 20250722. [#74277](https://github.com/PaddlePaddle/Paddle/pull/74277)

## 10. Installation Environment
---
### Bug Fixes
- Fixed compilation failure for macOS-x64 with -DONNXRUNTIME=ON. [#73631](https://github.com/PaddlePaddle/Paddle/pull/73631)
- Updated Kunlun acceleration image. [#73669](https://github.com/PaddlePaddle/Paddle/pull/73669)