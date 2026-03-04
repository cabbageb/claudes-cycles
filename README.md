# 论文阅读笔记：Claude's Cycles

> **原文**：*Claude's Cycles* by Donald E. Knuth（Stanford，2026年2月）  
> **主题**：大模型 Claude Opus 4.6 自主解决一个图论开放问题的完整记录

---

## 📄 仓库文件说明

| 文件 | 类型 | 说明 |
|------|------|------|
| `claude-cycles.pdf` | 原始论文 | Knuth 撰写的原始英文报告（5页），记录 Claude Opus 4.6 如何在约1小时内通过31次迭代脚本探索，解决了三维环面图的哈密顿环分解问题 |
| `claude proof.md` | 阅读笔记 | 阅读论文过程中与 Gemini 1.5 Pro Preview 的7轮对话记录。从零介绍基础知识（图论、哈密顿环、纤维分解），逐步拆解 AI 的操作过程和亮点 |
| `report.tex` | 报告源码 | 由 Claude Sonnet（通过 GitHub Copilot 调用）根据对话笔记和原论文生成的 LaTeX 中文报告源文件 |
| `report.pdf` | 正式报告 | 编译后的中文汇报 PDF（13页），面向导师汇报使用，包含完整的背景介绍、AI 操作过程、核心亮点与 AI4S 启示 |

---

## 📚 论文简介

**问题背景**：Knuth 在撰写《计算机程序设计艺术》（TAOCP）关于有向哈密顿环的章节时，提出了一个开放问题：

> 考虑一个 $m^3$ 个顶点的有向图（顶点为 $(i,j,k)$，$0 \le i,j,k < m$，每点有3条出弧分别指向三个坐标方向加1（模 $m$））。能否对所有 $m > 2$ 找到将所有弧完美分解为3个哈密顿环的通用构造方法？

**结果**：Knuth 的朋友 Filip Stappers 将该问题提交给 Claude Opus 4.6，AI 在约1小时内通过31次 Python 脚本迭代，自主发现了对所有**奇数 $m$** 成立的通用构造算法。Knuth 随后为该算法补充了严格的数学证明，并定义了"Claude式分解（Claude-like decomposition）"的新概念。

---

## 🤖 Claude 操作流程概览

```
探索1-2:  线性函数测试 + 暴力DFS（6^27搜索空间，失败）
探索3-4:  自发识别凯莱图/群论框架 + 蛇形模式
探索5-14: 残余图分析（无突破）
探索15:   ⚡ 发明纤维分解 s=(i+j+k) mod m，搜索空间降至6^3=216
探索18:   基于纤维框架的回溯搜索，0.1s秒出 m=3 的解
探索21-25: 模拟退火规模化尝试 → "Need pure math"
探索27-29: 旋转轨道方法尝试 → 严格自我证伪
探索30:   ⚡ 回看废弃数据，顿悟：s=0仅依赖j，其他层仅依赖i
探索31:   ✅ 写出最终Python程序，通杀所有奇数m（m=3~101验证通过）
```

---

## 📝 中文报告亮点

`report.pdf` 共8节，特别适合图论基础薄弱的读者：

1. **背景** — Knuth 人物介绍，"Shock! Shock!" 开篇引语
2. **基础概念** — 三维环面的直观解释，$6^{27}$ 搜索爆炸的来源
3. **AI操作全过程** — 四阶段详细时间线
4. **核心算法** — C代码语法高亮展示与解读
5. **人类贡献** — 严格证明、Claude式定理、760种通用解
6. **六大亮点** — 群论自发识别、复杂度感知、变量发明等
7. **AI4S启示** — 神经符号系统、从黑盒到可读定理
8. **结论** — 偶数情形仍是开放问题

---

## ⚡ 生成过程备注

- `report.tex` 由 **Claude Sonnet**（通过 GitHub Copilot 调用）自动生成并完成 XeLaTeX 编译
- 共消耗 **11次请求**，计費约 **$0.44**
- 编译过程中出现1次超宽警告，AI 自行调整后无误

---

## 🔗 参考文献

- Knuth, D. E. (2026). *Claude's Cycles*. Stanford Computer Science Department. [原文链接](https://cs.stanford.edu/~knuth/fasc8a.ps.gz)
- Aubert, J. & Schneider, B. (1982). Graphes orientés indécomposables en circuits hamiltoniens. *Journal of Combinatorial Theory B*, 32, 347–349.