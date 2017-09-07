# Computation Graph

## Background
1. PaddlePaddle use [Computation Graph](https://github.com/PaddlePaddle/Paddle/blob/develop/doc/design/graph.md) to describe Neural Network.

1. Computation Graph has two stages: `Compile Time` & `Runtime`.

1. Computation Graph is constructed by: `Data Node` & `Operation Node`

The concept to represent them is:

| |compile time|runtime|
|---|---|---|
|Data|[VarDesc(proto)](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/framework/framework.proto#L107)|[Variable(cpp)](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/framework/variable.h#L24)|
|Operation|[OpDesc(proto)](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/framework/framework.proto#L35)|[Operator(cpp)](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/framework/operator.h#L64)|

---
# Train/Infer Process
1. Use Python to describe their Computation.
1. Framework transform it into `Compile Time Graph`.
1. Framework will do several things on CompileTime Graph:
  ```shell
  a. Check correctness of the configuration.
  b. Infer shape of some data according to config and other data.
  c. Do memory plan and reuse.
  d. generate backward and optimization part of the Graph.
  e. split the graph for distributed computation.
  ```
4. Framework translate the CompileTime Graph into RunTime Graph.
4. Run the RunTime Graph.
