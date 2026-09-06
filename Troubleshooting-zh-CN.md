[English](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Troubleshooting) | [简体中文](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Troubleshooting-zh-CN)

# 常见问题与排查

## 启动时提示未安装匠魂

依赖加载失败发生在图鉴工作之前。请按[快速开始](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Getting-Started-zh-CN)核对 Minecraft 版本和匠魂依赖范围，把匹配的依赖放入实际启动的实例。

开发环境的 `runClient` 中，编译时可以引用某个库，不代表运行时一定加载了该模组。请检查启动日志和运行时依赖，不要删除强制依赖声明来掩盖问题。

## 没有结果，或找不到已知条目

先清空当前页筛选与搜索文字，再确认页面是否正确：匠魂强化要求有已识别的强化配方，匠魂词条还包含没有强化配方的条目。

多选不一定都取并集，[筛选规则](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Filtering-and-Sorting-zh-CN)说明了不同分类与版本的行为。

## 配方查看器能显示配方，但制作方式是“未识别”

**开发功能。** `unknown` 表示索引未识别到当前材料化部件的受支持制作路径，并不等于无法制作。

请核对准确材料 ID、部件物品 ID、生效配方，以及客户端/服务端数据是否一致。材料页汇总多个部件，精确排查请看部件页。配方查看器展示的路径与图鉴识别索引可能存在差异。

反馈时尽可能提供配方类型/序列化器和相关数据。修复方向应是通用配方或数据处理，而不是为特定材料或附属模组写硬编码例外。

## 消耗材料或适用工具的图标空白、只显示一部分

需要区分“没有识别到配方”与“有槽位但没有绘制物品”。仅凭空白方框不能确定原因。

请提供完整悬浮框、受影响强化 ID、`logs/latest.log` 和准确模组版本。条件允许时对比最小环境与完整整合包，并纳入资源包、渲染相关模组、修改配方的脚本等变量。

配方槽位可能轮换显示可替代材料，它们不代表所有候选物品都需要同时消耗。“适用工具”展示也不保证反映你手持的某把工具当前已安装强化与可用槽位。

## KubeJS 筛选或排序没有出现

依次检查：

1. 已安装 KubeJS，脚本位于实际启动客户端的 `kubejs/client_scripts/`。
2. 当前模组文件支持所调用的方法；[开发接口文档](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/KubeJS-API-zh-CN)不能证明旧版已经支持。
3. 使用 `TinkersFilterEvents.register` 事件，页面 ID 是文档列出的四个复数形式之一。
4. 自定义分类已注册，且有有效筛选项。引用未注册分类会导致选项被跳过。
5. 同页没有后注册的筛选/排序重复使用相同 ID。
6. 查看生成的 KubeJS 客户端日志及 `logs/latest.log`，检查注册或回调异常。
7. 修改后重启客户端并重新打开图鉴。

排序回调必须返回有限数字、文本或 `null`。接口集合是 Java 集合，不是 JavaScript 数组。

## 词条被归入“其他”

没有内置归类的词条，包括部分附属模组词条，可能显示在“其他”。这是展示分类，不表示词条没有游戏效果。

开发版本支持用真实完整词条 ID 调用 `traitCategories` 指定归类。此接口支持任意命名空间，不需要为某个附属模组编写特殊兼容分支。

## ForgeGradle 证书校验失败

这是开发依赖或网络问题，不是图鉴筛选设置。请核对 Gradle 实际使用的 Java、系统日期时间、证书信任链，以及是否存在 HTTPS 检查代理。浏览器能打开 Maven 网站，不代表 Java 使用相同的证书信任链。

不要把关闭证书验证作为常规安装步骤发布。应修正证书信任或网络问题，并使用项目要求的 Java 版本。

## 如何提供可复现反馈

请包含：

- Minecraft、Forge、本模组、匠魂及相关可选模组版本。
- 所在图鉴页面，准确条目/材料/部件/强化 ID，勾选筛选及排序方向。
- 复现步骤、预期结果、实际结果与完整截图。
- 相关日志、最小配方/KubeJS 片段，并说明移除整合包额外脚本或渲染模组后是否仍能复现。

公开日志前，请去除令牌、服务器凭据、聊天等隐私数据，以及个人文件路径。

[提交问题](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues)。

---

[返回首页](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Home-zh-CN) · [问题反馈](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues)
