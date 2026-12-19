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

将两个可信的本地仓库按原名并排放置。从共同父目录执行，使用已有 openpyxl 的 Python 3.9+ 环境。只改独立版的 REPORT.md 和 references/gen_report.py。不要在未审阅的仓库上执行此工具。

```sh
python deepseek-api-usage-checker/tools/sync_reports.py
python deepseek-api-usage-checker/tools/sync_reports.py --write
python deepseek-api-usage-checker/tools/sync_reports.py
```

[维护脚本](https://github.com/Yi-Lings/deepseek-api-usage-checker/blob/master/tools/sync_reports.py) 默认只检查。它在临时目录构造虚构响应，分别运行两个 Python 生成器和从 check_ds.sh 提取的 Python 段，比较四张表的单元格值与样例。不会启动浏览器或执行 Shell。语法树比较忽略注释、格式和模块文档字符串。

只有确认需要覆盖派生内容时才用第二条命令。它同步助手版规范、生成器与独立版内嵌 Python 段，不更新启动命令。执行后在两个仓库分别审阅 git diff。若模板需 Shell 展开或转义，请手动检查，工具会拒绝部分不安全字符。
