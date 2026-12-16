# VirtualRegion

**一台 Android 手机，反复验证不同的位置、网络与媒体场景。**

**Reproduce location, wireless, language, and camera scenarios on one Android device.**

[中文](#中文) · [English](#english) · **[下载最新 APK / Download the latest APK](https://github.com/zhou6514-ctrl/VirtualRegion-Releases/releases/latest)** · [Telegram](https://t.me/VirtualRegion)

## 中文

出门前想验证位置切换？修完一个 Wi-Fi 问题，想用同一份数据再跑一次？需要让相机每次接收同一段素材？VirtualRegion 把这些条件保存在一套可重复使用的配置里。选一个测试应用，应用场景，就能把时间花在比较结果上。

<table>
<tr>
<th>工作台</th>
<th>环境库</th>
<th>逐应用配置</th>
</tr>
<tr>
<td><img src="assets/screenshots/workbench.png" alt="工作台的总开关和快捷应用入口" width="225"></td>
<td><img src="assets/screenshots/environments.png" alt="可搜索的已保存环境列表" width="225"></td>
<td><img src="assets/screenshots/apps.png" alt="按应用实例设置虚拟环境" width="225"></td>
</tr>
<tr>
<th>路线模拟</th>
<th>确认并应用</th>
<th>虚拟媒体</th>
</tr>
<tr>
<td><img src="assets/screenshots/routes.png" alt="选择应用和路线的播放控制页面" width="225"></td>
<td><img src="assets/screenshots/quick-apply.png" alt="提交前确认目标应用" width="225"></td>
<td><img src="assets/screenshots/virtual-media.png" alt="虚拟媒体来源及相机替换开关" width="225"></td>
</tr>
</table>

*界面预览使用测试数据渲染。虚拟媒体图来自既有真机测试，素材文件名已遮盖。*

### 同一场景，随时再跑

- **位置、GPS 与 GNSS。** 在高德或 Google 地图搜索、选点、输入 WGS‑84 坐标，也可定位到当前位置。设置 GPS 自然抖动幅度，复现小范围漂移。采集海拔时标注实时或缓存来源，地图定位超时可回退到 Android 系统定位。
- **Wi‑Fi、基站和蓝牙随环境一起保存。** 采集附近 Wi‑Fi、基站、经典蓝牙与 BLE。编辑扫描列表、连接网络、信号、基站制式、蓝牙设备和配对列表，也能编辑 BLE 广播与扫描响应。支持按信号或手动选网、按范围查询 OpenCellID，以及在获授权后导入系统保存的 Wi‑Fi 元数据。
- **路线与摇杆。** 规划起终点，或录制并预览真实路线。录制可暂停、继续和恢复。回放可调速、循环或从暂停点重新规划终点，并同步位置、Wi‑Fi、基站与受支持的卫星状态。摇杆可即时控制方向和速度。兼容设备可在路线播放时模拟步行、跑步和驾车对应的传感器运动。
- **把常用条件留在环境库。** 支持预览、搜索、编辑、导出和批量整理，可导入 Fake Location 的环境文件。环境广场支持按名称或地区搜索公开和私密环境，预览、分享、从列表或分享码导入。

### 为每个测试目标选好条件

- **独立应用、双开和工作资料。** 给不同应用实例设置各自的环境与路线，单独开关 GPS、Wi‑Fi、基站和蓝牙，按需启用严格隔离。全局模式可共用场景，支持排除名单与系统应用范围。总开关可以暂停模拟并保留配置。
- **SIM、语言和时区。** 为实体 SIM 或 eSIM 订阅配置运营商、IMSI、ICCID、号码和测试信号。没有实体卡也能创建虚拟 SIM。语言与时区可以单独设置，按国家、城市或代码搜模板，也可以恢复系统设置。
- **应用可见性。** 按 Android 用户空间、名称或包名设置隐藏列表，复现普通应用遇到软件依赖缺失时的表现。页面显示选择保存与生效状态。
- **相机与麦克风。** 把 RTSP、RTMP、本地视频或照片作为兼容应用的相机输入。可独立控制预览、拍照和麦克风替换，兼容录像链路支持媒体音轨和麦克风混音。网络流加载时显示占位画面，素材不可用时回到真实输入。

### 开始第一个测试

1. 在已 Root 的 ARM Android 11 或以上设备安装 APK，在支持 Modern Xposed API 102 的 LSPosed 中启用模块并按提示配置作用域。
2. 重启设备，打开 VirtualRegion 并完成授权。创建一个环境，选择一个熟悉的测试应用，在运行状态确认配置已送达。
3. 测完后可从工作台一键恢复。通过环境、摇杆、路线和媒体四个悬浮窗在前台切换测试条件。管理器支持 18 种语言、深色模式、草稿恢复、同步重试、日志和崩溃导出，以及应用内更新。

兼容范围取决于 Android 版本、ROM、LSPosed 和目标应用所调用的接口。请用于自有设备和已授权的测试场景。

**[下载官方 APK](https://github.com/zhou6514-ctrl/VirtualRegion-Releases/releases/latest)** · [查看每版更新](https://github.com/zhou6514-ctrl/VirtualRegion-Releases/releases) · [获取帮助](https://t.me/VirtualRegion)

---

## English

Reproducing a Wi-Fi bug, checking a localized screen, or testing a camera flow with the same clip can take several rounds. Save the conditions once in VirtualRegion, apply them to the target app, and run the same scenario after each change.

<table>
<tr>
<th>Workspace</th>
<th>Saved environments</th>
<th>Per-app profiles</th>
</tr>
<tr>
<td><img src="assets/screenshots/workbench-en.png" alt="Workspace with the simulation switch and quick apply" width="225"></td>
<td><img src="assets/screenshots/environments-en.png" alt="Searchable saved environments" width="225"></td>
<td><img src="assets/screenshots/apps-en.png" alt="Choose a separate environment for each app instance" width="225"></td>
</tr>
<tr>
<th>Route playback</th>
<th>Quick apply</th>
<th>Virtual media</th>
</tr>
<tr>
<td><img src="assets/screenshots/routes-en.png" alt="Choose a target app and control route playback" width="225"></td>
<td><img src="assets/screenshots/quick-apply-en.png" alt="Review the selected apps before applying an environment" width="225"></td>
<td><img src="assets/screenshots/virtual-media-en.png" alt="Virtual media inputs and camera replacement settings" width="225"></td>
</tr>
</table>

*English interface previews rendered with test data.*

### Location, wireless, and movement

- **GPS and GNSS.** Search or pick a point in AMap or Google Maps, enter WGS‑84 coordinates, or return to the device location. Tune natural GPS drift. Captured altitude identifies live and cached readings. Android location can provide a fallback when a map request times out.
- **Wi‑Fi, cellular, and Bluetooth.** Capture nearby Wi‑Fi, cells, Bluetooth Classic, and BLE. Edit scan lists, connection details, signal, cell technologies, bonded devices, BLE advertisements, and scan responses. Choose a Wi‑Fi network or select one by strength. Look up cells through OpenCellID or import saved Wi‑Fi metadata with root permission.
- **Routes and joystick.** Plan a route on the map or record, pause, resume, and preview real movement. Replay with adjustable speed and looping, change the destination, or steer live with the joystick. Location, Wi‑Fi, cells, and supported satellite status can follow playback. Compatible devices can simulate motion sensor patterns for walking, running, and driving.
- **Environment library and Plaza.** Save, search, preview, edit, import, export, and clean up environments in batches. Bring in Fake Location exports, search public and private profiles by name or region, and share or import a profile with a code.

### Set the conditions for each app

- **Per-app and global profiles.** Give primary, cloned, and work-profile app instances their own settings. Toggle GPS, Wi‑Fi, cellular, or Bluetooth individually, and enable strict isolation when needed. Global mode supports exclusions and system-app scope. Pause simulation from the workspace and keep the saved settings.
- **SIM, language, and time zone.** Configure test fields for physical SIM or eSIM subscriptions, including carrier, IMSI, ICCID, phone number, and signal. Create a virtual profile on a device without a SIM. Set languages and time zones independently, search regional templates, and restore system defaults.
- **App visibility.** Search by name or package and set a hidden-app list per Android user. Reproduce how ordinary apps respond when a software dependency appears unavailable and check whether the configuration took effect.
- **Virtual Media.** Choose RTSP, RTMP, local clips, or photos. Control preview, photo capture, and microphone replacement separately. Compatible recording paths can use source audio or mix it with the microphone. Streams can display a loading frame, and media failure falls back to real input.

### Try one scenario

1. Install on a rooted ARM device running Android 11 or later. Enable the module in LSPosed with Modern Xposed API 102 and follow the scope instructions.
2. Reboot, open VirtualRegion, and complete authorization. Save an environment, choose a test app, and confirm delivery in runtime status.
3. Use the floating environment, joystick, route, and media tools to make changes while testing. The Manager also offers 18 interface languages, dark mode, drafts, sync retry, logs, crash exports, and update downloads.

Compatibility depends on the Android release, ROM, LSPosed build, and the target app’s APIs. Use your own devices and authorized test environments.

**[Download the official APK](https://github.com/zhou6514-ctrl/VirtualRegion-Releases/releases/latest)** · [Release history](https://github.com/zhou6514-ctrl/VirtualRegion-Releases/releases) · [Get help](https://t.me/VirtualRegion)
