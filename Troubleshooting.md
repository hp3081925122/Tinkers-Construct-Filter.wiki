[English](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Troubleshooting) | [简体中文](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Troubleshooting-zh-CN)

# Troubleshooting

## The game says Tinkers' Construct is not installed

A dependency-loading error occurs before the catalog can work. Check the exact Minecraft version and Tinkers' Construct requirement in [Getting started](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Getting-Started), and install the matching dependencies in the instance you actually launch.

For a development `runClient`, having a library available to compile against does not by itself prove the mod is present on the runtime classpath. Check the launch log and runtime dependencies. Do not disable the mandatory dependency declaration to hide the error.

## No results, or a known entry is missing

Clear the current page's filters and search text first. Make sure you are on the correct page: Modifiers requires a recognized modifier recipe; Traits also includes entries without one.

Multiple selected conditions are not always a union. The [filter rules](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Filtering-and-Sorting) explain the version-dependent behavior.

## “Unknown” production method, but a recipe viewer shows a recipe

**Development feature.** `unknown` means the index did not recognize a supported production route for that materialized part. It does not mean the part is uncraftable.

Compare the exact material ID, part item ID, active recipe, and client/server data state. A material overview aggregates multiple parts, so use the Parts page for precise checks. A recipe viewer's displayed route and the catalog's recognized index may differ.

Report the recipe's type/serializer and relevant data where possible. The intended solution is generic recipe/data handling, not hardcoded exceptions for named materials or addon mods.

## Consumed materials or applicable tools show blank/partial icons

Distinguish “no recognized recipe” from “slots are present but not drawn.” Blank rectangles alone do not identify the cause.

Capture the complete popup, affected modifier ID, `logs/latest.log`, and exact mod versions. Compare a minimal environment with the full pack if practical. Include resource packs, rendering-related mods, and recipe-changing scripts in the comparison.

A recipe slot may cycle through interchangeable candidates. Those candidates are alternatives, not a requirement to consume every candidate. Applicable-tool displays are not guaranteed to reflect the upgrades and slot availability of a particular tool you are holding.

## A KubeJS option does not appear

Check these in order:

1. The script is in the launched client's `kubejs/client_scripts/`, and KubeJS is installed.
2. Your mod file actually supports the method used; [development API documentation](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-API) is not proof an older release implements it.
3. The event is `TinkersFilterEvents.register`, and the page ID is one of the four documented plural IDs.
4. Custom categories are registered and contain effective filters. An unregistered category causes its filters to be skipped.
5. No later definition reuses the same filter/sort ID on that page.
6. Inspect the KubeJS client log, when generated, and `logs/latest.log` for registration/callback errors.
7. Restart the client and reopen the catalog after correcting the script.

Sorting callbacks must return a finite number, string, or `null`. View collections are Java collections, not JavaScript arrays.

## A trait is under “Other”

An unclassified trait, including addon traits without a built-in mapping, may be shown under Other. That is a display classification, not a claim that the trait has no gameplay effect.

Development builds allow an explicit `traitCategories` assignment using the actual full trait ID. This API works with any namespace and does not require a special addon compatibility branch.

## ForgeGradle certificate validation fails

This is a development dependency/network problem, not a catalog filter setting. Check the Java runtime used by Gradle, system date/time, certificate trust, and any HTTPS-inspecting proxy. A browser successfully opening the Maven host does not prove Java trusts the same certificate chain.

Do not publish a certificate-validation bypass as the normal setup. Correct the trust/network problem and keep the project on its required Java version.

## Reporting a reproducible issue

Include:

- Minecraft, Forge, this mod, Tinkers' Construct, and relevant optional-mod versions.
- Which catalog, exact entry/material/part/modifier IDs, selected filters, and sort direction.
- Steps to reproduce, expected behavior, actual behavior, and a complete screenshot.
- Relevant logs and minimal recipe/KubeJS snippets; state whether the issue reproduces without the pack's extra scripts or rendering mods.

Remove tokens, server credentials, chat/private data, and personal file paths before publishing logs.

[Open an issue](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues).

---

[Wiki home](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Home) · [Report an issue](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues)
