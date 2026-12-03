# Xiaomi-AW21024-Notes

小米背部灯环硬件（Awinic AW21024）和 MIUI 灯光链路的逆向笔记。**纯文档仓库，没有代码。**

Reverse-engineering notes on the Xiaomi `aw21024` rear ring light and the MIUI lighting stack.

## 为什么会有这份东西

想把背灯从 MIUI 手里接管过来，先得搞清楚三件事：硬件怎么点、软件怎么调、中间哪一层可以插进去。这个仓库是这三件事的记录，包含能复现的实验、寄存器指纹、以及踩过的坑。

配套的模块是 [Xiaomi-LightEnhance](https://github.com/YunYanShaoKaoJiang/Xiaomi-LightEnhance)（在 `system_server` 里接管）。

## 文档

| 文件 | 内容 |
|---|---|
| [`docs/HARDWARE_aw21024.md`](docs/HARDWARE_aw21024.md) | sysfs 节点、`hwen` 总使能、`effect` 取值表、寄存器指纹、I2C 地址 |
| [`docs/MIUI_STACK.md`](docs/MIUI_STACK.md) | MIUI 灯光分层、灯 id、Settings 键、亮灭判定、优先级仲裁、HAL 行为 |
| [`docs/EXPERIMENTS.md`](docs/EXPERIMENTS.md) | 14 组实验（E1–E14），含耗时、故障复现和对照实验 |
| [`docs/OPEN_QUESTIONS.md`](docs/OPEN_QUESTIONS.md) | 还没验证的问题，每条都写了验证方法 |

## 几条最要紧的结论

- **`hwen` 是硬件总闸。** `hwen=0` 的时候写 `effect`、`brightness`、`color` 读回都正常、也保持不变，但灯就是不亮。所有软件呼吸类实验必须先把 `hwen` 置 1，否则结论全是错的（本仓库早期就犯过这个错误，见 E14 的说明）。
- **`effect` 不是使能的唯一通路。** 只写 `hwen` + `brightness` 不亮（E10）；但 MIUI 放音乐时全程没写过 `effect`，灯照样亮，`reg 0x01` 是 `0xff` 而不是 `effect=1` 时的 `0x60`——说明还有一条走 `run` / 图案引擎的通路（E12、E13）。
- **`effect=6` 和 `run` / `period` / `repeat` 不能碰。** 写过之后芯片图案引擎会被锁死，任何 `effect` 写入 100 ms 内回退成 `breath_leds_on`，停服务、杀 HAL、解绑 i2c、循环 `hwen` 都救不回来，**只能重启**（E4）。
- **动画走 `brightness`。** 写一次 `effect=6` 约 227 ms，`effect=0` 约 1246 ms，写 `brightness` 只要 0.1 ms（E3）。要动起来只能改 `brightness`。
- **MIUI 的虚拟灯 id 到 HAL 只剩 3 和 4。** 18（背灯）、19（音乐）、20（紧急）全部以平台 id 4 下发，详见 MIUI_STACK.md。

## 环境

Redmi K100 Pro Max / Android 17 / 澎湃 OS 4.0，root shell。`/sys/class/leds/aw21024_led/*`，属主 `system:system`，I2C `3-0030`。

## 注意

所有实验都在真机上跑，涉及系统状态的都先做了快照。**写 `run` / `period` / `repeat` / `effect=6` 会需要重启**，别在主力机上随手试。

## 许可

MIT
