---
name: creativegame-framework
description: "CreativeGame: AI游戏生成框架 — 机制优先迭代、创意评分代理、谱系记忆系统。解决AI游戏迭代遗忘和评分通胀问题。"
version: 1.0.0
tags: [ai-game-generation, game-design, framework, mechanics, creativity]
related_skills: [game-design-kb]
---

# CreativeGame: AI 游戏机制化迭代框架

来源：机器之心 2026-05-10 | 论文：[arxiv.org/pdf/2604.19926](https://arxiv.org/pdf/2604.19926) | 项目：[CreativeEvolutionGame](https://yiweishi-cn.github.io/CreativeEvolutionGame/index.html)
研究团队：布里斯托大学 + 上海交通大学 + Sreal AI

## 核心问题

AI 生成游戏存在两个根本缺陷：

1. **迭代遗忘** — GPT 写到第 4 代就可能丢失核心玩法、搞崩物理引擎，只在视觉上换皮
2. **评分通胀** — AI 给自己打分总给 7-8 分，优化失去方向

## 三大机制

### 1. 机制优先（Mechanism-First Planning）

强制 AI 在写代码前先输出**结构化设计文档**，明确：
- **保留**什么核心机制
- **新增**什么规则
- **移除**什么旧设计
- **如何重组**已有元素

设计文档作为「机制合约」贯穿四个代码生成阶段：
1. **Skeleton** — 骨架/核心循环
2. **Feature** — 功能特性
3. **Visual** — 视觉呈现
4. **Refinement** — 细化打磨

> 传统流程中机制是事后标签，CreativeGame 把机制提到规划最前端。

### 2. CreativeProxyReward（创意代理奖励）

用**确定性代码编译**替代 LLM 主观打分，评估维度：
- 结构机制变化
- 计划机制的实现程度
- 相对全局专家机制库的新颖性
- 运行时鲁棒性

**两道硬门槛：**
- 游戏跑不起来 → 奖励直接腰斩
- 静态分析发现基础错误（游戏循环未调用、Canvas 上下文未获取、括号不匹配等）→ 分数打折

> LLM 主观创造力评价仅作辅助，不主导。

### 3. Lineage-Aware Memory（谱系记忆系统）

将游戏版本组织成**谱系树**，同一条进化线共享记忆池：
- 记忆在谱系内共享，谱系间隔离
- 每轮结束后**反思 Agent** 将**机制级差异**写入记忆（非版本摘要）
- 新版本生成时查询全局机制库 + 谱系积累的成功经验与失败教训

> 解决「单点生成遗忘」问题：确保进化不丢失核心玩法。

## 创意激发案例

### Game 1: Fireboy & Watergirl → Memory Relay
- 原版：双角色合作、元素限制、机关触发
- 创新：**「自己和自己的过去合作」** — 角色停放供能 + replay ghost 触发机关

### Game 2: Flappy Bird → 节拍记忆鸟
- 原版：单按钮控制、点击时机
- 创新：**节奏 → 能力解锁** + Perfect Pass 改写后续关卡 + 死亡回声帮助下一局

### Game 3: Happy Glass → Ritual Ink Cup
- 原版：画线引导水流
- 创新：线条变成 **programmable ink**（Solid/Absorb 两种模式）+ ritual charge 水流增值

### Game 4: Plants vs Zombies → Resonance Garden
- 原版：资源管理、单位放置、车道防守
- 创新：友方子弹被挡住 → 储能 → 释放爆发 + lane bend 折射攻击

## 范式转向

> 从追求单次输出的「惊艳感」，转向追求不断自我进化的「结构深度」与「一致性」。

## 应用指导

当用 AI 辅助游戏设计迭代时：
1. **先定机制合约**，再让 AI 写代码（参考 4 阶段流程）
2. **用确定性指标评分**，不要纯靠 LLM 自评
3. **维护版本谱系**，记录每轮机制级变更
4. **创意 ≠ 换皮**，真正的创新在于改变玩家的行为意义和决策空间

## 参考文件

- `references/mechanism-contract-example.md` — 机制合约模板 + 实际应用案例。展示如何扫描现有代码库、输出结构化合约、用确定性评分替代主观打分。
