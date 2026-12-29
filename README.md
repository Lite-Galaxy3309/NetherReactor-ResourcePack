# NetherReactor-ResourcePack

适用于 Minecraft 1.20.1 的下界反应堆资源包，是 DVdo 的 1.21.5 资源包《The Nether Reactor》的 1.20.1 移植版，配合 [NetherReactor](https://github.com/Lite-Galaxy3309/NetherReactor) 插件使用。

- **目标版本**：Minecraft 1.20.1（`pack_format: 15`）
- **文件**：`NetherReactor-ResourcePack-1.0.0.zip`

## 内容

| 路径 | 说明 |
|---|---|
| `assets/minecraft/lang/*.json` | 15 种语言的物品名覆盖 |
| `assets/minecraft/models/item/crying_obsidian.json` | 哭泣的黑曜石物品模型，作为反应核的自定义模型载体 |
| `assets/nether_reactor/lang/*.json` | 插件命名空间下的多语言译文 |
| `assets/nether_reactor/textures/block/*.png` | 8 张方块贴图（反应核各状态与发光黑曜石） |
| `assets/nether_reactor/models/block/*.json` | 方块模型，含 `active` / `dead` 状态 |
| `pack.mcmeta` / `pack.png` | 包元数据与图标 |

## 与上游 1.21.5 版的差异

1.21.4 起物品模型改为 `assets/<ns>/items/<id>.json` 新格式，1.20.1 不支持该目录。移植版将物品模型合并到 `models/item/crying_obsidian.json`，通过 `CustomModelData` 映射到对应模型，并将 `pack_format` 调整为 15。

未安装该资源包时插件仍可正常运行，物品使用原版回退名称与哭泣的黑曜石外观。

## 安装

- 客户端使用：将 zip 放入 `resourcepacks/` 并在游戏内启用。
- 服务端下发：将 zip 直链、SHA-1 与 `require-resource-pack=true` 写入 `server.properties`。
- 或安装 [NetherReactor](https://github.com/Lite-Galaxy3309/NetherReactor) 后执行 `/netherreactor pack` 导出内置资源包。

## 使用要求

需要 Minecraft 1.20.1 客户端与 [NetherReactor](https://github.com/Lite-Galaxy3309/NetherReactor) 1.0.0 插件。

## 许可与参考项目

- 原创移植部分以 MIT License 发布，详见 [LICENSE](LICENSE)。
- 原资源包与数据包：**DVdo**《The Nether Reactor》（Minecraft 1.21.5）。原资源包保留了 `By DVdo` 署名；第三方素材不在 MIT 许可范围内。
- 配套插件：[NetherReactor](https://github.com/Lite-Galaxy3309/NetherReactor)。
- 资源包格式参考 [Minecraft Wiki: Resource pack](https://minecraft.wiki/w/Resource_pack) 与 [Pack format](https://minecraft.wiki/w/Pack_format)。
