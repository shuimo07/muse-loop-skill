# 参考出处与许可

本仓库的文字全部原创。以下项目提供了结构、分类或机制灵感，按其许可注明出处；未复制其代码与文本。

| 来源 | 许可 | 借鉴了什么 |
|---|---|---|
| [maxmilian/loop-engineering](https://github.com/maxmilian/loop-engineering) | MIT | 七原则框架（杠杆在循环、确定性验证、定义全部出口、上下文预算、文件作记忆、验证/停止/升级最难、半自动优先）；仓库组织方式（SKILL.md + references + evals） |
| [obra/superpowers](https://github.com/obra/superpowers) | MIT | skills/ 目录组织与技能发现的仓库形态 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | MIT | 多 agent 插件清单 + evals 的组织方式 |
| [anthropics/skills](https://github.com/anthropics/skills) | 未标注 | 仅链接引用：Agent Skills 规范（SKILL.md + YAML frontmatter 的 name/description 约定）与官方模板位置；未复制其任何内容 |
| [fabianmagrini/skills](https://github.com/fabianmagrini/skills)（agent-loop-design） | MIT | 循环分类（reactive / proactive / conversational / hierarchical）与阶段划分（trigger / observe / reason / act / verify / report） |
| 贾斯泊 Jasper 的公开文章《让 Muse 每天自己刷 X 进化》 | 公开文章 | 调查水位线、按帖子 ID 去重、候选卡片字段、淘汰理由分类等机制灵感；只吸收机制，文字原创 |

## 本仓库自有机制

以下来自长期运行多循环的实践提炼，为本仓库原创整理：串行链排程与锚点循环、消息时段与静默规则、100 分制评分封顶规则、外部技能供应链审查红线、台账字段与 7/14 天复查、30/60 天止损阶梯、对抗性验收清单、竞标补丁 + 盲测、定时写失败错误分类、内容实验四列日志、WIP 上限、无进展检测。

## 许可说明

本仓库以 MIT 发布（见根目录 LICENSE）。引用上述 MIT 项目的结构与观点时已按要求保留出处说明；如需复用其原文或代码，请遵循各项目自身许可。
