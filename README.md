# TX tools

**TX tools，做最好用的免费工具箱。**

天选超频团队为 Windows 游戏本制作的硬件监控与调校工具。可以先查看电脑的运行状态，再决定是否调整 CPU、内存和电源设置。

## 下载与运行

前往本仓库的 **Releases** 页面，打开 **TX tools v1.3**，在 **Assets** 下下载 `TXToolbox.exe`。如果你只想运行软件，下载这一个文件即可。

- 适用环境为 Windows x64。启动需要管理员权限，部分传感器和调校功能需要兼容的固件及 PawnIO 驱动。
- 将 EXE 放在固定目录，尤其是准备开启登录自启动时。更新前请先从系统托盘退出旧版。
- 首次使用建议先看「硬件概览」，再打开「TX 信息」选择桌面自检或游戏自检。这两个入口用于查看数据。
- 此版本使用天选超频团队的自签代码签名证书。Windows 可能显示「未知发布者」或「证书链不受信任」。自签名无法提供公共证书机构的身份认证。请核对文件哈希和证书指纹，无需安装证书或改变系统信任设置。

## 功能一览

| 页面 | 可以做什么 |
| --- | --- |
| 硬件概览 | 查看 CPU、CCD 频率、温度、功耗、显卡和内存状态 |
| TX 信息 | 在桌面顶部刘海或游戏浮窗中查看 FPS、帧时间、Low 帧、逐核负载、显卡、内存和网络等读数 |
| 内存超频 | 查看 AMD DDR5 固件参数，编辑频率和时序，导入、导出配置，预览变更并核对回读 |
| CPU 分核降压 | 读取及调整逐核 CO、运行电压对齐与逐核搜索、验证稳定性、管理 PBO 频率上限 |
| 夯 | 管理 Windows 更新暂停、电源计划及高级选项可见性 |
| 设置 | 切换四种主题，设置登录启动、启动后隐藏和关闭到托盘 |

### 怎样看监控读数

桌面 FPS 统计 Windows 桌面合成，画面静止时读数会下降。要查看游戏帧率，请启用游戏内监控，必要时指定游戏进程。窗口和无边框模式可以使用 TX 浮窗，独占全屏需要兼容的 RTSS 环境。

- **1% Low / 0.1% Low** 分别在积累 100 / 1000 个有效帧间隔后显示。比较不同配置前可用「重置帧统计」重新开始。
- **T0 / T1** 表示同一个物理核心上的逻辑线程。CPU VID 表示请求电压。
- **内存配置** 的时钟按系统报告的 DDR 配置速率折算。固件时序依次为 CL、tRCD、tRP、tRAS。缺少传感器时显示「未上报」或「—」。

## 兼容性与使用提醒

不同机型、BIOS 和驱动提供的功能不同。CPU 调校面向部分 AMD Ryzen HX 平台，内存调校需要相应的 AMD 固件接口，显卡详细监控主要面向 NVIDIA。本版已在 Ryzen 9 9955HX3D 和 GeForce RTX 5070 Ti Laptop GPU 组合上做过读数测试。

调整电压、频率或时序前，请备份重要数据和原始配置，确认了解设备的恢复方式。自动调压结果需要继续验证稳定性。建议在确认稳定后再开启开机应用或运行保持。

## 文件校验

在下载目录中打开 PowerShell，运行以下命令，将显示的哈希值与同一版本 `SHA256SUMS.txt` 中对应文件的值进行比较。

```powershell
Get-FileHash -LiteralPath .\TXToolbox.exe -Algorithm SHA256
```

本版签名证书的 SHA-256 指纹为 **27FFC4C4097468D5B332FFB0A105896C5C55DACCBA3B8AFC530031CA1E46F164**。以下命令只读取并计算证书指纹。核对文件哈希和证书指纹时，请使用可信渠道获取的参考值。

~~~powershell
$cert = (Get-AuthenticodeSignature -LiteralPath .\TXToolbox.exe).SignerCertificate
if (!$cert) { throw '未找到签名证书' }
$sha = [System.Security.Cryptography.SHA256]::Create()
try {
    [BitConverter]::ToString($sha.ComputeHash($cert.RawData)).Replace('-', '')
} finally {
    $sha.Dispose()
}
~~~

## 许可与反馈

本仓库用于发布 TX tools 的免费二进制版本和使用说明。天选超频团队保留自研部分的权利。第三方组件按各自许可提供，相关声明、对应源码与构建资料见同一 Release 的 `TX-tools-v1.3-third-party.zip`。使用随附的 y-cruncher 进行商业调试前，请先向作者确认[商业使用许可](https://www.numberworld.org/y-cruncher/license.html)。

反馈问题时，请说明电脑型号、CPU、显卡、Windows 版本、操作步骤和错误提示。截图前请遮挡个人信息。

[哔哩哔哩](https://b23.tv/8czJbnW) · [抖音](https://v.douyin.com/4jbOOFNsMCQ/) · 粉丝 QQ 群 875176979
