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

先读契约，再按 core、data、gameplay、pet 和 ui 理解脚本。接入 Cocos Creator 3.8.8 工程时，需要补齐场景、预制体、美术和对应资源绑定；当前根目录没有可用的 npm run check。

## 当前状态

这是开发中的脚本与配置快照，尚不构成可直接发布的完整游戏。玩法类和配置存在，也需要在真实场景中接线与测试；历史工具仓库的配置数量不等于当前工程已完成的可玩关卡。

## 参考与许可

历史工具分别记录在 [v1.2 工具仓库](https://github.com/YGtemple/word-sprite-quest-tooling) 与 [v1.3 工具仓库](https://github.com/YGtemple/word-sprite-quest-v13-toolchain)。

许可文件：[LICENSE](LICENSE)。
