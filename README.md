# 高级第三人称相机 · Advanced Third Person Camera

在《战争之人：突击小队 2》中，你可以先从战术视角指挥全队，再接管一名士兵，从肩后观察街角，切到第一人称用枪上的瞄具射击。选中坦克、火炮或固定机枪，也可以从第三人称直接操纵。随时按 Tab 返回战术视角，继续下达命令。

Command your squad from the tactical map in Men of War: Assault Squad 2, then take over one soldier. Look around a corner over their shoulder, switch to first person and aim down the weapon’s sights. You can also take third-person control of tanks, artillery and emplaced guns. Press Tab to return to squad command.

[简体中文](#简体中文) · [English](#english)

[GitHub 最新版 / Latest release](https://github.com/1352537542/AS2-Advanced-Third-Person-Camera/releases/latest) · [双语更新日志 / Changelog](https://github.com/1352537542/AS2-Advanced-Third-Person-Camera/blob/main/CHANGELOG.txt)

[蓝奏云最新版 / Latest mirror](https://wwbqg.lanzoue.com/b00oej77ra)　密码 / Code **fzls**  
[蓝奏云历史版本 / Previous versions](https://wwbqg.lanzoue.com/b00oej783c)　密码 / Code **4pu3**

![Advanced Third Person Camera](preview.jpg)

## 简体中文

### 安装与启动

1. 下载 Assets 中以 AssaultSquad2TPS-v 开头的 ZIP，完整解压到独立的可写文件夹。保留 EXE、DLL、INI 和资源目录的相对位置。GitHub 自动生成的 Source code 包不含程序。
2. 运行 AssaultSquad2TPS.exe，在主页选择并保存包含 mowas_2.exe 或 mowas_2_ed.exe 的游戏目录。
3. 保持启动器运行，再打开游戏或编辑器。编辑器请用 F1 游戏模式。进入战局后再选兵接管。

### 第一次上手

选中一名可直接控制的步兵 → 短按 Tab 接管 → 用 WASD 移动、鼠标转向 → 右键瞄准、左键射击 → 再按 Tab 返回。想临时观察士兵的视野，按住 Tab，松开即返回。

### 常用按键

以下按发布包键位列出。移动和射击沿用游戏直控设置。模组热键可在主页或“步兵 → 热键”修改，点击键位后按 Delete 可清除绑定。

**视角与瞄准**

| 按键 | 操作 |
| --- | --- |
| **Tab** | 切换战术视角与直接控制。短按保留，长按松开返回，默认分界为 0.5 秒 |
| **T** | 步兵第三人称（TPS）与第一人称（FPS）互切 |
| **Q / E** | 切到左肩 / 右肩 |
| **鼠标中键** | 左右换肩 |
| **鼠标右键** | 放大瞄准，可选按住或切换。步兵 FPS 下进入机瞄 |
| **Alt** | 步兵 TPS 右键瞄准时，在放大与机瞄间切换。短按保留，长按松开还原 |
| **鼠标滚轮** | 普通 TPS 调整镜头远近，放大或机瞄时调整视野角。普通 FPS 保留游戏原用途 |

**移动与战斗**

| 按键 | 操作 |
| --- | --- |
| **W / A / S / D** | 移动，移动鼠标改变朝向 |
| **Shift + 移动键** | 步兵冲刺，瞄准可打断冲刺 |
| **Ctrl / Z** | 蹲下 / 卧倒，再按对应键恢复 |
| **空格** | 翻越障碍 |
| **鼠标左键** | 射击或使用手中物品 |
| **1 / 2** | 循环左 / 右武器栏。载具可用的武器与弹种由游戏决定 |
| **G** | 取出投掷物，再按循环种类 |
| **F** | 步兵近战，按一次攻击一次 |

**战术操作与设置**

| 按键 | 操作 |
| --- | --- |
| **X** | 启用“允许切换原版战术直接控制”后，可在保持直控时切回战术镜头。短按切换，长按临时使用 |
| **Home** | 呼出置顶启动器或最小化，方便边玩边调整 |

### 主要功能

- **视角与操作**。分别设置左右肩、第一人称、放大和机瞄的相机位置、视野与切换速度。可记住上次步兵视角、保存多套预设，并在打开背包或转移物品时自动释放鼠标。
- **武器与机瞄**。游戏本体及 DLC 轻武器均已适配机瞄。可使用真实武器模型或透明 PNG 瞄具。其他模组可在进阶配置中扫描武器库，逐把校准相机与枪械的位置，调整移动惯性和开火后坐力。
- **步兵动作**。可统一站立与行走持枪姿势，校正枪身侧倾，调节骨骼瞄准和开火动作。近战默认检查正前方 120°、4 米内最近的存活敌方步兵，范围可在“动作与瞄准”修改。
- **载具与固定武器**。分别设置普通与放大镜头，按车体高度自适应调整。可按实体保存独立参数，让坦克、火炮和固定机枪使用不同的观察位置和瞄准贴图。
- **准心与界面**。分别控制静态准心、子弹落点和散布圈。自定义准心可随行走、冲刺和射击扩张。还可隐藏底部快捷栏、第一人称头部模型，并减少近距离模型截断。
- **射击与反馈**。按视角调整精度和后坐力，按单位类型设置伤害与开火震动。可配置击中音效、击杀标志和个人击杀信息。步兵另有受击方向、低生命值红色滤镜和单人或编辑器中的自动回血。

### 更新、兼容与安全

升级前关闭游戏、编辑器和启动器，备份个人 INI、武器库、实体库与贴图。详细设置请看包内《使用说明-简体中文.txt》。遇到问题可在主页打开诊断日志，分享前请移除个人路径。

可搭配其他模组使用，特殊骨骼和资源定义可能影响效果。联机双方需保持资源一致，开启联机兼容模式并重启游戏。部分功能受限，近战只播放本地动画。

启动器会将随包 DLL 加载到游戏或编辑器进程。恶意软件也可能使用类似的进程注入方式，因此安全软件可能发出警告。请核对下载来源和 GitHub Release 附带的 SHA-256，无法确认时请勿运行。

## English

### Install and launch

1. Under Assets, download the ZIP starting with AssaultSquad2TPS-v. Extract the whole archive to a writable folder, keeping the EXE, DLL, INI files and resource folders together. GitHub’s automatic Source code archives contain no program.
2. Run AssaultSquad2TPS.exe. On Home, select and save the game folder containing mowas_2.exe or mowas_2_ed.exe.
3. Leave the launcher open, then start the game or editor. Use F1 game mode in the editor. Select a unit once the battle has loaded.

### First steps

Select a soldier who supports direct control. Tap Tab, move with WASD and look around with the mouse. Aim with the right mouse button and fire with the left. Tap Tab again to return. For a quick look from the soldier’s perspective, hold Tab and release to go back.

### Controls

These bindings match the release package. Movement and firing follow the game’s direct-control settings. Rebind mod shortcuts on Home or under Infantry → Hotkeys. Select a binding and press Delete to clear it.

**View and aim**

| Key | Action |
| --- | --- |
| **Tab** | Switch between tactical and direct control. Tap to stay or hold and release to return. The default threshold is 0.5 s |
| **T** | Switch infantry between third person (TPS) and first person (FPS) |
| **Q / E** | Select the left / right shoulder |
| **Middle mouse** | Swap shoulders |
| **Right mouse** | Aim using hold or toggle. In infantry FPS, aim down sights |
| **Alt** | While aiming in infantry TPS, switch between zoom and iron sights. Tap to keep the change or hold for a temporary switch |
| **Mouse wheel** | Adjust camera distance in TPS or field of view while zoomed or aiming down sights. Normal FPS keeps the game’s wheel action |

**Movement and combat**

| Key | Action |
| --- | --- |
| **W / A / S / D** | Move. Use the mouse to turn |
| **Shift + movement** | Sprint on foot. Aiming interrupts a sprint |
| **Ctrl / Z** | Toggle crouch / prone |
| **Space** | Vault an obstacle |
| **Left mouse** | Fire or use the held item |
| **1 / 2** | Cycle the left / right weapon slot. Vehicle weapons and ammunition depend on the unit |
| **G** | Equip a throwable. Press again to cycle types |
| **F** | Perform one infantry melee attack per press |

**Tactical control and settings**

| Key | Action |
| --- | --- |
| **X** | With stock tactical direct control enabled, keep controlling the unit from the tactical camera. Tap to toggle or hold temporarily |
| **Home** | Bring the launcher to the front or minimize it while playing |

### Features

- **Camera and controls**. Tune camera position, field of view and transitions for either shoulder, first person, zoom and iron sights. Remember the last infantry view, save presets and release the cursor automatically when managing inventory.
- **Weapons and sights**. Base-game and DLC small arms have sight profiles. Aim using the weapon model or a transparent PNG overlay. Scan mod libraries in Advanced Setup, align each weapon with the camera and tune sway and recoil.
- **Infantry movement**. Match standing and walking grips, correct weapon tilt and adjust aim alignment and firing animations. Melee targets the closest living enemy infantryman within a 120° forward arc and 4 m by default. Adjust both limits under Motion & Aim.
- **Vehicles and emplacements**. Tune normal and zoom views separately and adapt camera height to the unit. Give individual tanks, artillery pieces and mounted guns their own viewpoints and sight overlays.
- **Crosshairs and HUD**. Control the static reticle, impact marker and spread circle separately. Customize a crosshair that expands with movement and firing. Hide the bottom toolbar or first-person head model and reduce close-up clipping.
- **Fire and feedback**. Tune accuracy and recoil by view, and damage and camera shake by unit type. Customize hit sounds, kill markers and personal kill notices. Infantry options include directional damage indicators, a low-health tint and health regeneration in single-player or the editor.

### Updates, compatibility and security

Before updating, close the game, editor and launcher. Back up personal INI files, libraries and textures. See Readme-English.txt for details. Open the diagnostic log on Home and remove personal paths before sharing it.

Custom skeletons and resources in other mods can affect compatibility. For multiplayer, match resources on both PCs, enable compatibility mode and restart the game. Some features are limited. Melee plays only a local animation.

The launcher loads the included DLL into the game or editor process. Malware can use similar injection techniques, so security tools may flag this behavior. Verify the source and the SHA-256 supplied with the GitHub release. If unsure, do not run the files.
