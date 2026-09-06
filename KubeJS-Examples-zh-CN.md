[English](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-Examples) | [简体中文](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-Examples-zh-CN)

# KubeJS 脚本示例

将所需示例保存为 UTF-8 `.js` 文件，放入 `kubejs/client_scripts/`。本页使用中文选项标题，[英文页](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-Examples)提供英文标题。脚本标题是固定文本，不会随游戏语言自动翻译。

## 1. 原有材料筛选与排序

**要求：** 已提交的 1.1 源码基线中提供的原有 KubeJS 扩展接口。

```js
// 放入 kubejs/client_scripts，仅增加图鉴选项。
TinkersFilterEvents.register(event => {
  event.materialFilter('pack:has_parts', '至少可制作一个部件',
    view => view.getAvailablePartCount() > 0)
  event.materialSort('pack:part_count', '可用部件数量',
    view => view.getAvailablePartCount())
})
```

打开匠魂材料页，选择自定义筛选，再选择可用部件数量排序。此操作不会删除或修改配方。

## 2. 第一批扩展

**要求：** 模组文件包含开发新增接口。旧 JAR 不会因为粘贴示例而自动获得尚未实现的方法。

```js
// 放入 kubejs/client_scripts；需要包含第一批扩展接口的开发版本。
TinkersFilterEvents.register(event => {
  // 同分类任意满足；同时选择两项时包含两个等级范围。
  event.filterCategory('materials', 'pack:stage', '发展阶段', 'any')
  event.materialFilter('pack:stage', 'pack:early', '材料等级 0–2',
    view => view.getMaterialLevel() <= 2)
  event.materialFilter('pack:stage', 'pack:late', '材料等级 3 及以上',
    view => view.getMaterialLevel() >= 3)

  // 同分类全部满足；读取已有配方索引，不添加特定附属模组兼容。
  event.filterCategory('parts', 'pack:crafting', '加工条件', 'all')
  event.partFilter('pack:crafting', 'pack:part_builder', '可在部件加工台制作',
    view => view.getProductionMethods().contains('part_builder'))
  event.partFilter('pack:crafting', 'pack:has_traits', '具有材料词条',
    view => !view.getTraitIds().isEmpty())

  // 没有此词条时返回空值，无论升降序都排在末尾。
  event.partSort('pack:jagged_level', '锯齿等级',
    view => view.getTraitLevels().get('tconstruct:jagged'))

  // 区分词条来自工具固有定义，还是来自材料。
  event.filterCategory('modifiers', 'pack:source', '词条来源', 'any')
  event.modifierFilter('pack:source', 'pack:from_materials', '也来自材料',
    view => !view.getSourceMaterials().isEmpty())
  event.modifierFilter('pack:source', 'pack:from_tools', '也来自工具固有词条',
    view => !view.getSourceTools().isEmpty())
  event.modifierSort('pack:tool_count', '适用工具种类',
    view => view.getToolCategories().size())

  // 全词条页包含没有强化配方的条目，不改变其实际获取方式。
  event.filterCategory('traits', 'pack:recipe', '强化配方', 'any')
  event.traitFilter('pack:recipe', 'pack:with_recipe', '有强化配方',
    view => view.hasModifierRecipe())
  event.traitFilter('pack:recipe', 'pack:without_recipe', '无强化配方',
    view => !view.hasModifierRecipe())
  event.traitSort('pack:name', '按词条名称', view => view.getName())

  // 接口允许任何命名空间；此示例只保留锋利的攻击分类，不修改效果。
  event.traitCategories('tconstruct:sharpness', ['attack'])
})
```

此示例用于说明筛选组合规则：“发展阶段”**不会**读取玩家解锁进度，也不会锁定制作。`pack:` ID 用于标识脚本定义，不要求注册同名游戏内容。

示例中的 `tconstruct:` ID 来自已核对的匠魂实现。改为其他模组的词条时，请先确认真实完整 ID，不能把汉化名称当作 ID。

## 检查效果

1. 材料页：同时选择两个发展阶段，应按 ANY 包含两个等级范围。
2. 部件页：同时选择两个加工条件，应按 ALL 同时满足。
3. 再选择另一个分类的条件，不同分类仍然取交集。
4. 检查强化与词条的自定义排序、升降序及空值位置。
5. 确认工具固有词条来源没有与仅能接受强化的工具混淆。
6. 移除脚本并重启，确认脚本选项消失，效果归类恢复为内置定义。

源码示例已在两个受支持版本中经过自动化回归测试。Wiki 中译文保留相同接口调用；你的整合包内的视觉表现仍需实际进入游戏检查。

---

[返回首页](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Home-zh-CN) · [问题反馈](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues)
