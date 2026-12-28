# 《算力通天塔》旧模型归档

想在游戏里查看老角色，只需下载 [Wenxin-Legacy-Models.zip](https://raw.githubusercontent.com/1536497948-code/Wenxin-AGI/main/Wenxin-Legacy-Models.zip)。在支持「载入模型包」的版本中打开模型查看器，直接选中下载的 ZIP。请保留原包，重新压缩会改变游戏校验的大小和字节位置。正常登塔无需另装模型包。

| 下载 | 内容 | 字节数 |
| --- | --- | ---: |
| [历代角色模型](https://raw.githubusercontent.com/1536497948-code/Wenxin-AGI/main/Wenxin-Legacy-Models.zip) | 37 份 GLB，包括初版角色、旧守关者、Tripo 角色和分件 | 61,902,096 |
| [旧版美术工程与小兵](https://raw.githubusercontent.com/1536497948-code/Wenxin-AGI/main/Wenxin-Legacy-Extras.zip) | 4 份 Blender 工程、轮轴中间版、6 只巡逻小兵和两套早期角色包 | 44,777,439 |

## 找到旧文件

两个包可以独立使用。共收录 44 个不同的 GLB 和 4 个 Blender 工程，保留原始网格、贴图及已有动画。补充包中的两套早期角色包还包含当时的合影，其中 8 个 GLB 也在主包里，计数时只算一次。

- 主包里直接解压的模型，对应原工程的 `sky/dist/` 目录。初版文心和 Yun 位于包的根目录，旧守关者位于 `Guardians/`。
- 补充包里的 `Wenxin-Patrol-Minions.zip` 含鲸鱼、蝙蝠、猫咪、信使猫头鹰、月兔和夜巡小兵，各有待机与出招动画。将其解压到 `sky/patrol/models/` 即可查看。
- 补充包的 `sky/` 目录保留了 Blender 工程和轮轴中间模型的相对路径。`Guardians-3D.zip` 和 `Wenxin-Moon-Characters.zip` 是当年的原包。

## 核验和恢复

[校验清单](SHA256SUMS)列出两个 ZIP 的 SHA-256。把清单和两个 ZIP 放在同一目录，在该目录运行 `sha256sum -c SHA256SUMS` 可核验下载结果。Windows PowerShell 可用 `Get-FileHash .\Wenxin-Legacy-*.zip -Algorithm SHA256` 比对。

[逐文件清单](manifest.json)中，`path` 是原工程内的位置，`source` 按从外到内的顺序给出压缩包和文件名，`retired` 标记本次移出工作区的 27 个文件。需要恢复旧工程时，请先解压到新目录，避免覆盖仍在使用的同名源文件。
