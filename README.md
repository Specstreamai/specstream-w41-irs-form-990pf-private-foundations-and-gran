# IRS Form 990PF Private Foundations and Grantmakers Directory GitHub CLI 2026 Wave 41 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US IRS 990PF Private Foundations Directory** (1,988,631 total rows across IRS Form 990PF private foundations and grantmakers by state and assets on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=us-grantmakers-foundations-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "IRS Form 990PF Private Foundations and Grantmakers Directory GitHub CLI 2026 Wave 41"
```

## Sample Schema

Columns: `org_name`, `ein`, `org_class_label`, `cause_label`, `ntee_code`, `city_label`, `state_name`, `assets_display`, `rev_or_grants_display`, `tax_period`, `source_url`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/us-grantmakers-foundations-v2-lists
* Browse the complete family catalog: https://specstream.ai/data/us-grantmakers-foundations-v2-lists
* Pricing comparison (Candid GuideStar Alternative Data Pricing 2026): https://specstream.ai/candid-guidestar-alternative-data-pricing-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
