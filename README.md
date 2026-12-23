# Flclash_rules

FLClash / Mihomo (Clash Meta) 规则集，主要用于 **Claude / Anthropic** 完整分流。

仓库地址：https://github.com/linersi/Flclash_rules

## 文件说明

| 文件 | 说明 |
|------|------|
| `claude/claude_domains.txt` | 域名纯文本列表 |
| `claude/claude_ips.txt` | IP 段纯文本列表（含 IPv6） |
| `claude/claude_domain.yaml` | 域名规则（behavior: domain, format: yaml） |
| `claude/claude_ip.yaml` | IP-CIDR 规则（behavior: ipcidr, format: yaml） |
| `claude/claude_classical.yaml` | 混合 classical 规则（域名 + IP） |

> 提示：需要 `.mrs` 二进制时，用下面的 `mihomo convert-ruleset` 命令本地生成后上传，或自行放到客户端规则目录。

## 推荐用法（YAML，开箱即用）

```yaml
rule-providers:
  claude_domain:
    type: http
    behavior: domain
    format: yaml
    url: "https://raw.githubusercontent.com/linersi/Flclash_rules/main/claude/claude_domain.yaml"
    path: ./ruleset/claude_domain.yaml
    interval: 86400

  claude_ip:
    type: http
    behavior: ipcidr
    format: yaml
    url: "https://raw.githubusercontent.com/linersi/Flclash_rules/main/claude/claude_ip.yaml"
    path: ./ruleset/claude_ip.yaml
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

### 使用 classical 单文件（可选）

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

## 生成 MRS 二进制（可选，性能更好）

```bash
# 需要本机有 mihomo 可执行文件
mihomo convert-ruleset domain text claude/claude_domains.txt claude/claude_domain.mrs
mihomo convert-ruleset ipcidr text claude/claude_ips.txt claude/claude_ip.mrs
```

生成后把 `.mrs` 放到仓库或本地 `path`，并把 `format` 改为 `mrs` 即可。

## 覆盖范围

- 核心域名：`anthropic.com`、`claude.ai`、`claude.com`、`clau.de`、MCP 相关等
- CDN / 静态资源
- 认证（Auth0、Ghost）
- Intercom 客服
- 监控与遥测（Datadog、Sentry、Statsig、Sift）
- 支付与 KYC（Stripe、Persona、hCaptcha 等）
- Anthropic 自有 IP 段 + 常见相关 CIDR（含 IPv6 `2607:6bc0::/32`）

## 更新记录

- 2026-12-23：初始版本，整合用户清单 + [VPSDance/ai-proxy-rules](https://github.com/VPSDance/ai-proxy-rules) + [ip.net.coffee Claude 规则](https://ip.net.coffee/claude/site.html)
