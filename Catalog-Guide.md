[English](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Catalog-Guide) | [简体中文](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Catalog-Guide-zh-CN)

# Catalog guide

## Four catalogs

| Catalog | What an entry represents |
|---|---|
| Materials | One Tinkers' material, with aggregated properties and traits |
| Parts | A particular part made from a particular material |
| Modifiers | A modifier with a recognized modifier recipe |
| Tinkers Traits | The broader trait list, including traits without modifier recipes |

A trait appearing in the last catalog does **not** mean it can be added to a tool by crafting. “This trait has no modifier recipe” is a useful distinction, not automatically an error.

## Search and compare

Search matches names, IDs, traits, and trait descriptions. Space-separated search terms must all match; matching is case-insensitive. Clear the query when investigating a missing entry.

Use **Important options** on the Materials page to select part types whose properties you want to inspect. On the Traits page, the options select acquisition-source sections, such as materials, parts, and modifiers. In development code, innate tool sources are also exposed separately.

## Detail popups

Hover an entry to inspect it, and click to keep its detail popup open. Scroll inside long popups to inspect more content. Item icons have their own item tooltips.

Materials and parts can show underlined trait names with hover descriptions. **Development addition:** the Modifiers and Traits popups use the same underlined-name interaction instead of expanding every description in the main popup.

Modifier-related sections distinguish **Consumed materials** from **Applicable tools**. A slot may cycle through alternatives. Do not interpret every displayed alternative as a separate required ingredient.

## Read data at the correct scope

- Material properties and production methods summarize available parts; not every part supports every material property or method.
- A materialized part is more precise than the material overview.
- An applicable modifier tool is not the same as a tool that has the trait inherently.
- A browser is not a crafting permission system and does not enforce progression.

For exact crafting behavior, inspect the actual recipe in the running pack. See [Troubleshooting](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Troubleshooting) if the catalog and a recipe viewer disagree.

---

[Wiki home](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Home) · [Report an issue](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues)
