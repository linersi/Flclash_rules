# Flclash_rules

FLClash / Mihomo (Clash Meta) 规则集仓库。

仓库地址：https://github.com/linersi/Flclash_rules

---

## 1. Claude / Anthropic

| 文件 | 直链 |
|------|------|
| `claude/claude_domain.mrs` | https://raw.githubusercontent.com/linersi/Flclash_rules/main/claude/claude_domain.mrs |
| `claude/claude_ip.mrs` | https://raw.githubusercontent.com/linersi/Flclash_rules/main/claude/claude_ip.mrs |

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

## 2. Talkatone（全代理，2026-12-23 重写）

策略：**核心域名 + 通话/信令 IP + 分析 SDK 全部走 Talkatone 代理**；广告单独 REJECT。

| 文件 | 直链 |
|------|------|
| 域名 MRS | https://raw.githubusercontent.com/linersi/Flclash_rules/main/talkatone/Talkatone_domain.mrs |
| IP MRS | https://raw.githubusercontent.com/linersi/Flclash_rules/main/talkatone/Talkatone_ip.mrs |
| 广告 MRS | https://raw.githubusercontent.com/linersi/Flclash_rules/main/talkatone/Talkatone_Ads.mrs |
| classical（含 `*-sjc-*.tktn.be`） | https://raw.githubusercontent.com/linersi/Flclash_rules/main/talkatone/talkatone_classical.yaml |

根目录也有同名 MRS：`Talkatone_domain.mrs` / `Talkatone_ip.mrs` / `Talkatone_Ads.mrs`。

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
  # SJC 信令通配（domain MRS 无法表达，请写在主规则里）
  - DOMAIN-WILDCARD,*-sjc-*.tktn.be,Talkatone
  - RULE-SET,talkatone_ads,广告拦截
  - RULE-SET,talkatone_domain,Talkatone
  - RULE-SET,talkatone_ip,Talkatone,no-resolve
```

或使用 classical 单文件（已内置 `DOMAIN-WILDCARD,*-sjc-*.tktn.be`）：

```yaml
rule-providers:
  talkatone:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/linersi/Flclash_rules/main/talkatone/talkatone_classical.yaml"
    path: ./ruleset/talkatone_classical.yaml
    interval: 86400

rules:
  - RULE-SET,talkatone_ads,广告拦截
  - RULE-SET,talkatone,Talkatone
```

**本次扩充：** 域名约 30 条（含 `talkamobile.com`、`tktn.me`、`hcaptcha.com`、业务子域等）；IP 15 段（补全 XMPP/通话/短信）；广告 51 条。

---

## 更新记录

- 2026-12-23：Talkatone 全代理重写并自动编译 MRS
- 2026-12-23：合并原 Clash_rules；Claude 规则上线
