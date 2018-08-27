# Optimal-wind-farm-cable-routing-Modeling-branches-and-offshore-transformer-modules

I done an implementation in Python3 of the model and first example in article <a href="https://onlinelibrary.wiley.com/doi/abs/10.1002/net.21804">'Optimal wind farm cable routing: Modeling branches and offshore transformer modules'</a>' written by Martina Fischetti and David Pisinger.

## Optimization Problem
Let G=(V,A),a complete and loop-free directed graph,V is a set of node that is partitioned into $(V_{t},V_{0},V_{s})$ and A is a set of edge that represents all possible connection between nodes.Each node can be a turbine, a steiner node or a substation. The set $V_t$ is a partition that contains all turbines available, the $V_0$ is the set of all substations and $V_s$ is the set of all Steiner nodes. The Steiner node is usefull when in the path there is a obstacle that must be avoided to continue with link. 

Every node has a power production that is denote as $P_{h}$, if the node is a turbine the $P_{h} \geq 0$, if it is a Steiner node the $P_{h} = 0$ instead for a substation the $P_{h} \geq -1$.

Let $T$ A node set that contains all different cable types that can be used. Each cable $t$ haS a capacity $k_t$ and a unit cost $u_t \geq 0$.The unit cost $u_t$ is usefull to calculate the $c^t_i,j = u_t * dist(i,j)$ that is the cost of each arc $(i,j) \in A$ covered by cable $t \in T$.


### Decision Variables

$$
x^t_{ij} = \begin{cases}
1 \text{ iff arc $(i, j)$ is constructed with cable type t $∈$ T} \\
0 \text { otherwise}
\end{cases}
$$


$$
y_{ij}= \{\text{indicate whether an arc $(i, j)$ is built with any type of cable. } (i,j)\}
$$

$$
f^k_{ij} = \{\text{representing the energy flow from i to j }\}
$$


### Constraints


\begin{alignat}{3}
\min \sum_{({i,j})  \in A} \sum_{t  \in T} c^t_{ij}x^t_{i,j} &&\\
\sum_{t \in T} x^t_{i,j} = y_{i,j} &&\;\;  {(i,j)} \in A\\
\sum_{i \in V : i \not= h} f_{h,i} - f_{i,h} = P_{h} &&\;\; h \in V_{t} \cup V_{s}\\
\sum_{t \in T} k_{t}x^t_{i,j} \geq f_{i,j} &&\;\;  {(i,j)} \in A\\
\sum_{j \in V : j \not= h} y_{h,j} = 1 &&\;\; h \in V_{t}\\
\sum_{j \in V : j \not= h} y_{h,j} = 0 &&\;\; h \in V_{t}\\
\sum_{j \in V : j \not= h} y_{h,j} \leq 1  &&\;\; h \in V_{s}\\
\sum_{i \in V : j \not= h} y_{i,h} \leq 1  &&\;\; h \in V_{s}\\
\sum_{i \in V : j \not= h} y_{i,h} \leq C  &&\;\; h \in V_{t}\\
 y_{i,j}+y_{j,i}+y_{h,k}+y_{k,h} \leq 1  &&\;\; \;\; \forall \text{ crossing segments (i,j) and (h,k)}\\
\end{alignat}
