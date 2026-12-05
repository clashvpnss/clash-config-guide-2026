# proxy-providers 怎么配：把节点订阅和规则分开维护

直接用订阅下发的整份配置时，每次更新都会盖掉你自己改过的内容。`proxy-providers`（代理集合）让节点单独从订阅拉取，策略组和规则留在你自己的主配置里。本页字段说明依据 mihomo 官方文档，读取日期 2026-12-05。

## 最小可用写法

```yaml
proxy-providers:
  provider1:
    type: http
    url: "https://example.com/你的订阅链接"
    path: ./proxy_providers/provider1.yaml
    interval: 3600
    health-check:
      enable: true
      url: https://www.gstatic.com/generate_204
      interval: 300

proxy-groups:
  - name: 节点选择
    type: select
    use:
      - provider1
```

策略组用 `use` 引用集合名，节点不用逐个抄进配置。

## 三种类型怎么选

- **http**：从订阅链接下载节点，按设定的间隔更新，大多数人用这一种。
- **file**：读取本地文件，适合节点由自己手工维护的情况。
- **inline**：节点直接写在配置的 `payload` 里，适合只有一两个固定节点时。

## 几个字段分别管什么

- **名称**（上例的 `provider1`）：必填，不能重复，文档建议不要和策略组同名。
- **type**：必填，可选 `http`、`file`、`inline`。
- **url**：类型为 http 时需要填写。
- **path**：可选。不写时用 url 的 MD5 作文件名。出于安全考虑，路径限制在内核的工作目录内，要放别处得用 `SAFE_PATHS` 环境变量添加。
- **interval**：更新集合的间隔，单位是秒。
- **proxy**：指定经哪个代理下载和更新。订阅地址直连打不开时用得上。
- **size-limit**：限制下载文件大小，单位字节，默认 0 表示不限制。
- **header**：自定义请求头，有些服务按 User-Agent 返回不同格式时会用到。

## 健康检查

`health-check` 是延迟测试，文档推荐的测试地址有 `https://cp.cloudflare.com` 和 `https://www.gstatic.com/generate_204`。`interval` 单位为秒，`timeout` 单位为毫秒。`lazy` 默认 true，意思是这个集合的节点没在用时不测试。`expected-status` 用来指定期望的状态码。

## 只要一部分节点

```yaml
    filter: "(?i)港|hk|hong kong"
    exclude-filter: "过期|剩余"
    exclude-type: "ss|http"
```

`filter` 保留匹配关键词或正则的节点，`exclude-filter` 排除匹配的节点，两者都可以用反引号分隔多个正则。`exclude-type` 按节点类型排除，用 `|` 分割，不支持正则。

## 多个订阅一起用

给每个订阅起一个集合名，在策略组的 `use` 里全部列出即可。节点重名时，用覆写字段加前缀区分来源：

```yaml
    override:
      additional-prefix: "A | "
```

想改节点名里的文字，可以用 `override` 下的 `proxy-name`，`pattern` 写要匹配的内容（支持正则），`target` 写替换后的内容。除了名称，`override` 还能统一覆写节点的部分通用字段，例如 `udp`、`tfo`。覆写只改内核读到的结果，订阅源本身不变。

## 改完怎么确认生效

1. 重启内核或重新加载配置，看日志里有没有解析错误。
2. 在面板里打开集合列表，确认节点数量和更新时间符合预期。
3. 切到引用它的策略组，确认过滤后留下的是想要的地区。
4. 手动更新一次集合，再确认自己写的策略组和规则没有变化。

每次只改一个字段，出错时容易定位。改之前把主配置复制一份留底。

## 常见问题

**策略组里没有节点。** 先看订阅链接返回的是不是内核能解析的节点配置，再看 `filter` 是不是把节点全过滤掉了。可以先删掉过滤条件对照。

**一直是旧节点。** 检查 `interval`，以及下载是否失败。订阅域名需要走代理时，设置 `proxy`。

**下载失败时想有兜底。** `payload` 字段可以内联写备用节点，文档说明 http 或 file 解析失败时也能用它。

**客户端更新订阅后改动丢了。** 说明改的是订阅下发的文件。把集合和规则写在自己的主配置里，订阅链接只出现在 `url` 一处。

订阅链接等同于账号凭据，分享配置文件前记得把 `url` 换成占位符。

## 参考资料

- mihomo 文档 · 代理集合：https://wiki.metacubex.one/config/proxy-providers/ （2026-12-05 读取）
