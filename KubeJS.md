[English](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS) | [简体中文](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-zh-CN)

# KubeJS guide

## Requirements and feature availability

KubeJS is optional. It is required only if you want script-defined catalog filters, sorting, or classifications.

Use a compatible KubeJS file for your Minecraft version:

| Minecraft / loader | Declared KubeJS range |
|---|---|
| 1.19.2 Forge | `1902.6.2-build.73` or newer in the compatible 1.19.2 line |
| 1.20.1 Forge | `2001.6.5-build.16` or newer in the compatible 1.20.1 line |

The committed **1.1 source baseline** exposes three-argument `materialFilter` / `partFilter` and `materialSort` / `partSort`. Custom categories, modifier/trait filters and sorts, ID/level trait indexes, and `traitCategories` are **development additions**. Production-method access also requires the development implementation. Do not assume every JAR labeled 1.1 contains them.

## Script location and event

Create a UTF-8 JavaScript file in **`kubejs/client_scripts/`** for the client instance you actually launch. Register definitions inside:

```js
// 仅影响客户端图鉴，不会更改真实配方。
TinkersFilterEvents.register(event => {
  event.materialFilter('pack:has_parts', 'Has available parts',
    view => view.getAvailablePartCount() > 0)
})
```

Do not put this event in `server_scripts` or `startup_scripts`.

## What scripts can change

- Which additional filters and sorts the player can select.
- In development builds: named filter categories and ANY/ALL selection rules.
- In development builds: a trait's displayed Attack / Defense / Resource / Other classification.

These APIs **do not** register materials, alter recipes or modifier effects, change a tool's installed traits, or enforce progression locks. A catalog filter is a browsing option, not a crafting restriction.

## Loading and reloading

Definitions are cleared and registered again when catalog data is rebuilt; they do not accumulate between rebuilds.

After editing a script, restarting the client and reopening the catalog is the safest test. A server `/reload` is not a client-script reload. If you use a separate client-script reload mechanism, close the old catalog and reopen it; this extension does not add a hot-reload event or promise an immediate update to an already open page.

## Writing safe callbacks

Use the provided views and keep callbacks side-effect-free. Do not scan every recipe, access files, mutate entries, or trigger another catalog refresh from a callback.

Filter callbacks run during list rebuilding. Each custom sort value is calculated once per candidate entry per rebuild, rather than on every comparison.

In the development implementation, an exception is logged once and disables that definition until the next rebuild. A disabled filter lets entries pass; a disabled sort yields missing values. This keeps one bad script definition from breaking the whole catalog, but it means that an erroneous filter must never be used as an access-control mechanism.

Continue with the [API reference](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-API) or [examples](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-Examples).

---

[Wiki home](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Home) · [Report an issue](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues)
