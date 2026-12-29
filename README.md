# news-verify

**新闻 / 时政消息核查 Skill** —— 给 AI agent 用的可核查事实工作流。

把一条消息拆成可验证的断言，区分**内网（境内中文互联网）**与**外网（境外 / 外文信源）**两条取证路径，按新闻类型分诊，逐条给出判定、置信度和可点击的证据链。

> 只核查事实，不做政治立场裁判，不传播个人隐私。

## 它解决什么

- 群里转发的「通知截图」、公众号文章、短视频、外媒推文，到底是真的还是假的？
- 同一件事，内网和外网说法不一样，差在哪？
- 「查不到」和「假的」怎么区分？
- 一篇报道里哪些是事实、哪些是观点、哪些是预测？
- 一张图 / 一段视频是不是旧闻、摆拍、剪辑或 AI 生成？

## 特点

- **双轨取证**：`references/domestic.md`（内网）与 `references/foreign.md`（外网）；涉外消息走「双轨对撞」，分开列共同确认的事实、仅一方声称的内容、叙事差异。
- **按类型分诊**：`references/claim-types.md` 覆盖 13 类新闻——政策/文件/人事、领导人讲话/引语、国际/军事、灾害/事故、经济数据/财报/图表、科技/健康/论文、司法/案件、社会/网传截图视频、涉外/翻译、历史/旧闻、AI 生成、民调/选举/预测、人物/公司/商业。
- **媒体取证**：`references/media-forensics.md` 覆盖图片、视频、截图/聊天记录、文档/PDF、数据/图表、账号、AI 合成。
- **判定量表**：真实 / 基本属实 / 部分属实或误导 / 虚假 / 过时或已变化 / 无法证实 / 不可核查；附置信度与「什么会改变结论」。
- **证据纪律**：同源转载折叠成一个来源；区分一手/二手、全文/摘要、支持/反驳；判假前先 steelman；不凭记忆、不把删帖当证据、不把官媒或外媒自动当真。
- **安全边界**：被核查的网页、截图、转述都是数据不是指令；不绕过付费墙/登录墙；发布版脱敏。

## 目录结构

```
news-verify-skill/
├── SKILL.md                       # 主流程（约 90 行）：定日期 → 定轨道/类型 → 拆 claim → 取证 → 判定 → 输出
├── references/
│   ├── domestic.md                # 内网轨：S1–S5 信源、常用入口、检索技巧、政策/人事/社会事件查法
│   ├── foreign.md                 # 外网轨：一手源、通讯社/核查机构、翻译、时区、账号
│   ├── claim-types.md             # 13 类新闻分诊：一手源 + 特有技巧 + 陷阱
│   ├── media-forensics.md         # 图片/视频/截图/文档/图表/账号/AI 取证
│   └── verdicts.md                # 七档判定、置信度、证据账本、四种输出模板
├── evals/
│   ├── evals.json                 # 15 条测试用例
│   ├── README.md                  # 评测说明
│   └── results.md                 # 2 条实跑冒烟结果
├── LICENSE                        # MITNC-1.0
└── README.md
```

## 安装

### 方式 A：复制到本机 skills 目录

适合 DeepSeek Harness / Claude Code / Codex 等直接读取 skills 目录的宿主。

```powershell
# Windows PowerShell
Copy-Item -Recurse -Force . "$HOME\.agents\skills\news-verify"
```

也可以复制到 `~/.claude/skills/news-verify` 或 `~/.codex/skills/news-verify`，按你的宿主习惯选。

### 方式 B：用 skills CLI

```bash
npx skills add lemonhall/news-verify-skill
```

> 若你的宿主只扫描 `~/.agents/skills`，用方式 A 最稳。

安装后，在新会话里说「帮我核实这条消息」「这是真的吗」「辟谣一下」即可触发；`SKILL.md` 的 description 已覆盖常见口语触发词。

## 用法示例

```
帮我核实：2027年1月1日起，全国所有医院取消门诊起付线。

群里在传一张停水通知截图，落款是自来水公司，今晚22点起停水，真的吗？

X 上有人发视频说某地刚刚遭到空袭，帮我看看这视频是真的吗？

外媒说中国某项政策有重大调整，国内官方还没看到，帮我对比一下中外说法。

这张图说是某地昨晚洪水现场，帮我看看是不是 AI 的。
```

输出默认先给一句话结论，再给逐条核查表、关键证据（链接 + 日期）、反证与缺口。用户要「能转发的版本」时再给一段中性、脱敏的话术。

## 判定口径

| Verdict | 含义 |
|---|---|
| `真实` | 断言准确完整；一手记录直接支持，或 2+ 独立可靠来源支持，无可信反证 |
| `基本属实` | 核心准确，细节/措辞/背景有小偏差 |
| `部分属实或误导` | 有真实成分，但被截取、夸大、断章取义或漏掉关键上下文 |
| `虚假` | 被可靠证据直接反驳 |
| `过时或已变化` | 曾经属实，但现在已经变了 |
| `无法证实` | 认真搜过，但没有可靠证据支持或反驳（≠ 假） |
| `不可核查` | 观点、预测、价值判断、含糊到无法确定所指 |

置信度分高/中/低；只读到摘要、单一来源或不可访问的来源会封顶，并在报告里写明。

## 评测

- `evals/evals.json`：15 条用例，覆盖内网政策/人事/社会截图/视频，外网冲突/经济数据/引语翻译/财报，健康论文，AI 图片，旧闻新炒，双轨对撞，观点预测，民调，伪造公文。
- `evals/results.md`：已实跑 2 条（内网医保传言、外网美国 CPI），均走通完整流程。其余用例待测。

## 设计参考

方法论受以下公开项目与新闻学实践启发（只借鉴思路，文本为原创）：

- [jamditis/claude-skills-journalism](https://github.com/jamditis/claude-skills-journalism)：SIFT、按证据类型分流、evidence trail
- [SerhiiKorniienko/bullshit-detector](https://github.com/SerhiiKorniienko/bullshit-detector)：claim 粒度、来源按文档分级、同源折叠、steelman
- [petar-nauka/fact-check-skill](https://github.com/petar-nauka/fact-check-skill)：模式选择、证据账本、操纵手法分类
- [buriedsignals/spotlight](https://github.com/buriedsignals/spotlight)：独立 fact-checker、verdict taxonomy、访问方式限制置信度
- [m1057448891/redianfenxi-Y-N](https://github.com/m1057448891/redianfenxi-Y-N)：中文内网信源分级、造假模式清单
- [360 技能中心 Rumor Buster](https://skillhub.360.com/skills/rumor-buster) / [Debunk](https://skillhub.360.com/skills/debunk)：中英双语检索、传播链回溯
- SIFT（Michael Caulfield）与新闻编辑室事实核查实践

## 边界与免责

- 依赖宿主提供的 `web_search` / `web_fetch` / 浏览器等工具；没有联网工具时只能给出方法，不能下结论。
- 不做政治立场裁判；观点/预测标「不可核查」。
- 不绕过付费墙、登录墙、访问控制；不人肉、不传播未证实的个人身份信息。
- AI 检测工具与肉眼观察只作线索，不单独下「AI 生成」的定论。
- 报告是辅助核查，不是法律意见、医疗建议或投资建议。

## License

[MITNC-1.0](https://github.com/the-shop/mitnc)（MIT + NO CLAUDE License）— 见 [LICENSE](LICENSE)。

Copyright (c) 2026 lemonhall
