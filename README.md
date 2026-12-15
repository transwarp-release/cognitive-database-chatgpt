**English** · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [ภาษาไทย](README.th.md) · [Bahasa Melayu](README.ms.md)

<img src="assets/cognitive-database.png" width="72" alt="Transwarp Cognitive Database">

# Cognitive Database for ChatGPT

[**Install in ChatGPT ↗**](https://chatgpt.com/plugins/plugin_asdk_app_6ad9d27560148191afbe19ed3bfb6f76) · [Claude Code plugin](https://github.com/transwarp-release/cognitive-database-claude-code)

Ask a question about your data, inspect the SQL behind a chart, or trace an answer back to a financial report. **Transwarp Cognitive Database** brings GPU-accelerated SQL analytics and document search to ChatGPT.

## Try it with a public report

What allocation for industrial loans appears in the January 1939 Treasury Bulletin? If your Space includes the OfficeQA sample collection, try this question in ChatGPT.

> In the January 1939 Treasury Bulletin, find the row for payments to Federal Reserve Banks for industrial loans. Show the allocation, charges and remaining balance. Check the arithmetic and cite the document and table heading.

Check the answer against the original table. Ask ChatGPT to distinguish the reporting period from the publication date and flag any uncertain OCR digits.

## Start with your own data

1. [Open the official plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ad9d27560148191afbe19ed3bfb6f76) published by Transwarp Technology (Singapore) Pte. Ltd. and select **Install**. No GitHub download is required.
2. Sign in to Cognitive Database when prompted. Ask “Which Spaces can I access?” and choose the Space that contains your data.
3. Pick a task below. Replace the example fields with names from your dataset.

| Task | Prompt |
| --- | --- |
| Explore a CSV | I attached a CSV. Show the columns, missing values and duplicate keys. Ask before importing it. |
| Turn a question into SQL | Compare monthly revenue by region. Show the SQL and explain how you handled refunds. |
| Visualize a trend | Plot weekly orders. Mark partial weeks and tell me which regions contributed most to the change. |
| Search a knowledge base | Find the current returns policy in my Knowledge Volume. Cite the file and section for each exception. |

## Access and privacy

Available datasets and actions depend on the connected account and Space. For a read-only first run, ask for a plan before importing data or starting compute. Use documents you have permission to share.

[Product guide](https://transwarp-cloud.com/chatgpt-plugin) · [Privacy policy](https://account.transwarp-cloud.com/legal/privacy) · [Apache-2.0](LICENSE) · [Copyright](NOTICE)
