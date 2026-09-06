[English](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-Examples) | [简体中文](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-Examples-zh-CN)

# KubeJS examples

Save the example you need as a UTF-8 `.js` file in `kubejs/client_scripts/`. The English example uses English option titles; the [Chinese page](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-Examples-zh-CN) provides Chinese titles. Titles are literal strings, not automatically translated.

## 1. Original material filter and sort

**Requirement:** the original KubeJS extension API, present in the committed 1.1 source baseline.

```js
// 放入 kubejs/client_scripts，仅增加图鉴选项。
TinkersFilterEvents.register(event => {
  event.materialFilter('pack:has_parts', 'Has available parts',
    view => view.getAvailablePartCount() > 0)
  event.materialSort('pack:part_count', 'Available part count',
    view => view.getAvailablePartCount())
})
```

Open Materials, select the custom filter, then choose the custom part-count sort. This does not remove or change recipes.

## 2. First-batch extensions

**Requirement:** a mod build containing the development extensions. Do not paste this into an older JAR and expect unsupported methods to work.

```js
// 放入 kubejs/client_scripts；需要包含第一批扩展接口的开发版本。
TinkersFilterEvents.register(event => {
  // 同分类任意满足；同时选择两项时包含两个等级范围。
  event.filterCategory('materials', 'pack:stage', 'Progression stage', 'any')
  event.materialFilter('pack:stage', 'pack:early', 'Material level 0–2',
    view => view.getMaterialLevel() <= 2)
  event.materialFilter('pack:stage', 'pack:late', 'Material level 3 or higher',
    view => view.getMaterialLevel() >= 3)

  // 同分类全部满足；读取已有配方索引，不添加特定附属模组兼容。
  event.filterCategory('parts', 'pack:crafting', 'Processing requirements', 'all')
  event.partFilter('pack:crafting', 'pack:part_builder', 'Part Builder available',
    view => view.getProductionMethods().contains('part_builder'))
  event.partFilter('pack:crafting', 'pack:has_traits', 'Has material traits',
    view => !view.getTraitIds().isEmpty())

  // 没有此词条时返回空值，无论升降序都排在末尾。
  event.partSort('pack:jagged_level', 'Jagged level',
    view => view.getTraitLevels().get('tconstruct:jagged'))

  // 区分词条来自工具固有定义，还是来自材料。
  event.filterCategory('modifiers', 'pack:source', 'Trait sources', 'any')
  event.modifierFilter('pack:source', 'pack:from_materials', 'Also from materials',
    view => !view.getSourceMaterials().isEmpty())
  event.modifierFilter('pack:source', 'pack:from_tools', 'Also innate to tools',
    view => !view.getSourceTools().isEmpty())
  event.modifierSort('pack:tool_count', 'Applicable tool categories',
    view => view.getToolCategories().size())

  // 全词条页包含没有强化配方的条目，不改变其实际获取方式。
  event.filterCategory('traits', 'pack:recipe', 'Modifier recipes', 'any')
  event.traitFilter('pack:recipe', 'pack:with_recipe', 'Has modifier recipe',
    view => view.hasModifierRecipe())
  event.traitFilter('pack:recipe', 'pack:without_recipe', 'No modifier recipe',
    view => !view.hasModifierRecipe())
  event.traitSort('pack:name', 'Trait name', view => view.getName())

  // 接口允许任何命名空间；此示例只保留锋利的攻击分类，不修改效果。
  event.traitCategories('tconstruct:sharpness', ['attack'])
})
```

This example illustrates selection rules; “Progression stage” does **not** query a player's unlocked stages or lock crafting. The `pack:` IDs identify script definitions, not required registry entries.

The `tconstruct:` IDs in the example come from the verified Tinkers implementation. When adapting it to another mod, first obtain that mod's actual full trait ID; do not use a translated name as an ID.

## Check the result

1. Materials: select both stage ranges. ANY includes both ranges.
2. Parts: select both processing options. ALL requires both conditions.
3. Add a filter in a different category. Categories still combine with AND.
4. Inspect modifier and trait custom sorts; confirm direction and missing values.
5. Confirm that innate tool sources are not confused with tools that merely accept an upgrade.
6. Remove the script and restart to confirm script-defined options disappear and built-in classification returns.

The source example was exercised by automated regression tests for both supported versions. The translated Wiki snippets preserve those API calls; visual behavior in your pack still needs an in-game check.

---

[Wiki home](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Home) · [Report an issue](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues)
