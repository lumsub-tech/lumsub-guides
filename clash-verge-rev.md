# Clash Verge Rev 使用教程（Windows、macOS、Linux）

Clash Verge Rev 是免费开源的电脑客户端，支持 Windows、macOS 和 Linux。

官网图文版：[Clash Verge Rev 使用指引](https://lumsub.com/zh/guide-clash-verge-rev.html?utm_source=github) · [← 返回目录](README.md)

## 1. 下载安装

打开 Clash Verge Rev 的 GitHub 下载页（clash-verge-rev/clash-verge-rev 的 Releases），选择与你的系统对应的安装包：

| 系统 | 安装包 |
|---|---|
| Windows | `x64-setup.exe` |
| Apple 芯片的 Mac | `aarch64.dmg` |
| Intel 芯片的 Mac | `x64.dmg` |

安装并打开。macOS 首次打开如果提示无法验证开发者，在「系统设置 → 隐私与安全性」中点「仍要打开」。

## 2. 导入订阅

1. 先打开 Clash Verge Rev，再在同一台电脑上打开用户中心的「订阅链接」页面，点「导入 Clash Verge Rev」，浏览器询问时选择打开 Clash Verge Rev。
2. 在「订阅」页面可以看到名为 LumSub 的配置，卡片上显示已用流量和到期时间。点击它设为当前配置。

如果没有反应：复制订阅链接，粘贴到「订阅」页面顶部的输入框，点「导入」。

## 3. 连接使用

1. 在「代理」页面展开 LumSub 组，选择一个节点。「📅 到期」「🌐 续费」两条是信息条目，不能连接。
2. 在「设置」（或首页）中打开「系统代理」。需要让所有程序都使用时，可以改为打开「虚拟网卡模式」（TUN）。

配置会自动定期更新；需要手动更新时，在「订阅」页面点 LumSub 卡片上的刷新按钮。LumSub 的配置里已带备用地址，主地址打不开时会自动从备用地址更新。

## 常见问题

**打开了系统代理，网页还是打不开？**
在「代理」页面换一个节点再试，并确认「订阅」页面中 LumSub 是当前选中的配置。

**一键导入没有反应？**
确认 Clash Verge Rev 已安装并至少打开过一次；或者用复制链接的方式手动导入。

**有些程序不走代理？**
部分程序不读取系统代理设置。在「设置」中打开「虚拟网卡模式」，所有程序都会通过它连接。
