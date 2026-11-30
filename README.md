# 轻灵写作 · 云同步版

这是轻灵写作的云同步版（0.61.24-cloud），不在应用市场发布，只放在这里。

应用市场里的轻灵写作是单机版，不申请联网权限，稿件只留在本机。云同步版在单机版的基础上加了 WebDAV 同步（InkSync）：稿件通过你自己的 WebDAV 服务器在多台设备之间同步，支持坚果云和 Alist，同步目录是 `.inksync`。

同步只连接你自己配置的 WebDAV 服务器。

## 怎么用

1. 在 Releases 里下载最新版 APK，安装。
2. 在应用里填好你的 WebDAV 地址、账号和密码（坚果云地址是 dav.jianguoyun.com，也可以填自己的 Alist 地址）。
3. 打开同步，稿件会在多台设备之间同步。

鸿蒙 NEXT 设备可以通过卓易通安装此 APK。

注意：云同步版和应用市场版是同一个包名（com.qingling.writing），装了这个，就不能同时留着市场版。

## 和单机版的区别

- 单机版：不申请联网权限，稿件只留在本机。
- 云同步版：申请联网权限，只用于连接你配置的 WebDAV 服务器。

## 许可

PolyForm Noncommercial License 1.0.0，见 LICENSE。这个仓库只发云同步版的安装包，不放源码。

轻灵写作主仓库：https://github.com/nhwjzs-cyber/QinglingWriting
