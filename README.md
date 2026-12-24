# irs-rs

Read IRS income by ZIP code, county-to-county migration and the tax-exempt organization files from Rust with no API key.

![Income and migration totals from invented files](docs/showcase/soi_showcase.png)

*Real output on invented sample data; more in [docs/showcase.md](docs/showcase.md).*

## Install

```toml
[dependencies]
irs = { git = "https://github.com/davidawad/irs-rs", tag = "v0.1.0" }
```

## Tax-exempt organizations: `irs::exempt_orgs`

`irs-rs` is a blocking downloader and parser for IRS exempt-organization bulk files.

### Usage

The same flow is compiled from [`examples/exempt_orgs_basic.rs`](examples/exempt_orgs_basic.rs).

```rust,no_run
use irs::exempt_orgs::{records, unzip_first, Client, PUB78_URL};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let archive = Client::new()?.download(PUB78_URL)?;
    let (_, rows) = records(&unzip_first(&archive)?)?;
    println!("{} records", rows.len());
    Ok(())
}
```

No key is normally required. The caller controls download, cache, and extract retention; the example keeps the archive and extracted CSV in memory.

### Coverage

| Upstream endpoint or file | Supported access |
| --- | --- |
| IRS Business Master File | Download, ZIP extraction, EIN/name matching, and header-preserving CSV extracts |
| Publication 78 | Download and first-entry extraction |
| Automatic revocation file | Download endpoint constant and ZIP extraction |

### IRS terms

Terms reviewed 2026-11-26: [IRS exempt-organization data page](https://www.irs.gov/charities-non-profits/exempt-organizations-business-master-file-extract-eo-bmf) and [IRS digital products and services terms](https://www.irs.gov/privacy-disclosure/irs-digital-products-and-services-terms-of-use).

| Question | Terms summary |
| --- | --- |
| Automated access allowed? | IRS publishes these bulk extracts for download; automated clients should use the published endpoints and avoid disrupting the service. |
| Redistribution of data | The extracts are public government data, but users remain responsible for privacy, applicable law, and the current IRS terms when republishing. |
| Attribution required? | Identify the IRS exempt-organization file and its release date when presenting or deriving results. |
| Rate limits | No fixed quota is stated for these bulk-file endpoints; use bounded downloads and avoid repeated unnecessary transfers. |

## Income and migration: `irs::soi`

`irs-rs` fetches and decodes reusable IRS Statistics of Income ZIP income and county migration CSV data.

### Usage

See [`examples/soi_basic.rs`](examples/soi_basic.rs) for a compiling complete example. The client is blocking, uses rustls, retries transient network errors and HTTP 429/5xx with jittered backoff, and streams each bulk CSV and keeps only the requested place's rows (the file is never written to disk and no archive is kept). The IRS has no query API, so the path is `stream`; `Client::with_cache_dir(path)` adds a last-resort ephemeral cache (`ephemeral-cache` crate) of those small per-place extracts: TTL 7 days, size cap 8 MiB, oldest evicted first. The cache answers (`cache`) only when the stream fails. Chain `.offline()` to prohibit network access and require a fresh cache hit. `zip_metric` and `migration_metric` return the value with the `AnswerPath` that answered.

```rust,no_run
use irs::soi::{Client, Error};

fn main() -> Result<(), Error> {
    let cache = std::env::var_os("IRS_SOI_DATA_CACHE_DIR").map(std::path::PathBuf::from);
    let mut client = cache.map_or_else(Client::new, Client::with_cache_dir);
    if let Some((returns, path)) = client.zip_metric("10001", "returns")? {
        println!("ZIP 10001 reported {returns} returns ({})", path.as_str());
    }
    Ok(())
}
```

### Authentication

No credential or API key is needed. The IRS datasets are public downloads.

### Endpoints and files covered

| Dataset | Source file | Coverage exposed |
| --- | --- | --- |
| Individual income ZIP data | [`23zpallagi.csv`](https://www.irs.gov/pub/irs-soi/23zpallagi.csv) | ZIP returns, AGI, mean AGI, wages, dividends, capital gains, EITC share, AGI $200k+ share, itemizer share |
| County migration inflow | [`countyinflow2324.csv`](https://www.irs.gov/pub/irs-soi/countyinflow2324.csv) | County or state inflow returns and AGI |
| County migration outflow | [`countyoutflow2324.csv`](https://www.irs.gov/pub/irs-soi/countyoutflow2324.csv) | County or state outflow returns and AGI |

ZIP metrics: `returns`, `agi`, `mean_agi`, `wages`, `dividends`, `capital_gains`, `eitc_share`, `agi_200k_share`, and `itemizers_share`. Migration metrics: `in_migration_returns`, `out_migration_returns`, `net_migration_returns`, `in_migration_agi`, `out_migration_agi`, and `net_migration_agi`. County IDs are five digit state-plus-county FIPS strings; state IDs are two digit FIPS strings.

### Terms

Terms reviewed 2026-11-22. The [IRS privacy policy](https://www.irs.gov/privacy-disclosure/irs-privacy-policy) discusses personal information provided by website visitors; this client requests published aggregate CSV files without sending personal information. SOI pages describe downloadable ZIP and migration datasets.

| Question | Finding | Source |
| --- | --- | --- |
| Automated access allowed? | No prohibition on automated downloads is stated on the reviewed pages. This client uses a conservative retry policy for 429 and server errors. | [IRS privacy policy](https://www.irs.gov/privacy-disclosure/irs-privacy-policy), [ZIP data](https://www.irs.gov/statistics/soi-tax-stats-individual-income-tax-statistics-zip-code-data-soi), [migration data](https://www.irs.gov/statistics/soi-tax-stats-migration-data) |
| Redistribution of data | The crate redistributes no upstream data. IRS data are federal government works; downstream users should consult applicable law and current source terms before redistributing datasets. | [IRS privacy policy](https://www.irs.gov/privacy-disclosure/irs-privacy-policy), SOI pages above |
| Attribution required? | The reviewed pages state no attribution requirement for these downloads; attribution to IRS SOI is provided as a courtesy. | SOI pages above |
| Rate limits | The reviewed pages state no numeric request limit. Use reasonable request rates; transient 429/5xx responses receive jittered backoff. | SOI pages above |

## Related crates

No crate on crates.io covers these IRS files. Checked on crates.io 2026-12-24.

## License

GPL-3.0-or-later; see [LICENSE](LICENSE). Unofficial client, not affiliated with or endorsed by the Internal Revenue Service.
