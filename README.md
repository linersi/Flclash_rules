# Flclash_rules

FLClash / Mihomo (Clash Meta) 规则集，主要用于 **Claude / Anthropic** 完整分流。

## 文件说明

| 文件 | 说明 |
|------|------|
| `claude/claude_domain.mrs` | Claude 相关域名规则集（MRS 二进制，behavior: domain） |
| `claude/claude_ip.mrs` | Claude 相关 IP-CIDR 规则集（含 IPv6，behavior: ipcidr） |
| `claude/claude_domains.txt` | 域名纯文本列表（便于维护与转换） |
| `claude/claude_ips.txt` | IP 段纯文本列表 |

## 使用方法

在 Mihomo / FLClash 配置中添加：

```yaml
rule-providers:
  claude_domain:
    type: http
    behavior: domain
    format: mrs
    url: "https://raw.githubusercontent.com/linersi/Flclash_rules/main/claude/claude_domain.mrs"
    path: ./ruleset/claude_domain.mrs
    interval: 86400

  claude_ip:
    type: http
    behavior: ipcidr
    format: mrs
    url: "https://raw.githubusercontent.com/linersi/Flclash_rules/main/claude/claude_ip.mrs"
    path: ./ruleset/claude_ip.mrs
    interval: 86400
```

在 `rules` 中尽量靠前引用（建议放在 Google/YouTube 等之后、`cn_domain` 之前）：

```yaml
rules:
  - RULE-SET,claude_domain,Claude
  - RULE-SET,claude_ip,Claude,no-resolve
  # ... 其他规则
```

请把 `Claude` 换成你自己的固定出口策略组名称。

## 覆盖范围

- 核心域名：`anthropic.com`、`claude.ai`、`claude.com`、`clau.de`、MCP 相关等
- CDN / 静态资源
- 认证（Auth0、Ghost）
- Intercom 客服
- 监控与遥测（Datadog、Sentry、Statsig、Sift）
- 支付与 KYC（Stripe、Persona、hCaptcha 等）
- Anthropic 自有 IP 段 + 常见相关 CIDR（含 IPv6 `2607:6bc0::/32`）

## 本地转换 MRS

如需自己重新编译：

```bash
mihomo convert-ruleset domain text claude_domains.txt claude_domain.mrs
mihomo convert-ruleset ipcidr text claude_ips.txt claude_ip.mrs
```

## 更新记录

- 2026-12-23：初始版本，整合用户清单 + [VPSDance/ai-proxy-rules](https://github.com/VPSDance/ai-proxy-rules) + [ip.net.coffee Claude 规则](https://ip.net.coffee/claude/site.html)
