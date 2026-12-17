# Research Skills

## Skills 列表

1. [**LaTeX 论文逐句翻译**](skills/latex-bilingual-reading/SKILL.md)（LaTeX Paper Translator）
   - 一行英文，一行中文。长句按意群用 ` / ` 分开，方便对照原文看每个条件对应哪个结论。
   - 可以直接粘贴英文，也可以指定 LaTeX 项目里的章节、定理或附录。默认只在对话里翻译，不改源文件，也不编译 PDF。
   - 保留行内公式和独立公式，根据现有文件核对引用编号。能读取原图时，尽量把图和中英对照的图题放在一起。

2. [**Obsidian 每日科研记录**](skills/obsidian-chat-journal/SKILL.md)（Obsidian Chat Journal）
   - 把能读取的 Codex 对话和实际项目进展整理到同一个 Obsidian 库里。每个项目单独放一个文件夹，跨项目的进度和待办汇总到「学习总览」。
   - 把反复追问的内容合并成一篇笔记，保留自己讲清楚的思路，把还没想明白的地方列为待解问题。研究想法和数学推导也可以单独归档。
   - 同一天整理多次，会更新已有笔记，保留手写补充。需要时叫它整理即可，Skill 本身不会定时运行。

## 使用示例

### 1. LaTeX 论文逐句翻译

我读论文时喜欢把假设和结论对着看。比如下面这段，用斜线把“相互独立”和“方差相同”分开，再往下读，就能看到去掉独立性会有什么影响。

**发给 Codex**

```text
$latex-bilingual-reading 请逐句翻译下面两段，保留公式。

If the observations are independent and have a common variance $\sigma^2$, the variance of the sample mean is
\[
\mathrm{Var}(\bar{X}_n)=\frac{\sigma^2}{n}.
\]

When the observations are correlated, doubling the sample size does not necessarily halve the variance.
```

**对照阅读效果**

If the observations are independent / and have a common variance $\sigma^2$, / the variance of the sample mean is  
如果各次观测相互独立 / 且具有相同的方差 $\sigma^2$，/ 则样本均值的方差为

$$
\mathrm{Var}(\bar{X}_n)=\frac{\sigma^2}{n}.
$$

┄┄┄┄┄┄┄┄┄┄┄┄

When the observations are correlated, / doubling the sample size / does not necessarily halve the variance.  
当各次观测之间存在相关性时，/ 将样本量翻倍 / 不一定能使方差减半。

如果已经在 Codex 里打开了论文项目，也可以直接指定阅读范围。

```text
$latex-bilingual-reading 请翻译 main.tex 里的定理 1 和它的证明。如果证明在附录里，请找到对应的部分接着翻译。
```

### 2. Obsidian 每日科研记录

一天里可能开了好几个对话，第二天只想知道昨天弄懂了什么，还有哪一步没做完。可以让 Codex 把这些内容整理到同一个项目主页，再从学习总览链接过去。

**发给 Codex**

```text
$obsidian-chat-journal 请把今天这个项目的讨论和实际进展整理到我的 Obsidian 库「学习记录」目录下。保留我对问题的理解，把还没验证的想法单独列出来，更新项目主页和学习总览。
```

**整理效果示例**

假设今天先讨论了训练集和测试集怎么划分，后来又发现同一个人的记录可能出现在两边。项目笔记里可以这样写。

> **为什么要按参与者划分数据？**
>
> 如果要评估模型对新参与者的预测能力，同一个人的记录就应该放在同一组里。
>
> **我的理解**<br>
> 我原来是按行随机分的。一个人有好几条记录，就有可能一部分用来训练，另一部分用来测试。这样测出来的结果，不能直接说明模型对没见过的人预测得怎么样。
>
> **待验证**
> - [ ] 按参与者重新划分，确认训练集和测试集没有重复的参与者，再比较两次的测试误差。

第二天跑完实验后，再让它整理一次，就可以把结果补回原来的问题。若无法直接读取历史对话，也可以粘贴聊天内容或提供导出文件。没有指定笔记库位置时，可以先生成待导入的 Markdown。

## 安装到 Codex

每个 Skill 都可以单独安装。选一条发给 Codex 即可。

**LaTeX 论文逐句翻译**

```text
请从 https://github.com/fjqfengjianqi/research-skills/tree/main/skills/latex-bilingual-reading 安装这个 Skill 到我的个人 Skills 目录，并检查能否正常识别。
```

**Obsidian 每日科研记录**

```text
请从 https://github.com/fjqfengjianqi/research-skills/tree/main/skills/obsidian-chat-journal 安装这个 Skill 到我的个人 Skills 目录，保留 references 子目录，并检查能否正常识别。
```

也可以点击 **Code → Download ZIP**，解压后将 `skills/` 下所需的整个 Skill 文件夹复制到用户主目录的 `.agents/skills/` 下。如果技能列表没有刷新，可以重启 Codex。详见 [Codex 官方指南](https://learn.chatgpt.com/docs/build-skills)。
