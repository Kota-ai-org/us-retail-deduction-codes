# US Retail Deduction Code Atlas

An open dataset of **1,558 deduction and chargeback codes** used by **21 US retailers and CPG distributors**, including Walmart, Target, Costco, Amazon Vendor Central, UNFI and KeHE. Each record explains what the code means in plain English, where and how long a supplier has to dispute it, which documents usually support a dispute, and the operational causes behind it.

Version 1.0.0, released 2026-12-02. Licensed under [CC BY 4.0](LICENSE). Maintained by [Kota AI](https://meetkota.ai). Home page and guides: https://meetkota.ai/academy/retailer-deduction-codes

## What is in this repository

| Path | Contents |
|---|---|
| `data/us_retail_deduction_codes.json` | Full dataset as JSON (arrays are native lists) |
| `data/us_retail_deduction_codes.csv` | Same dataset as CSV (list fields are joined with `; `) |
| `schema/deduction_code.schema.json` | JSON Schema (Draft 2020-12) for one record |
| `datapackage.json` | Frictionless Data descriptor |
| `CITATION.cff` | Citation metadata |
| `LICENSE` | Creative Commons Attribution 4.0 International |

## Coverage

| Retailer | Type | Codes |
|---|---|---|
| UNFI | CPG distributor | 305 |
| Macy's | Retailer | 259 |
| Walmart | Retailer | 157 |
| Kohl's | Retailer | 117 |
| KeHE | CPG distributor | 109 |
| Target | Retailer | 94 |
| Nordstrom | Retailer | 84 |
| Amazon Vendor Central | Retailer | 61 |
| Lowe's | Retailer | 56 |
| Dollar General | Retailer | 51 |
| Dollar Tree / Family Dollar | Retailer | 49 |
| Albertsons / Safeway | Retailer | 44 |
| Kroger | Retailer | 41 |
| CVS | Retailer | 36 |
| Costco | Retailer | 29 |
| Dick's Sporting Goods | Retailer | 17 |
| Home Depot | Retailer | 16 |
| Walgreens | Retailer | 9 |
| Whole Foods | Retailer | 9 |
| Meijer | Retailer | 8 |
| Best Buy | Retailer | 7 |
| **Total** | | **1,558** |

### Categories

| Category | Meaning | Codes |
|---|---|---|
| `allowance_coop` | Allowances, co-op, promotional and marketing funds | 452 |
| `compliance_otif` | Compliance, OTIF, routing, labeling and appointment fines | 374 |
| `freight_logistics` | Freight, transportation and logistics charges | 173 |
| `defective_returns` | Defective goods, returns and recalls | 171 |
| `other` | Other or unclassified reasons | 136 |
| `invoice_edi` | Invoice, EDI and payment adjustments | 126 |
| `shortage` | Shortages and overages | 87 |
| `price_variance` | Price and cost discrepancies | 39 |

## Fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Unique, stable identifier for the record (retailer, code and name slug). |
| `retailer` | string | Retailer or CPG distributor that issues the deduction or chargeback. |
| `code` | string | Reason code, prefix, suffix or identifier as the retailer uses it. Some retailers publish named charges without a numeric code. |
| `official_name` | string | Name of the deduction as the retailer or its documents label it. |
| `category` | string | Kota category for the deduction. |
| `plain_english_meaning` | string | Plain English explanation, written by Kota. |
| `dispute_portal` | string | Where or how the supplier disputes the deduction. |
| `dispute_window` | string | Time limit to dispute, as reported, including notes where the retailer does not publish one. |
| `required_proof_docs` | array | Documents usually needed to support a dispute. |
| `common_root_causes` | array | Typical operational causes of the deduction. |
| `verified_date` | string | Date the record was last checked (YYYY-MM-DD). |

## Quick start

Python with pandas:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/Kota-ai-org/us-retail-deduction-codes/main/data/us_retail_deduction_codes.csv"
df = pd.read_csv(url)

# All Walmart shortage codes
print(df[(df.retailer == "Walmart") & (df.category == "shortage")][["code", "official_name", "dispute_window"]])
```

Python with the standard library:

```python
import json, urllib.request

url = "https://raw.githubusercontent.com/Kota-ai-org/us-retail-deduction-codes/main/data/us_retail_deduction_codes.json"
codes = json.load(urllib.request.urlopen(url))
print(len(codes), codes[0]["official_name"])
```

Node.js (18 or newer):

```js
const url = "https://raw.githubusercontent.com/Kota-ai-org/us-retail-deduction-codes/main/data/us_retail_deduction_codes.json";
const codes = await (await fetch(url)).json();
const target = codes.filter((c) => c.retailer === "Target");
console.log(target.length, target[0].official_name);
```

## Methodology

- Records were compiled from retailer vendor guides, routing guides, remittance specifications, public filings and publicly available supplier knowledge bases, then checked against each other where more than one source existed.
- Meanings, proof document lists and root causes are written in Kota's own words. No third-party text is reproduced.
- Retailers do not always publish a numbered code list. Where a retailer publishes only named charges, prefixes or invoice formats, the record keeps the name or format the retailer uses. Where a retailer publishes no dispute window, the record says so rather than guessing.
- Some retailers use one code letter for many charges (for example Dollar General prefixes). Each charge is its own record, so a code can appear more than once. The unique key is the `id` field.
- Every record carries a `verified_date`. Retailer programs change often, so confirm against your current vendor guide before you dispute or accept a deduction.
- This release does not include ANSI X12 code tables.

## License and attribution

This dataset is released under the [Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it, including commercially, if you give credit.

Suggested attribution:

> Kota AI, US Retail Deduction Code Atlas v1.0.0 (2026). https://meetkota.ai/academy/retailer-deduction-codes

BibTeX:

```bibtex
@dataset{kota_us_retail_deduction_code_atlas_2026,
  author  = {Kota AI},
  title   = {US Retail Deduction Code Atlas},
  version = {1.0.0},
  year    = {2026},
  url     = {https://meetkota.ai/academy/retailer-deduction-codes},
  license = {CC-BY-4.0}
}
```

Retailer and distributor names are trademarks of their owners and are used only to identify the programs the codes belong to. Kota is not affiliated with or endorsed by any of them. The dataset is provided for information and is not legal or financial advice.

## Contributing

Spot a missing or outdated code? Open an issue or pull request with the retailer, the code, and the source document or supplier experience behind it.
