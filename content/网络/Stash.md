## 简介

[Stash](https://stash.wiki/) 是完全兼容 Clash 配置标准的自研加强型内核，覆盖 iOS、tvOS、macOS 与 visionOS。你现有的配置无需改动即可使用，并可用上标准之外的增强能力。

此外，基于 Apple 平台特性，Stash 在 Clash Premium 功能基础上额外提供了以下特性：

- **配置同步**：Stash 的配置文件、规则、订阅等信息可以通过 iCloud 同步到所有设备上，实现一次配置，多设备共享。
- **远程控制**：Stash 设备的地址均安全存储于 iCloud，登录相同 iCloud 账号的设备可以直接远程控制局域网内的 Stash 设备，无需手动管理地址和密码。
- **快捷操作**：用户可以通过主屏幕和今天视图中的小组件、Siri 快捷指令快速启动、停止 Stash 或切换节点。
- **按需连接**：基于 Apple 的 VPN On Demand 功能，Stash 可以根据网络类型自动连接或断开，也可以按名称（SSID）排除特定 Wi-Fi 网络。
- **增强的网络引擎**：Stash 支持 MitM 功能，允许用户查看 HTTPS 流量，并基于 Apple WebKit 引擎提供 JavaScript 脚本改写其中的内容。
- **深度定制**：为了更好地适配移动设备，Stash 深入定制了内核与运行时代码，优秀地控制了内存、电量与网络资源消耗。
- **丰富代理协议**：紧跟开源社区的发展，Stash 支持 Hysteria、VLESS、TUIC、WireGuard 等多种热门代理协议。

## 安装

国区App Store无法下载。

港区 App Store 价格：HKD 48。

## 兼容[[Tailscale]]

**不建议使用**：直到12/5，Stash 内置的 Tailscale 版本为 `1.104.1-Stash(5.0.0)`，存在已知的安全漏洞。Tailscale 官方最新版本为 1.106.3。

### 通过覆写配置

App里手动添加：覆写->新建覆写入->本地代理->Tailscale->登陆，然后跳转浏览器登陆你的Tailscale账号并Approve授权即可

![[Pasted image 20261205224255.png|230]]![[Pasted image 20261205224402.png|230]]![[Pasted image 20261205224441.png|230]]![[Pasted image 20261205224528.png|230]]![[Pasted image 20261205224605.png|230]]

### 通过配置文件

参考[配置示例](https://stash.wiki/configuration/example-config) 添加配置接入：

```yaml  
# Tailscale（使用 auth-key 自动接入）
  - name: 'ts-main'
    type: tailscale
    auth-key: tskey-auth-xxxxxxxxxxxxxxxx
    hostname: ts-main
    control-url: https://controlplane.tailscale.com
    exit-node: exit-gateway.example.ts.net # 可选，留空或省略时自动选择可用出口节点

# Tailscale（不填写 auth-key，通过认证页面完成首次认证）
  - name: 'ts-main-interactive'
    type: tailscale
    # 省略 auth-key 后，请在 Stash 的节点菜单中打开 Tailscale 页面完成登录
    hostname: ts-main-interactive
    control-url: https://controlplane.tailscale.com
    exit-node: exit-gateway.example.ts.net # 可选，留空或省略时自动选择可用出口节点
```