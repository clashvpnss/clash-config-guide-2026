# Clash 策略组怎么配：select、url-test、fallback、load-balance 的区别

策略组决定「这一类流量走哪个节点」。下面四种类型的写法和字段，依据 mihomo（Clash Meta）官方文档的代理组部分整理，整理日期：2026-12-13。

## 四种类型一览

| 类型 | 行为 | 常见用法 |
| --- | --- | --- |
| `select` | 手动点哪个用哪个 | 需要固定出口时 |
| `url-test` | 按健康检查延迟自动挑节点 | 日常浏览 |
| `fallback` | 当前节点超时，按列表顺序用第一个可用的 | 需要出口相对稳定的账号类服务 |
| `load-balance` | 把请求分给组内不同节点 | 多节点并发下载类场景 |

## url-test

```yaml
proxy-groups:
  - name: "自动选择"
    type: url-test
    proxies: [香港01, 日本01]
    url: 'https://www.gstatic.com/generate_204'
    interval: 300
    tolerance: 50
```

- `interval`：健康检查间隔，单位秒；不为 0 时启用定时测试。
- `tolerance`：节点切换容差，单位毫秒。新节点没有快出这个幅度就不换，减少来回跳。

出口 IP 会随切换变化。已登录账号的服务如果对 IP 变化敏感，单独指给 `fallback` 或 `select` 组。

## fallback

```yaml
proxy-groups:
  - name: "故障转移"
    type: fallback
    proxies: [香港01, 香港02, 日本01]
    url: 'https://www.gstatic.com/generate_204'
    interval: 300
```

列表顺序就是优先级：把最想用的节点放最前面。

## load-balance

```yaml
proxy-groups:
  - name: "负载均衡"
    type: load-balance
    proxies: [香港01, 香港02, 香港03]
    url: 'https://www.gstatic.com/generate_204'
    interval: 300
    strategy: consistent-hashing
```

`strategy` 有三种写法：

- `round-robin`：请求依次分给组内节点。
- `consistent-hashing`：相同目标地址的请求固定走同一个节点。
- `sticky-sessions`：相同来源地址和目标地址的请求走同一个节点，缓存 10 分钟过期。

目标地址是域名时，按顶级域名匹配。需要出口 IP 稳定的网站不要放进 `round-robin` 组。

## 几个通用字段

- `lazy`：默认开启，没被选中的策略组不做测试。
- `filter` / `exclude-filter`：按名称关键词或正则筛节点，例如只要香港：`filter: "(?i)港|hk|hong kong"`。`filter` 只作用于从代理集合或 `include-all-proxies` 引入的节点。
- `use`：引入 `proxy-providers` 里的代理集合。注意组自身的 `url` 健康检查只检查 `proxies` 里写的节点，不检查用 `use` 引入的节点。
- `max-failed-times`：失败达到次数（默认 5）会触发一次强制健康检查。

## 写完怎么确认生效

1. 在客户端里重新载入配置，看组名和节点列表是否出现。
2. 手动触发一次延迟测试，确认节点有返回值。
3. 打开连接面板，看命中规则的流量走的是哪个组、哪个节点。

字段以 [mihomo 官方文档](https://wiki.metacubex.one/config/proxy-groups/) 为准；完整配置模板见本仓库的 [`config.yaml`](../config.yaml)，分流规则见 [clash-guize.md](clash-guize.md)。
