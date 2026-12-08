---
title: '给 TCL Q10M 开无线 ADB，我先在 USB 这一步卡住了'
date: '2026-12-08'
categories:
    - Configuration
draft: true
---

我给 TCL Q10M 打开了 ADB，拿遥控器关机再开机，回到 Mac 上敲了一遍 `adb devices`。

设备列表是空的。

电视上的开关藏在「设置」→「系统」→「本机信息」里。进到这一页，用遥控器按一遍**上、下、左、右**，就能看到 ADB 调试开关。我这台电视开完开关，用遥控器关开机没生效。把电源插头拔下来，等几秒再插回去，冷启动之后才连上。拔电后可以留 5 到 10 秒。

线这块也折腾了一下。双头 USB-C 线试过，Mac 没认出来。换了几款第三方多口扩展坞，也是一样。接通的是 MacBook Pro 加苹果单口 USB-C 转 USB 转换器，再用一根 USB-A 2.0 公对公数据线，插电视的 USB 2.0 口。

说到公对公线，买的时候得看一眼线序。两头的 5 V 供电线（VBUS）直接相通，可能把两台设备的 USB 供电接在一起。复现时选明确用于设备调试、两端 VBUS 不直通的线。我这根线只记了接口和速率，线序没记下来。[USB-IF 的 A 对 A 调试线说明](https://compliance.usb.org/index.asp?Format=Standard&UpdateFile=Cables+and+Connectors&pubDate=20261005)

Mac 上装好 [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)，线接好，再敲一次开头那条命令。

```sh
adb devices
```

看到电视的序列号，后面跟着一个 `device`，这一步就通了。

这时候线还插着。让 Mac 和电视待在同一个局域网里，再跑下面这条命令，让电视上的 ADB 开始监听 TCP 5555 端口。

```sh
adb tcpip 5555
```

命令成功之后就可以拔掉 USB 线了。在电视的网络设置里查到 IP，把下面的 `192.168.1.100` 换成电视的实际地址。

```sh
adb connect 192.168.1.100:5555
adb devices
```

再看一眼设备列表。现在跟在 `device` 前面的是电视的 IP 和端口，USB 线已经拔了。之后在同一个局域网里重新连电视，直接用 `adb connect` 就行。这个端口留给自己信任的局域网用。[Android Developers 的 ADB 有线转无线说明](https://developer.android.com/tools/adb)
