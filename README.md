# Comet815

> 青海 · 青北鹿工作室 · 做 AI 落地：本地部署、审查验证、生产流水线

**中文** · [English](README.en.md)

我做的是"把 AI 装进别人的机器里，并且证明它干得对"这一类活。

不是调 API 写 demo，是把模型、硬件、流程和证据链凑成一个能交付的东西。

---

## 现在

- 公办本科院校企业导师
- 带队获第八届大学生生态文明建设创意作品大赛一等奖（2026-12-06），此前获全国大学生电子设计竞赛省级一等奖；正筹备三创赛，冲击国赛
- 本地模型部署跑在 Mac mini、Windows / Linux 迷你主机（N100 / 8845HS 等）上，跑得动才算数

---

## 开源项目

### [AuditX Court](https://github.com/Comet815/auditx-court) · 审查庭

[![CI](https://github.com/Comet815/auditx-court/actions/workflows/ci.yml/badge.svg)](https://github.com/Comet815/auditx-court/actions/workflows/ci.yml)

**代码审查的「小额法庭」：仓库进去，判决书出来。**

不自己找漏洞——开三席，让三个不同来源的模型对着同一份代码各自出指控，再按块互相质证，
判决书只收维持项，每条带文件、行号、证据与质证理由；整条链可封存进签名账本，交给独立验证器复核。
已在 PyGoat 上做过完整校准（247 条指控 → 质证后维持 204 条），过程与失败都记在仓里。

`Python` `多模型对抗审查` `质证` `证据链`

![AuditX Court 架构图](docs/arch-court.png)

### [AuditX Verifier](https://github.com/Comet815/auditx-verifier) · 独立验证器

[![CI](https://github.com/Comet815/auditx-verifier/actions/workflows/ci.yml/badge.svg)](https://github.com/Comet815/auditx-verifier/actions/workflows/ci.yml)

**别信我，自己算。**

审查账本的独立复核器：哈希链 + 逐条 Ed25519 签名 + 被审文件清单 + 证据原文核对。
客户双击一个 HTML，浏览器本地重算一遍，不联网、不装 Python。

`Python` `JavaScript` `Cryptography` `零依赖`

![AuditX Verifier 架构图](docs/arch-verifier.png)

**[▶ 在线演示](https://comet815.github.io/auditx-verifier/)** —— 点开就能验，绿的是原始账本，红的是被改了一个词的。

**适用场景：**

- 单位软件验收：交付的不是一份 Word，而是一条能自己算的账本
- 代码审查：缺陷、整改条件、结论都留痕，改了能查出来
- 需要对外举证的交付：谁审的、审的哪一版、改没改过，都能复核

![审查庭](docs/auditx.png)

### [AuditX OCR Bridge](https://github.com/Comet815/auditx-ocr-bridge) · 审查接入层

[![CI](https://github.com/Comet815/auditx-ocr-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/Comet815/auditx-ocr-bridge/actions/workflows/ci.yml)

把开源代码审查工具 [open-code-review](https://github.com/alibaba/open-code-review) 的输出，
接进同一条账本。解决三个实际问题——分段后行号错位、跨块引用被当成"未导入"的假报、同一处重复计数。
diff 三种模式（`--commit` / `--from` / `--to`）已拿真模型全矩阵验过，验证报告提在上游
[issue #2556](https://github.com/alibaba/open-code-review/issues/2556)。

`Python` `代码审查` `行号映射`

![AuditX OCR Bridge 架构图](docs/arch-bridge.png)

### [Skills](https://github.com/Comet815/skills) · 工作方法与技能

把日常工作里的做法写成可复用的技能：理清需求、核实实时说法、自检与独立验证分开、台账数字要有人数过。
九个技能 + 一篇双语方法论（中文 / English），MIT。

`Agent Skills` `工作流` `双语`

![Skills 方法图](docs/arch-skills.png)

### [Hummingbird](https://github.com/Comet815/hummingbird) · 蜂鸟

**贵的地方只花在判断上，便宜的地方用来干活。**

一个人用的 AI 生产流水线方法：云上定标准，本地干活，机器门禁，换角色验收。
代码不公开，方法公开。

📄 **[方法全文 → METHOD.md](https://github.com/Comet815/hummingbird/blob/main/METHOD.md)**

![蜂鸟架构](docs/arch-hummingbird.png)

`Method` `LLM Pipeline` `Cost Engineering`

实测：本地写手 26.8 tok/s，门禁测试 11/11 一次跑通，云端成本每次几分钱。

---

## 在做的事

- 本地模型部署（Mac mini、Windows / Linux 迷你主机上，跑得动才算数）
- Windows 工控与嵌入式场景中的本地 AI 部署
- 给单位做软件验收与代码审查，出可复核的报告
- 审查流程数字化：把纸面 / Word 审查变成可独立复算的证据链

## 如何合作

**接这两类活：**

1. **本地模型部署** —— Mac mini、Windows / Linux 迷你主机上，跑得动才算数
2. **软件验收与代码审查** —— 出可复核的报告，不是只给一份 Word

**流程：**

1. 沟通需求和机器环境
2. 先定验收标准，再开工
3. 本地部署 / 审查，过程留痕
4. 交付报告 + 可独立复核的账本，客户自己能重算一遍

周期和费用按项目定，先聊需求再报价。

## 技术栈

Python · JavaScript · Ed25519 · JSONL 哈希链 · llama.cpp / 本地推理 · Windows 工控环境

## 也接开发

JavaScript · PHP · 网页开发

---

## 联系方式

- 邮箱：joe09598375@gmail.com
- 微信：tk1264

---

*青北鹿 · 青海*
