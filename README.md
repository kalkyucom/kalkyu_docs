# kalkyu.com Open Documentation, Embeddable Widgets & Free MCP Server

[![Website](https://img.shields.io/badge/Website-kalkyu.com-0F766E?style=flat-square)](https://kalkyu.com)
[![MCP Server](https://img.shields.io/badge/MCP-https%3A%2F%2Fkalkyu.com%2Fmcp-10B981?style=flat-square)](https://kalkyu.com/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-D97706?style=flat-square)](./LICENSE)

**kalkyu.com** is a free, fast Philippine personal finance calculator hub built for Filipino employees, freelancers, virtual assistants, OFWs, and everyday savers.

This public repository contains open documentation for:
- **Free Embeddable Calculator Widgets** for Philippine blogs, HR portals, and OFW sites ([docs/embed-widgets.md](./docs/embed-widgets.md))
- **Free Stateless MCP Server** (`https://kalkyu.com/mcp`) for Claude, Cursor, Windsurf, ChatGPT, and custom AI agents ([docs/mcp-server.md](./docs/mcp-server.md))
- **Public REST Calculator API** (`https://kalkyu.com/api/v1/calculate/{tool}`) for scripts, Zapier, n8n, and web apps ([docs/rest-api.md](./docs/rest-api.md))
- **2026/2027 Philippine Statutory Reference Baselines** ([docs/ph-rates-2026.md](./docs/ph-rates-2026.md))

---

## Live Philippine Finance Calculators on kalkyu.com

Every tool runs locally in the browser with zero sign-up required, updated 2026/2027 Philippine rules, and free Day/Night mode embed support.

| Calculator | Live Tool URL | Free Embed URL | MCP Tool Name |
| :--- | :--- | :--- | :--- |
| **PH Monthly Take-Home Pay** | [kalkyu.com/calculators/take-home-pay](https://kalkyu.com/calculators/take-home-pay) | `/embed/take-home-pay` | `calculate_take_home_pay` |
| **BIR 8% vs. Graduated Tax** | [kalkyu.com/calculators/bir-8-percent-tax](https://kalkyu.com/calculators/bir-8-percent-tax) | `/embed/bir-8-percent-tax` | `calculate_bir_tax` |
| **Pag-IBIG MP2 vs. Digital Banks** | [kalkyu.com/calculators/pagibig-mp2](https://kalkyu.com/calculators/pagibig-mp2) | `/embed/pagibig-mp2` | `calculate_pagibig_mp2` |
| **13th Month Pay & ₱90k Cap** | [kalkyu.com/calculators/13th-month-pay](https://kalkyu.com/calculators/13th-month-pay) | `/embed/13th-month-pay` | `calculate_13th_month_pay` |
| **SSS Maternity & Sickness** | [kalkyu.com/calculators/sss-maternity-benefit](https://kalkyu.com/calculators/sss-maternity-benefit) | `/embed/sss-maternity-benefit` | `calculate_sss_maternity` |
| **Pag-IBIG Housing Loan** | [kalkyu.com/calculators/pagibig-housing-loan](https://kalkyu.com/calculators/pagibig-housing-loan) | `/embed/pagibig-housing-loan` | `calculate_pagibig_housing_loan` |
| **DOLE Overtime & Holiday Pay** | [kalkyu.com/calculators/overtime-holiday-pay](https://kalkyu.com/calculators/overtime-holiday-pay) | `/embed/overtime-holiday-pay` | `calculate_overtime_holiday_pay` |
| **SSS Retirement Pension** | [kalkyu.com/calculators/sss-pension](https://kalkyu.com/calculators/sss-pension) | `/embed/sss-pension` | `calculate_sss_pension` |
| **Separation & Final Pay** | [kalkyu.com/calculators/separation-pay](https://kalkyu.com/calculators/separation-pay) | `/embed/separation-pay` | `calculate_separation_pay` |
| **USD to PHP OFW Remittance** | [kalkyu.com/calculators/usd-to-php-remittance](https://kalkyu.com/calculators/usd-to-php-remittance) | `/embed/usd-to-php-remittance` | `calculate_usd_to_php_remittance` |

---

## 1. Quickstart: Embed a Free Calculator on Your Website or Blog

Drop any kalkyu.com calculator directly into WordPress, Webflow, Ghost, Notion, or plain HTML. Widgets automatically stay updated with current Philippine statutory rates and support both Day mode (default) and Night mode (`?theme=dark`).

```html
<iframe
  src="https://kalkyu.com/embed/usd-to-php-remittance"
  title="USD to PHP True Remittance Net-Peso Calculator | kalkyu.com"
  width="100%"
  height="1360"
  style="border:1px solid #E7E5E4;border-radius:16px;max-width:100%;"
  loading="lazy"
></iframe>
<p style="font-size:12px;margin-top:6px;">
  Powered by <a href="https://kalkyu.com/calculators/usd-to-php-remittance" target="_blank" rel="noopener">kalkyu.com</a>
</p>
```

Want automatic height resizing on mobile and desktop? See [docs/embed-widgets.md](./docs/embed-widgets.md) or open [examples/embed-demo.html](./examples/embed-demo.html).

---

## 2. Quickstart: Connect the Free kalkyu.com MCP Server

AI assistants and agents can call all 10 Philippine finance calculators directly over **Streamable HTTP JSON-RPC 2.0** with **no API key required**:

- **MCP Endpoint:** `https://kalkyu.com/mcp`
- **Discovery Manifest:** `https://kalkyu.com/.well-known/mcp.json`
- **AI Crawler Index:** `https://kalkyu.com/llms.txt` and `https://kalkyu.com/llms-full.txt`

Add this to your MCP client config (Claude Desktop, Cursor, Windsurf, or any Streamable HTTP MCP client):

```json
{
  "mcpServers": {
    "kalkyu": {
      "url": "https://kalkyu.com/mcp"
    }
  }
}
```

Every MCP tool response returns verified peso math **plus** a pre-filled `interactiveChartUrl` (for example, `https://kalkyu.com/calculators/take-home-pay?salary=50000&allowances=3000&freq=semi-monthly`) so users can click straight into their exact scenario and interactive chart on **kalkyu.com**.

Full MCP tool schemas and JSON-RPC examples: [docs/mcp-server.md](./docs/mcp-server.md).

---

## 3. Quickstart: Call the Public REST API

For scripts, GPT Actions, Zapier, or n8n workflows:

```bash
curl "https://kalkyu.com/api/v1/calculate/calculate_take_home_pay?monthlyBasicSalary=50000&nonTaxableAllowances=3000"
```

```bash
curl "https://kalkyu.com/api/v1/calculate/calculate_usd_to_php_remittance?sendAmountUsd=810&midMarketRate=62&transfersPerYear=12"
```

Full REST reference and JavaScript/Python examples: [docs/rest-api.md](./docs/rest-api.md).

---

## 2026 Philippine Reference Tables & Guides

- [2026 SSS Contribution Table (15% Rate + WISP)](https://kalkyu.com/tables/sss-contribution-table-2026)
- [2026 BIR Withholding & Annual Tax Table](https://kalkyu.com/tables/bir-withholding-tax-table-2026)
- [2026 PhilHealth (5%) & Pag-IBIG Contribution Table](https://kalkyu.com/tables/philhealth-pagibig-table-2026)
- [Philippine Finance Guides & Blog](https://kalkyu.com/blog)

---

## Disclaimer & License

All calculations on [kalkyu.com](https://kalkyu.com) and its APIs are for **educational and planning estimates** based on published Philippine agency rules (BIR, SSS, PhilHealth, Pag-IBIG Fund, DOLE) and typical remittance fee structures. They do not constitute formal financial, tax, or legal advice. Read the full [Disclaimer](https://kalkyu.com/disclaimer), [Affiliate Disclosure](https://kalkyu.com/affiliate-disclosure), and [Privacy Policy](https://kalkyu.com/privacy-policy).

Documentation and code examples in this repository are released under the [MIT License](./LICENSE).
