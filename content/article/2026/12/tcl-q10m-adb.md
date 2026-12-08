---
title: 'TCL Q10M 有线和无线 ADB 设置实测'
date: '2026-12-08'
categories:
    - Configuration
draft: true
---

我有一台 TCL Q10M，想在 MacBook Pro 上用 ADB 调试电视，配好后就能通过局域网连接。先接 USB 时就遇到了问题。打开电视上的 ADB 开关，用遥控器关机再开机，Mac 上的 `adb devices` 还是空的。

线材、苹果单口转接器和电视 USB 口都没换。拔电冷启动后，Mac 就能识别到电视了。

拔电前我也试了双头 USB-C 线和几款多口扩展坞，当时都没识别。下面是冷启动后跑通的接法。

# 开启 USB ADB

1. 在电视上进入「设置 → 系统 → 本机信息」，用遥控器依次按**上、下、左、右**，打开隐藏的 **ADB 调试**开关。
2. 拔掉电视电源，等约 5–10 秒再通电开机。
3. 按这条链路接线。**MacBook Pro → 苹果单口 USB-C 转 USB 转换器 → USB-A 2.0 公对公数据线 → 电视 USB 2.0 口**。

复现时用两端 5 V 供电（VBUS）不直通的公对公调试线，避免两台设备的 USB 供电相连。 [USB-IF 的 A 对 A 调试线说明](https://compliance.usb.org/index.asp?Format=Standard&UpdateFile=Cables+and+Connectors&pubDate=20261005)

在装有 Android SDK Platform-Tools 的 Mac 上运行 `adb devices`。电视的序列号出现在列表里，状态为 `device`，有线就通了。 [Platform-Tools 下载](https://developer.android.com/tools/releases/platform-tools)

# 切到局域网 ADB

让 Mac 和电视接入同一个局域网。保持 USB 连接，运行下面这条命令。

```sh
adb tcpip 5555
```

命令成功后拔掉 USB 线，从电视的网络设置查看 IP，替换下面的示例地址。

```sh
adb connect 192.168.1.100:5555
adb devices
```

拔线后，`adb devices` 列出电视的 `IP:5555`，状态为 `device`，即无线连接成功。将 5555 端口的访问范围限制在可信局域网内。 [Android 官方 ADB 流程](https://developer.android.com/tools/adb)
