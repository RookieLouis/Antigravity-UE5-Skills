# Blueprint → C++ 迁移

适用：把现有 Blueprint 系统（包括第三方 BP 框架）的权威逻辑和数据类型逐步下沉到 C++。前提是项目已有 C++ 模块；没有时按 SKILL.md 第 1 步先征得用户确认。

## 原则

- **保留资产，换父类**：为 BP 新建 C++ 基类，再把 BP Reparent 到它，而不是删除重建；关卡实例、DataAsset 引用和 BP 子类因此得以保留。
- **一次只迁一个单元**：一个 Component，或一组 struct/enum。每一步都能编译、能跑 PIE、能单独回滚。
- **先迁被依赖的类型**：C++ 无法把 UserDefinedStruct / UserDefinedEnum 当作类型使用，所以先迁 struct/enum，再迁 Component，最后迁 Character、Ability 等上层类型。
- **对 Blueprint 的接口保持不变**：函数名、参数、Event Dispatcher 名称不变；必须改名时用 CoreRedirects。

## 步骤

1. 用 Reference Viewer 列出迁移单元的所有引用者，记录 BP 中对它的调用、变量读写和事件绑定。
2. 编写 C++ 基类或类型，按 [balancing-cpp-blueprint.md](balancing-cpp-blueprint.md) 的暴露规则设置 `UPROPERTY` / `UFUNCTION`。
3. 把 BP Reparent 到 C++ 基类，逐个用 C++ 成员替换 BP 变量和函数，再删除 BP 中的旧定义。
4. 打开并编译所有引用者，修复断开的节点。
5. PIE 回归：覆盖该单元相关的核心用例，以及存档加载。

## 风险点

- **同名冲突**：C++ 父类新增的属性或函数与 BP 子类已有成员同名时会冲突。迁移前规划命名，替换后检查所有引用。
- **UserDefinedStruct / UserDefinedEnum 换成 native 类型**：引用它们的 BP、DataTable、DataAsset 中已保存的值不会自动对应到新类型，可能丢失默认值和配置。先在少量资产上确认数据完整，再批量替换；替换前提交版本控制。
- **CoreRedirects**：类、属性、函数、struct、enum 改名或移动时，在 `Config/DefaultEngine.ini` 的 `[CoreRedirects]` 段添加对应条目，重新保存引用资产后确认生效。
- **第三方框架**：直接修改 Vendor BP 后无法再直接合并上游更新；记录被修改的资产清单。
- **存档兼容**：涉及 SaveGame 中的类型或字段时，验证旧存档仍能加载。

## 项目实测（UE 5.8，项目约定，非 Epic 原文）

以下来自本项目 Attributes 第一、二阶段迁移；升级引擎版本后需重新核实。

- **UserDefinedStruct → USTRUCT**：`StructRedirects` 未生效，改用 `ObjectRedirects`；旧成员名带 GUID 后缀，用 `PropertyRedirects` 映射到新成员名，结构体节点引脚才能匹配。
- **UserDefinedEnum → UENUM**：用 `EnumRedirects` + `ValueChanges`；原生枚举按旧枚举的**数值**排列，不按显示顺序。
- **默认值与精度**：原生类型的默认值必须与旧 UDS 一致；旧成员为 real/double 时 C++ 用 `double`。
- **编译加载**：新增反射类型不要依赖 Live Coding，关闭编辑器完整编译后再重启。
- **Tick**：BP 组件改挂到自身不 Tick 的原生中间父类后，该父类 UCLASS 需加 `meta=(ChildCanTick)`，否则 BP 子类的 Event Tick 会被禁用。
- **删除旧 UDS**：关闭编辑器后离线删除；5.8 中用 Python 删除可能崩溃。
- **快照范围**：迁移前后的快照除 BP 变量和默认值外，还要覆盖蒙太奇中的 AnimNotify 实例、关卡 Actor 实例和 Widget 树控件。

## 项目实测（UE 5.9 增量，项目约定，非 Epic 原文）

以下来自 UE 5.9 实战迁移与回归验证，面向 UE 5.9+ 项目迁移时重点核实：

