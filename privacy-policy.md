# PortGlance Privacy Policy

Effective Date: June 20, 2026

PortGlance is a local system status and localhost URL inspection utility. The app performs inspection on your Mac by default. It does not require an account, does not show ads, does not include third-party analytics SDKs, and does not upload CPU, memory, network, local URL, or browser tab information to a developer server.

The app reads local system status, network speed, and thermal state, and uses short-timeout network requests to check whether common localhost URLs are reachable. This powers the menu bar panel and suggestions. This version does not read Docker information or project paths, and it does not stop or control processes.

Resource ranking reads visible apps and related child processes on this Mac, including app names, process identifiers, CPU time, memory usage, and estimated heat contribution. This helps you understand which apps may be contributing to load. This information is calculated and displayed on-device only. It is not uploaded, sold, or shared with a developer server or third parties.

If you enable "Read Safari / Chrome Tabs" in Settings, the app can read browser tab URLs after macOS grants Automation permission. This is used only to check whether localhost, 127.0.0.1, or local-network pages are still open in the browser. Browser linking is optional; turning it off or denying permission does not affect localhost URL checks.

The app uses UserDefaults on this Mac to store preferences, language selection, display options, and trust or ignore rules that you create manually. Opening addresses, copying URLs, trusting services, and ignoring services are all actions initiated by the user.

You can revoke Safari or Chrome Automation permission in System Settings at any time, and you can turn off browser linking in PortGlance Settings. If you have questions about this policy, contact the developer through the support channel listed in App Store Connect.

## 简体中文

生效日期：2026 年 6 月 20 日

PortGlance 是一款本机运行状态和 localhost 地址巡检工具。应用默认在你的 Mac 本机完成检测，不要求账号登录，不展示广告，不接入第三方分析 SDK，也不会将 CPU、内存、网络、本地地址或浏览器标签信息上传到开发者服务器。

应用会读取本机系统状态、网络速率、热状态，并通过短超时网络请求检查常见 localhost 地址是否可访问，用于在菜单栏面板中展示运行现状和建议。当前版本不会读取 Docker 信息、项目路径，也不会停止或控制任何进程。

资源占用排行会在本机读取可见 App 及其相关子进程的名称、进程标识符、CPU 时间、内存占用和估算热量贡献，用于帮助你判断哪些应用可能带来负载。上述信息只在本机计算和展示，不会被上传、出售或共享给开发者服务器或第三方。

如果你在设置中开启“读取 Safari / Chrome 标签”，应用会在系统授权后读取浏览器标签 URL，用于判断 localhost、127.0.0.1 或局域网本地服务是否仍在浏览器中打开。浏览器联动是可选功能；关闭或拒绝授权不会影响本地端口检测。

应用会使用 UserDefaults 在本机保存偏好设置、语言设置、显示选项，以及你手动创建的信任规则和忽略规则。打开地址、复制网址、信任服务和忽略服务等操作均由用户主动触发。

你可以通过系统设置随时撤销 Safari 或 Chrome 自动化权限，也可以在 PortGlance 设置中关闭浏览器联动。若你对本政策有疑问，可以通过 App Store Connect 中列出的支持渠道联系开发者。
