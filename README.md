# Antigravity-UE5-Skills

[简体中文](#中文说明) · [English](#english)

## 中文说明

**Antigravity-UE5-Skills** 是一个面向 [Google Antigravity](https://antigravity.google/) 的全局/工作区插件包，将 [RookieLouis/ue5-skills](https://github.com/RookieLouis/ue5-skills) 封装为可直接启停的 Antigravity 原生插件，整合了 **UE5 Gameplay 架构设计**、**Epic UE 5.9 C++ 编码规范与资产命名** 两项核心技能，以及配套的常驻协作规则（`rules/AGENTS.md`）。

可与 [Antigravity-Aura](https://github.com/RookieLouis/Antigravity-Aura) 独立并行使用：`Antigravity-Aura` 负责本地 UE 编辑器 / MCP 工具链连接与操作红线，`Antigravity-UE5-Skills` 专注 Gameplay 架构设计、目录规划与 C++ 代码质量，互不覆盖、按需开关。

### 包含内容

| 组件 | 路径 | 说明 |
| --- | --- | --- |
| `ue5-architecture` | [skills/ue5-architecture/SKILL.md](skills/ue5-architecture/SKILL.md) | UE5 C++ / 纯 Blueprint 项目的 Gameplay 架构设计、组件职责边界、跨系统通信、数据驱动、Object Pooling、Blueprint → C++ 迁移与 Content 目录规划（含 11 份按需加载 `references/`）。 |
| `ue5-epic-cpp-standard` | [skills/ue5-epic-cpp-standard/SKILL.md](skills/ue5-epic-cpp-standard/SKILL.md) | 按 Epic UE 5.9 C++ Coding Standard 编写、重构、Debug 与 Review UE C++，附带原文行号索引与 Content 资产命名指南（含 `Epic_CPP_Coding_Standard.md` 原文快照与 `asset-naming-guide.md`）。 |
| 协作与优先级规则 | [rules/AGENTS.md](rules/AGENTS.md) | 插件启用时自动生效：定义最佳实践原则、技能触发边界、先设计后编码协作流程、项目约定、1–4 级规范优先级与实践改进持续迭代闭环。 |

### 安装到 Antigravity

#### 方式一：全局安装（对所有工作区生效）

Windows PowerShell：

```powershell
git clone https://github.com/RookieLouis/Antigravity-UE5-Skills.git "$HOME\.gemini\config\plugins\antigravity-ue5-skills"
```

macOS / Linux：

```bash
git clone https://github.com/RookieLouis/Antigravity-UE5-Skills.git ~/.gemini/config/plugins/antigravity-ue5-skills
```

#### 方式二：工作区安装（仅对当前 UE5 项目生效）

```powershell
git clone https://github.com/RookieLouis/Antigravity-UE5-Skills.git ".agents\plugins\antigravity-ue5-skills"
```

安装完成后，Antigravity 会自动发现并默认启用该插件，可在 **Customizations / Plugins** 页面一键开关；所有技能与规则从下一轮对话开始生效。在非 UE 项目中关闭该插件即可同时卸载技能与常驻规则，不占用上下文。

### 自定义说明

- [rules/AGENTS.md](rules/AGENTS.md) 中的项目约定（例如「优先采用详细注释（用户 C++ 刚入门）」）面向作者当前开发偏好，团队或个人使用时可按需调整。
- 插件默认内置中文版技能（保留 UE 英文技术术语及英文版 Epic 原文快照）。如需纯英文版技能，可从上游仓库 [RookieLouis/ue5-skills/tree/main/en](https://github.com/RookieLouis/ue5-skills/tree/main/en) 替换 `skills/` 目录，并用上游根目录的 `AGENTS.md` 替换 `rules/AGENTS.md`。

### 目录结构

```text
Antigravity-UE5-Skills/
├── plugin.json
├── README.md
├── LICENSE
├── .gitignore
├── assets/
│   └── logo.svg
├── rules/
│   └── AGENTS.md
└── skills/
    ├── ue5-architecture/
    │   ├── SKILL.md
    │   └── references/
    └── ue5-epic-cpp-standard/
        ├── SKILL.md
        └── references/
```

---

## English

**Antigravity-UE5-Skills** is a native [Google Antigravity](https://antigravity.google/) plugin packaging [RookieLouis/ue5-skills](https://github.com/RookieLouis/ue5-skills) as a single toggleable bundle. It ships two Unreal Engine 5 skills together with an always-on `rules/AGENTS.md` defining collaboration boundaries, project conventions, and rule precedence:

- **`ue5-architecture`**: Gameplay architecture design, refactor, and review for both C++ and Blueprint-only UE5 projects — covering Actor/Component/Subsystem responsibilities, communication patterns, data-driven design, C++/Blueprint boundaries, BP-to-C++ migration, and Content directory organization.
- **`ue5-epic-cpp-standard`**: UE C++ authoring and code review anchored to the Epic UE 5.9 C++ Coding Standard (with line-indexed lookup into the bundled verbatim reference snapshot) plus a Content asset naming guide.
- **`rules/AGENTS.md`**: Active whenever the plugin is enabled; enforces design-before-code collaboration, trigger boundaries, anti-overengineering rules, and rule priority.

Designed to work cleanly alongside [Antigravity-Aura](https://github.com/RookieLouis/Antigravity-Aura) with an independent lifecycle.

### Installation

Clone into Antigravity's global plugins directory (applies to all workspaces):

```bash
git clone https://github.com/RookieLouis/Antigravity-UE5-Skills.git ~/.gemini/config/plugins/antigravity-ue5-skills
```

Or install per-workspace at `.agents/plugins/antigravity-ue5-skills`.

> **Language note**: The default bundled skills and `rules/AGENTS.md` are in Simplified Chinese (keeping Unreal Engine terminology and the Epic C++ Coding Standard snapshot in English). For pure English skills, replace `skills/` with [`en/`](https://github.com/RookieLouis/ue5-skills/tree/main/en) and `rules/AGENTS.md` with [`AGENTS.md`](https://github.com/RookieLouis/ue5-skills/blob/main/AGENTS.md) from [RookieLouis/ue5-skills](https://github.com/RookieLouis/ue5-skills).

---

## Attribution & License

- Plugin packaging, rules, and custom skill content are licensed under the **MIT License** — see [LICENSE](LICENSE).
- `skills/ue5-epic-cpp-standard/references/Epic_CPP_Coding_Standard.md` is a verbatim reference snapshot of Epic Games' [Unreal Engine 5.9 C++ Coding Standard](https://dev.epicgames.com/documentation/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine?application_version=5.9). All rights to Epic Games' documentation belong to Epic Games, Inc.
- `skills/ue5-architecture/references/balancing-cpp-blueprint.md` references Epic Games' [Balancing Blueprint and C++](https://dev.epicgames.com/documentation/unreal-engine/balancing-blueprint-and-cplusplus?application_version=4.27#architecturenotes) documentation combined with project conventions.
