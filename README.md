# Surge Rules

精简高速 Surge `RULE-SET` 规则集（单文件严格控制在 1,000 行以内，常驻内存索引）：

- `Rule/R.txt` — 去广告与埋点拦截 (`REJECT`)
- `Rule/D.txt` — 国内常用域名 + 大陆/局域网 IPv4 段 (`DIRECT,no-resolve`)
- `Rule/AI.txt` — 主流 AI 服务分流 (`AI`)

## 用法

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/Blxy259911/surge-rules/main/Rule/R.txt,REJECT
RULE-SET,https://raw.githubusercontent.com/Blxy259911/surge-rules/main/Rule/D.txt,DIRECT,no-resolve
RULE-SET,https://raw.githubusercontent.com/Blxy259911/surge-rules/main/Rule/AI.txt,AI
FINAL,PROXY
```
