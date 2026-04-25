# AI Factory System

## 项目简介

AI Factory System 是一个面向 agent 协作执行的项目工作区。项目目标是让每轮大任务围绕明确的基准目标收敛执行，并通过模型分工、插件检查、代码验收和视觉验收保证交付质量。

## 技术栈

- 任务编排：GPT-5.5 负责大任务拆分、任务分发与需要视觉能力的 UI 验收。
- 执行与验收：GPT-5.3 负责 sub agent 执行、代码实现辅助与代码验收。
- 插件能力：每轮任务开始前，由 agent 自主判断是否需要使用已启用插件；若需要，优先在当前插件库内查找并读取对应技能说明。
- 版本管理：每轮大任务完成后执行 `git add` 与 `git commit`，提交信息需概括本轮可验收成果。

## 本地运行

当前仓库尚未定义具体运行入口。后续新增应用、服务、脚本或自动化流程时，需要在本节补充启动方式、环境变量和依赖安装步骤。

## 常用命令

```powershell
git status --short
git add README.md ARCHITECTURE.md CONTEXT.md
git commit -m "docs: define project execution rules"
```

## 目录结构

```text
.
├── README.md         # 项目整体说明、运行方式、常用命令
├── ARCHITECTURE.md   # 模块职责、关系、关键设计决策
└── CONTEXT.md        # 当前进度、最近决定、待办
```
