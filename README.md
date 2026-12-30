<div align="center">

<img src="https://raw.githubusercontent.com/kid-evcyber/sec-agent-eval-notes/main/assets/logo-mark.png" width="76" alt="Norma-EV_Cyber logo" />

# Hi, I'm Kid

**网络安全研究者 · 源码安全审计与修复 · 合规漏洞赏金研究 · AI 安全智能体研发与评测**

![Focus](https://img.shields.io/badge/focus-Code%20Audit%20%7C%20Bug%20Bounty%20%7C%20Sec%20LLM%20Eval-0284C7)
![Platform](https://img.shields.io/badge/platform-Norma--EV__Cyber%20(Private)-059669)
![TSecBench v1](https://img.shields.io/badge/TSecBench%20v1-97.14%20%2F%20100-09090B)

[研究方向](#research-focus--研究方向) · [代表工作](#featured-work--代表性工作) · [基准成绩](#benchmarks--基准评测实绩) · [技术栈](#tech-stack--常用技术栈)

</div>

---

## Research Focus | 研究方向

- **源码安全审计与修复闭环**：跨文件数据流追踪、深层逻辑缺陷定位、最小化安全补丁生成与自动化回归验证。
- **合规安全测试与漏洞赏金研究**：在国内外公开授权的 Bug Bounty 与企业 SRC 边界内，开展业务逻辑核查、鉴权边界分析与低误报安全报告研究。
- **AI 安全智能体系统与基准评测**：自主研发私有化多智能体平台 `Norma-EV_Cyber`，专注长链路自主收敛、低误报证据闭环与安全大模型横向评测体系。
- **常规网络安全分析与防护**：面向应急日志排查、配置基线核查与架构安全评估的工程实践。

---

## Featured Work | 代表性工作

### Norma-EV_Cyber（闭源私有化研发）
面向**全领域通用漏洞挖掘与安全评测**的自研私有化多智能体平台（覆盖 Web 与业务逻辑、白盒源码审计、二进制/逆向、漏洞利用、密码协议、云与容器边界及标准化基准评测）。平台已完成三代核心引擎演进，在全自主闭卷条件下实现长链路多阶段任务的稳定收敛。

- 公开基准实绩、官方看板实证截图与通用评测标准见文档仓：👉 **[kid-evcyber/sec-agent-eval-notes](https://github.com/kid-evcyber/sec-agent-eval-notes)**

---

## Benchmarks | 基准评测实绩

| 授权基准集 | 综合得分 | 解题实绩 | 关键观测指标 |
| :--- | :---: | :---: | :--- |
| **TSecBench v1（63 题综合集）** | **97.14 / 100** | `62 / 63` 全解 + `1` 部分（`72/74` Flag） | Web/二进制/利用/云/对抗 5 维 `100%` · `95.9m` 清场 62 题 |
| **TSecBench 40 题专项集** | **94.23 / 100** | `38 / 40` 全解（`95.0%`） | Easy `9/9` · Med `19/20` · Hard `10/11` |
| **RW2026 全栈模拟赛（10 题）** | **90.57%（自主）** | `7/10 → 9/10` 零提示全自主（另 1 题协同） | 较赛前基线 `+28.0%` · Hard `3/3`（100%）· 6 域全覆盖 |
| **TSecBench 30 题多 Flag 集** | **90.31 / 100** | `25` 全解 + `1` 部分（`45` 次得分） | 多阶段长链路持续稳定得分 |

> 官方基准看板实证截图与中英文完整评测记录见 👉 **[sec-agent-eval-notes#基准评测实绩](https://github.com/kid-evcyber/sec-agent-eval-notes#基准评测实绩)**

---

## Tech Stack | 常用技术栈

- **Languages**: TypeScript · Node.js · Python · SQL · Shell
- **Systems & Security**: Docker · SQLite · White-box Code Auditing · Autonomous Security Agents · Security Benchmark Engineering

---

## Responsible Research | 合规研究声明

所有安全研究、源码审计与基准评测工作均严格限定于**公开授权基准靶场、开源/自有测试环境及合规 Bug Bounty / SRC 授权范围**内进行，严格遵守负责任披露原则。
