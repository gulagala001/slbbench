# 评测方法

[项目简介](README.md) · [验收示例](EXAMPLES.md) · [English](#method)

## 任务与作答条件

StateLogic-Bench 的任务取材于开源项目、公开的问题记录和日常开发需求。当前使用的完整题面、隐藏测试和参考答案保密。

每批评测开始前固定任务版本、验收规则和运行条件。配置包括模型、服务渠道、Agent 版本、推理档位和工具权限。每套配置每题计入一份有效答卷。答卷按预先确定的有效性规则选取，得分高低不影响选取。

v1.0 共 30 题、44 轮作答。每题限时 90 分钟。其中 10 道项目演进题和 4 道机制设计题分两轮，先分析，再在同一会话中完成改动，两轮共用 90 分钟。其余 16 题各一轮。

## 验收与扣分

程序重放用户操作，检查操作结果、保存的数据和后续行为。AI 裁判对照匿名答卷、源码和运行记录，评估对代码的理解和对问题原因的分析。

以文件导出为例，进度条显示完成，文件却打不开，导出仍算失败。不同实现只要满足相同的行为要求，就能获得相同的分数。

分项得分相加后，再根据用户损失扣分。同一后果只计最严重的一次，不同后果分别计入。扣分幅度取决于影响范围、持续时间和恢复成本等因素。即使分项全满，误报成功等问题仍会降低得分。项目演进题先从改进效果中扣分，再计算整题得分。

## 计分

机制设计 11 题、产品实现 9 题、项目演进 10 题。每个阶段取本阶段各题得分的平均值。

项目演进分别评估改动前的**项目理解**和改动后的**改进效果**。

**项目演进单题得分 = 10% × 项目理解 + 60% × 改进效果 + 30% × 两项中的较低分**

例如，项目理解 80 分、改进效果 50 分，单题得分为 8 + 30 + 15 = 53 分。

**默认综合分 =（机制设计 + 产品实现 + 项目演进）÷ 3**

三个阶段分别得 81、72、66 分时，综合分为 73 分。网页上的自定义权重只影响当前视图。

## 区间与排序

未确定的验收项按未通过计算下限，按通过计算上限。整题未定分时保留原权重，计算阶段平均分时下限按 0 分计，上限按 100 分计。

榜单按得分区间中点排序，中点相同则并列。± 后的数字表示中点到区间两端的距离。例如，80 ± 2 表示得分范围为 78–82。区间重叠时，无法确定谁一定领先。

同一模型有多套可比配置时，主榜选取综合分中点最高的一套。各阶段沿用这套配置，按相应阶段的得分中点排序。

## 用量与费用

耗时包含分析和实施。生成速度按有完整计时的输出计算，包含推理，不含首字等待和工具执行时间。各项均值只计入该项有完整记录的题目。效率图中的用量均值只比较各配置都有记录的题目。

输入总量包含缓存读取和写入。扣除单独计价的缓存读写后，余下的是普通输入。每类 Token 的费用等于数量乘以对应的每百万 Token 单价，再除以一百万。各类费用相加得到单题估算费用。

人民币报价按 2026 年 12 月 8 日的参考汇率折算，1 元约合 0.149845954 美元。实际费用可能随计费方式而变化。

## Method

[Overview](README.en.md) · [Examples](EXAMPLES.md#examples)

### Tasks and conditions

Tasks draw on open-source projects, public issue reports and everyday development work. Full prompts, hidden checks and reference answers for active tasks remain private.

Each batch uses a fixed set of tasks, evaluation criteria and operating conditions. A configuration includes the model, provider, agent version, reasoning setting and tool permissions. One valid submission counts per configuration and task. Selection follows predetermined validity rules and is independent of the score.

Version 1.0 covers 30 tasks in 44 turns. Each task has a 90-minute limit. The ten Project Evolution tasks and four Mechanism Design tasks split this time between analysis and implementation in the same session. The remaining 16 tasks take one turn each.

### Evaluation and deductions

Automated checks replay user actions and verify outcomes, saved data and subsequent behavior. AI graders assess code comprehension and causal explanations against anonymized answers, source code and execution records.

An export fails if the file cannot be opened, even when the progress bar shows completion. Different implementations can earn the same score when they meet the same behavioral requirements.

Deductions for user harm apply to the component total. Only the most severe instance of each consequence counts. Distinct consequences count separately. The size of a deduction depends on the reach, duration and cost of recovery. A false success message can reduce a perfect component total. For Project Evolution, deductions apply to the improvement score before the task score is calculated.

### Scoring

Each stage score is the mean of its task scores. Mechanism Design has 11 tasks, Product Implementation has 9 and Project Evolution has 10.

Project Evolution scores **understanding** before the change and **improvement** after it.

**Evolution task score = 0.10 × understanding + 0.60 × improvement + 0.30 × min(understanding, improvement)**

For example, 80 for understanding and 50 for improvement yield 8 + 30 + 15 = 53.

**Default overall score = (design + implementation + evolution) ÷ 3**

Stage scores of 81, 72 and 66 yield 73 overall. Custom weights apply only to the current view.

### Ranges and ranking

Unresolved checks count as failures at the lower bound and passes at the upper bound. An unscored task keeps its weight and contributes 0 to the lower bound of its stage average and 100 to the upper bound.

The leaderboard ranks entries by score midpoint. Equal midpoints tie. The number after ± is the distance from the midpoint to either bound. For example, 80 ± 2 represents a range of 78–82. Overlapping ranges leave the order uncertain.

For each model, the main leaderboard selects the comparable configuration with the highest overall midpoint. Each stage ranks those same configurations by their stage midpoints.

### Usage and cost

Time includes analysis and implementation. Generation speed covers timed output, including reasoning. It excludes the wait for the first token and time spent running tools. Each metric uses tasks with complete records for that metric. The efficiency chart averages usage over tasks measured for all configurations in the comparison.

Total input includes cache reads and writes. Standard input is the remainder after subtracting separately billed reads and writes. The cost of each token category equals its count times the rate per million tokens, divided by one million. The sum gives the estimated cost per task.

CNY prices use the December 8, 2026 reference rate of approximately USD 0.149845954 per yuan. Actual charges depend on the billing plan.
