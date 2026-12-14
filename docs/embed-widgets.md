# Embeddable Philippine Finance Widgets (kalkyu.com)

All calculators on [kalkyu.com](https://kalkyu.com) offer free, chromeless, responsive `/embed/{slug}` routes built specifically for third-party blogs, WordPress sites, Webflow pages, Notion embeds, HR portals, and OFW communities.

Every `/embed/*` route ships with `Content-Security-Policy: frame-ancestors *` and `X-Robots-Tag: noindex, follow` so embeds work across any domain without hurting your site's SEO.

---

## Available Embed Routes & Recommended Heights

| Calculator | Embed URL | Recommended Desktop Height | Supports `?theme=dark` |
| :--- | :--- | :---: | :---: |
| **PH Monthly Take-Home Pay** | `https://kalkyu.com/embed/take-home-pay` | `1160px` | Yes |
| **BIR 8% vs. Graduated Tax** | `https://kalkyu.com/embed/bir-8-percent-tax` | `1580px` | Yes |
| **Pag-IBIG MP2 vs. Digital Bank** | `https://kalkyu.com/embed/pagibig-mp2` | `1040px` | Yes |
| **13th Month Pay & Bonus** | `https://kalkyu.com/embed/13th-month-pay` | `1250px` | Yes |
| **SSS Maternity & Sickness** | `https://kalkyu.com/embed/sss-maternity-benefit` | `1480px` | Yes |
| **Pag-IBIG Housing Loan** | `https://kalkyu.com/embed/pagibig-housing-loan` | `1300px` | Yes |
| **DOLE Overtime & Holiday Pay** | `https://kalkyu.com/embed/overtime-holiday-pay` | `1330px` | Yes |
| **SSS Retirement Pension** | `https://kalkyu.com/embed/sss-pension` | `1080px` | Yes |
| **Separation & Final Pay** | `https://kalkyu.com/embed/separation-pay` | `1360px` | Yes |
| **USD to PHP OFW Remittance** | `https://kalkyu.com/embed/usd-to-php-remittance` | `1360px` | Yes |
| **General Tape Calculator** | `https://kalkyu.com/embed/general` | `900px` | Yes |

---

## Basic Copy-Paste Embed Snippet

### Day Mode (Default)

```html
<iframe
  src="https://kalkyu.com/embed/take-home-pay"
  title="PH Monthly Take-Home Pay Calculator | kalkyu.com"
  width="100%"
  height="1160"
  style="border:1px solid #E7E5E4;border-radius:16px;max-width:100%;"
  loading="lazy"
></iframe>
<p style="font-size:12px;margin-top:6px;">
  Powered by <a href="https://kalkyu.com/calculators/take-home-pay" target="_blank" rel="noopener">kalkyu.com</a>
</p>
```

### Night Mode (`?theme=dark`)

```html
<iframe
  src="https://kalkyu.com/embed/take-home-pay?theme=dark"
  title="PH Monthly Take-Home Pay Calculator | kalkyu.com"
  width="100%"
  height="1160"
  style="border:1px solid #262626;border-radius:16px;max-width:100%;"
  loading="lazy"
></iframe>
<p style="font-size:12px;margin-top:6px;">
  Powered by <a href="https://kalkyu.com/calculators/take-home-pay" target="_blank" rel="noopener">kalkyu.com</a>
</p>
```

---

## Pre-Filling Default Values via Query Parameters

Four flagship widgets support pre-filled scenarios right in the embed URL:

- **Take-Home Pay:** `?salary=50000&allowances=3000&freq=semi-monthly`
- **BIR 8% Tax:** `?gross=1200000&expenses=150000&type=purely-self-employed`
- **Pag-IBIG MP2:** `?mode=monthly&amount=5000&mp2Rate=7.12&bankRate=5`
- **USD to PHP Remittance:** `?usd=810&rate=62&freq=12&quoteRate=60.45&quoteFee=4.99`

Example combining Night mode and a pre-filled ₱50,000 OFW remittance scenario:

```
https://kalkyu.com/embed/usd-to-php-remittance?theme=dark&usd=810&rate=62&freq=12
```

---

## Optional Auto-Resize Script (Zero Scrollbars on Mobile & Desktop)

Every kalkyu.com embed widget broadcasts its live pixel height via `window.parent.postMessage` whenever content expands or the viewport resizes:

```json
{
  "type": "kalkyu-embed-resize",
  "slug": "usd-to-php-remittance",
  "height": 1341
}
```

Add this tiny listener once on your host page so every embedded widget resizes automatically:

```html
<iframe
  src="https://kalkyu.com/embed/usd-to-php-remittance"
  data-kalkyu-embed="usd-to-php-remittance"
  title="USD to PHP Remittance Calculator | kalkyu.com"
  width="100%"
  height="1360"
  style="border:1px solid #E7E5E4;border-radius:16px;max-width:100%;"
  loading="lazy"
></iframe>

<script>
  window.addEventListener('message', function (event) {
    if (event.origin !== 'https://kalkyu.com') return;
    var data = event.data;
    if (!data || data.type !== 'kalkyu-embed-resize' || !data.slug || !data.height) return;
    var iframe = document.querySelector('iframe[data-kalkyu-embed="' + data.slug + '"]');
    if (iframe && typeof data.height === 'number' && data.height > 200 && data.height < 4000) {
      iframe.style.height = Math.ceil(data.height) + 'px';
    }
  });
</script>
```

---

## Platform Setup Notes

- **WordPress (Gutenberg):** Add a **Custom HTML** block and paste the snippet.
- **Webflow:** Drop an **Embed** element into your layout and paste the snippet.
- **Ghost:** Insert an **HTML** card and paste the snippet.
- **Notion:** Type `/embed` and paste the direct embed URL (e.g. `https://kalkyu.com/embed/pagibig-mp2`).

See a full working demo page in [examples/embed-demo.html](../examples/embed-demo.html).
