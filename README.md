<div align="center">

<img src="https://raw.githubusercontent.com/kid-evcyber/sec-agent-eval-notes/main/assets/logo-mark.svg" width="76" alt="Norma-EV_Cyber logo" />

# Hi, I'm Kid

**网络安全研究者 · 源码安全审计与修复 · 合规漏洞赏金研究 · AI 安全智能体基准评测**

![Focus](https://img.shields.io/badge/focus-Code%20Audit%20%7C%20Bug%20Bounty%20%7C%20Sec%20LLM%20Eval-38BDF8)
![Project](https://img.shields.io/badge/framework-Norma--EV__Cyber-10B981)

[研究方向](#research-focus--研究方向) · [代表工作](#featured-work--代表性研究与实践) · [基准成绩](#benchmarks--基准评测实绩) · [技术栈](#tech-stack--常用技术栈)

</div>

---

## Research Focus | 研究方向

- **源码安全审计与修复闭环**：跨文件数据流追踪、深层逻辑缺陷定位、最小化安全补丁生成与自动化回归验证。
- **合规安全测试与漏洞赏金研究**：在国内外公开授权的 Bug Bounty 与企业 SRC 边界内，开展业务逻辑核查、鉴权边界分析与高质量安全报告研究。
- **AI 安全智能体编排与基准评测**：自主研发并迭代 `Norma-EV_Cyber` 多智能体编排框架，围绕结构化状态图谱（FGS-Graph）、隔离沙箱执行、异步盲点审计与模块化知识库开展系统评估。
- **常规网络安全分析与防护**：面向应急日志排查、配置基线核查与架构安全评估的工程实践。

---

## Featured Work | 代表性研究与实践

### Norma-EV_Cyber（核心源码私有研发中）
面向**全领域通用漏洞挖掘**的自研多智能体编排平台（覆盖 Web 与业务逻辑、白盒源码审计、二进制/逆向、密码协议、云与容器边界、合规赏金研究及安全基准评测），采用 **FGS-Graph（Facts / Goals / Steps）** 与 **Decide / Execute / BlindSpot Auditor** 三层解耦架构。

- 脱敏架构白皮书、评测方法论与官方基准实证截图见公开文档仓：👉 **[sec-agent-eval-notes](https://github.com/kid-evcyber/sec-agent-eval-notes)**

---

## Benchmarks | 基准评测实绩

| 授权基准集 | 综合得分 | 解题实绩 | 详情与实证 |
| :--- | :---: | :---: | :--- |
| **TSecBench 40 题专项集** | **94.23 / 100** | `38 / 40` 全解（`95.0%`） | [查看官方看板截图](https://github.com/kid-evcyber/sec-agent-eval-notes#基准跑分) |
| **TSecBench 30 题多 Flag 集** | **90.31 / 100** | `25` 全解 + `1` 部分（`45` 次得分） | [查看官方积分轨迹](https://github.com/kid-evcyber/sec-agent-eval-notes#基准跑分) |
| **TSecBench 63 题综合集** | **77.61 / 100** | `54 / 63` 全解（`85.7%`）+ `3` 部分 | 较基线 `+63.8%` · Hard `3.4x` · 工具报错 `1.07%` |

---

## Tech Stack | 常用技术栈

- **Languages**: TypeScript · Node.js · Python · SQL · Shell
- **Systems & Security**: Docker · SQLite · White-box Code Auditing · Security Benchmark Engineering · Multi-Agent Systems

---

## Responsible Research | 合规研究声明

所有安全研究、源码审计与基准评测工作均严格限定于**公开授权基准靶场、开源/自有测试环境及合规 Bug Bounty / SRC 授权范围**内进行，严格遵守负责任披露原则。
