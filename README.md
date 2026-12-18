# BongoFell

BongoFell 是为 [BongoCat](https://github.com/vladelaina/BongoCat) 制作的非官方同人桌宠。菲尔（Fell）来自 lowiro 的《In Falsus》。她会跟随键鼠输入做出动作，颈束有十种颜色和五种特殊状态。

<img src="BongoFell/img/standard/resources/cover.png" alt="菲尔桌宠与键鼠" width="320">

**[下载模型 v1.0.3](https://github.com/Regnarts007/Fell-BongoCat/releases/download/v1.0.3/BongoFell.zip)**　·　**[可选下载 · 多键显示工具 v1.0.3（Windows x64）](https://github.com/Regnarts007/Fell-BongoCat/releases/download/v1.0.3/BongoFell-Keys.zip)**

模型可以单独使用。想让多个按住的键同时亮起，可以再下载多键工具。[版本记录](CHANGELOG.md) · [所有发行版](https://github.com/Regnarts007/Fell-BongoCat/releases)

## 导入

1. 下载并解压上方的 `BongoFell.zip`。
2. 打开 BongoCat 的「偏好设置 → 模型」，把包含 `config.json` 和 `img` 的 **BongoFell** 文件夹整个拖进去，选用标准模式。
3. 右键桌宠打开设置环，在表情中选择颈束状态。试着从「红色」切换到「红色 · 细粒子」或「红色 · 大三角」，再切回「红色」。

已在 Windows 版 BongoCat 1.14.0 验证。颈束动画由模型自身驱动。若修改 `config.json`，请保留动作名称所在的行内注释。

**从旧版升级**　v1.0.3 调整了脸型、头部姿态和键鼠角度，61 张按键高亮贴图也已更新。若要保留原有绑定，先退出 BongoCat 和多键工具，备份已导入的 BongoFell 文件夹，再用新版的整个 `img` 文件夹替换旧版 `img`，保留原有的 `config.json`。重新启动 BongoCat 后，再启动新版多键工具。

## 同时显示多个按键（可选）

原生标准模式一次只亮一个键。多键工具会补画同时按住的键，松开哪个就熄灭哪个。共享同一键帽的按键会等到最后一个松开才熄灭。左手动作、表情和颈束仍由 BongoCat 控制。

1. 在 Windows x64 上使用 BongoCat 默认存储位置，选用 **BongoFell** 的标准模式，只保留一个可见桌宠。工具需要 .NET Framework 4.8，也兼容 BongoFell-A2 和 FellNative4。
2. 单独解压 [BongoFell-Keys.zip](https://github.com/Regnarts007/Fell-BongoCat/releases/download/v1.0.3/BongoFell-Keys.zip)，双击 `BongoFell-Keys.exe`，不用拖进模型列表。连接成功后，屏幕上方会显示「多键显示已启用」，4 秒后自动关闭，也可点击关闭。若先启动工具，弹窗会提示正在等待桌宠，首次连接成功时再提示已启用。
3. 按住 **D、F、J、K** 再按空格。先松空格，四个字母应继续亮着。双击托盘图标可暂停或恢复，右键可退出。更新工具前请先退出旧版。

**截图或录屏**　高亮层允许鼠标穿透。只捕获 BongoCat 窗口可能漏掉多键高亮，建议捕获屏幕区域。若截图时桌宠消失，可临时关闭 BongoCat 的鼠标悬停隐藏功能。自动选窗与桌宠拖动冲突时，可以从桌宠外侧开始手动框选。

**隐私与限制**　工具在启用时读取模型贴图、显示设置和映射按键当前的按下状态。它不记录按键历史、不联网、不拦截输入，也不会设置开机启动。实体键盘未上报的组合键和极短的按键可能无法显示。

## 表情与动作

- 10 种颜色各有常亮、细粒子、大三角三种状态。另有自我解离、自惭形秽、杀意翻涌、情绪危机和他城，共 35 个持续表情。**他城含快速变色，光敏感者请避开并关闭随机表情。**
- 抬手·保持可以再次点击复位。歪头、点头和侧头自动收尾。Idle 偶尔睁眼，颈束动画由呼吸和物理参数驱动。
- 撒谎有两份静音、两份有声。四个槽位均可独立绑定，默认不占用按键。第 2 秒开始退场，结束后恢复当前颈束。
- 102 个输入名映射到 61 个键帽。鼠标位移、左右键、袖口和手腕联动。

## 作品说明

本项目由个人非商业制作，与 lowiro 无官方关联。角色及游戏音效的权利归相应权利人所有。模型含游戏音效 `Lie.wav`。截至本版发布时，尚未收到 lowiro 对公开分发的书面许可。仓库公开不代表授予相关素材的使用或再分发权。参见 [lowiro 二次创作指南](https://infalsus.lowiro.com/en-us/derivative-guidelines)。
