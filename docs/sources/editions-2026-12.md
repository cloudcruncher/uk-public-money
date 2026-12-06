# Editions pinned 2026-12-06 (weekly watcher, issue #12)

All files fetched from allowlisted hosts; sha256 recorded in data/sources.yml.

| Source | Old | New | sha256 | Notes |
|---|---|---|---|---|
| hmrc_receipts / hmrc_ns_table | updated 2026-09-22 | updated 2026-11-20 (cover sheet) | 485a2fef86fbdc1339547253e401029e49a9cae781210affdebd1fa87caddc22 | Replaced in place; landing page now links media/6af706889be17c68c69ca800 (same bytes). Annual receipts unchanged (monthly sheet extended). |
| ons_psf | ons_psf_aug2026 | ons_psf_oct2026 (published 2026-11-20, data to Oct 2026) | 5d78b822c6a609f889770938f3675279a4afbaceac500535f490d3b68c030b7e | ONS reuses the "final" filename. Financial-year values revised by under 0.1%. |
| dwp_benefits | Spring 2026 | dwp_autumn_2026 added (page updated 2026-11-24) | ff10851324fb1d60924af4cf5e5902900a75473bfb4300e08c1350ec4fa8e979 | Same sheet names for Table 1a/1c/UK welfare. In the UK welfare tab "Benefits funded by local authorities" and "Expenditure covered by DEL" moved from the main block to a new "wider welfare" block, and the DEL-covered spending is no longer inside "DWP Social Security (GB)" (2015-16: 170.815 vs 171.222 in Spring). `total_uk_welfare` stays the wider total (`Total, wider welfare`, equal to Spring's `Total`, 217.944 in 2015-16); the narrower main-block `Total` is published as `uk_welfare.total_core`; the three wider lines are `uk_welfare.<line>`. The real-terms block is not read. Spring stays pinned: R8 compares it with OBR EFO March 2026. |
| cabinet_office_spend | 2025-09 to 2026-08 | 2025-10 to 2026-09 (co_2026_09 added, co_2025_09 dropped) | 63b1d625d1d69690922acd3e697762a2e9dbf9db2a75c72678bda22b026caf29 | Rolling 12-month window (parser, build and API assume 12 months). Fixtures re-trimmed over the new window. |
| home_office_asylum | ho_asylum_summary_jun_2026 | ho_asylum_summary_sep_2026 (published 2026-11-26) | 7dc6655d5f546c221f4f7910a84ffecc3a3dc4f9e3447adfcbe48e24450172f6 | The June URL was replaced in place with the September tables. Calendar-year values 2015-2025 unchanged. |
