# Unreal Engine Skills

## 技能职责与触发边界

- **`ue5-architecture`（项目专属架构规范，非 Epic 官方）**：用于 Content 目录规划与资产归类、新系统规划、Actor/Component/Subsystem 职责边界、跨系统通信、数据驱动、Object Pooling、资源依赖、Blueprint → C++ 迁移与架构 Review（C++ 与纯 Blueprint 项目均适用）。普通语法解释、单点 Bug 修复、简单属性修改、仅添加日志时不自动触发；默认只读 `SKILL.md`，按任务读取对应 `references/`。
  - **新增 C++ 模块属于项目级决策**：先说明理由和成本，经用户确认后再执行；任何任务都不得顺带新增。
- **`ue5-epic-cpp-standard`（Epic Games UE 5.9 C++ Coding Standard + 资产命名指南）**：用于编写、修改、重构、Debug、Review 或解释 UE C++，以及规划/命名/审查 UE Content 资产。不涉及资产命名的纯 Blueprint 节点配置或美术调整不自动触发；仅对新增和本次改动的代码（及改动行附近）应用规范，不做全量整改；默认只读 `SKILL.md`，有争议时按行号索引读 `references/Epic_CPP_Coding_Standard.md` 原文，纯资产命名任务读 `references/asset-naming-guide.md` 且不套用 C++ 工作流或自动批量重命名已有资产。

## 协作规则

- **先设计后编码**：既涉及架构又要写 C++ 时，先按 `ue5-architecture` 确定方案，再按 `ue5-epic-cpp-standard` 编写代码。
- **职责分工**：职责划分、通信、数据组织、Content 目录与 C++/BP 分工以 `ue5-architecture` 为准；C++ 编码风格与资产命名以 `ue5-epic-cpp-standard` 为准；断言、日志、失败可见性策略以 `ue5-architecture/references/ue5-implementation.md` 为准（项目约定）。
- **Review 顺序**：正确性、编译、UObject 生命周期 → 架构问题（职责、依赖方向、配置与运行时状态分离）→ Coding Standard。
- **验证要求**：修改后执行与改动相关且可用的编译与测试；无法验证时明确说明。

## 项目约定

- 避免过度设计，不为模式引入不必要抽象（判断标准见 `ue5-architecture`）。
- 优先 UE 原生 API；标准库取舍以 Epic 原文 `Use of standard libraries` 为准。
- 不得将个人偏好或项目约定冒充 Epic 官方规范。
- **面向 C++ 入门者的注释约定**（与 `ue5-epic-cpp-standard` 统一口径）：紧贴 `UCLASS` / `USTRUCT` / `UENUM` / `UPROPERTY` / `UFUNCTION` 的头文件注释保持简洁（供 UHT 生成编辑器/蓝图 ToolTip，只写职责与契约）；面向 C++ 入门读者的详细解释性注释（重点解释 UE 反射宏作用、对象生命周期/GC 所有权、关键 API 机制与设计意图）写在 `.cpp` 实现体内或头文件 `//~`（UHT 忽略）中，不写逐行复述基础语法的废话注释。

## 规范优先级

编译器 / UHT / UBT 技术约束不参与排序；冲突时说明原因并给出替代方案。其余按顺序：

1. 用户当前任务的明确要求
2. 项目专属规范与架构约定（`ue5-architecture` 及 `ue5-epic-cpp-standard` 标明的“项目约定”）
3. Epic C++ Coding Standard（`ue5-epic-cpp-standard` 原文摘要）
4. 其他通用 C++ 实践

资产命名及 Content 目录指南属于独立推荐资料，应在用户明确要求和项目已有约定下使用；存在真实冲突时明确指出并给出方案。

## 实践改进上报与持续迭代闭环

- 在架构设计、C++ 编写/Review、BP → C++ 迁移或资产规划实践中，若发现 `ue5-architecture`、`ue5-epic-cpp-standard`、其 `references/` 文档或本规则存在版本偏差、规则冲突、知识缺口、流程绕路或值得沉淀的新实测坑点，必须在回复末尾单列 `## Skill 与工具流程改进建议` 小节简明上报（与 `antigravity-aura` 共用同一小节，无真实问题时不凑数），写明类型、涉及文件/章节、实测依据与可落地改法。
- **闭环流程**：对于**已实测确认的新坑点、版本偏差与文档缺口**，默认**无需先确认**，直接按「先备份原文件（`D:\02 GameDev\03_Backup\Aura\<月份>月\<task>\<timestamp>\`）→ 精准落地并做静态校验 → 同步并推送本机 Git 仓库（`Antigravity-UE5-Skills`，公开仓库注意脱敏）→ 在回复末尾汇报落地路径与 Commit → 下次实战复验」自动闭环执行；涉及规则大改、结构性重构或增删规范条目时仍先上报待用户确认。
