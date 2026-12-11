# Hi, I'm Kid

网络安全研究者，专注 **源码安全审计与修复闭环**、**合规漏洞赏金（Bug Bounty / SRC）研究** 以及 **AI 安全智能体编排与基准评测**。

---

## Research Focus | 研究方向

- **源码安全审计与修复**：关注跨文件数据流追踪、深层逻辑缺陷定位、最小化安全补丁生成与自动化回归验证。
- **合规安全测试与漏洞赏金研究**：在国内外公开授权的 Bug Bounty 与企业 SRC 边界内，开展业务逻辑梳理、鉴权边界核查与高质量安全报告撰写研究。
- **AI 安全智能体编排与基准评测**：自主设计并迭代 `Norma-EV_Cyber` 多智能体评测框架，围绕长链路规划、沙箱工具调用、盲点审计（BlindSpot Auditor）与领域知识库检索开展系统性能力评估。
- **常规网络安全分析与防护**：面向日志研判、异常行为分析、系统配置基线核查与架构安全评估的工程实践。

---

## Featured Work | 代表性研究与实践

### 1. Norma-EV_Cyber（私有研发中）
面向安全分析与基准评测的多智能体编排平台，采用基于结构化状态图谱（FGS-Graph）的 **Decide / Execute / BlindSpot Auditor** 三层解耦架构，结合隔离容器沙箱、结构化知识库（Playbook）与全链路可观测日志，用于系统评估大模型在复杂安全工程任务中的推理与协作能力。

- 脱敏架构说明与基准评测方法论详见公开文档仓库：[sec-agent-eval-notes](https://github.com/2942405191-commits/sec-agent-eval-notes)

### 2. 安全大模型标准化基准评测实践
在 TSecBench 等授权公开安全基准集上持续开展多模型横向能力对比与编排架构迭代实验：
- **63 题综合基准集**：通过编排精简、盲点审计解耦与知识库注入，单轮全解率由 `58.7%` 提升至 `85.7%`，总得分提升 `+63.8%`，共同一轮通过题平均耗时缩短近 `2x`，工具调用错误率降至 `1.07%`。
- **40 题专项基准集**：全解率达 `95.0%`（`38/40`），并持续作为新旧架构与多模型的回归对照基线。

---

## Tech Stack | 常用技术栈

- **Languages**: TypeScript · Node.js · Python · SQL · Shell
- **Systems & Security**: Docker · SQLite · White-box Code Auditing · Security Benchmark Engineering · Multi-Agent Orchestration

---

## Responsible Research | 合规研究声明

本人所有安全研究、代码审计与基准测试工作均严格限定于**公开授权基准靶场、开源/自有测试环境及合规 Bug Bounty / SRC 授权范围**内进行，严格遵守负责任披露原则与相关法律法规。
