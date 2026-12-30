# 单词精灵闯关 · 配置目录说明

我在这个目录保留主工程使用的四份玩法配置，方便核对日常任务、宠物、道具和体力规则。

## 当前文件

| 文件 | 用途 |
| --- | --- |
| [config/daily_tasks.json](config/daily_tasks.json) | 每日任务配置 |
| [config/pet_config_v1_3.json](config/pet_config_v1_3.json) | 宠物配置 |
| [config/props_config.json](config/props_config.json) | 道具配置 |
| [config/stamina_config.json](config/stamina_config.json) | 体力配置 |

## 接入方式

先对照 [玩法与数据契约](../docs/CONTRACT.md)，再检查 [游戏脚本](../assets/scripts/) 读取的字段和资源路径。把配置接入完整 Cocos Creator 工程后，需要在实际场景中验证任务结算、道具消耗和存档读写。

当前 tooling 目录没有 package.json、构建脚本、schema 或关卡集合，不能在这里执行 npm run check。主仓库保留的是脚本与配置快照；场景、预制体、美术与资源绑定仍需按实际工程补齐。

## 相关工具

我把历史工具版本另存为 [v1.2 工具仓库](https://github.com/YGtemple/word-sprite-quest-tooling) 和 [v1.3 工具仓库](https://github.com/YGtemple/word-sprite-quest-v13-toolchain)。各仓库的文件范围以各自说明为准。
