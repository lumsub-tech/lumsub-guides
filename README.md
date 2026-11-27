# LumSub 客户端使用教程

[LumSub](https://lumsub.com/zh/?utm_source=github) 是稳定可信的 VPN 节点订阅：一个长期订阅链接，导入你熟悉的客户端就能用。

这里是四个客户端的导入教程：下载安装、导入订阅、连接使用，每个大约 5 分钟。和官网的[导入指引](https://lumsub.com/zh/guides.html?utm_source=github)内容一致；客户端更新后界面可能略有不同，以实际界面为准。

English: [README.en.md](README.en.md)

## 我该用哪个客户端？

| 设备 | 推荐客户端 | 教程 |
|---|---|---|
| iPhone、iPad、Apple 芯片的 Mac | Shadowrocket（App Store 付费，一次买断） | [Shadowrocket 教程](shadowrocket.md) |
| Android 手机 | FlClash（免费开源） | [FlClash 教程](flclash.md) |
| Windows、Mac、Linux 电脑 | Clash Verge Rev（免费开源） | [Clash Verge Rev 教程](clash-verge-rev.md) |
| 所有设备都想用同一个 | Hiddify（免费开源） | [Hiddify 教程](hiddify.md) |

## 开始之前

1. 先有一个有效的套餐：在[用户中心](https://app.lumsub.com/?utm_source=github)选择套餐。注册只要邮箱。
2. 在用户中心的「订阅链接」页面找到你的订阅链接。在装有客户端的同一台设备上，点那里的「导入 …」按钮即可一键导入。

## 使用提示

- 订阅链接相当于你的账户凭证，不要发给别人。如果泄露了，在「订阅链接」页面重置，旧链接立即失效。
- 导入后，客户端会定期自动更新节点，不需要重复导入。
- 节点列表最上方的「📅 到期」「🌐 续费」等条目是信息条目，不能用来连接，请选择它们下面的节点。
- 每个节点名称里写着协议（AnyTLS 或 Hysteria 2）。一种协议在你的网络上不顺时，换同地区的另一种协议。两者的区别见[这篇文章](https://lumsub.com/zh/article-vpn-protocols-anytls-hysteria2.html?utm_source=github)。
- Hysteria 2 节点测延迟时显示超时很常见，不代表连不上：选中它，打开一个网页试试就知道。详见 [Hysteria 2 怎么用](https://lumsub.com/zh/article-hysteria2.html?utm_source=github)。
- 客户端里可能显示没有流量上限，或一个很大的总流量，这是正常的：每月高速流量额度不显示在客户端里，用量请在用户中心查看。
- 主订阅链接无法更新时，在用户中心的「备用入口」页面换用备用链接。

## 还是连不上？

按官网的[排查步骤](https://lumsub.com/zh/help.html?utm_source=github#troubleshooting)检查；各地区线路状态和近 30 天故障记录在[线路状态页](https://app.lumsub.com/status?utm_source=github)。

---

本仓库只放公开的使用教程，内容以 [lumsub.com](https://lumsub.com/zh/?utm_source=github) 为准。发现教程和实际界面不一致，欢迎提 issue。
