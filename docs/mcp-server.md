# kalkyu.com MCP Server Documentation

**kalkyu.com** hosts a free, stateless **Model Context Protocol (MCP)** server at `https://kalkyu.com/mcp` so AI assistants and autonomous agents can compute verified 2026/2027 Philippine personal finance numbers directly.

- **Endpoint:** `https://kalkyu.com/mcp`
- **Transport:** MCP Streamable HTTP (`POST /mcp` JSON-RPC 2.0, stateless)
- **Protocol Version:** `2025-03-26`
- **Authentication:** None required (free public access, CORS enabled)
- **Discovery Manifest:** `https://kalkyu.com/.well-known/mcp.json`
- **Server Card:** `GET https://kalkyu.com/mcp`

---

## Connect Your MCP Client

Paste this configuration into Claude Desktop, Cursor, Windsurf, or any Streamable HTTP MCP client (also saved in [examples/mcp-client-config.json](../examples/mcp-client-config.json)):

```json
{
  "mcpServers": {
    "kalkyu": {
      "url": "https://kalkyu.com/mcp"
    }
  }
}
```

---

## Available Tools (10)

| Tool Name | Key Parameters | Deep-Link Support |
| :--- | :--- | :--- |
| `calculate_take_home_pay` | `monthlyBasicSalary`, `nonTaxableAllowances`, `payFrequency` | Pre-filled `?salary=&allowances=&freq=` + `/salary/{amount}` |
| `calculate_bir_tax` | `annualGrossReceipts`, `operatingExpenses`, `taxpayerType`, `annualTaxableCompensation` | Pre-filled `?gross=&expenses=&type=` |
| `calculate_pagibig_mp2` | `mode`, `contributionAmount`, `mp2AnnualDividendRate`, `digitalBankGrossRate` | Pre-filled `?mode=&amount=&mp2Rate=&bankRate=` + `/mp2/{monthly}` |
| `calculate_13th_month_pay` | `monthlyBasicSalary`, `monthsWorked`, `unpaidAbsences`, `otherBonuses` | Direct link to `/calculators/13th-month-pay` |
| `calculate_sss_maternity` | `monthlyBasicSalary`, `claimType` (`live-birth`, `solo-parent`, `miscarriage`), `memberType` | Direct link to `/calculators/sss-maternity-benefit` |
| `calculate_pagibig_housing_loan` | `propertyPrice`, `downPaymentPercent`, `loanTermYears`, `annualInterestRate` | Direct link to `/calculators/pagibig-housing-loan` |
| `calculate_overtime_holiday_pay` | `monthlyBasicSalary` or `dailyRate`, `dayType`, `regularHoursWorked`, `overtimeHours`, `nightDiffRegularHours` | Direct link to `/calculators/overtime-holiday-pay` |
| `calculate_sss_pension` | `monthlySalaryOrAmsc`, `creditedYearsOfService`, `totalMonthlyContributions`, `qualifiedDependents` | Direct link to `/calculators/sss-pension` |
| `calculate_separation_pay` | `reason` (`redundancy`, `retrenchment`, `resignation`), `monthlyBasicSalary`, `yearsOfService`, `extraMonths` | Direct link to `/calculators/separation-pay` |
| `calculate_usd_to_php_remittance` | `sendAmountUsd`, `midMarketRate`, `transfersPerYear`, `customOfferedRate`, `customUpfrontFeeUsd` | Pre-filled `?usd=&rate=&freq=&quoteRate=&quoteFee=` |

---

## Available MCP Resources (2)

- `kalkyu://rates/2026` (JSON): Complete 2026 BIR TRAIN Law brackets, SSS 15% + WISP schedule, PhilHealth 5% cap, Pag-IBIG cap, and 7.12% MP2 baseline.
- `kalkyu://catalog` (JSON): Full calculator directory with live URLs and tags.

---

## Sample JSON-RPC 2.0 Calls

### 1. List Available Tools

```bash
curl -X POST https://kalkyu.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list"
  }'
```

### 2. Run an OFW Remittance Spread Calculation

```bash
curl -X POST https://kalkyu.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "calculate_usd_to_php_remittance",
      "arguments": {
        "sendAmountUsd": 810,
        "midMarketRate": 62,
        "transfersPerYear": 12,
        "customOfferedRate": 60.45,
        "customUpfrontFeeUsd": 4.99
      }
    }
  }'
```

### 3. Read 2026 Philippine Rates Resource

```bash
curl -X POST https://kalkyu.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "resources/read",
    "params": {
      "uri": "kalkyu://rates/2026"
    }
  }'
```

---

## Attribution & Interactive Deep Links

Every tool response includes:
- `structuredContent.interactiveChartUrl`: Pre-filled URL opening the user's exact scenario and visual chart on [kalkyu.com](https://kalkyu.com).
- `structuredContent.embedUrl`: Embeddable widget URL.
- `structuredContent.relatedLinks`: Helpful next-step tools and guides.

When displaying results to end users, please include the clickable `interactiveChartUrl` so they can tweak inputs, inspect charts, or copy/share their breakdown on **kalkyu.com**.
