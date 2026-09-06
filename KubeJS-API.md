[English](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-API) | [简体中文](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-API-zh-CN)

# KubeJS API reference

> This reference describes the development implementation for both supported Forge versions. “Baseline” means present in the committed 1.1 source; “Dev” does not imply availability in a published JAR.

## Registration methods

All methods below are called on `event` inside `TinkersFilterEvents.register`.

| Method | Arguments | Status |
|---|---|---|
| `materialFilter`, `partFilter` | `id, title, predicate` | Baseline |
| `materialFilter`, `partFilter` | `category, id, title, predicate` | Dev |
| `modifierFilter`, `traitFilter` | `id, title, predicate` or `category, id, title, predicate` | Dev |
| `materialSort`, `partSort` | `id, title, valueGetter` | Baseline |
| `modifierSort`, `traitSort` | `id, title, valueGetter` | Dev |
| `filterCategory` | `page, id, title, mode` | Dev |
| `traitCategories` | `modifierId, categories` | Dev |

### IDs, categories, and values

- `page`: exactly `materials`, `parts`, `modifiers`, or `traits`.
- `mode`: `any` or `all`. Categories are combined with AND; an unselected category does not restrict results.
- Category, filter, and sort IDs must be nonblank. Use a prefix such as `pack:` to avoid collisions.
- A category must be registered, but it may be registered before or after its filters. An option referencing an unregistered category is skipped and logged.
- Three-argument filters use the reserved `custom` category, with ALL by default. Explicitly registering `custom` changes that category's title and rule. Other script categories do not replace built-in categories.
- Filter IDs are unique per page: a later definition with the same ID replaces the earlier one, even if its category differs. Sort IDs follow the same per-page rule.
- Category order follows the first effective filter using each category. Empty categories are hidden.
- `title` is a display string; a blank title falls back to the ID. Dynamic translation-key titles are not part of this API.
- A predicate returns a boolean. A sort getter returns a finite number, string, or `null`. Missing values stay last; numeric values default to descending and text values to ascending. Multi-key comparators are not exposed.

## Shared entry view

| Method | Result |
|---|---|
| `getId()` | Entry ID |
| `getName()` | Display name |
| `getMaterialLevel()` | Material level; not an installed modifier level |
| `getTraitNames()` | Trait-name list |
| `getTraitDescriptions()` | Trait-description list |
| `getAttributeValues()` | Attribute key → numeric value |
| `getAttributeTexts()` | Attribute key → display text |
| `getTraitIds()` — Dev | Read-only set of material trait IDs |
| `getTraitLevels()` — Dev | Read-only map of full trait ID → integer level |

For a **part**, the ID/level index uses Tinkers' traits for that material and part-stat type. A specialized definition replaces the default; the default is not added back in.

For a **material**, the index aggregates the default definition and its available parts, taking the highest level for repeated trait IDs, not their sum. It does not represent an assembled tool's total trait levels.

Modifier/trait catalog entries are not installed tool instances. Their material-trait indexes are empty; use `getId()` for the entry's own modifier ID.

## Material view

| Method | Meaning |
|---|---|
| `getDefaultSortOrder()` | Material's default ordering value |
| `getAvailablePartCount()` | Number of available parts |
| `getMaterialDisplayItem()` | Display item stack |
| `getProductionMethods()` — Dev | Set of recognized production-method IDs across available parts |

## Part view

| Method | Meaning |
|---|---|
| `getMaterialId()`, `getMaterialName()` | Material identity |
| `getPartId()` | Part item ID |
| `getPartType()`, `getPartTypeName()` | Part-type ID and display name |
| `getMaterializedItem()` | Part item stack with its material |
| `getToolCategories()` | Tool ID → name for tools that can be assembled using this part |
| `getProductionMethods()` — Dev | Set of recognized production-method IDs for this materialized part |

Production IDs: `part_builder`, `casting`, `composite_casting`, `unknown`. A material's union does not mean every one of its parts supports every listed method.

## Modifier / trait view — Dev callbacks

Both pages pass a `ModifierView`; the registration method decides which page gets the filter or sort.

| Method | Meaning |
|---|---|
| `hasModifierRecipe()` | Whether a displayable modifier recipe exists |
| `getEffectCategories()` | Effective classification-ID list after script overrides |
| `getSlotCategories()` | Slot category ID → title |
| `getToolCategories()` | Applicable-tool category ID → title |
| `getModifierDescriptions()` | Modifier description strings |
| `getRecipeTools()` | Display stacks for applicable recipe tools |
| `getRecipeVariants()` | Recipe-variant list; each variant's `inputSlots()` is a list of slots, each containing candidate item stacks |
| `getSourceMaterials()` | Material entries carrying this trait |
| `getSourceParts()` | Materialized-part entries carrying this trait |
| `getSourceTools()` | Tools whose own definitions provide the trait; excludes material-derived traits and later upgrades |

Source material/part entries expose shared entry methods. Collections are read-only Java collections; use methods such as `isEmpty()`, `size()`, `contains()`, and `get()`. Item stacks are returned as copies; changing a display stack cannot change the real recipe.

## Trait classification override — Dev

`traitCategories(modifierId, categories)` changes display classification, not gameplay effects.

- Supply a full resource ID; any mod namespace is allowed. An absent ID does not create a modifier.
- Accepted categories: `attack`, `defense`, `resource`, `other`.
- Multiple values are allowed and deduplicated. If an explicit category accompanies `other`, `other` is removed. An empty list means `other`.
- A script assignment replaces that trait's built-in classification. Without an assignment, the current Minecraft version's built-in classification is used.
- An invalid category causes an error instead of silently falling back.
- To add labels such as “Ranged” or “Mining,” use `filterCategory` plus `traitFilter`; this method only changes the four built-in classifications.

---

[Wiki home](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Home) · [Report an issue](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues)
