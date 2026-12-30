# 评测方法

[项目简介](README.md) · [评测示例](EXAMPLES.md) · [English](#method)

## 任务与作答条件

SLB 从开源项目、实际开发需求和成熟产品的使用场景中取材。部分任务基于公开代码和已公开的问题记录改编。现役题目的完整题面、隐藏测试和参考答案保密。

每批评测在作答前固定任务版本、验收规则和运行条件。参评配置包括模型及服务渠道、Agent 版本、推理档位和工具权限。单题作答时限为 90 分钟。每套配置每题只计一份有效答卷。答卷按预先确定的有效性规则选取，得分高低不作为选取依据。

v1.0 的 30 道任务共 44 轮作答。10 道项目演进题和 4 道机制设计题分两轮进行。第一轮在只读环境中完成分析，保存回答后再在同一会话中实施。两轮共用单题时限。其余 16 题各一轮。

## 验收依据

程序在隔离环境中重放用户操作，核对返回结果、持久化状态和后续操作。对因果解释等需要语义判断的内容，AI 裁判依据匿名答卷、源码和运行记录进行判定。

判定依据是业务约束和可观察的用户后果。例如，导出功能报告成功，写出的文件却无法打开。即使界面正确显示了进度，这次导出仍然失败。反过来，两种设计只要都满足相同的行为要求，就可以获得相同的分数。

各分项合计后，再根据用户实际遭受的损失调整交付得分。同一后果只计最严重的一次，独立损失分别计入。影响范围、持续时间和恢复成本都会影响扣分幅度。例如，一项操作显示成功却没有产生预期结果，用户可能因此错过补救时机。即使各分项达到满分，这种损失仍会降低交付得分。项目演进题先调整改进效果，再计算整题得分。

## 计分

机制设计、产品实现和项目演进分别计分。同一阶段内，每道题权重相同。

项目演进题将改动前的**项目理解**与改动后的**改进效果**分别评分。每题按下式计算，再对 10 道题取平均。

**单题得分 = 10% × 项目理解 + 60% × 改进效果 + 30% × 两项中的较低分**

例如，项目理解为 80 分、改进效果为 50 分时，单题得分为 8 + 30 + 15 = 53 分。较低分参与计算，使分析和交付之间的差距反映在结果中。

**默认综合分 =（机制设计 + 产品实现 + 项目演进）÷ 3**

例如，三个阶段分别得 81、72、66 分，综合分为 73 分。调整网页权重只改变当前视图。

## 区间与排序

对证据不足的验收项，分别按未通过和通过计算得分下限与上限。区间表示这些判定对分数的影响。

整题未定分时保留该题权重，以 0 分计入阶段均分下限，以 100 分计入上限。排名使用区间中点，单题记录仍标为「未定分」。

同一模型在同卷、可比条件下有多套配置时，主榜按综合分区间中点选择代表配置。阶段榜沿用该配置，按对应阶段的分数中点排序。中点相同则并列。两个区间重叠时，排序不代表已经证实的领先关系。

## 用量与成本

耗时包含分析和实施。生成速度按有计时记录的输出计算，旁边标明覆盖范围。各项均值使用该项记录完整的题目，跨配置效率比较采用双方均有记录的题目。

输入总量包含缓存读取和写入。普通输入量等于输入总量减去单独计价的缓存读取量与写入量。普通输入、缓存读取、缓存写入和输出分别乘以对应的每百万 Token 单价，合计后除以一百万。人民币报价按 2026 年 12 月 8 日的参考汇率折算，每元约合 0.149845954 美元。费用为估算值，实际账单可能不同。

## Method

[Overview](README.en.md) · [Examples](EXAMPLES.md#examples)

### Tasks and conditions

Tasks draw on open-source projects, engineering requests and established products. Some tasks adapt public code and documented issues. Full active prompts, hidden checks and reference answers remain private.

Each batch fixes the tasks, checks and execution conditions in advance. A setup specifies the model, provider, agent version, reasoning setting and tool permissions. The time limit is 90 minutes per task. SLB scores one valid submission per setup per task. Predetermined validity criteria govern selection, regardless of the score.

The 30 tasks in v1.0 span 44 turns. Ten evolution tasks and four design tasks start with read-only analysis. SLB saves the answer before implementation begins in the same session. The two turns share the time limit. The other 16 tasks take one turn each.

### Evidence

Programs replay user actions in isolation and check outputs, saved state and subsequent behavior. For judgments such as causal explanations, AI graders review anonymized submissions alongside source code and execution records.

A successful export must produce a readable file. A progress bar can reach 100% while that requirement still fails. Different implementations that meet the same behavioral requirements can earn the same credit.

The component total is adjusted for harm to users. Only the most severe instance of a given consequence counts. Distinct harms accumulate according to their reach, duration and recovery cost. A false success message, for example, can cost users their chance to intervene. This can reduce a perfect component total. For Project Evolution, the adjustment applies to the improvement score before the task score is calculated.

### Scoring

Tasks carry equal weight within each stage. Project Evolution separates understanding before the edit from the effect of the change. SLB calculates each task score first, then averages the ten scores.

**Task score = 0.10 × understanding + 0.60 × improvement + 0.30 × min(understanding, improvement)**

For example, 80 for understanding and 50 for improvement yield 8 + 30 + 15 = 53.

**Default overall score = (design + implementation + evolution) ÷ 3**

Stage scores of 81, 72 and 66 yield 73 overall. Custom weights apply only to the current view.

### Ranges and ranking

Unresolved checks count as failures at the lower bound and successes at the upper bound. The range reflects the effect of those checks.

An unscored task keeps its full weight. It contributes 0 to the lower bound of the stage average and 100 to the upper bound. Rankings use interval midpoints. The task itself remains marked as unscored.

Among comparable setups on the same task set, the default leaderboard selects the setup with the highest overall midpoint for each model. Each stage ranks the same setups by their stage midpoints. Equal midpoints tie. Where ranges overlap, the displayed order does not establish a lead.

### Usage and cost

Time includes analysis and implementation. Generation speed covers timed output only, with coverage shown alongside the rate. Metric averages use tasks with complete records for that metric. Efficiency comparisons use tasks measured for both setups.

Total input includes cache reads and writes. Subtract separately billed reads and writes to get standard input. Multiply the counts for standard input, cache reads, cache writes and output by their respective rates per million tokens, sum the amounts and divide by one million. CNY estimates use the December 8, 2026 reference rate of approximately USD 0.149845954 per yuan. Estimates may differ from actual charges.
