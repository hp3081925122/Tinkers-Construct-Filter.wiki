[English](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS) | [简体中文](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-zh-CN)

# KubeJS 使用指南

## 环境要求与功能范围

KubeJS 是可选依赖。只有需要通过脚本增加图鉴筛选、排序或调整归类时才需要安装。

请按 Minecraft 版本选择对应的 KubeJS 文件：

| Minecraft / 加载器 | 声明的 KubeJS 范围 |
|---|---|
| 1.19.2 Forge | `1902.6.2-build.73` 起，仍须属于兼容的 1.19.2 版本线 |
| 1.20.1 Forge | `2001.6.5-build.16` 起，仍须属于兼容的 1.20.1 版本线 |

已提交的 **1.1 源码基线**提供三个参数的 `materialFilter` / `partFilter`，以及 `materialSort` / `partSort`。独立分类、强化与词条筛选排序、词条 ID/等级索引、`traitCategories` 属于**开发新增功能**。制作方式接口也要求包含该功能的开发实现，不能仅凭 JAR 标注 1.1 就认定支持。

## 脚本位置与事件

在实际启动的客户端实例 **`kubejs/client_scripts/`** 中新建 UTF-8 JavaScript 文件，在下列事件内注册：

```js
// 仅影响客户端图鉴，不会更改真实配方。
TinkersFilterEvents.register(event => {
  event.materialFilter('pack:has_parts', '至少可制作一个部件',
    view => view.getAvailablePartCount() > 0)
})
```

不要把这个事件放在 `server_scripts` 或 `startup_scripts`。

## 脚本能改变什么

- 增加玩家可选的筛选条件和排序项。
- 开发新增：自定义筛选分类及分类内的任意满足 / 全部满足规则。
- 开发新增：调整词条在攻击、防御、资源、其他四种效果分类中的展示归类。

这些接口**不会**注册材料、修改配方或强化效果、改变工具已安装的词条，也不能强制锁定整合包进度。图鉴筛选是浏览选项，不是制作限制。

## 加载与重载

图鉴数据重建时会清空定义并重新触发注册，不会越开越多。

修改脚本后，最稳妥的测试方式是重启客户端再打开图鉴。服务端 `/reload` 不等于客户端脚本重载。若使用其他客户端脚本重载机制，也应关闭旧图鉴后重新打开；本扩展未新增热重载事件，不保证已打开的页面立即更新。

## 回调编写要求

优先读取接口提供的数据，保持回调为纯计算。不要在回调内扫描整个配方表、读写文件、修改条目或再次触发图鉴刷新。

筛选在列表重建时执行；自定义排序值对每条候选条目每次重建只计算一次，不会在每次比较时重复执行脚本。

开发实现中，回调出错会记录一次日志并停用该定义，直到下次重建。失效筛选会放行条目，失效排序返回空值，以避免单个定义导致整个图鉴不可用。因此也不能把筛选当作权限或进度控制。

下一步：[接口参考](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-API-zh-CN) · [脚本示例](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-Examples-zh-CN)。

---

[返回首页](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Home-zh-CN) · [问题反馈](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues)
