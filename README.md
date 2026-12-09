# Hackintosh-Code01

机械革命 Code01 Ver 2.0 的 OpenCore 配置，同步自内置硬盘的 EFI。机型为 `MacBookPro16,2`，硬件为 AMD Ryzen 7 6800H 和 AMD Radeon 680M，系统为 macOS Tahoe 26.7.2。

## 当前硬盘配置（2026-12-09）

- 系统为 macOS Tahoe 26.7.2（`25G332`）。OpenCore 1.0.9 使用 DEBUG 构建。日志输出已关闭，`Target=0`、`DisplayLevel=0`，AppleDebug、ApplePanic、SysReport 均关闭。DebugEnhancer 已禁用。
- 菜单使用 OpenCanopy，主题为黑底白图标的 `Blackosx\PlainWhite`。`Timeout=0` 表示等待手动选择。常用入口为 macOS 和 Windows，维护工具列为辅助项，按空格可显示。旧安装器的隐藏标记保存在 macOS Preboot 卷，复制 EFI 不会带走这个标记。
- `DisableIoMapper=true`。当前启动参数为 `-amfipassbeta -vi2c-force-polling -rmbnomode2 -rmbvcnprep -rmbcmdstaging -rmballoclow -rmbnousb4sleep -rmbnonvcopy -rmbsvgaveto alcid=37 bt_pcie_srs=1 bt-transport-override=0`。
- 内置 EFI 已升级到 Arxusion 2.4.3。无线驱动使用 Tahoe 包，蓝牙驱动使用同版本的 AirportMtkBt 包。已移除 SimpleMtkBtFw 并禁用 BlueToolFixup。三个新驱动均已从硬盘读回校验，重启后还需验证实际加载和 AirDrop 收发。
- 音频使用 SimpleHDA 1.0.3 RELEASE、AppleALC 1.9.8 和 `alcid=37`。驱动来自 laobamac 的 Tahoe 发布包。重启后的播放、录音和耳机切换待实测。
- 本次核对了硬盘文件与配置。更新后的菜单、双系统冷启动和长期稳定性仍待实机复测。

## 此前实测

本机已用内置硬盘的 `MacBookPro16,2` 配置启动，内屏正常。内置摄像头在这份配置下恢复了画面。下表其余功能沿用此前在 1401 上的实测记录。公开副本仍需补齐文件和机器身份，见下方使用说明。

