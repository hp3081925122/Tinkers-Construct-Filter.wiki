[English](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Filtering-and-Sorting) | [简体中文](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Filtering-and-Sorting-zh-CN)

# Filtering and sorting

> **Version note:** the table below describes the development implementation. In the 1.1 source baseline, material-level and part-type multi-selection still uses ALL, and production-method filters are absent.

## Multi-selection

**ANY** means at least one selected option must match. **ALL** means every selected option must match. Different categories are combined with **AND**; an unselected category imposes no restriction.

| Page / category | Rule within the category |
|---|---|
| Materials / material level | ANY |
| Parts / part type | ANY |
| Parts / corresponding tools | ANY |
| Materials and Parts / production method | ANY |
| Traits / Attack, Defense, Resource, Other | ANY |
| Modifiers / slots | ALL |
| Modifiers / applicable tools | ALL |
| Original KubeJS custom filters | ALL by default |
| New KubeJS custom categories | Declared ANY or ALL |

Example: selecting two material levels includes both levels. Adding “Part Builder” in another category then keeps only matching materials that also have that production method.

## Production methods — development feature

| ID | Meaning |
|---|---|
| `part_builder` | A recognized Part Builder route |
| `casting` | A recognized casting route |
| `composite_casting` | A recognized composite-casting route |
| `unknown` | No supported route was recognized for that materialized part |

A material uses the **union** of its parts' methods and can include `unknown` when some parts have no recognized route. Unknown does **not** prove “impossible to craft.” The index uses loaded recipe data and Tinkers' display outputs, not hardcoded addon/material exceptions.

## Sorting

- Materials: default order, name, level, available part count, trait count, and available attributes.
- Parts: default order, name, part type, material name/level, trait count, and available attributes.
- Modifiers and Traits: default trait order; **development extensions** add script-defined sorts.
- Material/part custom sorting already exists in the baseline script API.

Numeric sorts default to descending; text sorts default to ascending. The order button changes the direction. Missing values stay at the end. Custom sorting returns a single number or string; multi-key script comparators are not exposed.

## Clear and check

Selections are tracked per page. Use **Clear** to remove that page's selected filters. When results look wrong, first clear filters and the search query, then add one condition at a time.

---

[Wiki home](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Home) · [Report an issue](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues)
