# rmrb-canary — Hermes Agent Skill

人民日报政治经济情报框架，为 [Hermes Agent](https://hermes-agent.nousresearch.com) 适配版本。

> **版本钉住（2026-07-17）**：本适配对应主仓 rmrb-canary@3809859（2026-04-09）快照。主仓 v3 升级（传导链定位 / 预测台账 / 回测校准 / 上游政策源，+4035 行）未回移——按 2026-07-17 决策暂不同步，将来需要时从 v3 重新生成适配（胶水仅 6 文件 <70 行，可脚本化）。

监测政策信号、叙事框架漂移、部委协同升级，输出风险窗口预测和战略建议。

## 安装

```bash
hermes skills install github:meta11/rmrb-canary-hermes
```

或手动安装：

```bash
git clone https://github.com/meta11/rmrb-canary-hermes ~/.hermes/skills/research/rmrb-canary
cd ~/.hermes/skills/research/rmrb-canary
pip3 install -r requirements.txt
```

## 依赖

```
requests>=2.31.0
beautifulsoup4>=4.12.0
lxml>=4.9.0
```

## 使用

在 Hermes 对话中直接描述需求：

> "分析光伏行业最近的人民日报政策信号"
> "新能源储能监管风险评估"
> "教育培训行业叙事框架有没有变化"

Hermes 会自动运行数据管道，输出结构化情报报告。

也可以直接运行管道（调试用）：

```bash
cd ~/.hermes/skills/research/rmrb-canary
python3 -m agent.agent --keyword 光伏 新能源
python3 -m agent.agent --keyword 教育 --date 20260405
python3 -m agent.agent --history
```

## 数据存储

分析历史保存在 `~/.rmrb_sentinel/history.db`（SQLite），跨会话持久化。
Hermes 的原生记忆系统用于补充战略层判断，两者互补。

## 架构

```
SKILL.md          — Hermes skill 定义（触发词、分析框架、报告格式）
agent/
  agent.py        — 9步分析管道入口（纯计算，零 LLM 调用）
  prompts/
    AGENT.md      — LLM 推理层系统提示
  tools/          — 各计算模块
    fetch_rmrb.py       — 人民日报采集
    fetch_media.py      — 多源交叉验证
    narrative_frame.py  — 叙事框架分类（加权）
    discourse_level.py  — 话语强度七级定级（加权）
    ministry_signals.py — 部委协同度检测（加权）
    policy_clock.py     — 政策时钟校正
    history_compare.py  — 历史趋势对比
    silence_detector.py — 沉默信号检测
    cooccurrence.py     — 共现语境分析
    weighting.py        — 版面/栏目加权系统
  store/
    db.py         — SQLite 历史存储层
scripts/          — 底层采集脚本
  rmrb_fetch.py
  media_fetch.py
```

## 与原版的差异

| 项目 | 原版（Claude Code skill） | 本版（Hermes skill） |
|------|--------------------------|---------------------|
| 触发方式 | Claude Code `Skill` tool | Hermes 原生 skill 系统 |
| 历史记忆 | SQLite only | SQLite + Hermes 跨会话记忆 |
| 运行环境 | Claude Code session | Hermes Agent（任意平台） |
| 管道代码 | 完全相同 | 完全相同 |
| 分析框架 | 完全相同 | 完全相同 |

数据管道和分析框架与原版完全一致，只改了 skill 包装层。

## License

MIT
