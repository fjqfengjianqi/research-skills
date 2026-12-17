# Research Skills

这里是我日常自己用的一些 Skills。我把它们分开存放在这个仓库里，方便自己随时取用。每个 Skill 都是按我自己的科研习惯写的，分享出来供大家参考。

## Skills 列表

1. [**LaTeX 论文逐句翻译**](skills/latex-bilingual-reading/SKILL.md)（LaTeX Paper Translator）
   - 一行英文，一行中文。长句按意群用 ` / ` 分开，方便对照原文看每个条件对应哪个结论。
   - 可以直接粘贴英文，也可以指定 LaTeX 项目里的章节、定理或附录。默认只在对话里翻译，不改源文件，也不编译 PDF。
   - 保留行内公式和独立公式，根据现有文件核对引用编号。能读取原图时，尽量把图和中英对照的图题放在一起。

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

## 安装到 Codex

每个 Skill 都可以单独安装。以论文翻译为例，把下面这句话发给 Codex 即可。

```text
请从 https://github.com/fjqfengjianqi/research-skills/tree/main/skills/latex-bilingual-reading 安装这个 Skill 到我的个人 Skills 目录，并检查能否正常识别。
```

也可以点击 **Code → Download ZIP**，解压后将 `skills/latex-bilingual-reading` 整个文件夹复制到用户主目录的 `.agents/skills/` 下。如果技能列表没有刷新，可以重启 Codex。详见 [Codex 官方指南](https://learn.chatgpt.com/docs/build-skills)。
