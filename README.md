# 红火服务商数据统计 Agent Skill

`mcn-provider-stats-skill` 遵循 Agent Skills 开放格式，用于查询大牛（UGC）和大神（PGC）推单的作者与用户统计。Agent 采用用户已明确的查询条件，只对缺失或有歧义的条件提供选项。 [Agent Skills 开放格式](https://agentskills.io/)

## 能力范围

| 数据 | 推单模式 | 日期维度 | 统计内容 | 接口指南 |
|---|---|---|---|---|
| 作者明细 | UGC、PGC | 日、月 | 按作者查看方案数、阅读量、解锁量、订单、金额、涨粉、付费与复购等指标 | [作者数据](mcn-provider-stats-skill/skills/mcn-provider-author-stats/SKILL.md) |
| 作者总数据 | UGC、PGC | 日、月 | 汇总发推作者数、方案数、订单、金额、涨粉、付费用户等指标 | [作者数据](mcn-provider-stats-skill/skills/mcn-provider-author-stats/SKILL.md) |
| 用户数据 | UGC、PGC | 日、月 | 查看付费用户数、订单、金额、人均订单、客单价、单均金额和新增付费相关指标 | [用户数据](mcn-provider-stats-skill/skills/mcn-provider-user-stats/SKILL.md) |

日维度使用 `yyyy-MM-dd`，月维度使用 `yyyy-MM`。作者数据需确定明细或总数据。完整的查询选择规则见 [技能入口](mcn-provider-stats-skill/SKILL.md)。

## 支持的 Agent

| Agent | 用户级安装目录 | 调用方式 |
|---|---|---|
| Codex | `${CODEX_HOME:-$HOME/.codex}/skills/mcn-provider-stats-skill` | `$mcn-provider-stats-skill` 或自然语言 |
| Claude Code | `~/.claude/skills/mcn-provider-stats-skill` | `/mcn-provider-stats-skill` 或自然语言 |
| GitHub Copilot | `~/.copilot/skills/mcn-provider-stats-skill` 或 `~/.agents/skills/mcn-provider-stats-skill` | 自然语言 |
| 其他兼容 Agent Skills 的客户端 | 客户端指定的技能根目录下的 `mcn-provider-stats-skill/` | 按客户端规则调用 |

Claude Code 和 GitHub Copilot 也支持项目级安装。具体目录见 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)和 [GitHub Copilot 技能文档](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)。

## 安装

### 让 Codex 自动安装

在提供 `$skill-installer` 的 Codex 中发送以下指令。

```text
使用 $skill-installer 从 GitHub 仓库 lei-wen/mcn-provider-stats-skill 的 master 分支安装 mcn-provider-stats-skill 目录，使用 git 安装方式。
```

对应的安装器参数如下。

```text
--repo lei-wen/mcn-provider-stats-skill --ref master --path mcn-provider-stats-skill --method git
```

### 让其他 Agent 安装

可将下列指令发给能运行 Git 并写入本地技能目录的 Agent。

```text
请用 Git 从 https://github.com/lei-wen/mcn-provider-stats-skill 克隆 master 分支，将其中的 mcn-provider-stats-skill/ 子目录完整复制到当前客户端的用户级技能根目录。安装后告诉我技能路径和调用方式。
```

也可以手动复制该子目录。保留 `SKILL.md`、`agents/` 和 `skills/`，安装后开启新会话或按客户端要求刷新技能索引。

## 本地配置

让 Agent 进程继承以下环境变量。完整接口地址已写入指南。

| 环境变量 | 用途 |
|---|---|
| `MCN_API_APP_ID` | `app-id` 请求头 |
| `MCN_API_APP_SECRET` | `app-secret` 请求头 |
| `MCN_API_ACCESS_TOKEN` | JSON 顶层 `access_token` |

调用模板使用 Bash、curl 和 jq。飞书文档中的用户数据接口使用 HTTP，仅在允许凭据明文传输的受信网络内调用。 [飞书《服务商数据统计 接口文档》](https://jnjr8fzspd.feishu.cn/docx/VevRdKlewodt7rxVljzcfyAgnmh)

## 调用示例

```text
查询昨天的 UGC 作者明细。
查询 2026 年 11 月的 PGC 作者总数据。
查询 2026 年 11 月的 UGC 用户付费统计。
```