| 功能 | 实测 |
|---|---|
| Radeon 680M | RembrandtGfx 驱动 2560×1600、120 Hz ，支持 Metal 3。 |
| CPU 温度与频率 | AMDRyzenCPUPowerManagement 与 SMCAMDProcessor 3.34.0 温度频率正常 |
| 电池状态 | 能读取电量百分比和充电状态。 |
| 内置摄像头 | 机主于 2026-11-28 确认恢复画面。[排查记录](#内置摄像头恢复记录) |

## 此前测试的限制

| 功能 | 当前 |
|---|---|
| 视频硬解 | VideoToolbox 对 H.264 和 HEVC 的硬件解码能力查询均返回 `false`。 |
| 摄像头模式切换 | 640×480 模式切换，以及重启后能否持续出画面，仍待复测。 |
| 双风扇转速 | 尚未确认 `GETC(1)` 两路读数与两只风扇实际 RPM 的对应关系。 |
| Wi-Fi、 AirDrop | 旧版切换 Wi-Fi 需要重启。2.4.3 的网络切换和 AirDrop 双向传输待复测。 |

## 内置摄像头恢复记录

这颗 SunplusIT 摄像头的 USB ID 为 `13d3:784b`，接在 `XHC2/HS01`。USB 映射将它标为内置端口（`UsbConnector=255`）。机主确认同一镜头在 Windows 有画面，Windows 安装日志显示视频接口使用 `usbvideo.inf`。

1. 在 Tahoe 26.7.2（`25G332`）上，640×360 的 MJPEG 和未压缩 YUY2 都能出帧，但画面全黑。用手遮住再移开镜头时，YUY2 收到 405 帧，抽查的 55 帧亮度始终为视频黑位 `Y=16`。
2. 在 macOS 中临时把曝光切到手动，分别试了 2 毫秒和 30 毫秒。设备确认收到了两档设置，画面仍黑。切回自动后，少量像素略高于黑位。停止采集后，从 USB 读回的曝光时间为 15.6 毫秒，增益为 4。
3. 当天 09:18，同一颗摄像头再次以 `640×360 YUY2` 开流，随后机主确认画面恢复。曝光测试到确认恢复之间没有重启，内核启动参数一直保留 `-rmbxhciintr1`。目前还无法确定哪一步使画面恢复。

曝光和视频格式都是本次运行时的设置。该次测试使用了 [11 月 28 日的配置](https://github.com/gxvince/Hackintosh-Code01/blob/5fe2557/EFI/OC/config.plist)。

## 使用范围

原盘有 5 张 ACPI 表、3 个 UEFI 驱动、28 个顶层 kext 和 7 个内嵌插件。Kernel/Add 共 31 项，其中 29 项启用。公开版附 22 个顶层 kext，另有 6 个需自行补齐。

1. 按[下载清单](DOWNLOADS.md)补齐 6 个启用的 kext。RembrandtGfx 提供源码和构建说明，尚未找到与原机一致的显卡驱动下载。
2. 按[主题下载说明](DOWNLOADS.md#补齐-plain-white-图标)补齐 4 个图标。Windows 用户保留自己磁盘上的 Windows Boot Manager。
3. 在 [config.plist](EFI/OC/config.plist) 中为自己的 MacBookPro16,2 身份填写 SystemSerialNumber、MLB、SystemUUID 和 ROM。
4. 原机为内屏注入了本机 VBIOS。请核实自己的硬件，再将本机 VBIOS 填回 GPU 设备属性的 `ATY,bin_image`。公开版已清除本机蓝牙身份数据。

[SHA256SUMS](SHA256SUMS) 校验仓库中全部 EFI 文件。[原盘依赖清单](DEPENDENCIES.md) 可核对另行下载的文件。公开版未单独上机启动测试。

[OpenCore](https://github.com/acidanthera/OpenCorePkg) · [CPU 温度驱动 v3.34.0](https://github.com/DrogaBox/SMCAMDProcessor-personal/releases/tag/v3.34.0)


## UEFI 驱动与工具

| 文件 | 用途 | 来源 |
|---|---|---|
| OpenRuntime.efi | 提供 OpenCore 运行时服务 | [OpenCore 1.0.9 DEBUG，ebea824](https://github.com/dortania/build-repo/releases/tag/OpenCorePkg-ebea824) |
| OpenHfsPlus.efi | 读取 HFS+ 文件系统 | 同一构建包的 X64 Drivers |
| OpenCanopy.efi | 显示图形启动菜单 | 同一构建包的 X64 Drivers |
| OpenShell.efi | UEFI 命令行 | [OpenCore 1.0.8 RELEASE](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8) |
| OpenControl.efi | OpenCore 控制工具 | 同一 1.0.8 RELEASE 包 |
| Save UEFI Memory Map | 用 OpenShell 和本机 startup.nsh 保存内存图 | Tools 子目录中的 OpenShell 与上表同一文件 |

三个 UEFI 驱动均已启用，均与 1.0.9 包内文件逐字节一致。两个工具程序也已与本地保存的 1.0.8 包核对。

## 内核扩展和内嵌插件

版本取自每个包的 CFBundleVersion。「未列入」指 Kernel/Add 没有该路径。项目链接标明来源，主程序或纯配置包的 Info.plist 与下载缓存一致时另有标注。逐文件校验值见[原盘清单](DEPENDENCIES.md)。

| 驱动或父包 / 插件 | 包版本 | 配置 | 用途 | 来源 |
|---|---|---|---|---|
| AMDRyzenCPUPowerManagement | 3.34.0 | 启用 | Ryzen 电源管理 | [项目源码](https://github.com/DrogaBox/SMCAMDProcessor-personal/tree/v3.34.0) |
| AMFIPass | 1.4.1 | 启用 | AMFI 兼容 | [上游](https://raw.githubusercontent.com/dortania/OpenCore-Legacy-Patcher/HEAD/payloads/Kexts/Acidanthera/AMFIPass-v1.4.1-RELEASE.zip)，与本地[下载包解压件](https://github.com/dortania/OpenCore-Legacy-Patcher/raw/main/payloads/Kexts/Acidanthera/AMFIPass-v1.4.1-RELEASE.zip)一致 |
| AirportMtkWlan | 2.4.3 | 启用 | 联发科 Wi-Fi 与 AWDL | [Arxusion v2.4.3](https://github.com/Arxusion/AirportMtkWlan/releases/tag/v2.4.3) |
| AirportMtkBtPatcher | 2.4.3 | 启用 | 蓝牙兼容补丁 | [Arxusion v2.4.3](https://github.com/Arxusion/AirportMtkWlan/releases/tag/v2.4.3) |
| AirportMtkBtFw | 2.4.3 | 启用 | 联发科蓝牙固件加载 | [Arxusion v2.4.3](https://github.com/Arxusion/AirportMtkWlan/releases/tag/v2.4.3) |
| AppleALC | 1.9.8 | 启用 | 板载 HDA 音频适配 | [项目源码](https://github.com/acidanthera/AppleALC) |
| AppleMCEReporterDisabler | 1.2 | 启用 | 阻止 AppleMCEReporter 在 AMD 平台加载 | [上游](https://github.com/acidanthera/bugtracker/files/3703498/AppleMCEReporterDisabler.kext.zip)，与本地[下载包解压件](https://github.com/acidanthera/bugtracker/files/3703498/AppleMCEReporterDisabler.kext.zip)一致 |
| BlueToolFixup | 2.7.3 | 禁用 | 蓝牙协议栈兼容 | [项目源码](https://github.com/acidanthera/BrcmPatchRAM/tree/65389020769837e92e9fb939bac34bd9a3e25bb2)，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/BrcmPatchRAM-6538902/BrcmPatchRAM-2.7.3-RELEASE.zip)一致 |
| BrightnessKeys | 1.0.3 | 启用 | 屏幕亮度快捷键 | [项目源码](https://github.com/acidanthera/BrightnessKeys) |
| Code01FanProbeV2 | 1.1.0 | 未列入 | 读取风扇诊断信息 | Code01 专用风扇探测工具，确切源码提交未核实 |
| Code01SMCFans | 1.0.0 | 启用 | 通过 SMC 提供风扇数据 | Code01 专用 SMC 风扇插件，确切源码提交未核实 |
| DebugEnhancer | 1.1.1 | 禁用 | 内核调试辅助 | [项目源码](https://github.com/acidanthera/DebugEnhancer) |
| ECEnabler | 1.0.6 | 启用 | 嵌入式控制器字段访问 | [下载 ZIP](https://github.com/dortania/build-repo/releases/download/ECEnabler-29dcde7/ECEnabler-1.0.6-RELEASE.zip)，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/ECEnabler-29dcde7/ECEnabler-1.0.6-RELEASE.zip)一致 |
| Lilu | 1.7.3 | 启用 | 内核补丁框架 | [项目源码](https://github.com/acidanthera/Lilu)，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/Lilu-0249c3a/Lilu-1.7.3-RELEASE.zip)一致 |
| NVMeFix | 1.1.3 | 启用 | NVMe 电源管理 | [项目源码](https://github.com/acidanthera/NVMeFix) |
| RTL812xLucy | 1.1.302 | 启用 | Realtek 有线网卡 | [项目源码](https://github.com/Mieze/RTL812xLucy/tree/v1.1.3)，与本地[下载包解压件](https://github.com/Mieze/RTL812xLucy/releases/download/v1.1.3/RTL812xLucy-V1.1.3.zip)一致 |
| RembrandtGfx | 0.1.0 | 启用 | Radeon 680M 图形适配 | [上游](https://github.com/wzh4869/Radeon-680M-Hackintosh/blob/HEAD/docs/build.zh-CN.md)，原机精确构建未确认 |
| RestrictEvents | 1.1.6 | 启用 | 系统事件及 CPU 型号显示修正 | [项目源码](https://github.com/acidanthera/RestrictEvents) |
| SMCAMDProcessor | 3.34.0 | 启用 | 向 SMC 提供 AMD CPU 传感器数据 | [项目源码](https://github.com/DrogaBox/SMCAMDProcessor-personal/tree/v3.34.0)，本机主程序与上一版不同，确切提交未确认 |
| SMCBatteryManager | 1.3.9 | 启用 | 电池状态 | [项目源码](https://github.com/acidanthera/VirtualSMC)，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/VirtualSMC-b5c62c2/VirtualSMC-1.3.9-RELEASE.zip)一致 |
| SimpleHDA | 1.0.3 | 启用 | 在 Tahoe 恢复 AppleHDA，配合 AppleALC 使用 | [下载 ZIP](https://github.com/laobamac/SimpleHDA/releases/download/v1.0.3/SimpleHDA-Tahoe-v1.0.3-RELEASE.zip) |
| USBToolBox | 1.2.0 | 启用 | USB 端口映射框架 | [下载 ZIP](https://github.com/USBToolBox/kext/releases/download/1.2.0/USBToolBox-1.2.0-RELEASE.zip)，与本地[下载包解压件](https://github.com/USBToolBox/kext/releases/download/1.2.0/USBToolBox-1.2.0-RELEASE.zip)一致 |
| UTBMap | 1.1 | 启用 | 本机 USB 端口定义 | 本机 USB 端口映射 |
| VirtualSMC | 1.3.9 | 启用 | SMC 模拟 | [项目源码](https://github.com/acidanthera/VirtualSMC)，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/VirtualSMC-b5c62c2/VirtualSMC-1.3.9-RELEASE.zip)一致 |
| VoodooI2C | 2.9.1 | 启用 | I²C 控制器支持 | [项目源码](https://github.com/VoodooI2C/VoodooI2C/tree/0271bbddda610fdbb553a37a7edf061054d1ff20)，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/VoodooI2C-0271bbd/release.zip)一致 |
| VoodooI2C / VoodooGPIO | 1.1 | 启用 | GPIO 中断支持 | 随 [项目源码](https://github.com/VoodooI2C/VoodooI2C/tree/0271bbddda610fdbb553a37a7edf061054d1ff20) 提供，[VoodooGPIO](https://github.com/VoodooI2C/VoodooGPIO)，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/VoodooI2C-0271bbd/release.zip)一致 |
| VoodooI2C / VoodooI2CServices | 1 | 启用 | I²C 配套服务 | 随 [项目源码](https://github.com/VoodooI2C/VoodooI2C/tree/0271bbddda610fdbb553a37a7edf061054d1ff20) 提供，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/VoodooI2C-0271bbd/release.zip)一致 |
| VoodooI2C / VoodooInput | 1.1.7 | 启用 | 输入事件 | 随 [项目源码](https://github.com/VoodooI2C/VoodooI2C/tree/0271bbddda610fdbb553a37a7edf061054d1ff20) 提供，[VoodooInput](https://github.com/acidanthera/VoodooInput)，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/VoodooI2C-0271bbd/release.zip)一致 |
| VoodooI2CHID | 1 | 启用 | I²C HID 输入设备 | [项目源码](https://github.com/VoodooI2C/VoodooI2CHID/tree/27277936bc16c215ae7f9b31e76e3231778d04bd)，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/VoodooI2C-0271bbd/release.zip)一致 |
| VoodooPS2Controller | 2.3.8 | 启用 | PS/2 控制器 | [项目源码](https://github.com/acidanthera/VoodooPS2/tree/7eab4a344d901d1e4aa6ece4189ecde5a7356287)，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/VoodooPS2-7eab4a3/VoodooPS2Controller-2.3.8-RELEASE.zip)一致 |
| VoodooPS2Controller / VoodooInput | 1.1.7 | 未列入 | 输入事件 | 随 [项目源码](https://github.com/acidanthera/VoodooPS2/tree/7eab4a344d901d1e4aa6ece4189ecde5a7356287) 提供，[VoodooInput](https://github.com/acidanthera/VoodooInput)，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/VoodooPS2-7eab4a3/VoodooPS2Controller-2.3.8-RELEASE.zip)一致 |
| VoodooPS2Controller / VoodooPS2Keyboard | 2.3.8 | 启用 | PS/2 键盘 | 随 [项目源码](https://github.com/acidanthera/VoodooPS2/tree/7eab4a344d901d1e4aa6ece4189ecde5a7356287) 提供，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/VoodooPS2-7eab4a3/VoodooPS2Controller-2.3.8-RELEASE.zip)一致 |
| VoodooPS2Controller / VoodooPS2Mouse | 2.3.8 | 未列入 | PS/2 鼠标 | 随 [项目源码](https://github.com/acidanthera/VoodooPS2/tree/7eab4a344d901d1e4aa6ece4189ecde5a7356287) 提供，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/VoodooPS2-7eab4a3/VoodooPS2Controller-2.3.8-RELEASE.zip)一致 |
| VoodooPS2Controller / VoodooPS2Trackpad | 2.3.8 | 未列入 | PS/2 触控板 | 随 [项目源码](https://github.com/acidanthera/VoodooPS2/tree/7eab4a344d901d1e4aa6ece4189ecde5a7356287) 提供，与本地[下载包解压件](https://github.com/dortania/build-repo/releases/download/VoodooPS2-7eab4a3/VoodooPS2Controller-2.3.8-RELEASE.zip)一致 |
| XhciNudge | 1.0.0 | 启用 | XHCI 控制器适配 | [项目源码](https://github.com/MonkaKokosowa/XhciNudge)，与本地[下载包解压件](https://github.com/MonkaKokosowa/XhciNudge/releases/download/1.0/XhciNudge-1.0.0.zip)一致 |
