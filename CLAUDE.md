# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个精选的 [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) 服务器列表仓库（awesome list）。由 [glama.ai](https://glama.ai/mcp/servers) 维护，与 Web 在线目录同步。所有服务器列表都存储在单个 `README.md` 文件中（超过 800KB），按类别组织。

## 核心文件结构

- `README.md` — 主列表文件（英文），包含所有 MCP 服务器条目，按分类字母顺序排列
- `README-zh.md` / `README-zh_TW.md` / `README-ja.md` / `README-ko.md` / `README-th.md` / `README-pt_BR.md` / `README-fa-ir.md` — 多语言版本
- `CONTRIBUTING.md` — 贡献指南
- `.github/workflows/check-glama.yml` — PR 自动验证工作流
- `LICENSE` — MIT 许可证

## 如何贡献（添加新服务器）

1. Fork 仓库并创建新分支
2. 编辑 `README.md`，在对应分类下按**字母顺序**添加新条目
3. 条目格式：
   ```
   - [owner/repo](https://github.com/owner/repo) [![Glama badge](https://glama.ai/mcp/servers/owner/repo/badges/score.svg)](https://glama.ai/mcp/servers/owner/repo) <emoji标签> - 简短描述
   ```
4. 提交并创建 PR

## PR 验证规则（由 CI 自动检查）

添加新条目时必须满足以下要求，否则 CI 会自动添加标签和评论提醒：

1. **Glama 徽章** — 每个新条目必须包含 Glama 评分徽章链接。需先在 https://glama.ai/mcp/servers 提交服务器并通过检查
2. **Emoji 标签** — 必须包含至少一个允许的 emoji 标签标识编程语言（🐍 📇 🏎️ 🦀 #️⃣ ☕ 🌊 💎）、范围（☁️ 🏠 📟）和操作系统（🍎 🪟 🐧）
3. **owner/repo 格式** — 链接文本必须使用完整的 `owner/repo` 格式，不能只写 repo 名
4. **GitHub 链接** — 主链接必须是 `https://github.com/` 地址
5. **禁止重复** — 不能添加已存在的服务器
6. **字母顺序** — 同一分类内按字母顺序排列

CI 工作流文件位于 `.github/workflows/check-glama.yml`，在 PR 创建/编辑时触发，自动检查上述规则。

## 机器人 PR 快速通道

如果是自动化 agent 提交的 PR，在 PR 标题末尾添加 `🤖🤖🤖` 即可进入快速合并通道。

## 服务器分类（共 50+ 类别）

主要类别包括：Aggregators、Art & Culture、Browser Automation、Cloud Platforms、Code Execution、Coding Agents、Command Line、Communication、Databases、Developer Tools、File Systems、Finance & Fintech、Knowledge & Memory、Security、Version Control、Workplace & Productivity 等。
