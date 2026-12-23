# CC-RES-2026-02: open data for the 16 December 2026 edition

[Crypto in Five Central and Eastern European Countries Under MiCA: Licences, Taxes and Ownership](https://cryptoczechia.com/articles/cryptoczechia-research-02-crypto-five-cee-countries-mica-licences-taxes-ownership-2026/) has since been updated. The web edition uses a [22 December snapshot](https://cryptoczechia.com/assets/data/CC-RES-2026-02_esma_CASPS_2026-12-22.csv). This repository preserves the **10 December snapshot** used in the original edition.

## Reproduce the host-country counts

From the repository directory, run with Python 3:

```sh
python -I -X utf8 CC-RES-2026-02_count_casps.py CC-RES-2026-02_esma_CASPS_2026-12-10.csv
```

The script compares three ways of parsing host countries. See the `regex` section for two-letter country codes, including irregular separators. It excludes domestic rows from each host count. The distinct LEI column covers all inbound rows. The blank end-date column counts rows, which can include repeated identifiers.

For the separate **home-country** count, filter `ae_homeMemberState` and keep rows with a blank `ac_authorisationEndDate`. The 10 December file contains 12 such rows for Czechia, 7 for Slovakia, 6 for Bulgaria and zero for Poland and Romania. Zero domestic rows does not rule out cross-border provision.

### Why Poland can show 197, 196 or 195

In the **10 December** file, use the `regex` section and read the column labels before quoting a number.

| Host country | Without a dated end | End cell blank | Distinct keys after the blank filter |
| --- | ---: | ---: | ---: |
| Czechia | 192 | 191 | 190 |
| Slovakia | 186 | 185 | 185 |
| Poland | 197 | 196 | 195 |
| Romania | 191 | 190 | 189 |
| Bulgaria | 184 | 183 | 182 |

The first column retains Payhound Limited because its end field contains a name instead of a date. The second excludes that ambiguous record. For the last column, deduplicate **after** filtering. EUWAX AG appears twice with the same LEI in the Polish subset. The script's printed `distinct LEI` field uses a different population, so it cannot substitute for this last step.

To reproduce the last column, insert these lines inside the script's country loop immediately after it assigns `blank_end`. Read the output for `regex`.

```python
        keys = {r["ae_lei"].strip() or r["ae_lei_name"].strip() for r in blank_end}
        print(c, "distinct inbound keys with blank end cell:", len(keys))
```

Splitting only on the vertical bar misses the letter I used between country codes in the Validvent Technology GmbH row. This affects Czechia and Romania in this table. Czechia coincidentally has 190 rows under that simpler split and 190 distinct keys under the corrected method. The populations differ.

These are historical register counts. A listed destination does not establish actual customer activity. The keys use identifiers as supplied, without independent validation of every LEI.

## Files and verification

- [ESMA register extract](CC-RES-2026-02_esma_CASPS_2026-12-10.csv) and [counting script](CC-RES-2026-02_count_casps.py)
- [Country indicators](CC-RES-2026-02_indicators.csv) and [exchange pair data](CC-RES-2026-02_exchange_pairs_2026-12-15.json)
- [Original checksum manifest](SHA256SUMS.txt) · SHA-256 `3e0fd416f1fb75f31dfb1e157beac1c1dc5161e8bbafde9b6ec293c10f741db3`

For byte-exact verification, download the four files above from [Zenodo](https://zenodo.org/records/25297941). All four match their entries in the manifest. The two CSVs and the JSON stored on GitHub use LF where the archive contains CRLF. Their raw hashes therefore differ. Comparing the files after replacing CRLF with LF gives identical content. The Python script matches byte for byte. The manifest also lists three PDFs outside this repository. This check covers only the four files linked above.

## Citation

CryptoCzechia. *CC-RES-2026-02*, v1.0, 16 December 2026. [Archived data and paper](https://doi.org/10.5281/zenodo.25297941). Licence: CC BY 4.0.

For figures from the revised study, cite Roman Belkov (Procházka) and Kostiantyn Bunkovskyi, [web edition 2.0, 22 December 2026](https://cryptoczechia.com/articles/cryptoczechia-research-02-crypto-five-cee-countries-mica-licences-taxes-ownership-2026/).
