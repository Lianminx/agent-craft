# Agent Authoring Skills

面向 Agent Skill 编写与 Tool 设计的两套可复用指导。以中文编写，采用标准 `SKILL.md` 与包内相对路径；包含模板、按需参考资料和评审清单。

## 包含的 Skills

| Skill | 用途 | 入口 |
| --- | --- | --- |
| `skill-authoring-guide` | 将流程、知识和执行经验整理为 Skill，覆盖触发条件、文件组织、验证与维护 | [SKILL.md](skills/skill-authoring-guide/SKILL.md) |
| `tool-authoring-guide` | 设计、实现与评审 Agent Tool，覆盖描述、Schema、可靠性、返回结果与评测 | [SKILL.md](skills/tool-authoring-guide/SKILL.md) |

两者分工：Skill 告诉 Agent 如何完成任务；Tool 提供可正确调用和恢复的执行能力；Reference 保存按需加载的专业知识。可以分别安装，也可以一起使用。

## 安装

下载仓库，或克隆：

```sh
git clone https://github.com/Lianminx/agent-authoring-skills.git
```

把 `skills/` 下需要的完整子目录复制到目标宿主的技能目录，保留包内结构。Codex 的个人目录为 `$CODEX_HOME/skills`，未设置时为 `~/.codex/skills`。例如：

```text
~/.codex/skills/
├── skill-authoring-guide/
│   ├── SKILL.md
│   └── ...
└── tool-authoring-guide/
    ├── SKILL.md
    └── ...
```

其他支持 Agent Skills 的宿主按自己的技能发现路径安装；`agents/openai.yaml` 是可选的 Codex UI 适配。工具权限、模型特性和凭据不会随文件自动获得。

## 使用示例

```text
使用 $skill-authoring-guide，把这份工作流程整理成可复用的 Skill，检查触发条件、执行步骤和验收规则。

使用 $tool-authoring-guide，评审这个 MCP 工具的描述、参数契约、错误恢复和分页结果语义。
```

## 文件与验证

核心步骤在 `SKILL.md`；长规范和示例在 `references/`；可复制模板在 `assets/`。按需加载，不需要在每次任务里读取整套资料。

初版已完成 Skill 格式、相对链接、UI 配置和数据样例检查；Tool 的 JSON Schema 示例还验证了有效输入与若干无效边界。评估用例是起步示例，未运行真实 Agent 的自动选择评测，亦未声明跨宿主兼容已验收。

## 来源

依据以下用户指定资料提炼，并补充可执行模板和自检清单：

- [Skills 规范以及进化指南](https://youmind.com/boards/019ed39d-ee4f-7035-be17-c4c1f35427a2?tab=file&file-id=01a1d3d2-4050-7c0c-8afa-c8a31af607ce)
- [tools 实现的最佳实践](https://youmind.com/boards/019ed39d-ee4f-7035-be17-c4c1f35427a2?tab=file&file-id=01a221b2-8ae6-7017-b8d8-cd07b96bcfe3)
- [Agent Skills 格式规范](https://agentskills.io/specification)

来源文档可能需要登录。仓库自包含可用，不依赖读取源链接；没有收录原文副本、截图、账号凭据或私人 Trace。官方格式、原文团队建议和本包的适配补充分开标注，详见各 Skill 的来源说明。
