# BongoFell

BongoFell 是为 [BongoCat](https://github.com/vladelaina/BongoCat) 制作的非官方同人桌宠。菲尔（Fell）来自 lowiro 的《In Falsus》。她会跟随键鼠输入做出动作，颈束有十种颜色和五种特殊状态。

<img src="BongoFell/img/standard/resources/cover.png" alt="菲尔桌宠与键鼠" width="320">

**[下载 BongoFell v1.0.1](https://github.com/Regnarts007/Fell-BongoCat/releases/download/v1.0.1/BongoFell.zip)** · [版本记录](CHANGELOG.md) · [所有发行版](https://github.com/Regnarts007/Fell-BongoCat/releases)

v1.0.1 修复了大三角周期性闪烁和细粒子卡顿，补上了两种特效与常亮状态之间的开启和关闭动画。

## 导入

1. 下载并解压上方的 `BongoFell.zip`。
2. 打开 BongoCat 的「偏好设置 → 模型」，把包含 `config.json` 和 `img` 的 **BongoFell** 文件夹整个拖进去，选用标准模式。
3. 右键桌宠打开设置环，在表情中选择颈束状态。试着从「红色」切换到「红色 · 细粒子」或「红色 · 大三角」，再切回「红色」。

已在 Windows 版 BongoCat 1.14.0 验证。颈束动画由模型自身驱动。原生标准模式同一时间仅显示一个高亮键，压缩包不含额外的多键工具。若修改 `config.json`，请保留动作名称所在的行内注释。

## 表情与动作

- 10 种颜色各有常亮、细粒子、大三角三种状态。另有自我解离、自惭形秽、杀意翻涌、情绪危机和他城，共 35 个持续表情。**他城含快速变色，光敏感者请避开并关闭随机表情。**
- 抬手·保持可以再次点击复位。歪头、点头和侧头自动收尾。Idle 偶尔睁眼，颈束动画由呼吸和物理参数驱动。
- 撒谎有两份静音、两份有声。四个槽位均可独立绑定，默认不占用按键。第 2 秒开始退场，结束后恢复当前颈束。
- 102 个输入名映射到 61 个键帽。鼠标位移、左右键、袖口和手腕联动。

## 作品说明

本项目由个人非商业制作，与 lowiro 无官方关联。角色及游戏音效的权利归相应权利人所有。模型含游戏音效 `Lie.wav`。截至本版发布时，尚未收到 lowiro 对公开分发的书面许可。仓库公开不代表授予相关素材的使用或再分发权。参见 [lowiro 二次创作指南](https://infalsus.lowiro.com/en-us/derivative-guidelines)。
