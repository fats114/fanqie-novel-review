# 番茄小说内容合规审稿 Skill（fanqie-novel-review）

当前版本：**v1.0.0** · [更新日志](CHANGELOG.md) · [MIT License](LICENSE)

规则基线：**《番茄小说内容创作安全指南》2026-12-08 发布版**（适用于长篇网文和短篇故事）

一个给 DeepSeek Harness（DSH）使用的 Agent Skill（也可按通用 `SKILL.md` 方式阅读和移植）。它让 AI 以**资深出版社审稿员**的身份，按番茄小说平台公开的内容安全标准，逐条审校小说稿件的标题、简介与正文；不符合平台的，明确指出问题并给出可执行的修改意见。

> 送审前自查工具，不是平台官方审核，也不构成法律意见。

## 它能做什么

输入一篇小说（正文、文件或文件路径），输出一份结构化审校报告：

| 产出 | 说明 |
| --- | --- |
| 审校结论 | 通过 / 修改后通过 / 不通过 / 无法判定 |
| 问题清单 | 级别、位置、原文逐字摘录、命中条款、问题说明、修改建议 |
| 逐条核查表 | 5 条平台倡导 + 8 类 17 项禁止细则，逐项 ✓ / ⚠ / ✗ |
| 修改优先级 | 先改什么；黄线怎么改还能保留剧情张力 |
| 审校声明 | 依据版本与适用范围说明 |

## 规则基线（2026-12-08 版）

指南的正文文字只写到“具体情节方面……包括但不限于如下要求”，真正的细则藏在 **8 张内嵌表格图**里。本 skill 已把那 8 张图全部转成文字，与原文合并整理到 [references/fanqie-content-safety-guide.md](references/fanqie-content-safety-guide.md)。

**5 条平台倡导**

1. 坚持正向价值导向，弘扬社会主义核心价值观
2. 共同关爱未成年人身心健康成长
3. 尊重知识产权与他人合法权益
4. 提倡描写健康真挚的情感与婚恋家庭观念
5. 倡导尊重不同群体的人格尊严与合法权益

**8 类禁止（17 项细则）**

| 类别 | 细则（编号为整理编号，便于报告引用） |
| --- | --- |
| 一、禁止宣扬不良价值观 | B1-1 禁止美化恶行；B1-2 禁止极端价值导向；B1-3 禁止悖离伦理 |
| 二、禁止描写色情低俗内容 | B2-1 禁止描写色情低俗内容；B2-2 禁止以禁忌关系为卖点 |
| 三、禁止宣扬违法犯罪与暴力血腥 | B3-1 禁止宣扬美化犯罪；B3-2 禁止渲染暴力血腥；B3-3 禁止描写恶俗猎奇内容 |
| 四、禁止宣扬不当婚恋观、违背公序良俗 | B4-1 禁止宣扬畸形婚恋；B4-2 禁止美化婚恋中的失德行为 |
| 五、禁止危害未成年人身心健康 | B5-1 禁止描写未成年涉性情节及亲密关系；B5-2 禁止宣扬、美化未成年人暴力行为或违法犯罪 |
| 六、禁止民族与宗教不当表述 | B6-1 禁止破坏民族团结、煽动民族仇恨；B6-2 禁止破坏国家宗教政策，宣扬邪教和封建迷信 |
| 七、禁止危害国家安全与公职人员形象 | B7-1 禁止危害国家安全；B7-2 禁止丑化公职人员群体 |
| 八、禁止历史虚无主义与贬损英雄烈士 | B8-1 禁止历史虚无主义创作、侮辱英烈行为 |

