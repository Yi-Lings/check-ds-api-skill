# DeepSeek 用量报表约定 · v1

[独立版](https://github.com/Yi-Lings/deepseek-api-usage-checker)和[助手版](https://github.com/Yi-Lings/check-ds-api-skill)分别生成本地 Excel。两者独立安装，运行时不获取对方的代码。

| 工作表（顺序固定） | 口径 |
| --- | --- |
| 账户总览 | 区分充值、赠送、当月消费和估算值。估算不代表可用额度承诺。 |
| 模型用量 | 按模型汇总请求次数、输入命中、输入未命中、输出、总量和命中率。 |
| 消费明细 | 按模型拆分输入命中、未命中和输出的费用，以人民币计。 |
| 按日分布 | 按日期和模型核对请求数、Token 和费用。 |

## 离线验算

以下为虚构样例，列顺序为命中、未命中、输出、预期总量、预期命中率。总量为前三列相加。命中率分母只含输入，分母为零显示 N/A。跨行汇总先加数量再计算比率。

```json
[[60,20,10,90,"75.00%"],[0,0,8,8,"N/A"],[0,10,0,10,"0.00%"],[1,2,0,3,"33.33%"]]
```

## 维护

以独立版的 REPORT.md 为源，改动后把同一文件复制到助手版，在两个本地仓库的父目录运行 `git diff --no-index deepseek-api-usage-checker/REPORT.md check-ds-api-skill/REPORT.md`，预期无差异。逐项对照两份 references/gen_report.py 和独立版 check_ds.sh 内嵌实现。只使用虚构值，不提交原始响应或真实账单。
