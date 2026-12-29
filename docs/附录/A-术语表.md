# 附录 A 术语表

> 统一用词，避免“节点 / 算力池 / 作业 / 副本”混用导致设计错误。术语随正文撰写持续补充。

## A.1 核心对象

| 术语 | 英文 | 定义 |
|---|---|---|
| AI Infra | AI Infrastructure | 支撑 AI 训练、后训练、推理与数据处理的软硬件与平台底座 |
| 节点 | node | 一台物理服务器，含多张 GPU / NPU、本地盘与网卡；交付与验收单位 |
| 算力池 | pool | 一组同构或近同构节点，加配额、优先级与调度策略；配额与调度域 |
| 作业 | job | 一次训练、后训练、数据处理或批处理任务，可跨多节点；队列与调度单位 |
| 副本 | replica | 一个可独立提供推理服务的进程组，可能跨多卡甚至多机；调度原子 |
| 规格卡 | spec card | 一份可复现的训练 / 推理规格：硬件、并行、精度、性能基线 |
| 超节点 | supernode | 通过高速互联把多张加速卡组合成更大 scale-up 域的节点形态〔核验〕 |

## A.2 硬件与网络

| 术语 | 英文 | 定义 |
|---|---|---|
| GPU | Graphics Processing Unit | 图形处理器，AI 训练与推理的主力算力之一 |
| NPU | Neural Processing Unit | 神经网络处理器；本书特指华为昇腾系列 |
| HBM | High Bandwidth Memory | 高带宽显存，容量与带宽直接决定可承载模型与并发 |
| NVLink / NVSwitch | — | NVIDIA 机内 / 超节点高速互联技术 |
| HCCS | Huawei Cache Coherence System | 昇腾机内高速互联〔核验〕 |
| RDMA | Remote Direct Memory Access | 远程直接内存访问，集合通信网络的基礎 |
| InfiniBand | — | 高性能无损网络技术，常用于大规模训练集群 |
| RoCEv2 | RDMA over Converged Ethernet v2 | 基于以太网的 RDMA；依赖 PFC / ECN 等无损机制 |
| leaf / spine | — | 数据中心网络层级；leaf 接服务器，spine 接 leaf |
| rail | — | 按网卡端口分组的优化拓扑 |
| 收敛比 | oversubscription ratio | 下行总带宽与上行带宽之比 |
| MIG | Multi-Instance GPU | 把一张 GPU 切分为多个隔离实例 |
| DRA | Dynamic Resource Allocation | Kubernetes 结构化设备分配机制〔核验〕 |
| scale-up / scale-out | — | 纵向扩展（机内 / 超节点互联）与横向扩展（跨机网络） |

## A.3 软件栈与生态

| 术语 | 英文 | 定义 |
|---|---|---|
| CUDA | Compute Unified Device Architecture | NVIDIA 的 GPU 计算平台与编程模型 |
| CANN | Compute Architecture for Neural Networks | 华为昇腾的异构计算架构与软件栈〔核验〕 |
| NCCL | NVIDIA Collective Communications Library | NVIDIA 集合通信库 |
| HCCL | Huawei Collective Communication Library | 昇腾集合通信库〔核验〕 |
| PyTorch | — | 开源深度学习框架，本书默认的训练框架锚点 |
| torch_npu | — | PyTorch 的昇腾 NPU 适配插件〔核验〕 |
| FSDP2 | Fully Sharded Data Parallel v2 | PyTorch 第二代全分片数据并行〔核验〕 |
| DTensor | Distributed Tensor | PyTorch 统一分布式张量抽象〔核验〕 |
| TP / PP / EP / CP | Tensor / Pipeline / Expert / Context Parallel | 张量并行、流水线并行、专家并行、上下文并行 |
| torch.compile | — | PyTorch 图编译与优化入口 |
| vLLM / SGLang | — | 主流开源 LLM 推理引擎 |
| TensorRT-LLM | — | NVIDIA 推理优化库 |
| MindIE | — | 昇腾推理引擎 / 服务化套件〔核验〕 |
| vLLM-Ascend | — | vLLM 的昇腾后端〔核验〕 |
| 算子 | operator / kernel | 在硬件上执行的基本计算单元 |
| 上游优先 | upstream first | 优先把改动贡献回开源上游，减少长期 fork 负担的治理原则 |

## A.4 调度与训练运行

| 术语 | 英文 | 定义 |
|---|---|---|
| Gang 调度 | gang scheduling | 作业的 N 个 Pod 要么全起、要么全不起 |
| Kueue / Volcano | — | Kubernetes 上的作业队列 / 批调度器〔核验〕 |
| Karmada | — | 多集群编排与调度项目〔核验〕 |
| burn-in | — | 新节点上架前的满载验收测试 |
| straggler | 慢节点 | 不报错但持续拖慢整体的节点 |
| checkpoint | 检查点 | 作业状态的持久化快照，用于故障恢复 |
| RTO | Recovery Time Objective | 故障后恢复目标时间 |
| 弹性训练 | elastic training | 作业在运行中可扩缩容或从部分失败中恢复 |
| 潮汐混部 | tidal co-location | 利用推理 / 训练 / 批处理负载的峰谷差共享算力池 |
| MFU / HFU | Model / Hardware FLOPs Utilization | 实测模型算力效率 / 硬件峰值算力效率 |
| 有效算力比 | effective compute ratio | 在利用率之外，实际有效计算占峰值的比例 |

## A.5 推理与性能

| 术语 | 英文 | 定义 |
|---|---|---|
| TTFT | Time To First Token | 首 token 延迟 |
| TPOT | Time Per Output Token | 每输出 token 间隔 |
| 连续批处理 | continuous batching | 动态加入 / 移出请求的批处理 |
| 前缀缓存 | prefix caching | 复用相同前缀的 KV，降低 prefill 开销 |
| KV Cache | — | 注意力键值缓存，随并发与上下文增长 |
| PD 分离 | Prefill / Decode disaggregation | 把 prefill 与 decode 拆到不同资源池 |
| 投机解码 | speculative decoding | 用小模型草稿加速大模型生成 |
| 量化 | quantization | FP8 / INT8 / INT4 等降低权重精度以省显存 / 提吞吐 |
| 冷启动 | cold start | 副本从零到可服务的时间，含拉镜像、拉权重、初始化、编译、预热 |

## A.6 运营与治理

| 术语 | 英文 | 定义 |
|---|---|---|
| TCO | Total Cost of Ownership | 全生命周期拥有成本 |
| PUE | Power Usage Effectiveness | 数据中心总能耗 / IT 设备能耗 |
| WUE | Water Usage Effectiveness | 水资源使用效率〔核验〕 |
| CUE | Carbon Usage Effectiveness | 碳使用效率〔核验〕 |
| showback / chargeback | — | 成本展示 / 成本回收（内部结算） |
| FinOps | — | 云与算力成本的持续治理方法 |
| SLO / SLA | Service Level Objective / Agreement | 内部目标 / 对外承诺 |
| 错误预算 | error budget | (1 − SLO) × 总量，用于控制变更 |
| ADR | Architecture Decision Record | 架构决策记录 |
