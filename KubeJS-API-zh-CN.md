[English](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-API) | [简体中文](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-API-zh-CN)

# KubeJS 接口参考

> 本页说明两个受支持 Forge 版本的开发实现。“基线”表示已存在于提交的 1.1 源码中；“开发新增”不表示已有公开发布的 JAR 支持。

## 注册方法

以下方法均在 `TinkersFilterEvents.register` 内通过 `event` 调用。

| 方法 | 参数 | 状态 |
|---|---|---|
| `materialFilter`、`partFilter` | `id, title, predicate` | 基线 |
| `materialFilter`、`partFilter` | `category, id, title, predicate` | 开发新增 |
| `modifierFilter`、`traitFilter` | `id, title, predicate` 或 `category, id, title, predicate` | 开发新增 |
| `materialSort`、`partSort` | `id, title, valueGetter` | 基线 |
| `modifierSort`、`traitSort` | `id, title, valueGetter` | 开发新增 |
| `filterCategory` | `page, id, title, mode` | 开发新增 |
| `traitCategories` | `modifierId, categories` | 开发新增 |

### ID、分类与返回值

- `page` 只接受 `materials`、`parts`、`modifiers`、`traits`。
- `mode` 为 `any`（任意满足）或 `all`（全部满足）。不同分类取交集；未勾选选项的分类不限制结果。
- 分类、筛选、排序 ID 不能为空，建议使用 `pack:` 等自己的前缀，避免冲突。
- 分类必须注册，但与筛选项的注册先后无关。引用未注册分类的选项会被跳过并记录日志。
- 三个参数的筛选入口使用保留分类 `custom`，默认 ALL。主动注册 `custom` 可改变其标题和规则；其他脚本分类不会替换内置分类。
- 筛选 ID 按页面隔离，同页同 ID 后注册覆盖前注册，即使分类不同；排序 ID 同理。
- 分类顺序由首次出现的有效筛选项决定；没有有效选项的分类不显示。
- `title` 是显示文本，空标题回退到 ID。本接口不提供动态语言键标题。
- 谓词返回布尔值；排序返回有限数字、文本或 `null`。空值始终排末尾，数字默认降序，文本默认升序，不提供多关键字比较器。

## 通用条目视图

| 方法 | 返回内容 |
|---|---|
| `getId()` | 条目 ID |
| `getName()` | 显示名称 |
| `getMaterialLevel()` | 材料等级，不是强化安装等级 |
| `getTraitNames()` | 词条名称列表 |
| `getTraitDescriptions()` | 词条介绍列表 |
| `getAttributeValues()` | 属性键 → 数值 |
| `getAttributeTexts()` | 属性键 → 显示文本 |
| `getTraitIds()` — 开发新增 | 只读材料词条 ID 集合 |
| `getTraitLevels()` — 开发新增 | 只读完整词条 ID → 整数等级映射 |

**部件**的 ID/等级索引以匠魂针对该材料与部件属性类型返回的词条为准。专用定义替代默认定义，不会再把默认词条混入。

**材料**的索引汇总默认定义与可用部件定义，同一词条取最高等级，不求和。这不是组装后工具的总词条等级。

强化、词条目录条目不是已经安装词条的工具实例，它们的材料词条索引为空；读取条目自身的强化 ID 请使用 `getId()`。

## 材料视图

| 方法 | 含义 |
|---|---|
| `getDefaultSortOrder()` | 材料默认排序值 |
| `getAvailablePartCount()` | 可用部件数量 |
| `getMaterialDisplayItem()` | 材料展示物品 |
| `getProductionMethods()` — 开发新增 | 所有可用部件已识别制作方式的集合 |

## 部件视图

| 方法 | 含义 |
|---|---|
| `getMaterialId()`、`getMaterialName()` | 材料 ID 与名称 |
| `getPartId()` | 部件物品 ID |
| `getPartType()`、`getPartTypeName()` | 部件类型 ID 与名称 |
| `getMaterializedItem()` | 携带材料信息的部件物品 |
| `getToolCategories()` | 可用此部件组装的工具 ID → 名称 |
| `getProductionMethods()` — 开发新增 | 当前材料化部件已识别制作方式的集合 |

制作方式 ID：`part_builder`、`casting`、`composite_casting`、`unknown`。材料采用并集，不代表它的每个部件都支持列出的每种方式。

## 强化 / 词条视图 — 开发新增回调

两页均向回调传入 `ModifierView`，注册入口决定筛选或排序出现在哪一页。

| 方法 | 含义 |
|---|---|
| `hasModifierRecipe()` | 是否有可展示的强化配方 |
| `getEffectCategories()` | 脚本覆盖后生效的效果分类 ID 列表 |
| `getSlotCategories()` | 槽位分类 ID → 标题 |
| `getToolCategories()` | 适用工具分类 ID → 标题 |
| `getModifierDescriptions()` | 强化介绍文本 |
| `getRecipeTools()` | 强化配方适用工具的展示物品 |
| `getRecipeVariants()` | 配方变体列表；变体的 `inputSlots()` 返回输入槽列表，每槽包含候选物品列表 |
| `getSourceMaterials()` | 带有该词条的材料条目 |
| `getSourceParts()` | 带有该词条的材料化部件条目 |
| `getSourceTools()` | 工具定义本身提供该词条的工具，不包含材料带来的词条或后加的强化 |

来源材料与部件可读取通用条目方法。集合是只读 Java 集合，使用 `isEmpty()`、`size()`、`contains()`、`get()` 等方法。返回的物品是副本，修改展示物品不会改变真实配方。

## 词条效果归类覆盖 — 开发新增

`traitCategories(modifierId, categories)` 只调整展示分类，不改变游戏效果。

- 必须使用完整资源 ID，允许任意模组命名空间；不存在的 ID 不会创建新词条。
- 分类只接受 `attack`、`defense`、`resource`、`other`。
- 可以多选并自动去重。明确分类与 `other` 同时出现时去掉 `other`；空列表归为 `other`。
- 脚本设置覆盖该词条的内置归类；没有设置时使用当前 Minecraft 版本的内置归类。
- 无效分类会报错，不会静默回退。
- 如需“远程”“采矿”等其他标签，请使用 `filterCategory` 配合 `traitFilter`；此接口只调整四个内置分类。

---

[返回首页](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Home-zh-CN) · [问题反馈](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues)
