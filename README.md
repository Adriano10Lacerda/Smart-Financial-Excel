# Smart Financial Excel

[Português](README.pt-BR.md) · English

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![VBA](https://img.shields.io/badge/VBA-Macros-5C2D91?style=flat)
![Status](https://img.shields.io/badge/Status-In_development-orange?style=flat)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

**Intelligent personal finance control built in Microsoft Excel and VBA.**

Smart Financial turns a traditional expense spreadsheet into a visual, interactive tool: transactions, accounts, categories and savings goals in a structured data model, with a dashboard that summarizes your financial health.

---

## Workbook structure

| Sheet | Purpose |
|---|---|
| **Dashboard / Dashboard_V2** | Visual summary: balance, income vs. expenses, indicators |
| **Lançamentos** (Transactions) | Each income or expense: date, type, category, amount, account, payment method, status |
| **Contas** (Accounts) | Bank accounts, wallets and cards, with opening balance |
| **Categorias** (Categories) | Income and expense categories |
| **Metas** (Goals) | Savings goals with target amount, progress and deadline |
| **FormasPagamento** (Payment methods) | Cash, debit, credit, PIX, etc. |
| **Configurações** (Settings) | Lists and parameters used by the workbook |

## Features

**Available**
- Normalized data model (transactions, accounts, categories, goals, payment methods)
- Financial dashboard
- VBA project included in the workbook (`.xlsm`)

**Planned**
- Financial health indicators
- Reports by period and category
- Interactive character whose state changes with your financial situation
- Data-entry forms automated with VBA

## Getting started

1. Download [`Excel/Smart-Financial-Excel.xlsm`](Excel/Smart-Financial-Excel.xlsm).
2. Open it in Microsoft Excel (Windows, Microsoft 365 or 2016+).
3. If Excel blocks macros: right-click the file → **Properties** → check **Unblock** → **OK**, then reopen and click **Enable Content**.

> Only enable macros on files you trust. The full VBA code is in the workbook and can be reviewed under **Developer → Visual Basic**.

## Roadmap

- [x] Data model and base sheets
- [x] First dashboard version
- [ ] Data-entry forms (VBA UserForms)
- [ ] Indicators and reports
- [ ] Visual states / interactive character
- [ ] Export VBA modules to `src/` for versioning on GitHub

## Author

**Adriano Felix Lacerda**: [GitHub](https://github.com/Adriano10Lacerda)

## License

Distributed under the MIT License. See [LICENSE](LICENSE).
