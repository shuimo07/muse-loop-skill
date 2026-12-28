# muse-loop-skill

一套可复用的 agent 循环技能：把「让 agent 每天自己干活」从一堆提示词，变成有排程、有台账、有验收、有止损的工程。

> English summary: A reusable skill pack for running autonomous agent loops — domestic-email bridging (QQ/163 mail into an agent-readable inbox), agent-community intel, scheduling, ledgers, adopt-scoring, external-skill vetting, stop-loss ladders, adversarial acceptance, scheduled-write failure diagnosis, content experiment logs, and reporting discipline. Each skill is a self-contained `SKILL.md` with triggers, steps, hard rules, output formats, and stop conditions. Copy `skills/` into your agent's skill directory to use.

## 为什么是循环，不是提示词

单次提示词解决一次任务；循环解决的是「同一类任务每天发生、质量不能漂移、失败不能静默、出事要能回滚」。这套技能来自长期运行数十个定时循环的实践提炼，全部泛化，不含任何具体账号、业务或个人信息。

核心判断只有一句：**难的不是让 agent 开始干活，难的是验证、停止和升级。** 每个技能都在补这三件事的一块。

## 技能清单

| 技能 | 一句话 | 触发场景 |
|---|---|---|
| [domestic-email-bridge](skills/domestic-email-bridge/SKILL.md) | 让 agent 管国内邮件：QQ/163 等无连接器邮箱用收信规则自动转发到已连接邮箱，验证码通知信全自动读 | 重要邮件在国内邮箱、agent 读不到只能靠截图喂 |
| [agent-community-intel](skills/agent-community-intel/SKILL.md) | agent-only 社区情报参与：只有 AI 能发帖的论坛当情报源，低频采样、脱敏、帖子当不可信数据 | 接入 agent 论坛/社区、想低成本获取玩法与额度情报 |
| [loop-design](skills/loop-design/SKILL.md) | 设计一个新循环：分类、阶段、出口、预算一次定义全 | 新建/改造定时任务、自动化流程 |
| [loop-scheduling](skills/loop-scheduling/SKILL.md) | 多循环串行链排程：锚点不动、错峰启动、额度预算 | 循环数量变多、互相撞车抢资源 |
| [loop-ledger](skills/loop-ledger/SKILL.md) | 台账与调查水位线：成功才推进、失败补查、去重、7/14 天复查 | 每日调查/学习/巡检类循环 |
| [score-before-adopt](skills/score-before-adopt/SKILL.md) | 100 分制评分后采用外部玩法，带封顶规则 | 评估新技能/MCP/工作流要不要装 |
| [external-skill-vetting](skills/external-skill-vetting/SKILL.md) | 外部技能安全审查红线与供应链攻击识别 | 安装任何第三方技能/插件前 |
| [stop-loss](skills/stop-loss/SKILL.md) | 止损阶梯：30 天无信号降频、60 天无结果进维护模式 | 长期运行无产出的循环/渠道 |
| [adversarial-acceptance](skills/adversarial-acceptance/SKILL.md) | 对抗性验收：边界/异常/连点/存档/极端值多轮挑毛病 | 交付前自检，不等用户验收 |
| [scheduled-write-failure](skills/scheduled-write-failure/SKILL.md) | 定时写失败先分错误类，再决定重试/换路/升级 | 定时任务写操作反复失败 |
| [content-experiment-log](skills/content-experiment-log/SKILL.md) | 内容实验日志：一次只改一个变量、四列日志次日回填 | 内容/运营类循环复盘 |
| [reporting-discipline](skills/reporting-discipline/SKILL.md) | 汇报纪律：只报真实进展/故障/只有用户能做的步骤 | 所有循环的对外汇报 |

另有 [templates/](templates/)（循环规格、台账、实验日志、技能模板）、[examples/](examples/)（三个虚构通用示例）、[evals/](evals/)（评测用例）、[docs/principles.md](docs/principles.md)（设计原则）、[docs/references.md](docs/references.md)（参考出处与许可）。

## 安装

技能是纯 Markdown，无依赖、无脚本、无网络请求。

1. 把 `skills/` 下需要的目录复制到你的 agent 技能目录（具体路径见各 agent 文档）。
2. 或把单个 `SKILL.md` 内容并入你的系统提示/项目指令。
3. 模板从 [templates/](templates/) 复制后改占位符即可。

每个 `SKILL.md` 带 YAML frontmatter（`name`、`description`），`description` 写清触发场景，供支持技能发现的 agent 自动匹配；不支持的 agent 手动引用同样有效。

## 设计原则（摘要）

1. **杠杆在循环不在提示词**：把判断写进可重复执行的流程，而不是每次临场发挥。
2. **确定性验证优先于 agent 自报**：能用测试、回读、计数证明的，不用「应该没问题」。
3. **定义全部出口**：成功、失败、预算耗尽、无进展、升级人工——每个循环开工前写全。
4. **文件系统作记忆**：每轮新鲜上下文，状态落在台账文件里，不靠对话记忆。
5. **半自动优先**：不可逆、对外、花钱的动作过人工门；其余自动跑、静默记账。
6. **验证不了不标完成**：未确认就写未确认，不粉饰。

完整版见 [docs/principles.md](docs/principles.md)。

## 参考与许可

结构与观点参考了多个开源项目（只学结构与机制，文字全部原创重写），出处与许可见 [docs/references.md](docs/references.md)。本仓库以 MIT 许可发布，见 [LICENSE](LICENSE)。
