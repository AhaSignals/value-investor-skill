# value-investor-skill

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md)

[从 Awesome Claude Skills 来的？体验示例或下载 ZIP](https://ahasignals.com/value-investor-skill/?utm_source=awesome-claude-skills&utm_medium=readme&utm_campaign=value_investor)

[免安装体验微软反向 DCF，调整假设并查看敏感性](https://ahasignals.com/company-valuation/microsoft-msft-reverse-dcf-valuation/?utm_source=github&utm_medium=readme#experiment)

[摩根大通的股价隐含多高的净资产收益率？](https://ahasignals.com/company-valuation/jpmorgan-jpm-bank-stock-valuation/?utm_source=github&utm_medium=readme#experiment) · [Realty Income 的每股调整后运营资金需要增长多快？](https://ahasignals.com/company-valuation/realty-income-o-reit-valuation/?utm_source=github&utm_medium=readme#experiment)

## 从一个股票名称，到可以检查的估值

**免费的本地投研工作台：获取公开财报、检查现金创造能力、比较三种估值方法，保存哪些证据会改变你的判断。** 1 个 AI skill、8 个研究流程。研究台需要 Python 3.9+，不需要模型 API 或 pip 依赖。

```bash
git clone https://github.com/AhaSignals/value-investor-skill.git
cd value-investor-skill
python3 scripts/investor.py desk
```

打开终端显示的本地网址。离线选择**微软、可口可乐、卡特彼勒**的真实财务摘录，或输入支持的美股名称获取新资料。可先载入明确标注的“示意假设”，复核后计算，再修改假设观察变化。拥有完整项目、Python 和联网能力的助手，可以从公司名称替你完成同一流程。

**3 份真实财务数据 · 3 种估值方法 · 反向 DCF · 敏感性图表 · 观点快照 · 可选 PIT 检查。** 归一化现金和估值参数需要研究与复核；不会仅凭代码生成一个“公允价值”。若使用 AI 服务，其费用另计。[三家公司研究演示](docs/research-desk.md) · [公式与边界](references/valuation-desk.md) · [AhaSignals 研究台指南](https://ahasignals.com/value-investor-skill/desk/?utm_source=github&utm_medium=readme&utm_campaign=value_investor_launch_2026_11&utm_content=zh_desk)。Windows 可用 `py -3` 替换 `python3`。

## 只输入美股名称或代码

> **研究 MSFT。自动获取公开财报和历史行情，解释利润与现金流的差异，并找出最强反证。**

在已安装完整技能、具备 Python 和联网能力的宿主中，助手会自动运行数据流程。不需要填写 JSON 或申请 API key。普通聊天窗口依赖自身的浏览能力；粘贴提示词不会安装下载器。

```bash
# 在已克隆或解压的项目目录中运行：
python3 scripts/investor.py research Microsoft --out output/msft
```

打开 `output/msft/research.html`，查看财报扫描、历史 PE 和价格背景；助手继续阅读报告与财报，完成业务分析、反证和待核实问题。**优先支持美股非金融经营企业**，缺失字段保留未知。[数据范围与断网重放](references/us-research.md)。

**真实案例：[微软利润增长，为什么扣除资本开支后的现金减少？](docs/msft-research.md)** 公开的五年 SEC 财务摘录可离线复算；另一次完整联网演示获取了 1,260 根日线和 61 个 PE 月度样本，实际覆盖因公司及来源而异。[查看官网案例](https://ahasignals.com/value-investor-skill/msft/?utm_source=github&utm_medium=readme&utm_campaign=value_investor_launch_2026_11&utm_content=zh_msft_case)。


## 这只股票，值现在这个价吗？

**1 个 AI skill，8 个价值投资研究流程：扫描财报、比较历史 PE、查看价格趋势、看懂业务、计算估值情景、检查股价假设、寻找反证、追踪证据变化。**

适用于 Claude、ChatGPT（GPT）、DeepSeek、Grok、Gemini 和 Kimi。从公司名称或一个问题开始。复制指令即可免安装聊天；安装完整技能后，可运行本地 Python 计算并保存研究版本。

**6 个聊天工具入口 · 7 种语言指南 · 3 个虚构案例 · 4 张演示图 · HTML、Markdown、JSON 三种输出。**

**免费、MIT 开源、不需要注册项目账号。** AI 服务本身的账号、工具权限和费用仍适用。

[30 秒在线演示](https://ahasignals.com/value-investor-skill/?utm_source=github&utm_medium=readme&utm_campaign=value_investor_launch_2026_11&utm_content=zh_demo) · [选择你的助手](docs/hosts.md) · [English](README.md) · [AhaSignals 出品](https://ahasignals.com)

## 用你已经在用的助手开始

| 你使用的产品 | 最快入口 |
| --- | --- |
| **Claude、ChatGPT、DeepSeek、Grok、Gemini、Kimi 聊天** | 把[这份完整中文指令](prompts/START_HERE.zh-CN.md)复制到新对话，再输入公司名称。无需终端。 |
| **已启用 Skills 的 Claude** | 上传[技能 ZIP](https://github.com/AhaSignals/value-investor-skill/releases/download/v0.6.0/value-investor-skill-upload-v0.6.0.zip)，在 Customize → Skills 中启用。 |
| **Claude Code** | 输入下方两条插件命令。 |
| **Gemini CLI 或 Kimi Code** | 用 `--host gemini` 或 `--host kimi` 安装同一个技能。[步骤](docs/hosts.md#gemini-cli-and-kimi-code)。 |
| **使用 GPT 的 Codex** | 请它把本仓库安装为 skill；或使用下方 Python 安装器。 |
| **使用 DeepSeek 的技能宿主** | 按已配置的 Claude Code / Codex 宿主安装。[说明](docs/hosts.md#deepseek-chat-or-a-configured-skill-host)。 |

在 Claude Code 内输入：

```text
/plugin marketplace add AhaSignals/value-investor-skill
/plugin install value-investor@value-investor-skill
```

然后问：

> 用虚构的 40 美元股票给我演示：改一个估值假设，再撤回支撑它的证据，解释结果为什么改变。

研究真实公司时：

> 研究一下[公司名称]。它靠什么赚钱？当前股价要求哪些假设成立？什么证据会让我改变判断？

助手负责理解资料和解释；有执行权限和可写文件时，Python 负责情景计算和版本记录。普通聊天可以采用相同研究方法，但不会仅凭提示词建立持久账本。不能联网时，请提供原始资料。[能力说明与排错](docs/hosts.md)。

![虚构的40美元股票：同一价格，不同假设](assets/demo.svg)

<details>
<summary>习惯用终端？一分钟运行完整离线演示。</summary>

Python 3.9+。虚构演示不需要 pip 依赖、API key 或模型调用。

```bash
git clone https://github.com/AhaSignals/value-investor-skill.git
cd value-investor-skill
python3 scripts/doctor.py
python3 scripts/investor.py demo --out output/first-demo
```

打开 `output/first-demo/before/research.html`，再打开 `output/first-demo/after/research.html`。重跑请换一个输出目录。Windows 可把 `python3` 换成 `py -3`。

复制安装：`python3 scripts/install.py --host codex` 或 `--host claude`。仅用于一个项目时，加 `--scope project --project ./my-project`。安装器保留已有安装。

也可使用[skills CLI](https://github.com/vercel-labs/skills)（Node.js 22.20+）：`npx skills add AhaSignals/value-investor-skill --skill value-investor-skill`。选择一种安装方式即可；设置 `DISABLE_TELEMETRY=1` 可关闭该 CLI 的遥测。

</details>

## 两分钟试用

1. [复制研究指令](https://ahasignals.com/value-investor-skill/?utm_source=github&utm_medium=readme&utm_campaign=value_investor_launch_2026_11&utm_content=try_chat&lang=zh#start)，选择聊天工具和语言。
2. 请助手演示虚构的 40 美元案例，再要求撤回证据。
3. [核对预期结果](docs/compatibility.md#two-minute-acceptance-check)，或[反馈卡住的步骤](https://github.com/AhaSignals/value-investor-skill/issues/new?template=experience.yml)。

## 八个问题

| 你想知道 | 得到什么 |
| --- | --- |
| 公司靠什么赚钱？ | 业务说明、资金需求、真正影响价值的事件 |
| 不同结果下值多少？ | 现金、债务、成本、融资与稀释明确的估值情景 |
| 现在的价格要求什么？ | 支撑现价的多组假设，不强造唯一概率 |
| 我忽略了什么？ | 反证、缺失资料、暂缓结论的原因 |
| 跟上次相比变了什么？ | 新证据、受影响估值、保留下来的旧版本 |
| 利润变成现金了吗？ | 年度现金转化、经营现金流减资本支出、净债务、股数稀释 |
| PE 低，是不是有原因？ | 历史月度均值、中位数、分位数；亏损与不可比情形暂缓比较 |
| 价格历史说明了什么？ | 日线 OHLC 检查、50/200 个观察值均线和回撤，作为研究背景 |

业务判断与来源审查由助手或研究者完成。CLI 不会独立发现公司真实价值，也不会生成已验证的成功概率。具体方法见[研究协议](references/research-protocol.md)。

## 项目具体包含什么？

| 项目 | 实际内容 |
| --- | --- |
| **1 个可安装 skill** | 根目录一份 `SKILL.md`，包含八个研究流程，新增财报、历史估值和价格背景扫描。 |
| **3 个虚构案例** | 临床阶段公司、固定现金收购、低 PE 但现金流恶化的制造企业。[运行说明](docs/demo.md)。 |
| **4 张演示图** | 40 美元案例（SVG/PNG 只计一次），以及[利润与现金](assets/cash-vs-profit.svg)、[历史 PE](assets/pe-history.svg)、[价格背景](assets/price-context.svg)。 |
| **3 种报告格式** | 本地 HTML、Markdown 研究报告和结构化 JSON 输出。 |
| **6 个聊天工具入口** | Claude、ChatGPT、DeepSeek、Grok、Gemini、Kimi 可使用通用指令；实际工具能力取决于宿主。[安装与验证范围](docs/hosts.md)。 |
| **7 种语言指南** | 英、中、日、韩、德、法、西；可直接复制的指令为中英文，CLI 生成报告为英文。 |

本地引擎负责已提供情景的计算、来源截止时间检查和 SQLite 研究版本保存。适用于股票基本面分析、估值情景研究和投资观点复核。

## PE 只剩历史一半，值得买吗？先查现金。

虚构制造企业的 **PE 为 10 倍，历史月度中位数为 20 倍**。但年净利润 1500 万、经营现金流 500 万、资本支出 800 万：**经营现金流减资本支出为负 300 万**。净债务和稀释股数还在增加。扫描结果会追问这是暂时投入，还是经营质量发生了持久变化。

![虚构制造企业的利润与资本支出后现金流](assets/cash-vs-profit.svg)

直接向聊天助手提问：

> 根据财报研究[公司]：利润变成现金了吗？PE 低是否因为业务发生了变化？把日线价格作为背景，然后列出最强反证和下一份应查的资料。给出来源，缺失信息保持未知。

本地运行完整虚构演示：

```bash
python3 scripts/investor.py scan-demo --out output/value-trap
```

打开 `output/value-trap/scan.html`，查看三张图、带日期的指标、被排除的证据和下一步研究问题。真实公司和自选列表可由助手从财报及获准使用的价格数据中整理输入：

```bash
python3 scripts/investor.py scan company.json --out output/company
python3 scripts/investor.py scan-batch watchlist.json --out output/watchlist
```

`research` 会自动获取支持范围内的美股资料；`scan` / `scan-batch` 也接受整理好的数据。不自动抓取全市场或解析任意 PDF。普通聊天可以使用同样的问题，执行报告需要 Python 与文件权限。[数据格式](references/scan-input.md) · [扫描方法与均值回归边界](references/scanning.md)。

历史 PE 是比较基准，不是合理价值；均线是价格背景，不预测反转。均值回归需要经营机制、可比环境和可推翻它的证据。银行、保险与房地产信托需要不同的财务分析口径。

## 40美元的例子

*以下全部是假设数据，情景值为假设的每股现值。*

| 有利情景 | 不利情景 | 使加权价值等于40美元的有利情景权重 |
| ---: | ---: | ---: |
| 80美元 | 20美元 | 33.3% |
| 60美元 | 20美元 | 50.0% |

**哪些证据支持80美元，而不是60美元？** 这才是下一步要研究的问题。

两行是分别计算的二状态假设，不是成功概率或统计置信区间。示例随后撤回上市时间依据：两个依赖它的有利情景都变成 `NEEDS_REVIEW`，旧研究保留，新估值暂缓。[查看完整演示](docs/demo.md)。

## AhaSignals 的差异

- **价格与证据分开。** 股价变化不改变已输入的状态经济价值；研究协议禁止用价格反推想要的成功概率。
- **资料有时间。** 区分公开时间与实际观察时间；未来资料、撤回资料会阻断依赖它的估值。
- **融资同时影响现金和股数。** 不只计算筹到了多少钱，也计算新增股份。
- **更新留下历史。** SQLite 保存输入、输出与变更事件，新版本不覆盖旧判断。
- **不知道就明确说。** v0.1 不估计经过校准的概率或可执行价差；在情景计算之外保留 `NOT_ESTIMATED` 和 `NO_QUOTE`。

这些是可检查的功能和方法边界，不是盈利或优于所有其他研究工具的承诺。

## 用于自己的研究

复制示例结构，逐项替换为审查过的证据与假设，设 `fictional` 为 `false` 并提供真实来源 URL。不要把示例数字套在真实公司上。

```bash
python3 scripts/investor.py analyze my-research.json --out output/my-review
python3 scripts/investor.py freeze my-research.json --db output/my-ledger.sqlite
python3 scripts/investor.py verify --db output/my-ledger.sqlite
```

[完整字段、更新与历史命令](references/input-contract.md)。可选的 SEC 工具按 CIK 和受理时间筛选最近申报索引，需要组织/联系标识与网络；不声称覆盖全部历史资料，也不自动生成估值。

## 当前边界

已实现：技能安装、本地情景计算、条件式二状态反演、资料时间与依赖检查、版本账本、修订比较、HTML/Markdown/JSON 报告、假设临床与并购案例、可选 SEC 索引发现。

尚不提供：经过校准的临床模型、全市场自动研究、完整 DCF、把假设情景当统计分布、组合配置建议、持续监控、交易执行或已验证 alpha。临床与简单现金并购有专项研究清单；其他公司需要合适的自定义模型。

程序不验证声明的来源是否真实，不消除模型预训练中的未来知识，也不保证本地数据库管理员无法改写历史。第三方数据使用权与代码许可证分开。

## 验证与参与

```bash
python3 -m unittest discover -s tests -v
python3 scripts/check_public_identity.py
python3 scripts/package_release.py --out dist
```

测试覆盖计算、稀释、时间截点、陈旧价格、资料失效、版本冲突、重复事件、恢复、改写检测和独立安装；不证明投资收益。[贡献方式](CONTRIBUTING.md) · [安全说明](SECURITY.md) · [版本记录](CHANGELOG.md)

欢迎提交可复现且已去除私人信息的案例。不要在 issue 上传私人持仓、凭证或无权公开的原始文件。

AhaSignals 是独立研究发布者。本项目仅供研究与教育，不构成投资、交易、法律、税务或医疗建议；第三方名称仅作来源或兼容说明，不表示合作或背书。代码与原创假设数据采用 MIT 许可，第三方来源权利不由该许可授予。

后续开发方向见 [Roadmap](docs/roadmap.md)；中英文发布文案见 [Launch kit](docs/launch-kit.md)。开源工具无需 AhaSignals 账号，v0.1 不会自动上传研究资料。

## 贡献者

<table>
  <tr>
    <td align="center"><a href="https://github.com/AhaSignals"><img src="https://github.com/AhaSignals.png?size=64" width="48" height="48" alt="AhaSignals" /><br />AhaSignals</a><br /><sub>项目维护与发布</sub></td>
    <td align="center"><a href="https://chatgpt.com/"><img src="https://github.com/openai.png?size=64" width="48" height="48" alt="ChatGPT / Codex — OpenAI 标识" /><br />ChatGPT / Codex</a><br /><sub>AI 辅助开发</sub></td>
  </tr>
</table>

本项目使用 OpenAI 的 Codex 辅助开发，由 AhaSignals 维护和发布。OpenAI 图标用于标识所使用的工具，归 OpenAI 所有，不表示合作或背书。

## 继续阅读 AhaSignals

[查看有来源和日期的现金流案例](https://ahasignals.com/research/rebalance-cash-review/?utm_source=github&utm_medium=readme&utm_campaign=value_investor_launch_2026_11&utm_content=zh_case)，或[了解资料时间与修订方法](https://ahasignals.com/methodology/?utm_source=github&utm_medium=readme&utm_campaign=value_investor_launch_2026_11&utm_content=zh_methodology)。[多语言范围与翻译贡献](docs/translations.md)。
