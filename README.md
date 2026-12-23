# Flclash_rules

FLClash / Mihomo (Clash Meta) 规则集仓库。

仓库地址：https://github.com/linersi/Flclash_rules

已合并原 [Clash_rules](https://github.com/linersi/Clash_rules) 中的 Talkatone 规则。

---

## 1. Claude / Anthropic

| 文件 | 直链 |
|------|------|
| `claude/claude_domain.mrs` | https://raw.githubusercontent.com/linersi/Flclash_rules/main/claude/claude_domain.mrs |
| `claude/claude_ip.mrs` | https://raw.githubusercontent.com/linersi/Flclash_rules/main/claude/claude_ip.mrs |
| `claude/claude_domain.yaml` | https://raw.githubusercontent.com/linersi/Flclash_rules/main/claude/claude_domain.yaml |
| `claude/claude_ip.yaml` | https://raw.githubusercontent.com/linersi/Flclash_rules/main/claude/claude_ip.yaml |
| `claude/claude_classical.yaml` | https://raw.githubusercontent.com/linersi/Flclash_rules/main/claude/claude_classical.yaml |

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

rules:
  - RULE-SET,claude_domain,Claude
  - RULE-SET,claude_ip,Claude,no-resolve
```

---

## 2. Talkatone（来自 Clash_rules）

根目录与 `talkatone/` 目录各有一份，内容相同。

| 文件 | 直链（推荐 talkatone 路径） |
|------|------|
| Talkatone 域名 | https://raw.githubusercontent.com/linersi/Flclash_rules/main/talkatone/Talkatone_domain.mrs |
| Talkatone IP | https://raw.githubusercontent.com/linersi/Flclash_rules/main/talkatone/Talkatone_ip.mrs |
| Talkatone 广告 | https://raw.githubusercontent.com/linersi/Flclash_rules/main/talkatone/Talkatone_Ads.mrs |

兼容根目录地址（与旧 Clash_rules 文件名一致，仅仓库不同）：

- https://raw.githubusercontent.com/linersi/Flclash_rules/main/Talkatone_domain.mrs
- https://raw.githubusercontent.com/linersi/Flclash_rules/main/Talkatone_ip.mrs
- https://raw.githubusercontent.com/linersi/Flclash_rules/main/Talkatone_Ads.mrs

```yaml
rule-providers:
  talkatone_domain:
    type: http
    behavior: domain
    format: mrs
    url: "https://raw.githubusercontent.com/linersi/Flclash_rules/main/talkatone/Talkatone_domain.mrs"
    path: ./ruleset/Talkatone_domain.mrs
    interval: 86400

  talkatone_ip:
    type: http
    behavior: ipcidr
    format: mrs
    url: "https://raw.githubusercontent.com/linersi/Flclash_rules/main/talkatone/Talkatone_ip.mrs"
    path: ./ruleset/Talkatone_ip.mrs
    interval: 86400

  talkatone_ads:
    type: http
    behavior: domain
    format: mrs
    url: "https://raw.githubusercontent.com/linersi/Flclash_rules/main/talkatone/Talkatone_Ads.mrs"
    path: ./ruleset/Talkatone_Ads.mrs
    interval: 86400

rules:
  - RULE-SET,talkatone_ads,广告拦截
  - RULE-SET,talkatone_domain,Talkatone
  - RULE-SET,talkatone_ip,Talkatone,no-resolve
```

> 说明：原 `Clash_rules` 仓库仍可访问；本仓库已完整合并，建议统一改用 `Flclash_rules` 地址。

---

## 更新记录

- 2026-12-23：合并 [Clash_rules](https://github.com/linersi/Clash_rules) Talkatone 规则
- 2026-12-23：Claude 规则初始版本 + 自动构建 MRS
