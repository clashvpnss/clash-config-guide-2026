# clash规则怎样分类，匹配顺序如何读
> clash规则需要同时看匹配条件、所在位置和最终策略。规则集合是被引用的内容，不能只看一个类型名就省略对应配置。
> 依据:mihomo 路由规则文档与 Clash Verge Rev 规则文档 · 最近核对 2026-10-29

## 类型分别匹配什么？
按条件而非优劣分类，下面是mihomo文档列出的规则概念。

| 类别 | 类型举例 | 含义 |
| --- | --- | --- |
| 域名 | DOMAIN、DOMAIN-SUFFIX | 完整名称与后缀 |
| IP | IP-CIDR、GEOIP | 地址段或所属国家代码 |
| 端口进程 | DST-PORT、PROCESS-NAME | 目标端口或程序名称 |
| 引用 | RULE-SET | 使用已配置的规则集合 |
| 逻辑 | AND、OR、NOT | 组合或否定条件 |
| 兜底 | MATCH | 接收未被前面处理的请求 |

DOMAIN不是后缀匹配的别名。进程与逻辑项只按文档名称理解，不自行添加未列的表达式。

## 占位规则怎样看顺序？
从上向下阅读，MATCH位于末尾。以下是占位内容，不包含实际服务资料。

```yaml
rules:
  - DOMAIN,www.example.com,代理
  - DOMAIN-SUFFIX,example.com,代理
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - GEOIP,CN,DIRECT
  - RULE-SET,你的规则集名,代理
  - MATCH,代理
```

如果请求为UDP而所选出站不支持UDP，文档写会继续往下匹配。看到前面条件相符，不代表可以忽略转发能力与后续规则。

## 能跳过所有解析吗？
不会，它针对目标IP类规则的域名解析触发。更早已经解析过的请求，仍可能匹配带该选项的规则，不能把名称解释成完全不经过DNS。

## 集合与自定义位置怎么读？
RULE-SET需要对应`rule-providers`。集合行为有domain、ipcidr、classical，格式可为yaml、text、mrs，默认yaml；类型与内容形式又是两项安排。

Clash Verge Rev文档区分前置和后置规则，前置先匹配，后置在订阅规则之后。文档建议自定义放前置，同时提醒域名会变化，要对应实际访问确认规则是否生效。

规则及配置资料见[匹配配置的问题](https://www.jichangyyds.com/faq/clients/)，失败现象的区分见[连接问题定位](https://www.jichangyyds.com/troubleshoot/)。

## 常见问题
Q: MATCH能放在需要匹配的规则前吗？
A: 文档将它作为末尾兜底，提前会影响后面的处理。

Q: RULE-SET只是另一种域名写法吗？
A: 不是，它引用规则集合，需有对应集合配置。

Q: 扩展类型可以直接套到所有旧内核吗？
A: 文档没有说明统一兼容范围，以mihomo文档所列为准。

## 出处
- [路由规则类型](https://wiki.metacubex.one/config/rules/)
- [规则集合配置](https://wiki.metacubex.one/config/rule-providers/)
