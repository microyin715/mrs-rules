# mrs-rules

Mihomo / OpenClash MRS 规则集。源文件为文本（domain behavior），`.mrs` 由 Mihomo 转换后随仓库发布。

## 规则集

- `adblock-cn`：国内去广告域名（穿山甲/字节、阿里妈妈、百度联盟、优量汇素材、快手广告、友盟等），79 条。每星期维护一次。
- `adblock.sgmodule`：小火箭（Shadowrocket）去广告模块公开版，102 条 REJECT + 8 条 DIRECT（农行/微信/QQ），含红果 Map Local，MITM 仅 `*.snssdk.com`。直连：https://fastly.jsdelivr.net/gh/microyin715/mrs-rules@main/adblock.sgmodule

## OpenClash / Mihomo 用法

```yaml
rule-providers:
  adblock-cn:
    type: http
    behavior: domain
    format: mrs
    path: ./ruleset/adblock-cn.mrs
    url: https://fastly.jsdelivr.net/gh/microyin715/mrs-rules@main/adblock-cn.mrs
    interval: 86400

rules:
  - RULE-SET,adblock-cn,REJECT
```

把 `RULE-SET,adblock-cn,REJECT` 放在代理/直连通用规则之前。

说明：与正片同域名下发的信息流广告，域名规则拦不掉，只能拦广告 SDK 与广告域名。`gdt.qq.com` 未加入（与微信/QQ 冲突）。

文本源直连：https://raw.githubusercontent.com/microyin715/mrs-rules/main/adblock-cn.txt
