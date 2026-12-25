# Plain SCI Writing

[简体中文](#简体中文) · [English](#english) · [GitHub][repo]

中英文科研写作助手，先理清论点与证据，再润色语言。

An editing skill for research papers in Chinese and English. It checks the logic of a claim before revising the prose.

## 简体中文

[功能](#功能) · [安装与兼容性](#安装与兼容性) · [使用示例](#使用示例) · [润色前后对比](#润色前后对比) · [学术准确性边界](#学术准确性边界)

**Plain SCI Writing** 适合在论文结构基本确定后，逐段检查读者能否看清研究发现、证据和适用范围。它保留必要的专业术语和限定语，删去空泛的评价和重复铺垫。

### 功能

| 写作任务 | 具体处理 |
| --- | --- |
| 中文逻辑梳理 | 明确谁做了什么、比较了什么、发现了什么。需要英译时，先理顺中文，再按英文表达习惯改写。 |
| 英文学术润色 | 拆解冗长的名词短语，选用准确的动词，保留变量名称、单位和统计符号。 |
| 章节修订 | 按摘要、引言、方法、结果、讨论、结论或审稿回复的用途组织信息。结果写观察，讨论写解释与局限。 |
| 减少模板化表达 | 找出重复句式、空泛的贡献声明和缺乏逻辑联系的过渡词，用具体内容替代。 |
| 过度推断检查 | 检查因果措辞、统计显著性和结论的适用范围是否超出原文证据。 |

遇到长文、套话密集的段落、结果与讨论混写，或需要逐项诊断时，Skill 会参考[写作检查清单][checklist]。简短改写通常只返回可替换的正文。若原文有明显的逻辑问题，会先简要指出。

### 安装与兼容性

仓库根目录就是一个完整的 [Agent Skill][spec]，包含写作指令、界面配置和检查清单。使用支持 Skills 的客户端即可，无需额外安装 Python 或 Node.js 包。可用 Git 安装，也可手动下载 ZIP。

#### 在 Codex CLI 中安装

在 macOS 或 Linux 终端中执行以下命令，当前用户即可跨项目使用。

```sh
git clone https://github.com/Duke-Lau/plain-sci-writing.git "$HOME/.agents/skills/plain-sci-writing"
```

打开 Codex CLI，输入 `/skills` 查找 `plain-sci-writing`。如果没有显示，检查 `$HOME/.agents/skills/plain-sci-writing/SKILL.md` 是否存在，然后重启客户端。

#### 手动安装与其他客户端

1. 在[仓库][repo]选择 **Code → Download ZIP**，解压后将包含 `SKILL.md` 的文件夹改名为 `plain-sci-writing`。
2. 从下表选择一个父目录。如果目录不存在，先创建它。项目目录以项目根目录为起点。
3. 将整个文件夹放入所选目录，确保 `SKILL.md` 直接位于 `plain-sci-writing/` 下，并保留同级的 `agents/` 和 `references/`。已用 Git 安装的用户无需重复安装。

| 本地客户端 | 个人目录 | 项目目录 | 在对话中调用 | 核验范围 |
| --- | --- | --- | --- | --- |
| [Codex CLI][codex] | `~/.agents/skills/` | `.agents/skills/` | `$plain-sci-writing` | 个人与项目目录均已实测 |
| [Claude Code][claude] | `~/.claude/skills/` | `.claude/skills/` | `/plain-sci-writing` | 已核对官方文档和文件结构 |
| [GitHub Copilot CLI][copilot] | `~/.copilot/skills/` | `.github/skills/` | `/plain-sci-writing` | 已核对官方文档和文件结构 |

> 核验基于[提交 `565bd4d`][revision]。在 Linux 上，Codex CLI `0.172.0-alpha.2` 能在两种目录中识别该 Skill，显示其已启用，并读取显示名称、简介和默认提示词。测试只覆盖本地加载与配置读取。Claude Code 和 Copilot CLI 仅核对了文档，未做实机测试。两者未必读取 OpenAI 的界面设置。

### 使用示例

在 **Codex CLI 的对话框**中输入以下提示。使用上表另外两个客户端时，将开头的 `$plain-sci-writing` 换成 `/plain-sci-writing`。例文和数据均为虚构。

**快速润色**

```text
$plain-sci-writing 润色下面这句方法描述，只返回英文修订稿，保留样本量和任务名称。

A total of 24 participants were recruited for the purpose of completing a visual search task.
```

> **修订示例**　We recruited 24 participants to complete a visual search task.

**先理顺中文，再译成英文**

```text
$plain-sci-writing 先给出中文逻辑版，再给出英文版。保留“主观工作负荷”这一术语。

对于主观工作负荷的测量，本研究采用的是 NASA-TLX 量表，
填写该量表的时间是在参与者完成每项任务之后。
```

> **中文逻辑版**　参与者在每项任务结束后填写 NASA-TLX 量表，报告主观工作负荷。
>
> **英文版**　After each task, participants completed the NASA-TLX to report their subjective workload.

**诊断段落**

```text
$plain-sci-writing 请用检查清单审阅下一段。先指出最关键的两处问题，
再分别给出适合结果和讨论的句子。缺少检验结果时，不要推断统计显著性。

在模拟驾驶任务中，24 名驾驶员使用新版和旧版界面时，单次视线离开道路的平均时长分别为 1.2 秒和 1.5 秒。
这一重要发现充分证明，新版界面能够显著降低真实道路上的事故风险。
```

**回复审稿人**

```text
$plain-sci-writing 把下面的回复改成简洁、礼貌的英文。页码和行号留作占位符。

感谢审稿人的提醒。我们已在方法部分补充说明，所有参与者在正式任务前均完成了两次练习。
```

### 润色前后对比

以下数值仅用于演示编辑判断。实际输出会随上下文和模型而变化。

#### 示例一 · 区分观察结果与安全推断

**原文**

> 在模拟驾驶任务中，24 名驾驶员使用新版和旧版界面时，单次视线离开道路的平均时长分别为 1.2 秒和 1.5 秒。这一重要发现充分证明，新版界面能够显著降低真实道路上的事故风险。

**修订稿**

> **结果**　在 24 名驾驶员参与的模拟驾驶任务中，单次视线离开道路的平均时长在新版界面下为 1.2 秒，在旧版界面下为 1.5 秒。
>
> **讨论**　新版界面下，单次视线离开道路的平均时长较短。仅凭这一差异，尚无法判断真实道路上的事故风险是否降低。

**修改依据**　原文报告了时长，未报告事故率或显著性检验。修订稿保留两个均值及其对应条件，把真实道路上的风险留作待验证的问题。

#### 示例二 · 精简句式，保留统计信息

**原文**

> 值得注意的是，在这项针对 180 名学生开展的横断面调查中，研究结果显示，学生对虚拟教师的社会临场感评分与其使用意向评分之间存在正相关关系（*r* = 0.32，95% CI [0.18, 0.45]）。

**修订稿**

> 在这项横断面调查中，180 名学生对虚拟教师的社会临场感评分与其使用意向评分呈正相关（*r* = 0.32，95% CI [0.18, 0.45]）。

**修改依据**　删除重复引入结果的短语，保留研究设计、样本量、变量、相关系数和置信区间。“正相关”不能改写成“提高了使用意向”。

### 学术准确性边界

- **忠实于原稿。** 保留数据、比较方向、不确定性和适用范围。不得编造研究目的、样本、机制、文献、创新性或研究意义。必要信息缺失时，用 `[补充样本量]` 或 `[说明对照组]` 标记。
- **按证据选择措辞。** 只有相应检验提供支持时才写“统计学显著”。因果解释需要研究设计和分析方法支持。作者仍需对照原始数据、分析输出和文献复核修订稿。
- **明确分工。** 文献检索与引文核验、全文重构、Word/PDF 排版、数据清理、统计模型选择与推断有效性评估均需另行完成。
- **遵守投稿要求。** 减少模板腔只针对行文质量，不保证任何 AI 检测结果或期刊录用。作者应按目标期刊的要求披露 AI 辅助写作情况。

[English ↓](#english) · [查看仓库文件](#repository-files)

---

## English

[Features](#features) · [Installation and compatibility](#installation-and-compatibility) · [Usage examples](#usage-examples) · [Before and after](#before-and-after) · [Academic accuracy and limits](#academic-accuracy-and-limits)

**Plain SCI Writing** helps authors revise manuscripts and responses to reviewers once the overall structure is in place. It identifies what each paragraph claims, what evidence supports it, and where the interpretation should stop. It then trims repetition while keeping technical terms and necessary qualifications.

### Features

| Task | What the skill does |
| --- | --- |
| Clarify a Chinese draft | Identifies who did what, what was compared, and what the study found. When translating, it can clarify the Chinese first and then write idiomatic English. |
| Polish academic English | Breaks up long noun phrases, chooses precise verbs, and preserves variable names, units, and statistical notation. |
| Revise a section | Adapts the paragraph to an abstract, introduction, methods, results, discussion, conclusion, or response letter. Separates observations from interpretation. |
| Reduce formulaic phrasing | Replaces generic claims of importance with concrete findings and removes repetitive sentence openings and unnecessary transitions. |
| Check for overstatement | Flags causal language, claims of statistical significance, and generalizations that go beyond the evidence provided. |

For longer passages, heavy use of stock phrases, mixed Results and Discussion, or an explicit audit, the skill consults the [plainness checklist][checklist]. A quick rewrite usually returns replacement text alone. If the reasoning has a serious gap, the skill briefly flags it first.

### Installation and compatibility

The repository root is a complete [Agent Skill][spec] with instructions, interface settings, and a checklist. Use a client that supports skills and install with Git or a ZIP download. No additional Python or Node.js packages are required.

#### Install in Codex CLI

Run this command in a macOS or Linux terminal to make the skill available across projects for your user account.

```sh
git clone https://github.com/Duke-Lau/plain-sci-writing.git "$HOME/.agents/skills/plain-sci-writing"
```

Open Codex CLI and enter `/skills` to find `plain-sci-writing`. If it is missing, check that `$HOME/.agents/skills/plain-sci-writing/SKILL.md` exists and restart the client.

#### Manual installation and other clients

1. Select **Code → Download ZIP** in the [repository][repo]. Extract the archive and rename the folder containing `SKILL.md` to `plain-sci-writing`.
2. Choose one parent directory from the table. Create it if needed. Project paths are relative to the project root.
3. Move the entire folder into that directory. Keep `SKILL.md`, `agents/`, and `references/` directly inside `plain-sci-writing/`. Skip this installation if you already used Git for the same client.

| Local client | User directory | Project directory | In a prompt | Verification |
| --- | --- | --- | --- | --- |
| [Codex CLI][codex] | `~/.agents/skills/` | `.agents/skills/` | `$plain-sci-writing` | Discovery tested in both locations |
| [Claude Code][claude] | `~/.claude/skills/` | `.claude/skills/` | `/plain-sci-writing` | File layout checked against official docs |
| [GitHub Copilot CLI][copilot] | `~/.copilot/skills/` | `.github/skills/` | `/plain-sci-writing` | File layout checked against official docs |

> Verification used [commit `565bd4d`][revision]. On Linux, Codex CLI `0.172.0-alpha.2` listed the skill as enabled in both locations and read its display name, short description, and default prompt. The test covered local discovery and metadata only. Claude Code and Copilot CLI were not run locally. They may handle OpenAI interface settings differently.

### Usage examples

Paste a prompt into **Codex CLI** during a chat session. In the other two clients listed above, replace the opening `$plain-sci-writing` with `/plain-sci-writing`. All examples are fictional.

**Quick rewrite**

```text
$plain-sci-writing Edit this Methods sentence. Keep the sample size and task name.
Return only the revised sentence.

A total of 24 participants were recruited for the purpose of completing a visual search task.
```

> **Sample revision**  
> We recruited 24 participants to complete a visual search task.

**Chinese to English**

```text
$plain-sci-writing First clarify the Chinese, then give an English version.
Use “subjective workload” for “主观工作负荷”.

对于主观工作负荷的测量，本研究采用的是 NASA-TLX 量表，
填写该量表的时间是在参与者完成每项任务之后。
```

> **Revised Chinese**  
> 参与者在每项任务结束后填写 NASA-TLX 量表，报告主观工作负荷。
>
> **English version**  
> After each task, participants completed the NASA-TLX to report their subjective workload.

**Paragraph audit**

```text
$plain-sci-writing Use the checklist to identify the two most important issues.
Write separate revisions for Results and Discussion.
Do not infer statistical significance when no test results are reported.

In a driving simulator, 24 drivers looked away from the road for an average of
1.2 seconds per glance with the new interface and 1.5 seconds with the old interface.
This important finding conclusively demonstrates that the new interface significantly
reduces the risk of crashes on real roads.
```

**Response to a reviewer**

```text
$plain-sci-writing Make this response concise and courteous. Leave placeholders
for the page and line numbers.

Thank you for pointing this out. We have clarified in the Methods section
that all participants completed two practice trials before the main task.
```

### Before and after

The numbers below illustrate editorial decisions. Actual wording will vary with the model and the context.

#### Example 1 · Separate an observation from a safety claim

**Before**

> In a driving simulator, 24 drivers looked away from the road for an average of 1.2 seconds per glance with the new interface and 1.5 seconds with the old interface. This important finding conclusively demonstrates that the new interface significantly reduces the risk of crashes on real roads.

**After**

> **Results**  
> In the simulator, the 24 drivers’ glances away from the road averaged 1.2 seconds with the new interface and 1.5 seconds with the old interface.
>
> **Discussion**  
> The shorter mean glance duration with the new interface does not establish a reduction in real-world crash risk.

**Why this edit works**  
The passage reports glance duration. It gives neither crash rates nor a statistical test. The revision keeps each mean paired with the correct interface and leaves real-world crash risk unresolved.

#### Example 2 · Shorten the sentence and keep the estimates

**Before**

> It is worth noting that, in this cross-sectional survey of 180 students, the results of the study showed that there was a positive correlation between students’ ratings of the virtual instructor’s social presence and their self-reported intention to use the system (*r* = 0.32, 95% CI [0.18, 0.45]).

**After**

> In a cross-sectional survey of 180 students, higher ratings of the virtual instructor’s social presence were associated with a stronger self-reported intention to use the system (*r* = 0.32, 95% CI [0.18, 0.45]).

**Why this edit works**  
The revision removes the long lead-in and preserves the study design, sample size, variables, correlation coefficient, and confidence interval. The survey does not establish that social presence increased students’ intention to use the system.

### Academic accuracy and limits

- **Stay faithful to the source.** Preserve values, the direction of comparisons, uncertainty, and scope. Never invent study aims, sample details, mechanisms, references, novelty, or implications. Mark essential gaps with placeholders such as `[add sample size]` or `[state comparison group]`.
- **Match claims to evidence.** Use “statistically significant” only when the reported test supports it. Causal language requires a design and analysis that support causal inference. Authors should check every revision against their data, analysis output, and sources.
- **Use separate workflows for specialist tasks.** Literature searches, citation verification, manuscript restructuring, Word or PDF formatting, data cleaning, model selection, and validation of statistical inference fall outside this skill’s scope.
- **Follow the journal’s policy.** Removing stock phrases cannot guarantee a particular AI detection score or acceptance for publication. Authors should follow the target journal’s disclosure requirements for AI-assisted writing.

[返回中文](#简体中文) · [Repository files](#repository-files)

---

## Repository files

| File · 文件 | 用途 | Purpose |
| --- | --- | --- |
| [`SKILL.md`][skill] | 定义触发条件、编辑顺序、四种输出形式和学术边界。 | Specifies when to use the skill, how to edit, the four response formats, and their limits. |
| [`agents/openai.yaml`][ui] | 定义显示名称、简短说明和默认提示词。 | Sets the display name, short description, and default prompt for OpenAI clients. |
| [`references/plainness-checklist.md`][checklist] | 检查段落逻辑、模板化措辞、章节分工、中文表达和修订稿。 | Guides the review of paragraph logic, stock phrases, section boundaries, Chinese drafts, and the final revision. |

[repo]: https://github.com/Duke-Lau/plain-sci-writing
[skill]: https://github.com/Duke-Lau/plain-sci-writing/blob/main/SKILL.md
[ui]: https://github.com/Duke-Lau/plain-sci-writing/blob/main/agents/openai.yaml
[checklist]: https://github.com/Duke-Lau/plain-sci-writing/blob/main/references/plainness-checklist.md
[revision]: https://github.com/Duke-Lau/plain-sci-writing/commit/565bd4d2b510496e09c12ba74f697ee0bf279801
[spec]: https://agentskills.io/specification
[codex]: https://learn.chatgpt.com/docs/build-skills
[claude]: https://code.claude.com/docs/en/skills
[copilot]: https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills
