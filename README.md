# 高级第三人称相机 · Advanced Third Person Camera

**Men of War: Assault Squad 2 · 战争之人：突击小队 2**  
[下载 v158 / Download v158](https://github.com/1352537542/AS2-Advanced-Third-Person-Camera/releases/download/v158/AssaultSquad2TPS-v158.zip) · [更新日志 / Changelog · v128–v158](CHANGELOG.txt) · [English](#english)

![Advanced Third Person Camera](preview.jpg)

## 下载与分流 / Downloads

| 版本 / Version | 蓝奏云 / Lanzou | 密码 / Code |
| --- | --- | --- |
| 最新版 / Latest | https://wwbqg.lanzoue.com/b00oej77ra | `fzls` |
| 历史版本 / Archive | https://wwbqg.lanzoue.com/b00oej783c | `4pu3` |

在 GitHub [Releases](https://github.com/1352537542/AS2-Advanced-Third-Person-Camera/releases/latest) 的 Assets 中选择 **AssaultSquad2TPS-v158.zip**。GitHub 自动生成的 Source code 压缩包只含项目介绍和更新记录。  
Choose **AssaultSquad2TPS-v158.zip** under Assets. GitHub’s automatic Source code archives contain the project page and changelog only.

## 简体中文

选中一名士兵，按 **Tab** 从战术视角切到肩后，按 **T** 换到第一人称。靠近掩体时可用鼠标中键换肩。选中载具或固定武器后，也可以按 Tab 从第三人称直接操作。

### 安装与首次使用

1. 将完整 ZIP 解压到可写的独立文件夹，保持 EXE、DLL、INI 和资源目录在一起。无需把程序放进游戏的 mods 目录。
2. 运行 **AssaultSquad2TPS.exe**，在主页检查游戏路径。若路径与本机不同，选择包含 `mowas_2.exe` 或 `mowas_2_ed.exe` 的文件夹并保存。
3. 保持启动器运行，再打开游戏或编辑器。编辑器请进入 F1 游戏模式。进入战局，选中支持直接控制的单位后按 Tab。
4. 更新前关闭游戏、编辑器和启动器，备份个人 INI、武器库、实体库和贴图。建议先将新版解压到新目录，再迁移个人设置。

| 默认操作 | 效果 |
| --- | --- |
| Tab | 短按切换视角，长按松开后返回，默认分界为 0.5 秒 |
| T / 鼠标中键 | 步兵第一、第三人称切换 / 左右换肩 |
| 鼠标右键 | 放大瞄准，可在主页选择按住或切换 |
| F | 步兵近战，轻按一次执行一次 |
| Home | 呼出置顶启动器或最小化 |

### 可以调节什么

- **步兵**。分别设置相机偏移、视野和过渡。游戏本体及 DLC 轻武器已适配机瞄。使用其他模组时，在机瞄相机的进阶配置中重新扫描武器库，可按武器调整模型机瞄、校准跟随或使用透明 PNG。
- **动作与瞄准**。v158 近战默认覆盖正前方 120°、4 米。按键生效 0.4 秒后按当时朝向和距离判定，只击杀最近的一名范围内存活敌方步兵。动作提前结束仍会判定。角度和距离可调，已有设置会保留。
- **载具与固定武器**。分别调节常规和放大镜头，可按实体设置自适应高度与瞄准贴图。
- **准心与射击反馈**。可分别控制原版标志、自定义动态准心、相机震动、后坐力、击中与击杀反馈。详细参数见包内《使用说明-简体中文.txt》。

### 兼容性与故障排查

启动器将随包 DLL 加载到运行中的游戏或编辑器进程，以实现相机和控制功能。这种行为也可能触发安全软件警告。请核对下载来源和 Release 附带的 SHA-256，无法确认时请勿运行。

其他模组的骨骼、武器和资源定义可能影响效果。联机前双方可在主页开启联机兼容模式并重启游戏。双方仍需保持游戏资源一致，部分功能受限，近战仅播放本地动画。遇到问题请在主页打开诊断日志，反馈游戏版本、模组列表和复现步骤，分享前移除个人路径等信息。

## English

Press **Tab** to move from the tactical map to an over-the-shoulder view. Switch to first person with **T**, or swap shoulders with the middle mouse button when working around cover. Vehicles and emplaced weapons also support third-person control.

### Install and play

1. Extract the full ZIP into a writable folder. Keep the EXE, DLL, INI files and resource folders together. The game’s mods folder is optional.
2. Run **AssaultSquad2TPS.exe**. On Home, check the game path and save the folder containing `mowas_2.exe` or `mowas_2_ed.exe`.
3. Leave the launcher open and start the game or editor. Use F1 game mode in the editor. Select a unit that supports direct control and press Tab.
4. Before updating, close the game, editor and launcher. Back up personal settings, libraries and textures. Extract the new build separately before migrating your settings.

| Default control | Action |
| --- | --- |
| Tab | Tap to switch views or hold and release to return. The default threshold is 0.5 seconds. |
| T / Middle mouse | Switch infantry perspective / swap shoulders |
| Right mouse | Aim. Choose hold or toggle on Home. |
| F | Perform one infantry melee attack per press |
| Home | Bring the launcher to the front or minimize it |

### Features

- **Infantry**. Tune offsets, field of view and transitions. Iron sights cover base-game and DLC small arms. For modded weapons, rescan the library in Advanced Setup, then calibrate model sights or assign transparent PNG overlays.
- **Motion & Aim**. In v158, melee defaults to a 120° forward arc and a 4 m reach. Each press checks once after 0.4 seconds of game time, even if the animation ends early. Only the closest living enemy infantryman inside the current arc and range is killed. Both limits are adjustable. Saved settings are preserved.
- **Vehicles & Guns**. Set normal and zoom cameras independently. Override adaptive height and aim textures for individual entities.
- **Crosshairs and feedback**. Customize native indicators, dynamic crosshairs, shake, recoil, hit sounds and kill notices. See Readme-English.txt in the ZIP for details.

### Compatibility and troubleshooting

The launcher loads the included DLL into the running game or editor to provide camera and control features. Security tools may flag this behavior. Verify the source and release SHA-256 before running. If in doubt, stop.

Custom skeletons, weapon definitions and resources can affect compatibility. For multiplayer, enable compatibility mode on both PCs and restart the game. Matching resources are still required. Some features are restricted and melee is animation-only. For support, open the diagnostic log on Home and include your game build, active mods and steps to reproduce. Remove personal paths before sharing logs.
