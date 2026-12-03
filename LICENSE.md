# Licence requirements: plugin-integrator-alpaca

What this repository's licence allows, what the parts that are not ours ask, and what the data it fetches allows.

## This repository's code

The code in this repository is released under the BSD Zero Clause License (**0BSD**); the full text is in
[LICENSE](LICENSE). You may use, copy, modify and distribute it for any purpose, with or without fee, with no
conditions at all: no notice to keep, no credit to give. It comes with no warranty.

The copyright holder (the Liminal authors, pcxmac-dev) may release future versions under a stricter licence. Every
version already released stays 0BSD for good. Outside contributions are accepted only under 0BSD terms that keep that
freedom: a contribution is licensed under 0BSD, and may be released later under a stricter licence with the rest.

## Third-party parts in this repository

None. The tests hold a few rows written in the provider's formats (codes, names, dates, prices) to feed a fake session; no file of the provider's is copied in.

## Dependencies (installed, not included)

Declared in `pyproject.toml`: only `liminal-libs`, and `pytest` for the tests.

- `liminal-libs` (>= 1.49.0): Liminal's own library, 0BSD under the same decision (D21); its own LICENSE.md lists what it brings in (pandas, numpy, requests and others).
- `requests` (Apache-2.0): imported directly by `src/plugin_integrator_alpaca/client.py`, but not declared here; it arrives through `liminal-libs`, with its own dependencies charset-normalizer (MIT), idna (BSD-3-Clause), urllib3 (MIT) and certifi (MPL-2.0).
- `pytest` (>= 8, MIT): the `dev` extra, for the tests only.
- The CI workflow (`.github/workflows/ci.yml`) uses GitHub's `actions/checkout@v4` and `actions/setup-python@v5`: build-time only, never shipped; their licence is UNKNOWN (to check).

The packages above are notice-only (MIT, BSD, Apache-2.0): whoever redistributes them keeps their licence and copyright notices. Nothing here ships any of them; pip installs them. The exception is certifi (MPL-2.0, file-level copyleft), which comes with requests: unmodified and installed by pip it asks nothing; whoever ships its files ships them with the MPL-2.0 text and says where their source is, and whoever changes them publishes those files under the MPL-2.0.

## Software and services it drives

The plugin starts and links no program: it only sends HTTPS and WebSocket requests, through `liminal-libs`' clients. The services below are run by their providers. Liminal ships nothing of theirs and passes on no right in their data: the user opens the Alpaca account, chooses the plan and accepts Alpaca's agreements.

- Alpaca's Market Data API, `https://data.alpaca.markets`, its Trading API (an asset's record only; no order is ever placed), `https://paper-api.alpaca.markets` or `https://api.alpaca.markets`, and its market data stream, `wss://stream.data.alpaca.markets/v2/iex`, with the user's own account keys (crypto bars need none): [plans and pricing](https://alpaca.markets/data). This repository does not link Alpaca's terms.

## Data terms

What the provider allows, as this repository states it; points marked "to confirm" come from general knowledge of the provider and are to be checked against its current terms and the user's own plan or agreement. These terms bind whoever fetches and uses the data, not this code: the code is 0BSD.

### Alpaca: US stock bars and trades (SIP, IEX), Blue Ocean's overnight feed, crypto bars (Kraken venue)

Terms: Alpaca's customer and market data agreements: UNKNOWN here (not quoted or linked in this repository; to check).

Stated in this repository: plans and limits only (Basic, free: the consolidated tape up to 15 minutes ago, IEX live, 30 symbols; Algo Trader Plus, $99 a month); no terms text.

- **Personal use:** known, to confirm: yes, the account holder, as a non-professional unless subscribed otherwise.
- **Commercial use:** known, to confirm: needs the matching subscription and the exchanges' terms.
- **Redistribution:** known, to confirm: no, nor display to anyone else, without a vendor agreement.
- **Attribution:** not stated (to confirm).

Known, to confirm: the consolidated tape carries CTA/UTP subscriber terms, Blue Ocean's data has its own entitlement, and the crypto bars (Kraken's book, keyless) have Kraken's terms behind them.

For Liminal: store it and show it only to the person whose account or key fetched it; never to another Liminal user, a shared or hosted instance, an export, a public repository or anything commercial.

Liminal's master licence summary: https://github.com/pcxmac-dev/liminal/blob/main/LICENSES.md
