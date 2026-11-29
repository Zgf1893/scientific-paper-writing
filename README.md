# scientific-paper-writing

> 中文标题：科技论文写作与投稿 · 可执行规范
> A checklist-style skill for AI coding/writing agents: section-by-section formulas for writing a journal paper, plus the submission and peer-review workflow. Written in Chinese; the rules are language-agnostic and the output it produces is English.

把「科技论文写作」的规则整理成一份**可直接执行的规范**，供 AI 助手在写稿、审稿、投稿时加载。不是教程，是清单。

## 内容

`SKILL.md`（约 225 行，两部分）

**第一部分 · 写稿**
- 三条元规则：目标期刊先行、结构传统内容新颖、亮点意识
- 摘要七句公式、Introduction 五段公式（段↔摘要句映射）
- Related Work / Method / Experiments / Conclusion 的硬规则
- 图表规则、语言与句式、交稿前检查清单、高频退稿点

**第二部分 · 投稿与返修**
- 选刊四维度（契合度 / 权威性 / 成本 / **周期**）
- 期刊角色（EIC / Admin / AE / 审稿人）与单盲双盲
- 审稿结果四档及应对、Response letter 结构
- 编辑部沟通、伦理红线、投稿前十分钟自查

## 安装

**方式一（推荐，不用命令行）**

1. 本页右上角 `Code` → `Download ZIP`
2. 解压得到 `scientific-paper-writing` 文件夹
3. 把整个文件夹放进 `~/.dsh/skills/`（或某个项目的 `.dsh/skills/`）

最终路径应为 `~/.dsh/skills/scientific-paper-writing/SKILL.md`，重启会话后生效。

**方式二（用 git）**

点 `Code` 复制仓库地址，然后把它粘在下面的命令里，路径最后一段保持 `scientific-paper-writing`：

```bash
git clone "$REPO" ~/.dsh/skills/scientific-paper-writing
```

其中 `REPO` 换成刚才复制的地址。也可以先 clone 到任意位置，再软链接：

```bash
ln -s "$PWD/scientific-paper-writing" ~/.dsh/skills/scientific-paper-writing
```

## 在其他工具中使用

`SKILL.md` 是纯 Markdown，可直接作为系统提示词或知识文件投喂给任意 LLM；
若支持 Claude Skills 格式（YAML frontmatter 的 `name` + `description` + 正文），可原样使用。

## 维护

- 写作规则基本稳定，投稿流程会随期刊政策变化，建议每年复核一次第 13–19 节。
- 英文版（面向非中文使用者）尚未提供，需要时再补。

## License

**CC BY-NC 4.0**：可自由复制、修改、转发，**须署名**，**不得用于商业用途**（付费课程、付费社群、付费咨询等需事先取得书面许可）。

详见 [LICENSE](LICENSE)。

## 说明

本规范为个人学习整理，已去除课程与个人身份信息。
