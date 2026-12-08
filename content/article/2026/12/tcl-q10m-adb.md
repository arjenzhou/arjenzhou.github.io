---
title: 'TCL Q10M 有线和无线 ADB 设置实测'
date: '2026-12-08'
categories:
    - Configuration
draft: true
---

我这台 TCL Q10M 有两个实测卡点。

- **启动方式**。打开 ADB 后，用遥控器关开机，Mac 仍识别不到电视。拔电冷启动后，USB 调试生效。
- **连接方式**。我试过的双头 USB-C 线和几款多口扩展坞均未识别电视。实测可用的链路是 MacBook Pro → 苹果单口 USB-C 转 USB 转换器 → USB-A 2.0 公对公数据线 → 电视的 USB 2.0 口。

# 开启有线 ADB

1. 进入电视「设置 → 系统 → 本机信息」，用遥控器依次按**上、下、左、右**，打开隐藏的 **ADB 调试**开关。
2. 拔掉电视电源，等 5–10 秒，再通电开机。
3. 按上面的链路接好线。在装有 Android SDK Platform-Tools 的 Mac 上运行 `adb devices`，确认电视状态为 `device`。 [Platform-Tools 下载](https://developer.android.com/tools/releases/platform-tools)

公对公数据线选两端 5 V 供电（VBUS）不直通的调试线，避免把两台设备的 USB 供电接在一起。 [USB-IF 调试线说明](https://compliance.usb.org/index.asp?Format=Standard&UpdateFile=Cables+and+Connectors&pubDate=20261005)

# 切换到无线 ADB

让 Mac 和电视接入同一局域网。保持 USB 连接，执行 `adb tcpip 5555`。

命令成功后拔掉 USB 线，在电视的网络设置里查到 IP，把示例中的 `192.168.1.100` 换成实际地址。

```sh
adb connect 192.168.1.100:5555
adb devices
```

列表中显示电视的 `IP:5555`，且状态为 `device`，即连接成功。将 5555 端口的访问范围限制在可信局域网内。 [Android 官方 ADB 说明](https://developer.android.com/tools/adb)
