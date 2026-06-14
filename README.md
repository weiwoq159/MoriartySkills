# MoriartySkills

这是一个面向 Claude / Codex 等 Agent 使用的多 skill 集合仓库。仓库内每个一级子目录都是一个独立 skill，用于在小说设定维护、世界观边界检查和正文润色等场景中提供明确的工作规则。

本仓库只保存 skill 说明与使用约定，不引入运行时依赖，也不包含自动安装脚本。

## 项目用途

- 集中管理多个可复用的写作与设定类 skill。
- 为 HP 同人、HP × DNF 融合设定和中文网文正文润色提供稳定的职责边界。
- 方便在 Claude、Codex 或其他支持本地 skill 的 Agent 环境中按需安装和启用。

## 当前包含的 skills

| Skill | 职责简介 |
| --- | --- |
| `hp-dnf-fanfic-editor` | 维护《哈利波特》世界观下融合 DNF 女战斗法师设定的同人小说项目，重点处理战斗法师能力体系、卢克版本边界、圣耀救赎战矛、炫纹、贝亚娜、战力平衡和长期连载可写性。 |
| `hp-wizarding-world-consultant` | 检查 HP / Wizarding World 世界观边界，区分七本原著、电影表现、神奇动物系列、Pottermore / Wizarding World 衍生资料、合理同人推断和用户私设。 |
| `webnovel-style-polisher` | 负责中文网文正文表达层面的润色和“去 AI 味”，让草稿、片段、大纲扩写稿或 AI 初稿更自然，但不改动世界观、能力体系、人物关系和剧情事实。 |

## 推荐安装方式

推荐按单个 skill 目录安装，而不是把整个仓库作为一个 skill 安装。

### Codex

将需要使用的 skill 子目录复制或软链接到 Codex 的本地 skills 目录中，例如：

```text
~/.codex/skills/hp-dnf-fanfic-editor
~/.codex/skills/hp-wizarding-world-consultant
~/.codex/skills/webnovel-style-polisher
```

如果你的 Codex 环境使用了其他自定义 skills 路径，请以实际配置为准。

### Claude

将需要使用的 skill 子目录复制到 Claude 支持的本地 skills 目录中，并确保每个目录内保留原有 `SKILL.md`。

建议只安装当前任务需要的 skill，避免多个职责相近的 skill 同时触发造成边界不清。

## 推荐使用方式

- 讨论 HP 正史、魔法规则、角色行为、资料层级时，优先使用 `hp-wizarding-world-consultant`。
- 讨论 HP × DNF、女战斗法师、圣耀救赎战矛、炫纹、贝亚娜、卢克版本能力边界时，使用 `hp-dnf-fanfic-editor`。
- 已有正文、草稿、对白、战斗片段、大纲扩写稿需要润色时，使用 `webnovel-style-polisher`。
- 同一问题同时涉及世界观和正文表达时，建议先用世界观相关 skill 确认设定成立，再用 `webnovel-style-polisher` 润色正文。

## 目录结构

```text
MoriartySkills/
├─ LICENSE
├─ README.md
├─ hp-dnf-fanfic-editor/
│  ├─ README.md
│  └─ SKILL.md
├─ hp-wizarding-world-consultant/
│  ├─ README.md
│  └─ SKILL.md
└─ webnovel-style-polisher/
   ├─ README.md
   └─ SKILL.md
```

## 维护原则

- `SKILL.md` 是每个 skill 的核心规则文件，修改前应确认不会破坏既有职责边界。
- README 只用于说明用途、安装方式和使用边界，不承载核心设定。
- 小说设定、世界观规则、能力体系和剧情边界应继续以对应 skill 的 `SKILL.md` 为准。
