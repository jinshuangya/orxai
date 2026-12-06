---
title: ORxAI
tags:
  - 首页
date: 2026-12-06
---

# ORxAI

这是一个关于运筹学（Operations Research，OR）与人工智能（Artificial Intelligence，AI）的学习笔记站。没有个人简介、没有简历、没有成果列表——只有笔记。

## 这个站是干什么的

OR 研究「怎么把有限的资源用得最好」：排班、调度、路径、定价、库存、网络流。AI 研究「怎么从数据里学出规律」：预测、分类、生成、决策。两个领域本来就长在一起：很多 AI 问题本质上是优化问题，很多 OR 问题现在也用学习的方法来解。

所以这里的笔记分四块，互相串联：

## 四个栏目

- **[[or/linear-programming-duality|OR 笔记]]**：优化的理论底座。从[[or/linear-programming-duality|线性规划对偶]]、[[or/convex-optimization|凸优化]]出发，写直觉、写证明思路、写容易踩的坑。
- **[[ai/reinforcement-learning|AI 笔记]]**：从[[ai/reinforcement-learning|强化学习]]、[[ai/large-language-models|大语言模型]]出发，写模型是怎么工作的，以及它在什么地方会失灵。
- **[[cross/ai-for-or|交叉笔记]]**：两个方向的交汇处。一边是 [[cross/ai-for-or|AI for OR]]——用学习的方法解优化问题；另一边是 [[cross/or-for-ai|OR for AI]]——用优化的方法让 AI 训得更快、跑得更省。
- **[[papers/reading-template|论文阅读]]**与**[[ideas/open-questions|开放问题]]**：读过的论文用一页纸写清楚，外加一些还没想清楚的问题，留着以后回来填。

## 怎么读这个站

- 每篇笔记右上角有**关系图谱**，能看到它和哪些笔记连在一起；页面底部有**反向链接**，能看到哪些笔记引用了它。
- 按 `Ctrl / Cmd + K` 可以全文搜索。右上角可以切换深色模式。
- 笔记里的公式用 LaTeX 排版，点开任何一篇带公式的笔记就能看到效果，比如 [[or/linear-programming-duality|线性规划对偶]] 里的对偶问题。

> 写作原则：先写直觉，再写形式化；先写一个最小的例子，再写一般结论；不确定的地方就写「还没想清楚」，不装懂。
