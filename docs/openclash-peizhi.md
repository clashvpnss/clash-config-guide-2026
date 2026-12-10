# OpenClash 配置：设置项怎样对应 Mihomo 的配置段

> OpenClash 配置要分清运行模式、DNS 处理与覆写，名称相近不代表改的是同一项。覆写会合并并覆盖配置，对同一项发生覆盖时，订阅中的原始值不是最终采用值。

> 依据:OpenClash 项目 README 与用户功能指南、Mihomo 配置文档 · 最近核对 2026-10-29

## 运行模式对应哪些设置？

运行模式涉及 DNS 处理和接入组合，代理模式则对应内核的转发选择。

OpenClash 是供 OpenWrt 使用的 LuCI 插件，用于管理 Mihomo 内核。LuCI 是这里的管理界面，入口为“服务 → OpenClash”。以下名称依据项目仓库内《用户功能指南》记录。

| 设置页名称 | 作用 | Mihomo 配置项 |
| --- | --- | --- |
| 选择运行模式 | DNS 处理方式分 fake-ip 与 redir-host | dns.enhanced-mode |
| TUN 堆栈类型 | 选择 system、gvisor、mixed 或 mips | tun.stack |
| 代理模式 | 选择 rule、global 或 direct | mode |

TUN 利用虚拟网卡接管网络层的流量；堆栈类型只在 TUN 或混合模式下显示，插件默认 mips。代理模式默认为 rule，不能把它与 DNS 处理方式当成一组取值。

截至 2026-10-29，发布页标为最新的是 v0.48.002，发布于 2026-10-12。

## DNS 劫持怎样区分取值？

“本地 DNS 劫持”选择的是查询如何送到核心。

| 取值 | 指南描述的处理方式 |
| --- | --- |
| 0 | 禁用这项处理 |
| 1 | 由路由器自带的解析程序将查询转交核心 |
| 2 | 通过防火墙在网络层重定向，跳过该解析程序 |

指南把默认值记为 1，核心接收 DNS 查询的对应配置为 dns.listen。接收位置与转交查询的方法不同，不能把 dns.listen 当成这组选项本身。

## 覆写中的 DNS 项改哪里？

覆写选项按各自作用调整 DNS 与映射保存配置。

| 设置页名称 | 作用 | Mihomo 配置项 |
| --- | --- | --- |
| 自定义上游 DNS 服务器 | 按列表替换对应 DNS 设置 | dns.nameserver、dns.fallback、dns.default-nameserver |
| 遵守路由规则 | DNS 解析器发出的连接也按规则匹配 | dns.respect-rules |
| 持久化 Fake-IP | 保存名称映射，重启后恢复 | profile.store-fake-ip |

自定义上游与遵守路由规则默认关闭。Mihomo 文档另要求 respect-rules 配合 proxy-server-nameserver，不能只看选项名称而省去这项关联。

Fake-IP 是将域名映射到虚拟地址的处理方式。持久化描述的是保存并恢复这种映射；配置章节可读[配置组成与修改范围](https://www.jichangyyds.com/faq/clients/)。

## 规则和域名探测对应哪里？

规则注入和域名探测分别作用于规则列表与探测配置。

| 设置页名称 | 作用 | Mihomo 配置项 |
| --- | --- | --- |
| 启用流量（域名）探测 | 从协议握手提取目标域名 | sniffer.enable |
| 自定义规则 | 把自定义规则内容加入运行配置 | rules |
| 优先规则编辑框 | 放到规则列表顶部，优先匹配 | rules 的顶部 |

优先规则编辑框依赖自定义规则开启，不能把输入内容与总开关分开理解。

## 覆写与排错先看什么？

同一项被覆盖时，采用覆写后的值；出错则按指南先生成调试日志。

覆写采用深度合并再覆盖的方式，作用于运行配置。读订阅里的原值时，还要对应已经启用的覆写设置，不能只凭原文件解释当前运行值。

- 看修改属于运行模式、DNS 还是规则。
- 看同一项是否又被覆写设置覆盖。
- 报告问题前，按指南生成调试日志。

配置报错的具体症状可看[配置异常的排查说明](https://www.jichangyyds.com/troubleshoot/)。

## 常见问题

### 代理模式就是 Fake-IP 吗？

不是同一项。前者对应 mode，后者属于 dns.enhanced-mode 的取值。

### 订阅里的值始终有效吗？

还要看覆写。同一项发生覆盖时，原值不能代表合并后的运行配置。

### 持久化 Fake-IP 保存什么？

它保存域名与虚拟地址的映射，重启后可以恢复该映射。

## 出处

- [OpenClash：项目与用户功能指南入口](https://github.com/vernesong/OpenClash)
- [Mihomo：DNS 配置说明](https://wiki.metacubex.one/config/dns/)
