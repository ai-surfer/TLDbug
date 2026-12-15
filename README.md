# TLDbug Open Data

Weekly JSON snapshots of domain registration pricing data from [tldbug.com](https://tldbug.com).

- **Last updated:** 2026-12-15 16:42 +08:00 / 2026-12-15T08:42:40.273Z
- **Data release:** `78` (generation 71, published 2026-12-14 12:43:46.586)
- **Coverage:** 3,381 TLDs · 110 registrars · 22 promotions
- **Prices in:** USD (converted from registrar-listed currencies, FX as of 2026-12-15T07:16:13.734Z)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — attribute **tldbug.com**

## This week's promotions

| Registrar | Promotion | Example suffix | First-year | Original | Ends |
| --- | --- | --- | --- | --- | --- |
| Spaceship | Spaceship 优惠码 COM67 | `com` | 3.8 USD | 9.68 USD | 2026-12-31T23:59:59.000Z |
| Wix | Wix 优惠码 DOM50 | `com` | 3.95 USD | 7.9 USD | 2027-01-01T23:59:59.000Z |
| Namecheap | Namecheap 优惠码 NEWCOM648 | `com` | 6.48 USD | 12.28 USD | 2026-12-31T23:59:59.000Z |
| Namecheap | Namecheap 优惠码 NEWCOM679 | `com` | 6.79 USD | 12.28 USD | — |
| Nameslink | Nameslink 优惠码 NL529（.com 首年 $3.82） | `com` | 3.82 USD | 11.65 USD | 2026-12-31T23:59:59.000Z |
| Spaceship | Spaceship 优惠码 SPSCOMTR | `com` | 3.94 USD | 9.68 USD | 2026-12-31T23:59:59.000Z |
| Hostinger | Hostinger 优惠码 TLDLIST15 | `com` | 8.69 USD | 10.19 USD | 2026-12-31T23:59:59.000Z |
| Namecheap | Namecheap 优惠码 99SPECIAL | `top` | 0.99 USD | 6.18 USD | — |
| Spaceship | Spaceship 优惠码 SPSR86 | `top` | 1.18 USD | 1.6 USD | 2026-12-31T23:59:59.000Z |
| Namecheap | Namecheap 优惠码 NCTLDLIST | `net` | 11.98 USD | 12.68 USD | — |

## Weekly changes

Initial publication of the dataset.

## Data files

| File | Rows | Size |
| --- | --- | --- |
| [data/tlds.json](https://raw.githubusercontent.com/ai-surfer/TLDbug/main/data/tlds.json) | 3,381 | 1077 KB |
| [data/registrars.json](https://raw.githubusercontent.com/ai-surfer/TLDbug/main/data/registrars.json) | 110 | 60 KB |
| [data/prices.json](https://raw.githubusercontent.com/ai-surfer/TLDbug/main/data/prices.json) | 2,840 | 2595 KB |
| [data/prices-full.json](https://raw.githubusercontent.com/ai-surfer/TLDbug/main/data/prices-full.json) | 41,382 | 9543 KB |
| [data/promos.json](https://raw.githubusercontent.com/ai-surfer/TLDbug/main/data/promos.json) | 22 | 27 KB |

`manifest.json` lists row counts and SHA-256 checksums for every file.

## Usage

```bash
curl -s https://raw.githubusercontent.com/ai-surfer/TLDbug/main/data/prices.json | jq '.data[0]'
```

```python
import json, urllib.request
with urllib.request.urlopen('https://raw.githubusercontent.com/ai-surfer/TLDbug/main/data/promos.json') as r:
    promos = json.load(r)['data']
print(promos[0]['title'])
```

## Fields (prices.json)

| Field | Meaning |
| --- | --- |
| `suffix` | TLD, punycode ASCII form |
| `registrarName` / `registrarId` | Cheapest registrar for this suffix |
| `registration` / `renewal` / `transfer` | Year-1 price per operation, USD, string decimals (`null` = unknown) |
| `total` | Multi-year ownership total (matches site default term) |
| `originalCurrency` | Currency the registrar actually lists |
| `validUntil` | Quote validity date |
| `promotion` | Promo code and crossed-out original price, if any |
| `status` | `reference` = registrar-listed price; `unknown` = unverified |

`prices-full.json` contains the same price fields for every registrar × TLD pair.
`registrars.json` and `tlds.json` describe the catalog; `promos.json` carries promotion scope, conditions and pricing.

## Update schedule

Every **Tuesday 14:00 (UTC+8)**. Files are regenerated from the currently published data release; if the release is unchanged the repo is left untouched.

## Source & license

Data is collected and verified by [tldbug.com](https://tldbug.com) from registrar price lists and ICANN sources. Prices change frequently — always confirm at the registrar before buying.

This dataset is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Full legal text: <https://creativecommons.org/licenses/by/4.0/legalcode>.
