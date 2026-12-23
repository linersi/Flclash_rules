# Flclash_rules

FLClash / Mihomo (Clash Meta) 规则集，主要用于 **Claude / Anthropic** 完整分流。

仓库地址：https://github.com/linersi/Flclash_rules

## 文件说明

| 文件 | 说明 |
|------|------|
| `claude/claude_domain.mrs` | **推荐** 域名规则集（MRS 二进制，behavior: domain） |
| `claude/claude_ip.mrs` | **推荐** IP-CIDR 规则集（含 IPv6，behavior: ipcidr） |
| `claude/claude_domains.txt` | 域名纯文本列表（源文件） |
| `claude/claude_ips.txt` | IP 段纯文本列表（源文件） |
| `claude/claude_domain.yaml` | 域名规则（yaml，备选） |
| `claude/claude_ip.yaml` | IP-CIDR 规则（yaml，备选） |
| `claude/claude_classical.yaml` | 混合 classical 规则（域名 + IP） |

`.mrs` 由 GitHub Actions 在更新 `*_domains.txt` / `*_ips.txt` 后自动重新编译。

## 推荐用法（MRS，性能最好）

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

把 `Claude` 换成你自己的固定出口策略组名称。

### YAML 备选

把上面的 `format: mrs` 改成 `format: yaml`，并把 url/path 改成对应的 `.yaml` 文件即可。

### classical 单文件（可选）

```yaml
rule-providers:
  claude:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/linersi/Flclash_rules/main/claude/claude_classical.yaml"
    path: ./ruleset/claude_classical.yaml
    interval: 86400

rules:
  - RULE-SET,claude,Claude
```

## 覆盖范围

- 核心域名：`anthropic.com`、`claude.ai`、`claude.com`、`clau.de`、MCP 相关等
- CDN / 静态资源
- 认证（Auth0、Ghost）
- Intercom 客服
- 监控与遥测（Datadog、Sentry、Statsig、Sift）
- 支付与 KYC（Stripe、Persona、hCaptcha 等）
- Anthropic 自有 IP 段 + 常见相关 CIDR（含 IPv6 `2607:6bc0::/32`）

## 更新记录

- 2026-12-23：初始版本 + 自动构建 MRS；整合用户清单、[VPSDance/ai-proxy-rules](https://github.com/VPSDance/ai-proxy-rules)、[ip.net.coffee Claude 规则](https://ip.net.coffee/claude/site.html)