规则来源：[番茄小说网 · 作家专区《番茄小说内容创作安全指南》](https://fanqienovel.com/writer/zone/article/7716838364111962174)（页面发布时间：2026-12-08 11:08:27；整理日期：2026-12-23）。

## 审稿口径

| 级别 | 定义 | 处理 |
| --- | --- | --- |
| 红线 | 明确落入某条禁止情形（或其若干情形之一） | 必须删除或重写；存在任一红线 → **不通过** |
| 黄线 | 擦边、依赖语境，或整体上有宣扬 / 美化 / 猎奇风险 | 按意见修改后再提交；无红线但有黄线 → **修改后通过** |
| 提示 | 不构成违规，但接近边界或与倡导方向有偏差 | 可选优化；仅提示或无问题 → **通过** |

材料不足、文本缺失导致无法完整判断时，结论为 **无法判定**，并说明缺什么。

几条重要原则：

- **“描写”不等于“宣扬”**：人物可以有多面性、情节可以有冲突；关键看作品是否对恶持肯定 / 欣赏态度，是否把它写成爽点或值得效仿的选择，以及有无价值纠偏。
- **红线从严**：涉未成年人的性化 / 亲密关系、露骨色情、美化犯罪与私刑、犯罪手法教学、真实邪教、民族仇恨、危害国家安全、侮辱英烈等明确出现，即按红线处理。
- **看爽点机制**：爽点建立在违规点上的（作恶、私刑、滥杀、以收服女性或男性为目标、偷窥猥亵类金手指、凌驾法律之上等），标黄线或红线。
- **引用逐字**：原文摘录必须来自稿件原文；无法定位的改为情节概述，绝不编造。
- **不教规避**：不提供谐音、暗语、拆字、图片化等绕过审核的建议，修改意见只能是实质合规的改写。

## 安装

### 方式一：手动安装（DSH）

将本目录放到 DSH 的用户技能目录，保持 `SKILL.md` 位于 `fanqie-novel-review/` 根下：

| 系统 | 目标路径 |
| --- | --- |
| Windows | `%USERPROFILE%\.dsh\skills\fanqie-novel-review\` |
| macOS / Linux | `~/.dsh/skills/fanqie-novel-review/` |

DSH 会自动发现目录中的 `SKILL.md`（若技能清单暂未出现，新开会话即可）。

### 方式二：下载 Release zip

到 [Releases](https://github.com/fats114/fanqie-novel-review/releases) 下载 `fanqie-novel-review-v1.0.0.zip`，解压到 `~/.dsh/skills/`，得到：

```
~/.dsh/skills/fanqie-novel-review/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── LICENSE
├── .gitignore
└── references/
    ├── fanqie-content-safety-guide.md
    └── report-template.md
```

### 方式三：git clone

```bash
git clone https://github.com/fats114/fanqie-novel-review.git ~/.dsh/skills/fanqie-novel-review
```

之后在仓库目录里 `git pull` 即可更新。

## 使用

把稿件发给 agent，并提到审稿即可，例如：

- “用 fanqie-novel-review 审一下这篇小说：”（后接标题 / 简介 / 正文）
- “按番茄平台要求审核一下这篇短篇，不符合的给出修改意见”
- “审稿：`D:\novels\我的小说.txt`”

长篇可以一次发一章，或直接给文件路径让 agent 按章通读。报告会写明实际审到的范围；材料不足时结论为“无法判定”。

报告结构示例：

```
《书名》番茄平台内容审校报告
  审校范围与依据
  审校结论：不通过（红线 1 处 / 黄线 2 处 / 提示 1 处）
  一、问题清单（按 红线 → 黄线 → 提示 排序）
  二、逐条核查表（5 条倡导 + 17 项禁止细则）
  三、总体评价与修改优先级
  四、审校声明
```

完整模板见 [references/report-template.md](references/report-template.md)。

## 文件结构

```
fanqie-novel-review/
├── SKILL.md                              # skill 主文件（DSH 读取）
├── README.md                             # 本文件
├── CHANGELOG.md                          # 版本变更记录
├── LICENSE                               # MIT
├── .gitignore
└── references/
    ├── fanqie-content-safety-guide.md    # 指南原文整理（含 8 张图表格）
    └── report-template.md                # 审校报告模板
```

## 版本管理

- 版本号写在 `SKILL.md` 的 frontmatter `version` 字段，与 Git tag 一致（当前 `1.0.0` / `v1.0.0`）。
- 变更记录在 [CHANGELOG.md](CHANGELOG.md)，按 Keep a Changelog 格式；版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。
- 每次发布：提交 → 打 tag → 推送 → 创建 GitHub Release，并附上 `fanqie-novel-review-v<version>.zip`（由 `git archive` 生成，只含被跟踪的发布文件）。
- 规则基线日期记录在本文件顶部、`references/fanqie-content-safety-guide.md` 与 `CHANGELOG.md` 中。

### 指南更新时怎么升级

1. 对照[官方页面](https://fanqienovel.com/writer/zone/article/7716838364111962174)更新 `references/fanqie-content-safety-guide.md`（特别注意内嵌图片里的细则）。
2. 同步核对 `SKILL.md` 里的条款编号与判定口径、`README.md` 里的基线说明。
3. 按改动大小调整 `SKILL.md` 的 `version`，在 `CHANGELOG.md` 记一笔，提交、打 tag、发布 Release。

## 免责声明

本 skill 依据公开的《番茄小说内容创作安全指南》（2026-12-08 发布版）整理，用于投稿前的内容自查与修改参考；不代表番茄小说平台，不构成平台官方审核结论或法律意见。平台规则可能更新，最终认定以平台官方审核为准。

## License

[MIT](LICENSE) © 2026 fats114
