<div align="center">

# 三星固件下载工具

**填型号和地区码，查到官方最新固件，下载、解密、解压一次做完。**

Android 与 Windows 双端 · 免登录 · 不用开电脑也能给手机下固件

**简体中文** · [English](README_EN.md)

[![Release](https://img.shields.io/github/v/release/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid?style=flat-square&color=1428A0)](https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases)&nbsp;[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#下载)&nbsp;[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?style=flat-square&logo=windows&logoColor=white)](#下载)&nbsp;[![APK](https://img.shields.io/badge/APK-2.1%20MB-lightgrey?style=flat-square)](#下载)

<br />

[![下载 Android 版](https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%20Android%20%E7%89%88-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases/download/v0.1.5/SamsungFirmwareDownloaderAndroid-v0.1.5.apk)&nbsp;&nbsp;[![下载 Windows 版](https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%20Windows%20%E7%89%88-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases/download/windows-v1.5.11/SamsungFirmwareDownloaderWindows-v1.5.11.exe)

<p>
<img src="docs/screenshots/android-home.png" width="18%" />&nbsp;<img src="docs/screenshots/android-download.png" width="18%" />&nbsp;<img src="docs/screenshots/android-info.png" width="18%" />&nbsp;<img src="docs/screenshots/android-history.png" width="18%" />&nbsp;<img src="docs/screenshots/android-about.png" width="18%" />
</p>

</div>

---

## 这是什么

一个查固件、下固件的小工具。输入手机型号和地区码，它把三星官方服务器上对应的固件找出来——版本号、文件大小、Android 版本、安全补丁、官方中文更新日志——然后下载、解密、解压，最后交给你一个可以直接刷机的 ZIP。

Android 版装在手机上，随时随地能下，不用守着一台开着的电脑；Windows 版在电脑上操作，窗口更大，还带一键进入刷机模式。

两端都免登录、免注册、不收集任何数据。

## 能做什么

**查固件**

- 按型号 + 地区码查当前最新版本，比如 `SM-S9380` + `CHC`
- 历史版本列表，一个机型能列出全部历史固件
- 每个版本标注 **BIT 位**和**可否降级**，判断能不能回退时不用再翻资料
- 固件详情：版本号、文件名、大小、Android 版本、安全补丁日期、三星官方更新日志

**下固件**

- 断点续传，网络断了、切后台了、关屏了都能接着下
- 暂停 / 继续 / 取消，主界面和通知栏都能操作
- 实时进度、速度、预计剩余时间
- 可选多线程下载（2 / 4 / 6 / 8 连接，默认关闭，服务器不支持时自动回退单线程）
- 下载完成后自动解密，得到一个可用的 ZIP
- 需要时可以接着解压，直接拿到刷机文件

**其他**

- **固件更新提醒**：后台定时监控指定型号，三星上传新固件就推通知
- 9 套主题配色，跟随系统深浅色
- 应用内检查更新，发现新版直接跳转下载

## 怎么用

**Android**

1. 填型号（如 `SM-S9380`）和地区码（如 `CHC`）
2. 点「检查更新」，版本号自动填入，下方显示这个固件的详细信息
3. 点「下载固件」，选一个保存目录，开下
4. 下完自动解密，弹窗问要不要顺手解压

**Windows**

<img src="docs/screenshots/windows.png" width="88%" />

流程一样。左侧是日志，右下角是下载进度；多线程、自动解密、自动解压都有开关。v1.5 起多了一个「进入刷机模式」按钮，省掉手按音量键那一步。

## 下载

| 平台 | 文件 | 大小 |
| --- | --- | --- |
| Android 8.0+ | [SamsungFirmwareDownloaderAndroid-v0.1.5.apk](https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases/download/v0.1.5/SamsungFirmwareDownloaderAndroid-v0.1.5.apk) | 2.1 MB |
| Windows 10 / 11 | [SamsungFirmwareDownloaderWindows-v1.5.11.exe](https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases/download/windows-v1.5.11/SamsungFirmwareDownloaderWindows-v1.5.11.exe) | 2.4 MB |

点文件名直接下载。全部历史版本在 [Releases](https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases)；那边的 Latest 标签只跟 Windows 版走，Android 最新包在 [v0.1.5](https://github.com/laobaibaibai-maker/SamsungFirmwareDownloaderAndroid/releases/tag/v0.1.5)。

Android 装的时候需要允许「安装未知来源应用」。Windows 版依赖 .NET Framework 4.8，Win10/11 一般自带。

## 几个说明

- **保存位置自己选**：Android 端用系统文件选择器指定文件夹，不用申请全盘存储权限。
- **解压需要目录授权**：只下载不解压的话选好目录就能用；要解压得给这个目录的访问权。
- **建议允许通知**：不然下载进度、固件更新提醒都看不到。
- **应用内更新**：读取本仓库的 `update-android.json` 和 `update-windows.json`，发现新版会引导到 Releases 手动下载安装（系统不允许静默安装）。

## 更新记录

### Android v0.1.5

- 增加下载预计剩余时间，主界面与通知同步显示
- 修复重复下载任务及 Activity 重建后的状态恢复
- 下载完全使用 SAF，移除所有文件访问权限
- 加强暂停、断点续传和解密临时文件清理
- 修复安卓端误识别 PC 版更新的问题

### Android v0.1.4

- 监控到新版本后自动拉取固件详情，前台查看时直接展示完整信息
- 加入版本 BIT 检测，历史版本显示对应 BIT
- 加入版本可否降级判断，辅助判断历史固件可刷性

### Windows v1.5.11

- 修复 200% 等高分屏下控件重叠、进度条被遮、按钮被裁的问题：高 DPI 开关改为进程内直接启用，单 exe 不再需要也不生成 `.exe.config`，首次启动即按系统 DPI 正确缩放
- 拉伸窗口、最大化、还原时整个界面按比例缩放：字体、行高、间距、按钮和自绘圆角/进度条一起变化，不再只有 Dock.Fill 区域被拉长
- 消除拉伸、最大化、还原时的闪烁：整窗双缓冲；布局重排期间冻结重绘，结束后一次性刷新；最大化/还原即时重排，不再等防抖
- 所有弹窗按 DPI 正确缩放并裁剪进屏幕工作区；小屏/高缩放下窗口不再被最小尺寸顶出屏幕；圆角输入框内边距与边框随 DPI 和窗口比例缩放

### Windows v1.5.6

- 日志面板顶部新增「复制日志 / 清空日志 / 清除缓存」三个按钮（此前按钮已定义但未加入界面）
- 「清空日志」清空日志框与当天日志文件
- 「清除缓存」确认后清理旧版 latest.log、旧 Backend 目录、旧设置备份与临时文件，不动已下载固件、当前设置、当天日志和 .parts 分片

### Windows v1.5.5

- 断网、换网后遇到 403 自动刷新凭据重试，不再需要清缓存或重启：401 和 403 都视为凭据失效
- 多线程分片重试次数 3 → 8，失败保留已写分片按 Range 续传，不整片丢弃重下
- 并发 401/403 只发一次 nonce 请求，其余线程直接用新凭据
- 多个分片同时失败时合并为可读错误原因，不再只显示「发生一个或多个错误。」
- 下载超时放宽到 60 秒 / 120 秒
- 日志按天分文件 Logs\yyyy-MM-dd.log，保留 30 天、启动时自动清理过期文件，单天上限 5MB

### Windows v1.5.4

- 下载中断后的每次重试都写进日志：单线程「下载中断，第 3/12 次重试：原因」，多线程「分片 5 传输中断，第 2/3 次重试：原因」
- 进度卡状态文字在重试期间显示「重试中 3/12」，不用翻日志也能看出正在重试第几次
- 下载结束或失败后多一行汇总：「本次下载过程中共重试 N 次」/「失败前共重试 N 次」
- 重试耗尽时异常消息带次数，日志同时写入 %LOCALAPPDATA%\LaobaiSamloader\Logs\latest.log

### Windows v1.5.3

- 窗口标题的版本号改为跟随程序内部版本常量生成，不再硬编码，以后升版本不会出现标题和实际版本不一致
- 关于对话框的应用名与版本同样动态生成，英文界面下正确显示英文名

### Windows v1.5.2

- 布局回到 v1.3 骨架：左右卡片改回 Dock.Fill，去掉卡片内滚动容器，缩放窗口时不再出现控件重叠、进度条被盖住
- 顶部「语言 / 主题 / 关于」按钮改用表格布局居中，任何缩放比例下都不会掉到卡片边缘被裁
- DPI 缩放改为增量应用，窗口拖到不同 DPI 的显示器不会越放越大

### Windows v1.5.1

- 修复窗口边缘 1px 深色线（原先跟随系统主题，多窗口时显得过重）
- 边框颜色改为跟随窗口背景，标题栏跟随深色主题
- 高 DPI 原生渲染（PerMonitorV2），文字和控件不再被位图拉伸
- 进度条在低进度时不再缩成一个点，也不会被卡片裁切

### Windows v1.5

- 加入版本 BIT 检测与可否降级判断
- 增加一键进入刷机模式按钮
- 修复最小化后完成时，解密/解压/完成弹窗跑到屏幕左上角的问题

## 适用范围

本工具仅用于查询和下载公开可获取的三星官方固件资源。

请勿用于任何违法、侵权、绕过授权或破坏设备安全机制的用途。刷机有风险，因使用本工具造成的设备故障、数据丢失由使用者自行承担。

完整条款见 [DISCLAIMER.md](DISCLAIMER.md)。

## 致谢

固件查询与下载的思路来自开源项目 **Samloader**（GPL-3.0），Android 端为原生重写实现。