- **Cascade 粒子模块拆分（`CascadeRuntime`）**：UE 5.9 已将旧 Cascade（`Particles/ParticleSystem.h`、`UParticleSystem`、`SpawnEmitterAtLocation/Attached`）从 `Engine` 拆分到内置模块 `CascadeRuntime`。BP → C++ 迁移涉及旧 Cascade 粒子特效时，须在 `.Build.cs` 的 `PublicDependencyModuleNames` 中添加 `"CascadeRuntime"`，并改用 `#include "CascadeFunctionLibrary.h"` + `UCascadeFunctionLibrary::SpawnEmitter*`（而非 `UGameplayStatics::SpawnEmitter*`）。
- **`USaveGame` 重命名与 `[CoreRedirects]` 避坑**：`UGameplayStatics::LoadGameFromMemory` 读取 `.sav` 头部 `SaveGameClassName` 时直接走 `UClass::TryFindTypeSlow` / `LoadObject`，**不会自动查询 `[CoreRedirects]`**。重命名或迁移 C++ `USaveGame` 子类后，应在自定义存档加载入口先读 `.sav` 头部类名，再通过 `FCoreRedirects::GetRedirectedName(ECoreRedirectFlags::Type_Class, FCoreRedirectObjectName(OldClassName))` 解析目标 `UClass`，反序列化成功后再静默回写升级 `.sav`，避免既有存档失效。
- **C++ `uint8` / `UENUM` 桥接蓝图 `UserDefinedEnum`**：历史上增删过条目的 `UserDefinedEnum`，其内部名 `NewEnumeratorN` 后缀常与底层 `uint8` 索引不一致（例如 `0 = NewEnumerator1`、`1 = NewEnumerator0`）。任何跨 C++/BP 的枚举或字节互操作前，必须先实查该枚举的真实 `index / value / displayName` 映射表，禁止凭 `NewEnumeratorN` 编号猜测。
- **UE 5.9 Reparent 零冲突原则与 `UDataAsset` 嵌套 `USTRUCT` 可编辑性**：
  1. 为既有含大量 SCS 组件的蓝图（如角色、武器、拾取物）编写 C++ 父类时，构造函数不要重复 `CreateDefaultSubobject` 与既有蓝图 SCS 同名或同职责的 Mesh/Camera/Socket，改为在 `BeginPlay()` 自动发现并缓存既有组件（同时提供显式注册接口），可实现无损 Reparent。
  2. `UDataAsset` / `UPrimaryDataAsset` 本身是资产实例而非蓝图 CDO；其内嵌配置 `USTRUCT` 的字段若标为 `EditDefaultsOnly`，在 Python 脚本构造结构体实例写入时会报 `cannot be edited on instances`。建议将嵌套 `USTRUCT` 内部字段标为 `EditAnywhere, BlueprintReadOnly`，由外层 `UDataAsset` 属性控制 `EditDefaultsOnly` 或 `EditAnywhere`。
  3. 迁移旧输入映射至 UE 5.9 Enhanced Input 时，Python 批量构建 `UInputMappingContext` 必须同时写入 UE 5.9 新增的 `default_key_mappings`（`InputMappingContextMappingData`），仅写旧 `mappings` 字段会导致运行时映射缺失。
- **依赖倒置拆环与 C++ `UGameInstanceSubsystem` / 多播委托桥接经验（UE 5.9）**：
  1. 用 `UGameInstanceSubsystem` 承载跨关卡数据目录、全局设置变更广播与枪匠/UI 依赖倒置事件（如 `OnSettingsUpdated`、`OnPreviewPartLocationUpdated`）时，建议在子系统类上提供 `UFUNCTION(BlueprintPure, meta=(WorldContext="WorldContextObject")) static UMySubsystem* GetMySubsystem(const UObject* WorldContextObject);` 静态访问器，既便于蓝图图谱与自动化工具无歧义调用，也能以零反向硬引用切断 UI ↔ 玩法/拾取物循环依赖。
  2. 将蓝图自定义事件迁移到 C++ `DECLARE_DYNAMIC_MULTICAST_DELEGATE`（含 `const FHitResult&` / `const FText&` 参数）时，需同步将蓝图回调参数切为 `const by ref`（对 `const FText&` 优先使用带 `bPassByReference + bIsConst` 的函数图避免 `No value will be returned by reference` 编译警告）；当原事件与绑定节点分处不同子图时，按「解绑旧委托 → 改签名 → 绑定新委托」三步推进。
  3. 对高扇入 `BlueprintMacroLibrary` 的交互宏，将输入引脚从具体蓝图角色类（`Player_BP`）放宽为 C++ 基类（如 `AFPSPlayerCharacter`），再通过 C++ `UPlayerHUDWidget` 的 `BlueprintNativeEvent` 转发展示，可零改动兼容全部现有调用方并一举将该宏库移出强连通依赖环（SCC）。

## 验收

- 所有引用者编译无错误。
- 迁移前后，同一组 PIE 用例的行为一致。
- 这一步迁移可以在版本控制中单独回滚。
