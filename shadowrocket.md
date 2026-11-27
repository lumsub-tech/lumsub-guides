# Shadowrocket 使用教程（iPhone、iPad、Mac）

Shadowrocket 是 iOS 上的付费 App（一次买断），支持 iPhone、iPad 和 Apple 芯片的 Mac，需要在 App Store 购买。

官网图文版：[Shadowrocket 使用指引](https://lumsub.com/zh/guide-shadowrocket.html?utm_source=github) · [← 返回目录](README.md)

## 1. 下载安装

在 App Store 搜索 Shadowrocket，购买并安装。首次打开时，允许 Shadowrocket 添加 VPN 配置。

部分地区的 App Store 没有上架。搜不到时，可以新建一个只在 App Store 里登录的单独 Apple ID：[美区 Apple ID 教程](https://lumsub.com/zh/article-apple-id-us.html?utm_source=github) · [港区 Apple ID 教程](https://lumsub.com/zh/article-apple-id-hk.html?utm_source=github)。

## 2. 导入订阅

1. 在 iPhone 上打开用户中心的「订阅链接」页面，点「导入 Shadowrocket」，Safari 询问时选择「打开」。
2. Shadowrocket 会自动添加名为 LumSub 的订阅，并下载节点列表。

如果没有反应：复制订阅链接，打开 Shadowrocket，点右上角「+」，类型选「Subscribe」，把链接粘贴到「URL」，备注填 LumSub，点「完成」。

## 3. 连接使用

1. 订阅的第一行显示到期时间；下面的「📅 到期」「🌐 续费」两条是信息条目。选择它们下方的节点，延迟数字越小通常越快。
2. 打开顶部的连接开关。
3. 在「设置 → 订阅」中打开「打开时更新」，保持节点列表最新。需要手动更新时，在首页下拉，或在订阅上向左滑动点「更新」。

## 常见问题

**Hysteria 2 节点测延迟显示超时？**
很常见，不代表连不上。选中它，打开一个网页试试就知道。

**导入后看不到节点？**
在订阅上向左滑动，点「更新」。仍然没有，请检查套餐是否有效，或者在用户中心「备用入口」页面换用备用订阅链接。

**少了部分节点（例如 Hysteria 2、AnyTLS）？**
旧版本的 Shadowrocket 不支持部分协议，这些节点会被自动隐藏。在 App Store 更新 Shadowrocket 后，再更新订阅即可。

**提示设备数量超出？**
套餐限制同时在线的设备数量。断开不用的设备，稍等几分钟再连接即可。
