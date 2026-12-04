---
layout: home
hero:
  name: 学习笔记
  text: 多主题学习笔记站
  tagline: 用 VitePress 组织的结构化学习笔记 —— RAG、LLM、前端、更多专题持续更新中
  actions:
    - theme: brand
      text: 开始学习 RAG
      link: /rag/
    - theme: alt
      text: 关于本站
      link: /about
features:
  - icon: 🔍
    title: RAG 专题
    details: 以 rag-chatbot-fork 为案例，从全流程概览到摄入/查询两条流水线，配交互测验和速查表。
    link: /rag/
  - icon: 🤖
    title: Pi Agent 专题
    details: 拆解 10 万星开源 AI 智能体工具包：统一 LLM API、agent 循环、会话管理、编程 CLI。
    link: /pi/
  - icon: 🎓
    title: AI 基础专题
    details: 基于微软官方课程精选：神经网络、Embedding、Transformer，打通原理到应用的链路。
    link: /ai/
  - icon: 🧠
    title: Agent 产品认知
    details: 产品二姐的 Agent 产品经理知识框架：生态分层、模型选型、Re-Act 与四大件、评测。
    link: /agent/
  - icon: 📘
    title: Agent 工程白皮书
    details: 阿里云开源《AI Agent Handbook》精读笔记：架构、构建、运行、治理、调优的完整生命周期。
    link: /agent-handbook/
  - icon: 🤖
    title: 孙宇晨机器人观点
    details: 把散落在社交平台、演讲、投资动作里的机器人判断拼成逻辑链，逐条标注证据强度。
    link: /sun/
  - icon: 📚
    title: 结构化组织
    details: 每个主题一个目录，侧边栏自动导航，内置全文搜索，内容用 Markdown 维护，加一篇即上线。
  - icon: 🚀
    title: 持续更新
    details: 后续新主题（LLM 应用、前端、算法等）直接在 docs/ 下新增目录，站点自动扩展。
---

## 专题列表

新增：[每天十分钟 · 认知与表达](/growth/) —— 工作日早晨的五日学习、复述和打卡。

新增：[Agent 面经与解析 · 16 题](/agent/interview-notes) —— 从字节、美团、蚂蚁的四篇公开面经整理，保留出处，附学习版参考答案与练习。

| 专题 | 说明 | 进度 |
| ---- | ---- | ---- |
| [RAG 原理课程](/rag/) | 检索增强生成原理：基础三课（A 系列）+ 进阶六篇（B 系列） | 🟢 9 篇已完成 |
| [Pi Agent Harness](/pi/) | AI 智能体工具包：统一 LLM API、agent 循环、编程 CLI（10 万星项目） | 🟢 8 篇已完成 |
| [AI 基础](/ai/) | 基于微软 AI-For-Beginners：神经网络、Embedding、Transformer | 🟢 5 篇已完成 |
| [Agent 产品认知](/agent/) | 产品二姐的 Agent 产品经理框架：生态分层、选型、Re-Act、评测 | 🟢 7 篇已完成 |
| [Agent 工程白皮书](/agent-handbook/) | 阿里云《AI Agent Handbook》精读：架构、构建、运行、治理、调优、实践 | 🟢 7 篇已完成 |
| [孙宇晨机器人观点](/sun/) | 深度解读 + 联网调研汇总：五层逻辑链、四大赛道、证据强度分级 | 🟢 12 章已完成 |
| ~~更多专题~~ | 待你后续添加 | ⬜ 敬请期待 |

> 💡 想加新专题？把资料写成 Markdown 放到 `docs/<专题名>/` 下，在 `docs/.vitepress/config.mts` 里加一个侧边栏条目即可。

## 推荐资源

| 站点 | 内容 |
| ---- | ---- |
| [⭐ 秀才的进阶之路（golangstar.cn）](https://golangstar.cn/) | Go 语言系统学习 + 后端进阶面试（缓存/数据库/消息队列/分布式）+ AI 应用开发 + Vibe Coding 实战，251 篇文章 |
