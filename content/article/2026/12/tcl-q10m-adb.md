---
title: 'TCL Q10M 开启 ADB 实测：从 Mac 有线连接到局域网无线调试'
date: '2026-12-08'
categories:
    - Configuration
draft: true
---

给 TCL Q10M 开 ADB 的时候，我在隐藏菜单里打开了调试开关，用遥控器关机再开机，Mac 还是识别不到电视。后来拔掉电视电源重启，再用苹果单口转接器和 USB-A 公对公数据线，`adb devices` 才看到了电视。有线连通之后，就可以把 ADB 切到局域网里用。

# 打开 ADB 开关后拔电重启

在电视上进入「设置」→「系统」→「本机信息」，用遥控器依次按 **上、下、左、右**，调出隐藏的 **ADB 调试**开关并打开。

开完开关，拔掉电视电源插头，等约 5 到 10 秒再插回去开机。我这台 Q10M 用遥控器关开机没有生效，拔电冷启动后才连通。

# 先让 Mac 通过 USB 识别电视

我用的连接顺序是 **MacBook Pro → 苹果单口 USB-C 转 USB 转换器 → USB-A 2.0 公对公数据线 → 电视的 USB 2.0 口**。

试过的双头 USB-C 线和几款第三方多口扩展坞都没识别出来。我这次用苹果单口转接器接上了。

公对公的线要先确认规格。两端的 5 V 供电线（VBUS）如果直通，可能把电脑和电视的 USB 供电连在一起。复现时应选明确适用于设备调试、两端 VBUS 不直通的线。我这次记录了线材的接口和速率，线序没有记录。[USB-IF 关于 Standard-A 对 Standard-A 调试线的说明](https://compliance.usb.org/index.asp?Format=Standard&UpdateFile=Cables+and+Connectors&pubDate=20261005)

Mac 上先准备好 [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)，接好线后，在终端运行这条命令。

```sh
adb devices
```

列表里出现电视的序列号，且右边显示 `device`，就可以继续。列表为空的话，先回头检查电视有没有拔电重启，以及线是不是接在电视的 USB 2.0 口。

# 切到局域网 ADB

让 Mac 和电视接入同一个局域网。电视还连着 USB 时，执行：

```sh
adb tcpip 5555
```

这条命令让电视上的 ADB 监听 TCP 5555 端口。执行成功后拔掉 USB 线，在电视的网络设置里查到 IP 地址，然后连接。下面用 `192.168.1.100` 举例，执行前换成电视的实际 IP。

```sh
adb connect 192.168.1.100:5555
adb devices
```

如果列表里出现 `192.168.1.100:5555`，状态是 `device`，拔线后的连接就验证成功了。把 5555 端口的访问范围限制在可信局域网内。[Android Developers 的 ADB 有线转无线说明](https://developer.android.com/tools/adb)
