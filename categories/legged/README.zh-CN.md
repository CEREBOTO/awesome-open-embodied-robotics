# 四足 / 腿式机器人

本页是 [Awesome Open Embodied Robotics](../../README.zh-CN.md) 的一部分，提供本类别的逐字段对照表和简短对比分析。整体清单见[首页](../../README.zh-CN.md)。

[English](README.md) · [贡献指南](../../CONTRIBUTING.zh-CN.md) · [许可证](../../LICENSE) · 数据：[`data/projects.yaml`](../../data/projects.yaml)

本类别内项目按**英文名称字母顺序**排列。星标数、价格、更新时间和商业关系都不参与排序。

硬件许可证与软件许可证分开记录，来源是 LICENSE 文件或官方许可证声明。找不到时填写「未知」。

仓库活跃度（星标、最近一次提交）记录于 **2026-11-21**（Asia/Shanghai）。YAML 中的提交时间是 UTC，这里转换为 Asia/Shanghai 显示。这些数字会变化，请当作快照。

## 对照表

| 图片 | 项目 | 维护者 | 简介 | 自由度 / 规格 | 电机与通信 | 约略 BOM 成本 | 软件生态 | 许可证（硬件 / 软件） | 仓库活跃度 | 购买渠道 | 核实状态 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Alexhuge1/Alexbotmini_hardware/main/1_Mechanic/Alexbotmini_V1.0/4_Photos/alexbotmini_stand.jpg" alt="AlexbotMini" width="120"> | [AlexbotMini](https://roboparty.feishu.cn/wiki/IRANwwUcWi8EpLkuGC3c3G3Envf)<br>([仓库](https://github.com/Alexhuge1/Alexbotmini_hardware)) | 萝博派对 / Alexhuge (Fourier-sponsored per official README) | 面向强化学习步态研究的开源双足机器人，提供机械、硬件和算法相关仓库。 | 12 (listed on the source index technical specs; treat as unverified if not restated in the short README)<br>Official README: lower body 700 mm, upper body 500 mm (about 1.2 m overall), human-proportioned | Fourier actuators (source index; official README names Fourier as sponsor but does not list a motor SKU in the short README)<br>通信：未知 | 未知 | 未知 | 硬件: BSD-3-Clause<br>软件: BSD-3-Clause | 星标 79<br>最近提交 2025-04-15 14:10 (Asia/Shanghai)<br>统计截至 2026-11-21 | 未知 | 已对源核查 |
| <img src="https://raw.githubusercontent.com/abdumutalipabay0/itwalks/main/dog/pictures/hero.webp" alt="itwalks 机器狗" width="120"> | [itwalks 机器狗](https://abdumutalipabay0.github.io/itwalks/)<br>([仓库](https://github.com/abdumutalipabay0/itwalks)) | Abay Abdumutalip | 可 3D 打印的四足机器人，使用十二个普通舵机（MG996R 或 DS3218 至 DS3235）和 ESP32，整机由一个参数化文件生成，附打印排版、采购清单、图文装配指南以及 MJCF 和 URDF 模型。 | 12 (three servos per leg: hip roll, hip pitch, knee)<br>Official README: 346 mm long, 2.8 kg with battery; no printed part needs support; 0.25 m/s in simulation with DS3235 servos, 0.17 m/s in simulation with MG996R | DS3218, DS3225 or DS3235 hobby servos ×12 (same printed parts); or MG996R ×12 (own print files)<br>通信：PWM from a PCA9685 servo board (I2C); ESP32 with its own WiFi page for the phone | About USD 640 with DS3235 servos, about USD 440 with MG996R (official parts.md) | MuJoCo | 硬件: MIT<br>软件: MIT | 星标 6<br>最近提交 2026-12-27 04:54 (Asia/Shanghai)<br>统计截至 2026-12-27 | 未知 | 未核实 |
| <img src="https://raw.githubusercontent.com/MuShibo/Micro-Wheeled_leg-Robot/master/4.Docs/Image/RobotReal.jpg" alt="桌面轮足机器人" width="120"> | [桌面轮足机器人](https://github.com/MuShibo/Micro-Wheeled_leg-Robot) | 世博同学 (MuShibo) | 桌面级双轮腿机器人，主控为 ESP32，腿部使用飞特总线舵机，轮部使用 simpleFOC 无刷驱动。 | 未知<br>ESP32 main board; four self-made PCBs; designed as a beginner-friendly open hardware project | Feetech bus servos (legs) and brushless wheel motors driven with L6234PD013TR / simpleFOC (README)<br>通信：Feetech servo bus; I2C for AS5600 encoders and MPU6050 IMU; Wi-Fi / WebSocket for the web UI | 未知 | 未知 | 硬件: 未知<br>软件: 未知 | 星标 3864<br>最近提交 2024-12-12 20:01 (Asia/Shanghai)<br>统计截至 2026-11-21 | 未知 | 已对源核查 |
| <img src="https://github.com/user-attachments/assets/e240c06e-769f-4c87-b65f-189a442cf1e9" alt="Open Duck Mini" width="120"> | [Open Duck Mini](https://github.com/apirrone/Open_Duck_Mini) | Antoine Pirrone and contributors | 受迪士尼 BDX 机器人启发的桌面尺度开源双足，提供公开 BOM、打印文件以及独立的运行时仓库。 | Unknown from a single official one-line spec in the hub README; community/docs materials describe a 14-DoF STS3215 layout — not copied here because it was not in the official hub README we opened<br>Official hub README: about 42 cm tall with legs extended; Raspberry Pi Zero 2W is used in the runtime repo | Feetech STS3215 (widely documented around the project; official runtime/docs materials)<br>通信：Feetech STS serial bus | Full BOM should be under USD 400 (official hub README) | MuJoCo | 硬件: Apache-2.0<br>软件: Apache-2.0 (hub repo); Unknown (runtime repo) | 星标 4762<br>最近提交 2026-01-31 18:28 (Asia/Shanghai)<br>统计截至 2026-11-21 | [Cereboto Open Duck Mini V2](https://cereboto.com/product/open-duck-mini-v2/) (Commercial kit) | 已对源核查 |
| <img src="https://raw.githubusercontent.com/unitreerobotics/Qmini/main/images/Qmini.jpeg" alt="宇树 Qmini" width="120"> | [宇树 Qmini](https://github.com/unitreerobotics/Qmini) | Unitree Robotics; training/deployment stack also from VSISLab, Shandong University | 可完全 3D 打印的开源双足，使用 11 个宇树 8010 电机，参考主控为树莓派 4B，并有配套的强化学习部署栈。 | 11 motors (10 for locomotion, 1 neck reserved for expansion; official README)<br>Official README: assemble in about 3–5 hours after printing; Raspberry Pi 4 Model B as the default reference controller | 11× Unitree 8010 (GO-M8010-6 in related docs)<br>通信：Unknown (related write-ups mention RS-485 for Unitree 8010-style actuators, but this was not copied from the official README we opened) | 未知 | Isaac Gym | 硬件: CC BY-NC-SA 4.0<br>软件: MIT (RoboTamer4Qmini); CC BY-NC-SA 4.0 (Qmini repo, which also contains models and DIY files) | 星标 906<br>最近提交 2025-09-17 16:11 (Asia/Shanghai)<br>统计截至 2026-11-21 | 未知 | 已对源核查 |

## 对比分析

这一批里其实没有经典四足，全部是双足或轮腿，是从源网站的「双足机器人」分类改归到本类的。Open Duck Mini 是桌面尺度（约 42 厘米）双足，官方枢纽仓库写明完整 BOM 低于 400 美元，使用飞特 STS3215，许可证为 Apache-2.0。宇树 Qmini 是可 3D 打印双足，使用 11 个宇树 8010 电机，参考主控为树莓派 4B；官方仓库为 CC BY-NC-SA 4.0，没有找到 BOM 总价。AlexbotMini 是傅利叶赞助的约 1.2 米级双足（README：下半身 700 毫米、上半身 500 毫米），硬件仓库为 BSD-3-Clause；未确认到公开的 BOM 总价。桌面轮足机器人是桌面级双轮腿设计，主控 ESP32，腿部为飞特总线舵机，轮部为 FOC 无刷电机；仓库中没有找到 LICENSE 文件。 之后加入的 itwalks 机器狗是经典四足：十二个普通舵机、ESP32、3D 打印零件，全部采用 MIT 许可证。

## 免责声明

成本、交期和购买信息都会变化。购买或动手制作前，请向官方项目核实价格与许可证。本目录不构成对任何卖方的背书，也不构成许可证方面的法律意见。

_由 `scripts/generate_readme.py` 根据 `data/projects.yaml` 生成。对源核查快照：2026-11-21（Asia/Shanghai）。_
