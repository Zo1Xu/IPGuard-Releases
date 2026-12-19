# IP Guard for Mac

**[下载 IP Guard 0.2.0 · Mac 通用安装包（ZIP，2.75 MB）](https://github.com/Zo1Xu/IPGuard-Releases/releases/download/v0.2.0/IPGuard-0.2.0-macOS-universal.zip)** · [最新版本说明](https://github.com/Zo1Xu/IPGuard-Releases/releases/latest)

适用于 macOS 14 或更高版本，支持 Apple 芯片和 Intel。点击上方链接下载安装包，解压后将 **IP Guard.app** 拖入「应用程序」。只需下载这一个 ZIP 文件。

## 首次安装

当前版本采用本地签名，尚未经过 Apple 公证。如果 macOS 提示无法验证开发者，请先核对来源和发布页的 SHA-256。确认可信后，可在「系统设置 → 隐私与安全性」中单独允许打开 IP Guard。如果系统提示已损坏或包含恶意软件，请停止安装。

首次启动默认仅监测。应用通过 ipify、icanhazip、ident.me 检查出口 IP。代理保护仅覆盖接入本机保护端口的 HTTP CONNECT 连接，详情见压缩包中的安装说明。

## 接收更新

- 使用 0.1.0 或 0.1.1 时，先退出旧版，再手动安装 0.2.0 或更高版本一次。
- 从 0.2.0 开始，应用运行期间默认每天检查一次更新。左侧「软件更新」可以手动检查，也可以关闭自动检查。
- 发现新版后可查看说明并选择安装时间。应用会验证更新清单和安装包的签名。安装时应用重启，保护端口连接会短暂中断，已保存的配置和历史记录会保留。
