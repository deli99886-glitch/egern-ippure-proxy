# egern-ippure-proxy

ippure 纯净度 / 指纹检测页走 PROXY 的规则集。用于 Egern / Surge / sing-box。

## 导入地址

classical（Egern / Surge 规则集）：

```
https://cdn.jsdelivr.net/gh/deli99886-glitch/egern-ippure-proxy@main/ippure.list
```

Egern 原生：

```
https://cdn.jsdelivr.net/gh/deli99886-glitch/egern-ippure-proxy@main/ippure.yaml
```

sing-box：

```
https://cdn.jsdelivr.net/gh/deli99886-glitch/egern-ippure-proxy@main/ippure-singbox.json
```

## 为什么不是只代理 ippure.com

页面会并发调用多个第三方 IP 回显接口做交叉校验。只代理主域时，这些第三方请求带着真实出口 IP 出去，页面拿到的分数是掺的，看起来像节点脏或规则没生效。

本表来自 2026-12-09 实测：在真实浏览器里打开 https://ippure.com/ 与 https://ippure.com/fingerprint ，取 `performance.getEntriesByType('resource')` 的域名集合。

覆盖：`ippure.com`、`api.123169.xyz`、`cf.999831.xyz`、`icanhazip.com`（含 ipv4./ipv6. 子域）、`ipapi.co`、`ipinfo.io`、`myip.ipip.net`。

已排除 `static.cloudflareinsights.com`（纯统计，不影响判分）。

## 用法要点

规则要排在 `default` / `geoip: CN` / 宽 `domain_keyword` 之前，否则永不命中。策略名必须与配置里的组名完全一致。
