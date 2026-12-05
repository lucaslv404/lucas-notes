## 简介

[Tailscale](https://tailscale.com/) 是一个基于身份的零信任连接平台，基于 [[WireGuard]] 协议构建的虚拟组网工具，可以让手机、电脑、云服务器和 NAS（如群晖）无论身处何地，都能像连接在同一个家里的路由器一样，实现安全、高速的互访。即使设备位于防火墙、公司内网或没有公网 IP 的移动网络（CGNAT）之后，Tailscale 也能通过 NAT 穿透技术让它们直接点对点连通。

## 工作原理

> 参考官方文档 [技术细节](https://tailscale.com/docs/concepts/what-is-tailscale#technical-details) 和 [工作原理](https://tailscale.com/blog/how-tailscale-works)

Tailscale 是一款安全的网络解决方案，能够在不同网络之间安全地连接设备和服务。它通过开源的[WireGuard](https://www.wireguard.com/) 协议实现加密点对点连接，这意味着只有你私有网络上的设备才能相互通信。

![[Pasted image 20261205175239.png]]

Tailscale 构建了一个点对点的网格网络（称为 tailnet）。不过，你仍然可以像传统 VPN 一样使用 Tailscale，通过一个[出口节点](https://tailscale.com/docs/features/exit-nodes)路由所有流量。

![[Pasted image 20261205173908.png]]
> 中央网关可能靠近用户，也可能不近，因此延迟会更高。由于流量集中化，它也可能成为瓶颈，进一步拖慢连接速度。

![[Pasted image 20261205174026.png]]
> 使用 Tailscale 时，每个设备直接连接对方，从而降低延迟。

Tailscale 方法尽可能避免集中化，因此既[能实现更高的吞吐量](https://tailscale.com/blog/more-throughput) ，也降低延迟，因为网络流量可以直接在设备之间流动。此外，去中心化通过减少单点故障提高了稳定性和可靠性。

### NAT穿透

两个节点都位于不同的NAT防火墙内也可以正常通信，具体的细节待展开：[NAT 穿透机制如何运作](https://tailscale.com/blog/how-nat-traversal-works) 。

目前可以说的是，Tailscale 采用了多种非常先进的技术，基于互联网 [STUN](https://tools.ietf.org/html/rfc5389) 和 [ICE](https://tools.ietf.org/html/rfc8445) 标准，使这些连接得以正常运作，尽管你可能认为这不可能实现。这避免了对防火墙配置或任何面向公众开放端口的需求，从而大大降低了人为错误的可能性。

![[Pasted image 20261205175347.png]]

### 加密 TCP 中继（DERP）

针对完全屏蔽UDP或者严格到无法通过 STUN 和 ICE 访问的网络，Tailscale 提供了 DERP（Designated Encrypted Relay for Packets）服务器。它们在 ICE 标准中承担与 [TURN 服务器](https://tools.ietf.org/html/rfc5766)相同的角色，只是它们使用 HTTPS 流和 WireGuard 密钥，而非已经过时的 TURN 推荐。

![[Pasted image 20261205175917.png]]

DERP服务器无法解密转发的流量，因为Tailscale私钥只在生成时保存节点上。DERP只是盲目地将已经加密的流量从一个节点转发到另一个节点。

博客作者开源了[（相当简单的）DERP 中继服务器代码](https://github.com/tailscale/tailscale/tree/main/derp)

## 核心概念

### 节点与协调服务器

参与组网的设备称作 **节点（Node）** ，这些设备上运行 [开源的节点软件](https://github.com/tailscale/tailscale) 跟 **协调服务器（Coordination Server）** 通信，实现在节点之间分享[[非对称加密#公钥|公钥]]。

注意：节点之间的主要流量并不经过协调服务器。而是点对点传输，或者经过[[#DERP中继服务器]]转发加密流量。

![[Pasted image 20261205174934.png]]

### DERP中继服务器

在NAT穿透不管用时，Tailscale通过中继服务器在节点之间转发加密的流量。工作原理见[[#加密 TCP 中继（DERP）]]

## 安全漏洞

在 [控制台](https://login.tailscale.com/admin/machines) 里可以看到各个节点的Tailscale版本号，存在安全漏洞的版本会提示升级。

2026年11月20日随着[[黎曼猜想]]的[[Lean]]形式化证明被Anthropic[发布](https://zh.wikipedia.org/zh-cn/%E9%98%BF%E5%B0%94%E6%99%AE%E6%A0%BC%E5%AF%B9%E9%BB%8E%E6%9B%BC%E7%8C%9C%E6%83%B3%E7%9A%84%E8%AF%81%E6%98%8E)，有许多媒体报道，现在AI的快速发展很可能威胁[[非对称加密]]的安全性。