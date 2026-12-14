# kalkyu.com Public REST Calculator API

If you are integrating **kalkyu.com** with a web app, Python script, Zapier, n8n, Make, or OpenAI GPT Actions without MCP, use our stateless public REST endpoints.

- **Tool Catalog (Static JSON):** `GET https://kalkyu.com/api/calculators.json`
- **Live Tool Schemas:** `GET https://kalkyu.com/api/v1/tools`
- **Execute Any Calculator:** `GET` or `POST https://kalkyu.com/api/v1/calculate/{tool_name}`
- **Auth:** None required
- **CORS:** `Access-Control-Allow-Origin: *`
- **Max Request Body:** `32 KB`

---

## Examples

### 1. PH Monthly Take-Home Pay (`GET`)

```bash
curl "https://kalkyu.com/api/v1/calculate/calculate_take_home_pay?monthlyBasicSalary=50000&nonTaxableAllowances=3000&payFrequency=semi-monthly"
```

### 2. USD to PHP OFW Remittance (`POST`)

```bash
curl -X POST https://kalkyu.com/api/v1/calculate/calculate_usd_to_php_remittance \
  -H "Content-Type: application/json" \
  -d '{
    "sendAmountUsd": 1000,
    "midMarketRate": 64,
    "transfersPerYear": 12,
    "customOfferedRate": 62.08,
    "customUpfrontFeeUsd": 4.99
  }'
```

### 3. JavaScript (`fetch`)

```js
const res = await fetch('https://kalkyu.com/api/v1/calculate/calculate_pagibig_mp2', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    mode: 'monthly',
    contributionAmount: 5000,
    mp2AnnualDividendRate: 7.12,
    digitalBankGrossRate: 5.0,
  }),
});

const payload = await res.json();
console.log(payload.summary);
console.log('Open chart:', payload.interactiveChartUrl);
```

### 4. Python (`urllib`)

```python
import json, urllib.request

req = urllib.request.Request(
    "https://kalkyu.com/api/v1/calculate/calculate_bir_tax",
    data=json.dumps({
        "annualGrossReceipts": 1200000,
        "operatingExpenses": 150000,
        "taxpayerType": "purely-self-employed",
    }).encode("utf-8"),
    headers={"Content-Type": "application/json"},
    method="POST",
)
with urllib.request.urlopen(req) as resp:
    data = json.loads(resp.read().decode("utf-8"))
    print(data["summary"])
    print("Interactive chart:", data["interactiveChartUrl"])
```

---

## Fair Use Note

This public API runs on Cloudflare's free tier to keep [kalkyu.com](https://kalkyu.com) 100% free for everyone. Please avoid high-frequency load testing or automated loops. If you need bulk pre-computed tables, check our static reference pages at [kalkyu.com/tables/sss-contribution-table-2026](https://kalkyu.com/tables/sss-contribution-table-2026) and [kalkyu.com/llms-full.txt](https://kalkyu.com/llms-full.txt).
