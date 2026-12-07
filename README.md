# Controller Race Haptics

**Feel the physics. Drive at the limit.**

Telemetry-driven controller haptics for racing simulators.

![Platform · Windows x64](https://img.shields.io/badge/Platform-Windows%20x64-0078D4) ![Edition · Free / Pro](https://img.shields.io/badge/Edition-Free%20%2F%20Pro-8250DF) ![Languages · 6](https://img.shields.io/badge/Languages-6-007EC6)

![Controller · DualSense](https://img.shields.io/badge/Controller-DualSense-003791) ![Controller · Xbox](https://img.shields.io/badge/Controller-Xbox-107C10) ![Feedback · Telemetry](https://img.shields.io/badge/Feedback-Telemetry-007EC6)

![Sim · LMU](https://img.shields.io/badge/Sim-LMU-2274A5) ![Sim · ACC](https://img.shields.io/badge/Sim-ACC-CF222E) ![Sim · iRacing](https://img.shields.io/badge/Sim-iRacing-007EC6) ![Sim · rFactor 2](https://img.shields.io/badge/Sim-rFactor%202-E67E22)

[![GitHub stars](https://img.shields.io/github/stars/zonda-xu/Controller-Race-Haptics-public)](https://github.com/zonda-xu/Controller-Race-Haptics-public/stargazers) [![Open issues](https://img.shields.io/github/issues/zonda-xu/Controller-Race-Haptics-public)](https://github.com/zonda-xu/Controller-Race-Haptics-public/issues) [![Privacy · Policy](https://img.shields.io/badge/Privacy-Policy-007EC6)](PRIVACY.md)

## Overview / 产品介绍

Feel a kerb through the grips while your brake trigger signals ABS intervention. CRH reads telemetry from the simulator you select and maps each cue to the channels your controller can drive. On a USB DualSense, adaptive triggers and left/right voice coils can carry different effects. On an Xbox-compatible pad with grip motors only, choose whether braking and traction warnings or road and kerb detail take priority.

压上路肩时，握把可以传递路面起伏，刹车扳机同时提示 ABS 介入。CRH 根据所选模拟器的遥测和手柄可用通道分配反馈。USB DualSense 支持自适应扳机与左右音圈。如果 Xbox 兼容手柄只有握把振动，可以选择优先感受制动与牵引提示，或路面与路肩细节。

[![DualSense road and kerb settings in CRH 1.0.0 / 路面与路肩设置](store/en/04-road.png)](store/en/04-road.png)

## Supported Simulators / 支持的模拟器

| Simulator | What you can feel / 反馈特点 |
| --- | --- |
| Le Mans Ultimate | On supported non-ABS cars, wheel slip, contact and load inform Pro braking warnings and a learned brake reference. 支持的无 ABS 车型可依据逐轮滑移、接地与载荷生成临界预警和学习制动参考。 |
| Assetto Corsa Competizione | Native ABS and TC intervention, tyre slip and kerb detail. 可感受游戏报告的 ABS、TC 介入及轮胎滑移与路肩变化。 |
| iRacing | Left/right suspension cues and an outside-grip cue in corners. Pro estimates over-braking from comparable braking events. 左右握把表达同侧悬架运动，过弯时外侧更强。Pro 根据相似制动过程的减速效率估计过制动风险。 |
| rFactor 2 | Wheel contact and load via the rF2 Shared Memory Map plugin. Pro braking cues depend on car data and driving assists. 需启用共享内存插件，高级制动提示取决于车型数据与驾驶辅助设置。 |

## Key Features / 核心功能

![DualSense · Adaptive Triggers](https://img.shields.io/badge/DualSense-Adaptive%20Triggers-003791) ![DualSense · Voice Coil](https://img.shields.io/badge/DualSense-Voice%20Coil-003791) ![Pro · Brake Learning](https://img.shields.io/badge/Pro-Brake%20Learning-8250DF)

![Feedback · ABS / TC](https://img.shields.io/badge/Feedback-ABS%20%2F%20TC-007EC6) ![Pro · Per-Car Profiles](https://img.shields.io/badge/Pro-Per--Car%20Profiles-8250DF) ![Input · Real-time Telemetry](https://img.shields.io/badge/Input-Real--time%20Telemetry-007EC6)

| | Free / 免费 | Pro / 按游戏买断 |
| --- | --- | --- |
| Games / 游戏 | Switch freely, one active simulator at a time. 四款游戏可切换，每次启用一款。 | One permanent purchase unlocks Pro for the selected simulator. 一次购买解锁对应游戏的高级功能。 |
| Feedback / 反馈 | Default tuning, road and kerb effects, ABS/TC where available. 默认调校、基础路感及游戏可提供的 ABS/TC 提示。 | Advanced braking, traction and road effects according to available telemetry. 高级制动、牵引和路感取决于游戏可提供的数据。 |
| Profiles / 配置 | Default car settings. 默认车型参数。 | Tune, import and share per-car profiles. 可逐车调校、导入和分享配置。 |

A learned braking reference reflects earlier stops under comparable conditions. A compatible adaptive trigger can express it as resistance. Xbox vibration motors convey active warnings through the available trigger or grip channels.

学习制动参考来自相似工况下的历史制动。支持阻力的扳机可以形成制动墙，Xbox 手柄通过可用的扳机或握把马达传递动态预警。

## Engineering Quality / 工程质量

Windows automation checks the x64 MSIX build and launch, language resources, iRacing feedback routing, and USB output for DualSense and DualSense Edge. The USB checks compare the bytes sent for active feedback and stop commands. Physical response time and feel require measurement on the controller.

Windows 自动化检查覆盖 x64 MSIX 构建与启动、语言资源、iRacing 反馈分配，以及普通 DualSense 和 Edge 的 USB 活动与停止指令。实际振动何时到达手上、不同提示能否分辨，需要连接实体手柄验证。

## Languages / 多语言

Choose a language for the full product description, hardware requirements and four captioned screenshots. 选择语言可查看完整介绍、设备要求和四张带图注的界面截图。

| 语言 / Language | 简介 / Overview | 界面预览 / Preview |
| --- | --- | --- |
| [**简体中文**](store/zh-CN/README.md) | 通过手柄感受路肩、刹车和牵引力变化。CRH 根据模拟器遥测和手柄可用的振动通道生成反馈。 | [<img src="store/zh-CN/01-games.png" width="220" alt="展开游戏列表，选择 LMU、ACC、iRacing 或 rFactor 2。">](store/zh-CN/01-games.png) |
| [**English**](store/en/README.md) | Feel the difference between a kerb strike and a braking warning. CRH turns racing telemetry into feedback your controller can play. | [<img src="store/en/02-controller.png" width="220" alt="Select Xbox or compatible gamepads, refresh the controller list and check the connection state.">](store/en/02-controller.png) |
| [**Français**](store/fr/README.md) | Ressentez la différence entre un passage sur un vibreur et une alerte de freinage. CRH traduit la télémétrie en sensations adaptées à votre manette. | [<img src="store/fr/03-triggers.png" width="220" alt="L’onglet des gâchettes présente le profil actif et les commandes de création, d’importation et de partage. La modification des profils par voiture nécessite Pro pour ce jeu.">](store/fr/03-triggers.png) |
| [**Español**](store/es/README.md) | Distingue al tacto un piano de un aviso de frenada. CRH convierte la telemetría del simulador en efectos que tu mando puede reproducir. | [<img src="store/es/04-road.png" width="220" alt="Los ajustes de vibración del DualSense incluyen la salida de audio, los canales izquierdo y derecho y los efectos de los pianos.">](store/es/04-road.png) |
| [**Русский**](store/ru/README.md) | Почувствуйте на геймпаде наезд на поребрик и приближение к пределу торможения. CRH формирует отклик по телеметрии симулятора с учётом возможностей устройства. | [<img src="store/ru/02-controller.png" width="220" alt="Выберите геймпады Xbox и совместимые модели, обновите список устройств и проверьте состояние подключения.">](store/ru/02-controller.png) |
| [**العربية**](store/ar/README.md) | ميّز بيديك بين ملامسة حافة الحلبة والتنبيه إلى شدة الفرملة. يحوّل CRH بيانات المحاكاة إلى مؤثرات تناسب قدرات وحدة التحكم لديك. | [<img src="store/ar/01-games.png" width="220" alt="افتح قائمة الألعاب واختر LMU أو ACC أو iRacing أو rFactor 2.">](store/ar/01-games.png) |

截图来自 Windows x64 正式版 1.0.0，展示免费版在未连接手柄、模拟器未运行时的界面。各通道显示的是此时的实际状态。

Screenshots show version 1.0.0 for Windows x64 in the free tier, with no controller or simulator connected. Output indicators reflect that state.

[Download all descriptions and screenshots / 下载六语说明与截图（ZIP）](https://github.com/zonda-xu/Controller-Race-Haptics-public/archive/refs/heads/main.zip)

## Support & Privacy / 支持与隐私

For device issues, include the simulator, controller model and connection type. 反馈设备问题时，请注明模拟器、手柄型号以及 USB、蓝牙或无线接收器等连接方式。Issues 为公开页面，请勿发布账号或订单信息。

[CRH support / 项目反馈](https://github.com/zonda-xu/Controller-Race-Haptics-public/issues) · [Privacy policy / 隐私政策](PRIVACY.md)
