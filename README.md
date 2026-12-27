# qx-rules
分流规则合集

自建 Quantumult X 分流规则库。

## 规则

| 文件 | 说明 | 条数 |
|---|---|---|
| AI-Global.list | 海外 AI + 全球加速合并去重 | 见文件头 |

## 用法

在 Quantumult X 配置 [filter_remote] 中添加（force-policy 改成自己的策略组名）：

```
https://raw.githubusercontent.com/ElJany/qx-rules/main/AI-Global.list, tag=AI+全球加速, force-policy=海外 AI, update-interval=172800, opt-parser=false, inserted-resource=false, enabled=true
```

inserted-resource=false 表示优先级低于本地规则；改成 true 则高于本地。
