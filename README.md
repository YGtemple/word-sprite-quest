# 单词精灵闯关

我想把词汇练习做成能随手玩一局的小游戏，把玩法、宠物养成和资源系统拆成脚本与配置，在这里保留开发过程中的核心实现。

## 从这里开始

| 文件或目录 | 内容 |
| --- | --- |
| [docs/CONTRACT.md](docs/CONTRACT.md) | 玩法与数据契约 |
| [assets/scripts/](assets/scripts/) | Cocos TypeScript 脚本 |
| [assets/resources/](assets/resources/) | 资源配置 |
| [tooling/README.md](tooling/README.md) | 配置目录与历史工具索引 |

## 使用方法

我建议先读[玩法与数据契约](docs/CONTRACT.md)，再顺着一次闯关看脚本：

1. 从 [LevelManager.ts](assets/scripts/core/LevelManager.ts) 看关卡如何组织。
2. 以拼写关为例，打开 [SpellLevel.ts](assets/scripts/gameplay/SpellLevel.ts)，对照[资源配置](assets/resources/)看一道题需要哪些数据。
3. 想看宠物养成部分，接着读 [PetSystem.ts](assets/scripts/pet/PetSystem.ts)。

要在 Cocos Creator 3.8.8 里运行，还需要补齐场景、预制体、美术资源和组件绑定。历史工具的用法见[工具目录说明](tooling/README.md)。

## 当前状态

这是开发中的脚本与配置快照，尚不构成可直接发布的完整游戏。玩法类和配置存在，也需要在真实场景中接线与测试；历史工具仓库的配置数量不等于当前工程已完成的可玩关卡。

## 参考与许可

历史工具分别记录在 [v1.2 工具仓库](https://github.com/YGtemple/word-sprite-quest-tooling) 与 [v1.3 工具仓库](https://github.com/YGtemple/word-sprite-quest-v13-toolchain)。

许可文件：[LICENSE](LICENSE)。
