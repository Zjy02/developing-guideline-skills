---
name: frontend-code-change-guidelines
description: Frontend code-change discipline for Codex agents. Use when modifying frontend project code, especially React/Vue/TypeScript/JavaScript/CSS/Less modules, to plan risky changes with the user, keep files organized, add concise rationale comments where useful, use local lint/format tools carefully, and avoid oversized or tangled implementations.
---

# Frontend Code Change Guidelines

## Core Workflow

在前端项目中改动代码时，先读现有实现、依赖和局部约定，再决定改动范围。优先沿用当前模块已有的组件、hooks、utils、常量、类型、样式组织方式。

大规模或复杂改动前，先向用户说明分析结果和计划改动点，等待用户确认后再改。需要确认的情况包括：

- 涉及多个模块、路由、公共组件、全局状态、接口封装或构建配置。
- 需要重构现有结构、抽离大量代码、调整公共 API 或影响复用组件行为。
- 当前文件明显臃肿、耦合高、上下文不清晰，直接改需求可能带来较高回归风险。
- 格式化、lint 自动修复或迁移脚本可能触碰大量文件。

小范围、低风险、局部明确的改动可以直接执行，但仍要在最终回复里说明改动内容和验证结果。

## Before Editing

检查目标文件是否已经存在臃肿、职责混杂或高风险逻辑。如果当前结构会明显影响需求实现，先告知用户是否建议做局部优化，再进行需求改动。不要为了追求形式重构无关代码。

评估新增代码是否需要抽离。需要封装组件、hooks、工具函数、常量、类型或样式时，优先放到当前模块指定位置，而不是堆在入口文件里。

## Code Organization

模块内资源按类型放置：

- `components/*`：模块私有组件。
- `hooks/*`：模块私有 hooks。
- `utils/*`：模块私有工具函数。
- `constant/*`：模块私有常量、枚举、配置。
- `type/*`：模块私有类型声明。
- `styles/*`：模块私有样式资源。

每类目录按文件分类组织，并通过该目录的 `index` 文件导出。组件使用大驼峰并首字母大写，例如 `UserSelect`。非组件文件使用小驼峰并首字母小写，例如 `formatDate`、`useUserList`、`queryConfig`。

组件过大时，使用组件目录承载内部结构：

```text
MyComponent/
├── index.tsx
├── components/
├── hooks/
├── utils/
├── constant/
├── type/
└── styles/
```

新增或修改后，如果单个文件超过约 500 行，检查是否值得抽离为 hooks、utils、组件、常量或类型。500 行只是风险信号，不是硬性规则；只有在抽离能降低复杂度、提升复用或隔离职责时才抽离。

## Import Style

当一个模块导入项过多时，不要用大量解构导入堆满 import 区。优先使用命名空间或默认聚合对象，让调用点体现来源。

```ts
import * as Api from './api';
import Utils from './utils';

Api.createUser(params);
Utils.formatDate(value);
```

仅在导入项较少、来源清晰、符合项目既有风格时使用解构导入。

## Comments

对每个有必要解释的改动点添加简洁注释，说明改动原因、解决的问题或风险边界。注释服务于未来维护者，不要重复代码表面含义。

适合加注释的情况：

- 兼容历史数据、后端异常返回或旧业务流程。
- 使用非直观条件、特殊边界判断或临时规避方案。
- 抽离逻辑的原因不容易从代码结构直接看出。
- 修复问题时需要说明 bug 根因或防止回归的关键判断。

不需要给简单赋值、常规 JSX、显而易见的函数调用添加注释。

## Formatting

改动完成后，优先使用当前项目本地配置的 ESLint、Prettier 或已有格式化命令。只能在项目中能发现相关依赖、配置或脚本时执行格式化；没有本地工具或配置时不要引入新的格式化方式。

格式化后检查 git diff。如果格式化导致大量无关文件或大面积无关行变化，回退本次格式化造成的无关改动，只保留需求相关修改。回退时要保护用户已有改动，不要使用会丢弃他人工作的破坏性命令。

## Final Check

完成后检查：

- 改动范围是否符合用户需求。
- 是否误改无关文件或引入大面积格式化噪音。
- 新增代码是否已经按模块目录抽离到合适位置。
- 超过约 500 行的文件是否已评估抽离必要性。
- 必要注释是否覆盖关键原因和问题背景。
- 能运行的 lint、typecheck、test 或构建命令是否已经运行；不能运行时说明原因。
