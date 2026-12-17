# Research Skills · 科研小帮手

这里收集一些日常做科研时用到的 AI Skills。每个 Skill 都放在 [skills/](skills/) 下的独立文件夹里，可以按需安装。

## LaTeX 论文中英逐句精读

[**latex-bilingual-reading**](skills/latex-bilingual-reading/SKILL.md) 适合边看英文原文、边读中文翻译。遇到很长的定理或证明时，它会保留英文语序，用 ` / ` 标出条件、结论和修饰成分。中文紧跟在原句下一行，在相同的位置分段，方便看清每个条件修饰的是哪一部分。

可以直接粘贴一段英文，也可以在 Codex 里打开 LaTeX 项目，指定要读的章节、定理或附录。默认只在对话中展示译文，不改源文件，也不编译 PDF。

### 看一个例子

把下面这段话发给 Codex。

```text
$latex-bilingual-reading 请逐句翻译下面两段，保留公式。

If the observations are independent and have a common variance $\sigma^2$, the variance of the sample mean is
\[
\operatorname{Var}(\bar X_n)=\frac{\sigma^2}{n}.
\]

When the observations are correlated, doubling the sample size does not necessarily halve the variance.
```

**对照阅读效果**

If the observations are independent / and have a common variance $\sigma^2$, / the variance of the sample mean is  
如果各次观测相互独立 / 且具有相同的方差 $\sigma^2$，/ 则样本均值的方差为

$$
\operatorname{Var}(\bar X_n)=\frac{\sigma^2}{n}.
$$

┄┄┄┄┄┄┄┄┄┄┄┄

When the observations are correlated, / doubling the sample size / does not necessarily halve the variance.  
当各次观测之间存在相关性时，/ 将样本量翻倍 / 不一定能使方差减半。

### 读完整篇论文时

- **公式**　行内公式在英中两行中各保留一次，独立公式由两行共用。读取到宏定义后，会将自定义命令展开为对话中可显示的 LaTeX。
- **编号与引用**　根据源码、已有 PDF 或辅助文件核对定理、公式和文献编号。无法核实时会提示需要哪些信息。
- **图表**　尽量在对应位置展示原图，逐句翻译图题。表格保留数字和单位，中英文表头对照。图片能否显示取决于可用的文件和客户端。

### 安装到 Codex

把下面这句话复制到 Codex 即可。只需安装这个子目录。

```text
请从 https://github.com/fjqfengjianqi/research-skills/tree/main/skills/latex-bilingual-reading 安装 latex-bilingual-reading 到我的个人 Skills 目录，并检查 Codex 能否识别它。
```

也可以在仓库首页点击 **Code → Download ZIP**，解压后把 `skills/latex-bilingual-reading` 整个文件夹复制到用户主目录的 `.agents/skills/` 下。安装后，文件位置应为

```text
~/.agents/skills/latex-bilingual-reading/
├── SKILL.md
└── agents/
    └── openai.yaml
```

如果技能列表没有刷新，可以重启 Codex。更多安装方式见 [Codex 官方指南](https://learn.chatgpt.com/docs/build-skills)。

### 在论文项目中试试

```text
$latex-bilingual-reading 请从 main.tex 的定理 1 开始，读到证明结束。如果证明在附录里，请接着翻译对应的证明。
```

```text
$latex-bilingual-reading 请翻译第 3 节的前两段和图 2 的图题，并在对应位置展示原图。
```
