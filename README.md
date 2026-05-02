# PR-Mate: AI-Powered Code Reviewer

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**PR-Mate** 是一个基于 Xiaomi MiMo 大模型的智能代码审查工具。它能自动分析 GitHub Pull Request 的变更，从架构一致性、业务逻辑隐患、可维护性等角度生成人类可读的 Review 意见。


## 解决的问题
传统代码审查面临三个痛点：
- **人力覆盖有限**：评审者难免忽略跨文件的架构问题。
- **知识盲区**：新人或不熟悉项目的评审者难以快速理解上下文。
- **反馈速度**：小型团队无法做到 7x24 即时审查。

PR-Mate 将 MiMo 作为项目“虚拟架构师”，提供 7x24 的架构级审查，让人类专注于创造性讨论。

## 工作原理
1. **获取上下文** - 读取 PR 的 diff，并自动抓取仓库的 README、设计文档作为补充上下文。
2. **智能分析** - 将变更和上下文送入定制 Prompt，调用 MiMo API 进行分析。
3. **生成报告** - 输出带严重级别、代码位置、修改建议的结构化 Review，并自动发布到 PR 评论区。

## 当前状态
- [x] 完成 MiMo API 基础调用测试
- [x] 确定技术栈：TypeScript + GitHub Action
- [x] 选定了 3 个试点开源项目
- [ ] CLI 核心功能开发中
- [ ] GitHub Action 封装中

## 路线图（30天冲刺计划）
| 时间段 | 目标 |
|--------|------|
| 第1周 | 完成 diff 解析与 Prompt 模板，跑通基础审查回路 |
| 第2周 | 接入 GitHub API，实现自动评论功能 |
| 第3周 | 加入项目上下文感知模块，丰富审查维度 |
| 第4周 | 封装为 GitHub Action，撰写使用文档，录制对比视频 |

## 技术栈
- **Runtime**: Node.js / TypeScript
- **AI Model**: Xiaomi MiMo-V2.5 (API)
- **Target**: CLI tool + GitHub Action

## 联系与反馈
如果您对本项目感兴趣，或希望进行真实的 PR 测试，欢迎提 Issue！  
