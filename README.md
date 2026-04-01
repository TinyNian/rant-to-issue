# rant-to-issue

> 把吐槽变成高质量 GitHub Issue 的 Claude Code Skill。

你的团队成员不需要记 Issue 模板，不需要手动填环境信息，甚至不需要组织语言。

只要对 AI 说一句话，剩下的它来。

---

## 安装

打开你的 Claude Code，发一句话：

```
帮我安装一下这个 skill：https://github.com/TinyNian/rant-to-issue/tree/main/issue-reporter
```

## 使用

### 报 Bug

跟 AI 说：

> 「Her 发消息之后页面不会自动滚到底部，每次都要手动拉，烦死了」

它会自动检测你的系统版本和 App 版本，帮你把吐槽整理成结构化的 Issue——
复现步骤、期望行为、环境信息、优先级标签，预览确认后一键提交到 GitHub。

### 提需求

> 「TOKENICODE 能不能支持会话导出成 markdown？我想存档和 Claude 的对话」

AI 会帮你理清使用场景和期望方案，写成规范的 Feature Request。

### 信息不足时

> 「Her 又崩了」

AI 不会硬猜，会追问关键信息：什么操作触发的？每次都崩还是偶发？然后再整理提交。

---

## 它做了什么

| 步骤 | 说明 |
|------|------|
| **收集** | 从你的自然语言描述（和截图）中提取问题信息 |
| **检测** | 自动获取系统版本、App 版本、CPU 架构 |
| **分析** | 判断类型（Bug / 功能需求 / 问题咨询）和严重程度 |
| **优化** | 把口语化描述转成清晰的技术表达，补全结构 |
| **预览** | 展示完整 Issue 预览，你确认后才提交 |
| **提交** | 通过 `gh` CLI 直接创建 GitHub Issue，返回链接 |

---

## 前置条件

- [GitHub CLI (`gh`)](https://cli.github.com/) 已安装并登录
- 对目标仓库有 Issue 创建权限

## 自定义项目

Skill 内置了项目注册表，默认包含 Her-Desktop 和 TOKENICODE。

如果你的团队用其他项目，安装后编辑 `~/.claude/skills/issue-reporter/SKILL.md`，找到「项目注册表」，加一行就行：

```markdown
| 你的项目 | `org/repo-name` | 识别词1, 识别词2 | `package.json` |
```

## License

MIT
