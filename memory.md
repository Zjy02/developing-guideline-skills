<!--
 * @Author: zhoujinyu@xhqb.com zhoujinyu@xhqb.com
 * @Date: 2026-07-03 16:41:38
 * @LastEditors: zhoujinyu@xhqb.com zhoujinyu@xhqb.com
 * @LastEditTime: 2026-07-03 16:42:29
 * @FilePath: /undefined/Users/zhoujinyu/Documents/project/developing-guideline-skills/memory.md
 * @Description: 这是默认设置,请设置`customMade`, 打开koroFileHeader查看配置 进行设置: https://github.com/OBKoro1/koro1FileHeader/wiki/%E9%85%8D%E7%BD%AE
-->
# Memory

本文件用于记录 developing-guideline-skills 仓库中各 skills 的开发进度、待完善事项和下一步。开启新对话后，Agent 应先读取本文件，再继续开发。

## Repository

- GitHub: `https://github.com/Zjy02/developing-guideline-skills.git`
- 目标：存放多个关于前端开发规范的 Codex skills。
- 使用方式：本地拉取仓库后，将 `skills/*` 中需要使用的 skill 复制或软链到 Codex skills 目录。

## Skills Progress

### frontend-code-change-guidelines

- 状态：初版完成，待用户确认和实际使用反馈。
- 目标：约束 Agent 在前端项目中进行代码改动时的沟通、组织、注释、格式化和验证流程。
- 已包含：
  - 大规模复杂改动前先说明分析结果和改动点，等待用户确认。
  - 改动后优先使用项目本地 ESLint/Prettier/已有脚本，缺失时不强行格式化。
  - 格式化导致大量无关变更时，回退格式化造成的无关改动。
  - 对必要改动点添加简洁注释，说明原因、解决问题或风险边界。
  - 文件超过约 500 行时评估是否抽离 hooks、utils、组件、常量、类型等。
  - 当前文件臃肿或风险高时，先告知是否建议优化，再进行需求改动。
  - 模块内按 `components/`、`type/`、`utils/`、`constant/`、`hooks/`、`styles/` 分类。
  - 大组件使用组件目录继续拆分内部 `components/`、`utils/`、`constant/` 等。
  - 导入项过多时优先使用命名空间或默认聚合对象，例如 `Api.create()`、`Utils.date()`。
- 待完善：
  - 根据真实项目实践补充更具体的目录示例。
  - 确认是否需要加入前端测试、截图验证、浏览器验证规范。
  - 确认是否需要拆分出独立的 review skill、组件封装 skill、样式规范 skill。

## Next Steps

- 等待用户确认 `frontend-code-change-guidelines` 初版内容。
- 继续收集第二个前端开发规范 skill 的主题和具体规则。
