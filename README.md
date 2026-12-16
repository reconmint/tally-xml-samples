# TallyPrime XML Samples

Synthetic sample reports for testing Indian marketplace, quick-commerce and broker settlement-to-TallyPrime XML workflows.

These files have synthetic IDs and amounts. They contain **no customer personal information** and are free to use for parser tests, demos and integration checks.

## Included samples

| File | Platform | Type |
| --- | --- | --- |
| `meesho_tcs_sales_sample.csv` | Meesho | GST sales report with taxable value, CGST/SGST/IGST, TCS, TDS and fees |
| `amazon_settlement_sample.csv` | Amazon | Settlement summary with order, refund, referral/FBA fees, TCS and TDS |
| `flipkart_settlement_sample.csv` | Flipkart | Seller settlement with marketplace/shipping fees, TCS and TDS u/s 194-O |
| `myntra_settlement_sample.csv` | Myntra | Fashion settlement with commission, logistics, TCS and TDS |
| `zomato_settlement_sample.csv` | Zomato | Restaurant payout under Section 9(5) GST |
| `swiggy_payout_sample.csv` | Swiggy | Restaurant payout under Section 9(5) GST |
| `blinkit_settlement_sample.csv` | Blinkit | Quick-commerce settlement report |
| `zepto_settlement_sample.csv` | Zepto | Quick-commerce settlement report |
| `zerodha_tradebook_sample.csv` | Zerodha | Equity/F&O tradebook |
| `groww_tradebook_sample.csv` | Groww | Equity/F&O tradebook |
| `angel_one_tradebook_sample.csv` | Angel One | Equity/F&O tradebook |
| `upstox_tradebook_sample.csv` | Upstox | Equity/F&O tradebook |
| `icici_direct_tradebook_sample.csv` | ICICI Direct | Equity/F&O tradebook |
| `hdfc_securities_tradebook_sample.csv` | HDFC Securities | Equity/F&O tradebook |
| `kotak_securities_tradebook_sample.csv` | Kotak Securities | Equity/F&O tradebook |
| `motilal_oswal_tradebook_sample.csv` | Motilal Oswal | Equity/F&O tradebook |
| `sharekhan_tradebook_sample.csv` | Sharekhan | Equity/F&O tradebook |
| `5paisa_tradebook_sample.csv` | 5paisa | Equity/F&O tradebook |

## Using the samples

1. Download a CSV from this repository.
2. Upload it to [ReconMint](https://reconmint.in/convert) to see the parsed reconciliation card and download TallyPrime XML.
3. In TallyPrime, import `Masters_Ledgers.xml` first with **Alt+O → Import → Masters**, then `Vouchers_Import.xml` with **Alt+O → Import → Transactions**.
4. Validate generated XML with the free [Tally XML Validator](https://reconmint.in/tally-xml-validator).

Broker tradebooks map BUY → Purchase, SELL → Sales, and brokerage/STT/GST → Journal with zero Output GST. Blinkit and Zepto purchase-order files leave the party ledger open until a settlement advice is merged.

## Related resources

- [ReconMint](https://reconmint.in) — convert settlement reports into balanced TallyPrime XML
- [Guides](https://reconmint.in/guides) — 20 worked guides on Meesho TCS, Section 9(5), TDS 194-O, Tally XML errors and CA workflows
- [Tally XML Validator](https://reconmint.in/tally-xml-validator)
- [GST / TCS / TDS Calculator](https://reconmint.in/gst-tcs-tds-calculator)

## Security

Report vulnerabilities privately to **hello@reconmint.in**. See [SECURITY.md](SECURITY.md).

## License

MIT — see [LICENSE](LICENSE).

## Disclaimer

ReconMint is not affiliated with Tally Solutions, Meesho, Amazon, Flipkart, Myntra, Zomato, Swiggy, Blinkit, Zepto, Zerodha or any other platform named here. Sample outputs are for testing only; verify tax treatment with your CA before filing.
