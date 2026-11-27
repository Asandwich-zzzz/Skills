# Skills

## EmoteLab Atlas Match

**把角色设定图做成 EmoteLab 中可加载的 CoffeeBean 角色。** 这个 Codex Skill 把图鉴检索、整角生图、透明拆件、脚本导入和表情导出串成一套流程。可以只用它找部件，也可以从一张角色图开始做完整角色。

[查看 Skill 入口](emotelab-atlas-match/SKILL.md)

### 从参考图到角色文件

| 阶段 | 你会得到什么 |
| --- | --- |
| 图鉴匹配 | 按发型、眼眉、兽耳、头饰和服装查找原生样式，给出候选、配置 ID 及核实状态。 |
| 整角预览 | 从 7 张原生整角参考里选结构最接近的一张。例如尖猫耳优先对照同类耳形，再看发束、头饰和遮挡。原生图提供比例、描边和上色，角色设定图提供造型、配色和配饰。 |
| 透明拆件 | 按确认的定稿和各槽位的 `WeightTransfer` 模板重绘，补全被遮挡的部分。例如分别绘制完整前发、后发、左右鼠耳、内搭和战术背心。 |
| 脚本导入 | 写入角色 JSON 和 `Regions`，核对槽位、画布尺寸、偏移和透明边缘。只打包角色实际使用的自绘贴图，其余区域由内置图集补齐。 |
| 实机确认与导出 | 文件校验通过后，由你在 EmoteLab 打开角色并微调。保存后，可按指定动作和规格批量导出表情。 |

整角和拆件沿用 CoffeeBean 的大圆头、粗描边和大色块。发束高光跟随发束走向，衣领或颈饰贴到下巴。拆件时，眼眉沿用内置部件。兼容的前发、后发和 B 型兽耳可使用 Skill 记录的默认摆放参数，已有实机微调值优先。

### 安装与素材

1. 下载本仓库，把 `emotelab-atlas-match` 整个文件夹复制到 Codex 的个人 Skill 目录，通常是 `~/.codex/skills/`。
2. 准备本地 CoffeeBean 图鉴、整角参考图和与当前模型版本对应的原生槽位模板。按 [生图规范](emotelab-atlas-match/references/coffeebean-style.md) 和 [拆件与导入比例标准](emotelab-atlas-match/references/component-proportions.md) 中的目录结构放置。
3. 在 Codex 对话里选择或点名 `emotelab-atlas-match`，附上角色图并说明要做的阶段。

仓库提供 Skill 文档。原生游戏贴图、参考图片、本地图鉴和编辑器补丁需自行准备。

### 可以直接这样用

> 用 emotelab-atlas-match 看这张图，找最接近的 CoffeeBean 发型、眼睛和兽耳，列出候选配置 ID。

> 按这张设定图做一版 CoffeeBean 正面整角预览。保留发束高光、头饰和颈饰。

> 这版确认了。按原生槽位重绘透明拆件并用脚本导入，我自己在 EmoteLab 里确认。

### 可选的编辑器优化

首次使用 Skill 时会询问是否启用。改造包括角色列表折叠、部件控制分栏、部件旋转、高亮和启动恢复上次角色。横纵位置滑块范围为 `−5` 到 `5`，步长为 `0.1`。这些改造需要兼容的本机补丁，角色检索、生图和脚本导入也可在原生编辑器流程下使用。[查看改造、安装与验收说明](emotelab-atlas-match/references/editor-optimizations.md)
