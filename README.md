# developing-guideline-skills

前端开发规范 skills 集合。仓库用于沉淀 Codex/Agent 在前端项目中开发、重构、修复、优化时应遵守的工作流与代码规范。

## 使用方式

本仓库的 skills 存放在 `skills/` 目录下。拉取仓库后，可以将需要使用的 skill 目录复制或软链到本地 Codex skills 目录，例如 `~/.codex/skills/`。

## Skills

### frontend-code-change-guidelines

前端代码改动规范。适用于 Agent 修改前端代码时约束改动前沟通、复杂改动确认、模块目录组织、必要注释、格式化策略、文件体积控制和最终检查。

典型使用场景：

- 新增前端功能、修复 bug、优化已有逻辑。
- 修改 React/Vue/TypeScript/JavaScript/CSS/Less 等前端代码。
- 需要判断是否抽离组件、hooks、utils、constant、type、styles。
- 改动风险较高，需要先向用户说明方案并等待确认。

## 进度记录

开发进度和待完善事项记录在 `memory.md`。开启新对话后，Agent 应先读取 `memory.md`，再继续开发或完善 skills。
