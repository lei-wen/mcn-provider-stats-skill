# 红火服务商数据统计 Agent Skill

`mcn-provider-stats-skill` 是遵循 [Agent Skills 开放格式](https://agentskills.io/) 的红火服务商数据统计 API 统一入口。Agent 根据查询意图选择作者或用户接口，补齐推单模式、统计日期和作者数据粒度。安装一次即可使用两份接口指南。

## 能力范围

| 数据表 | 能力 | 接口指南 |
|---|---|---|
| 作者明细 | 按作者查询方案数、阅读量、解锁量、订单、金额、涨粉、付费与复购等指标，支持 UGC、PGC 日报和月报 | [作者数据](mcn-provider-stats-skill/skills/mcn-provider-author-stats/SKILL.md) |
| 作者总数据 | 汇总发推作者数、方案数、订单、金额、涨粉和付费用户等指标，支持 UGC、PGC 日报和月报 | [作者数据](mcn-provider-stats-skill/skills/mcn-provider-author-stats/SKILL.md) |
| 用户数据 | 查询付费用户数、订单、金额、人均订单、客单价、单均金额和新增付费指标，支持 UGC、PGC 日报和月报 | [用户数据](mcn-provider-stats-skill/skills/mcn-provider-user-stats/SKILL.md) |

各接口指南包含请求地址、参数、curl 模板和字段映射。日维度使用 `yyyy-MM-dd`，月维度使用 `yyyy-MM`。按业务意图选择接口时可查看 [技能入口](mcn-provider-stats-skill/SKILL.md)。

## 支持的 Agent

| Agent | 用户级安装目录 | 调用方式 |
|---|---|---|
| Codex | `${CODEX_HOME:-$HOME/.codex}/skills/mcn-provider-stats-skill` | `$mcn-provider-stats-skill` 或自然语言 |
| Claude Code | `~/.claude/skills/mcn-provider-stats-skill` | `/mcn-provider-stats-skill` 或自然语言 |
| GitHub Copilot | `~/.copilot/skills/mcn-provider-stats-skill` 或 `~/.agents/skills/mcn-provider-stats-skill` | 自然语言 |
| 其他兼容 Agent Skills 的客户端 | 客户端指定的技能根目录下的 `mcn-provider-stats-skill/` | 按客户端规则调用 |

项目级安装可选用 Claude Code 的 `.claude/skills/`，或 GitHub Copilot 的 `.github/skills/`、`.claude/skills/`、`.agents/skills/`。具体位置见 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)和 [GitHub Copilot 技能文档](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)。

## 安装

### 让 Codex 自动安装

如果 Codex 提供 `$skill-installer`，将下面这句话发送给 Codex。

```text
使用 $skill-installer 从 GitHub 仓库 lei-wen/mcn-provider-stats-skill 的 master 分支安装 mcn-provider-stats-skill 目录，使用 git 安装方式。
```

对应的安装器参数如下。

```text
--repo lei-wen/mcn-provider-stats-skill --ref master --path mcn-provider-stats-skill --method git
```

### 使用安装脚本

```bash
git clone --depth 1 --branch master https://github.com/lei-wen/mcn-provider-stats-skill.git
cd mcn-provider-stats-skill
./scripts/install.sh codex
```

可将 `codex` 替换为 `claude`、`copilot` 或 `agents`。安装脚本也接受第二个参数作为技能根目录，例如 `./scripts/install.sh copilot "$PWD/.github/skills"`。安装器遇到同名目录时会停止，请先确认如何处理已有版本。

### 手动安装

将仓库内的 `mcn-provider-stats-skill/` 目录连同接口指南一起复制到目标客户端的技能根目录。安装完成后开启新会话，或按客户端要求刷新技能索引。

## 本地配置

让 Agent 进程继承 `MCN_API_APP_ID` 和 `MCN_API_APP_SECRET`。这两个环境变量与红火粉丝经济数据技能共用，已配置的进程可直接复用。两个统计接口还读取同一个 `MCN_API_ACCESS_TOKEN`。变量名见 [.env.example](.env.example)。调用模板使用 Bash、curl 和 jq。 [红火粉丝经济数据技能](https://github.com/lei-wen/mcn_api_skill)

作者和用户统计均通过 HTTPS 调用，完整地址已写入接口指南。用户发起只读查询且查询口径明确后，技能直接调用对应接口。若客户端使用受管网络，可由管理员将 `api.51aitou.com` 和 `api.17honghuoyun.com` 纳入允许列表，以减少网络审批提示。 [Codex 网络权限配置](https://learn.chatgpt.com/docs/config-file/config-reference)

接口依据 [飞书《服务商数据统计 接口文档》](https://jnjr8fzspd.feishu.cn/docx/VevRdKlewodt7rxVljzcfyAgnmh)
