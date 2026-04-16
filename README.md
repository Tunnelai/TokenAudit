# TokenAudit

Token 消耗监控与对账平台 - 监控多个中转站和官方的 token 消耗与扣费对比

## 功能目标

- 监控多个 API 中转站的 token 消耗
- 对比官方 API 的 token 扣费情况
- 检测异常扣费和 token 消耗差异
- 生成审计报告和告警

## 项目结构

```
TokenAudit/
├── README.md
├── .gitignore
├── src/
│   ├── __init__.py
│   ├── monitor.py      # token 监控核心逻辑
│   ├── reconciler.py   # 对账比较逻辑
│   └── reporter.py     # 报告生成
├── tests/
└── config/
    └── config.yaml     # 配置文件
```

## 快速开始

待完善...

## License

MIT
