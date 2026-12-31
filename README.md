# 《刺客信条：幻景》独立修改器 · 吊打市面上所有修改器，聚合修改（无冲突）

**最终版 2026.12.31** ｜ Windows x64 ｜ Steam 3035570 ｜ 简体中文

一个窗口管理《幻景》的自研辅助、显示与性能、主线与成就提示，以及本机安装的第三方修改器。标题中的「无冲突」是项目口号。面板会拦截已知冲突，无法保证所有版本及开关组合兼容。

[下载完整版](./AC-Mirage-Trainer-Final.zip)　[仅下载源码](./AC-Mirage-Trainer-Source.zip)　[校验值](./SHA256SUMS.txt)　[文件清单](./FILES.txt)

完整版含 105 份内容文件及校验清单。源码包省去 5 个可执行文件。两份都包含构建说明。

## 功能与依赖

| 分区 | 能做什么 | 使用条件 |
| --- | --- | --- |
| 独立面板 | 搜索、置顶、折叠分组、明暗主题、窗口尺寸记忆 | Python 3.13 和 PySide6 等运行库 |
| 显示与性能 | 显示实时帧率、按全局倍速计算前台限帧、失焦降帧 | 需本机 RTSS 和对应游戏配置 |
| 任务与成就 | 识别可见任务提示、显示下一步、提示成就冲突、备份本地存档 | OCR 需要 Windows 中文识别能力。部分信息依赖 Steam 本地数据 |
| 互动与剧情 | 按键辅助、对话快进和窗口键盘布局切换 | 相关功能启用后在游戏前台响应 |
| 修改器分区 | 集中显示 Impulse、hex 和角色表支持的项目，区分记忆和本局回执 | 依赖各自的外部程序、兼容版本和本地授权 |

## 使用前

1. 先保留一份独立的游戏存档备份。仅供单机使用。涉及剧情、伤害、资源和完全同步挑战的操作可能影响进度。
2. 解压至空目录，从解压根目录运行 `python -B verify.py`。校验只读取发行文件。源码包与完整版各有一份独立的校验清单。
3. 本版本沿用原有部署路径。将 `Mirage` 放在 `D:\GameTools\Impulse\Mirage`，Python 环境位于 `D:\miniconda3`，Steam 游戏位于 `D:\Steam\steamapps\common\Assassin's Creed Mirage`。替换已有部署前请单独备份配置。
4. `reference/requirements.txt` 记录面板的 Python 依赖。视觉组件的依赖版本在 `reference/vision-requirements.txt`，独立依赖目录为 `Mirage\TapVision\vision`。使用系统中文 OCR 时需安装中文语言功能。
5. 完整版入口为 `Mirage\Role3\panel.py`。如需随游戏运行，可在 Python 环境中分别启动 `Mirage\MirageLink.py watch` 和 `Mirage\Companion\panel.py --watch`。首次使用不会自动创建系统登录启动项。
6. 查看包内 `Mirage/Role3/独立面板说明.md`、`Mirage/Story/主线进度说明.md` 和 `src/BUILD.md`。源码包需自行构建配套程序并核实版本。

## 兼容性与已知限制

- 本项目未打包游戏、游戏媒体、第三方修改器或 CE 整表。未提供账户、配对凭据或存档。需自行准备合法取得且版本匹配的依赖，缺少依赖时相关功能不可用。
- Impulse 默认位于 `D:\GameTools\Impulse\Impulse.exe`，需要独立完成本机配对。面板保留对程序、游戏会话和回执的检查。hex 为可选组件，发行版从 `Mirage\External\hex` 查找已支持的版本。角色表相关功能依赖另备的匹配表，包括 `MirageReturn.CT`。
- 「无限迪拉姆」开关可以记住选择，已观察到 hex 物品功能初始化失败的情况。请以本局回执及游戏实际结果为准。不要把记忆状态当作已生效。
- 已完成发行包文件校验、五组 C# 源码的离线编译与模拟开关测试。未在全新电脑上验证所有游戏内功能。
