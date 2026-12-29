# 02 Android 运行与安装

[返回索引](README.md) · [产品边界](01-product.md) · [采集策略](03-capture.md) · [恢复交互](07-experience.md)

建议用原生 Kotlin。记录页只发起用户操作并读取状态。前台服务持有订阅，平台适配层把 `LocationManager` 回调和 `SensorManager` 信号分别交给观测写入器和策略控制器。控制器只改变后续请求。写入器串行提交到应用私有 SQLite，诊断页和导出器读取已提交内容。服务独立于页面生命周期，全程可断网运行。建议首版省去联网权限，把观测库、诊断和临时导出文件排除在系统自动云备份之外。

## 先按能力选择路径

首次启动和系统升级后记录 `Build.VERSION.SDK_INT`、系统版本、应用版本和 `targetSdk`。Mate 60 Pro 的兼容 SDK 尚待读取，不能按 HarmonyOS 版本号换算。枚举定位提供方，核对开关、授权和实际回调。精确授权下优先 GPS，网络定位可用时补充。缺少精确权限时只请求当前授权允许的提供方。仅获粗略权限且无可用主动提供方时提示“粗略定位不可用，请检查定位设置或授予精确位置”，待能力变化后重查。被动监听只接收其他请求带来的位置。

- API 31 起可用平台 [LocationRequest.Builder](https://developer.android.com/reference/android/location/LocationRequest.Builder) 设置间隔、最小距离和最大交付延迟。允许延迟至少为请求间隔的两倍时才可能批量交付，实际取决于提供方。[LocationListener](https://developer.android.com/reference/android/location/LocationListener) 的列表与单条回调共用逐点处理路径。低版本使用 `requestLocationUpdates(provider, minTime, minDistance, listener, looper)`。
- 检查计步、显著运动、加速度计是否存在，记录唤醒属性、FIFO 容量和注册结果。Android 10 起按需申请 `ACTIVITY_RECOGNITION` 使用计步能力。缺失或拒绝时回退到定位与可用的低频信号。传感器频率、缓冲深度和锁屏唤醒均以实测为准。

## 授权与服务时序

1. 用户在可见 Activity 点击开始。检查系统定位开关，申请 `ACCESS_COARSE_LOCATION`，需要精确时同时申请 `ACCESS_FINE_LOCATION`。仅获粗略权限就降级并标明精度。持续记录优先使用可见时启动的定位前台服务。另有确需后台定位的功能才分步申请 `ACCESS_BACKGROUND_LOCATION`，Android 11 起引导至设置授权。
2. 清单声明 `FOREGROUND_SERVICE`，服务声明 `foregroundServiceType="location"`。面向 Android 14 及以上再声明 `FOREGROUND_SERVICE_LOCATION`。Android 12 起受后台启动限制，Android 14 对相应目标版本在创建服务时检查使用期间权限。保持界面可见并复查权限后再启动。捕获启动受限和权限异常，回到可操作的失败页。
3. Android 8 起创建通知渠道，调用 `startForegroundService` 后立即以持续通知执行 `startForeground`，再注册监听。更低版本若纳入支持则用 `startService` 后提升前台。Android 13 起申请 `POST_NOTIFICATIONS`。拒绝后仍须提交前台通知，系统可能只在任务管理器显示，页内提示可见性限制。

## 中断边界

锁屏、返回桌面和关闭页面时继续请求，划掉最近任务后的存活情况单测。撤权可能直接结束进程，感知到撤权就取消订阅。用户明确停止时关闭会话并停服务。系统回收、强停或重启后，下次打开按持久状态核对中断，用户从前台恢复。强停期间无法依靠广播自启。空间不足时按采集篇停写并报警。

## Windows 自用分发

拟用 Android Studio 和 SDK Platform Tools 构建签名 APK。首次生成自用发布密钥，离线加密备份并与工程分开保管。核对包名、签名证书、版本号后，经 USB 调试授权安装或在设备端确认本地安装。升级前导出校验，保持包名与签名、递增 `versionCode`，用 `adb install -r "D:\Builds\EnRoute\recorder-release.apk"` 覆盖安装，路径按实际产物替换。迁移失败保留旧库并停止写入，提供兼容修复版。签名不符时找回原签名私钥与证书并重新签名，避免卸载清库。

平台依据见 Android 官方的 [定位权限](https://developer.android.com/develop/sensors-and-location/location/permissions)、[前台服务类型](https://developer.android.com/develop/background-work/services/fgs/service-types#location)、[后台启动限制](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start)、[通知权限](https://developer.android.com/develop/ui/views/notifications/notification-permission)、[LocationManager](https://developer.android.com/reference/android/location/LocationManager)、[传感器概览](https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview)与[应用签名](https://developer.android.com/studio/publish/app-signing)。
