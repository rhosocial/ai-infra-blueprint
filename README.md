# AI Infra Blueprint

> AI 基础设施的参考蓝本：从机房电力到可运营的训练与推理底座。

**在线阅读：<https://dev.rho.social/ai-infra-blueprint/>**

这是与 [MaaS Blueprint](https://dev.rho.social/maas-blueprint/) 互补的一本参考蓝本，不是规范。
书中的架构、参数、配置与流程都是参考解，团队应结合自己的负载结构、成本、合规属地、
团队规模与硬件生态做决策。

两本书的分工：

- **AI Infra Blueprint（本书）**：算力与平台底座怎么建、怎么算账。覆盖自建、云上、混合与异构
  （GPU + 昇腾 NPU）四种形态，以及 PyTorch 等开源栈与昇腾适配。
- **[MaaS Blueprint](https://dev.rho.social/maas-blueprint/)**：模型能力怎么交付、怎么售卖。
  计费、任务系统、产品化、内容审核与备案以该书为主，本书在相关章节回链。

## 内容

- 第一篇 定位与约束：边界、负载画像、全生命周期成本、机房/供应链/合规约束、总体架构
- 第二篇 硬件与物理设施：GPU 与昇腾 NPU、机房供电散热、集群网络、存储体系
- 第三篇 软件栈与生态适配：软件栈全景、PyTorch 与训练框架、昇腾适配、异构纳管、开源治理
- 第四篇 集群与调度：节点验收、资源模型、Gang/拓扑调度、多集群与混合云
- 第五篇 训练基础设施：分布式通信、弹性与 checkpoint、故障闭环、后训练与强化学习、混部
- 第六篇 推理底座：部署规格、引擎与硬件适配、路由与 KV 缓存、弹性与发布
- 第七篇 数据与平台工程：数据平台与加载、工作空间、作业编排、多租户安全、可观测
- 第八篇 运营与组织：容量与压测、FinOps、SLO 与应急、绿色算力
- 第九篇 实施与场景：四阶段路线图、四种场景落地、组织与决策记录
- 附录：术语表、模板、场景检查清单、指标字典、待核验事实清单

## 本地构建

```bash
python -m venv .venv-docs
# Windows（国内网络可加 -i https://repo.huaweicloud.com/repository/pypi/simple/）
.venv-docs\Scripts\pip install -r requirements-docs.txt
.venv-docs\Scripts\mkdocs serve
```

构建静态站点：

```bash
.venv-docs\Scripts\mkdocs build --strict
```

发布：仓库为公开状态后，在 `Settings → Pages → Build and deployment` 把 Source 设为
**GitHub Actions**。之后每次 push 到 `main`，`.github/workflows/pages.yml` 会自动构建并发布到
`https://dev.rho.social/ai-infra-blueprint/`。

## 仓库结构

```
ai-infra-blueprint/
├── docs/                 # 书稿与站点首页
├── mkdocs.yml            # 站点与导航配置
├── site/                 # 构建产物（不提交）
├── LICENSE
├── DISCLAIMER.md
└── CONTRIBUTING.md
```

站点使用 MkDocs Material 构建，配置与 maas-blueprint 保持一致。该主题将于 **2027-05-05**
停止维护，届时可迁移到同团队的继任者 Zensical（兼容现有 `mkdocs.yml`）或 VitePress。

## 许可

- 文档：CC BY 4.0
- 代码示例：Apache-2.0

详见 [LICENSE](LICENSE)。使用本蓝本产生的决策与后果由使用者自行承担，见
[DISCLAIMER.md](DISCLAIMER.md)。
