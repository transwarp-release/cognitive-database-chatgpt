[English](README.md) · **简体中文** · [Español](README.es.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [ภาษาไทย](README.th.md) · [Bahasa Melayu](README.ms.md)

<img src="assets/cognitive-database.png" width="72" alt="星环科技 Cognitive Database">

# Cognitive Database for ChatGPT

[**在 ChatGPT 中安装 ↗**](https://chatgpt.com/plugins/plugin_asdk_app_6ad9d27560148191afbe19ed3bfb6f76) · [Claude Code 插件](https://github.com/transwarp-release/cognitive-database-claude-code)

用自然语言分析数据，查看图表背后的 SQL，或从财务报告中找到答案的原文出处。星环科技（Transwarp）的 Cognitive Database 插件支持在 ChatGPT 中进行 GPU 加速 SQL 分析和知识库文档检索。

## 用一份公开财报试试

如果你的空间包含 OfficeQA 示例文档，可以用这条问题测试文档检索和数字核对。

> 在 1939 年 1 月的美国财政部公报中，找到向联邦储备银行支付工业贷款款项的那一行。列出分配金额、已支出金额和余额，验算三者关系，并注明文件名和表头。

再让 ChatGPT 区分公报出版时间和数据统计期，标出可能受 OCR 识别影响的数字，方便你对照原表。

## 分析自己的数据

1. 打开 [ChatGPT 官方插件页](https://chatgpt.com/plugins/plugin_asdk_app_6ad9d27560148191afbe19ed3bfb6f76)，确认发布方是 Transwarp Technology (Singapore) Pte. Ltd.，点击安装。无需下载 GitHub 文件。
2. 按提示登录 Cognitive Database，询问「我能访问哪些空间？」，选择数据所在的空间。
3. 将下面的示例字段替换成你自己的字段。

| 任务 | 可以这样问 |
| --- | --- |
| 探索 CSV | 检查附件的字段、缺失值和重复键。导入前先征求我的同意。 |
| 自然语言生成 SQL | 按地区比较每月营收，展示 SQL，并解释退款如何处理。 |
| 制作趋势图 | 绘制每周订单量，标出不完整的周，分析哪些地区对变化贡献最大。 |
| 检索知识库 | 在知识卷中找到现行退货政策，为每条例外注明文件和章节。 |

## 权限与隐私

数据范围和可用操作取决于当前账号及空间权限。首次体验可以要求只读分析，导入数据或启动计算资源前先查看计划。请仅使用有权分享的文档。

[产品介绍](https://transwarp-cloud.com/chatgpt-plugin) · [隐私政策](https://account.transwarp-cloud.com/legal/privacy) · [Apache-2.0](LICENSE) · [版权信息](NOTICE)
