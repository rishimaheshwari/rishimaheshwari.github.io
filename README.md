# SOXL wheel backtest

Published at https://rishimaheshwari.github.io/soxl-backtest/.

Static snapshot through November 25, 2026: $1M starting cash, 25–45 DTE,
1.5%–2% put premium hurdle, approximately 10% descending strike steps per expiry,
covered calls at original assignment basis, and cash earning the Treasury proxy.

The report includes 34 starting-date accounts, share cost basis, searchable trades,
NAV and monthly tables. Gzip table data loads only when opened. CSV links download
generated simulation records. No raw vendor chain or historical input files are included.

Premiums use a retrospectively calibrated approximation, not reconstructed executable
historical quotes. The report documents synthetic listings and other limitations.

GitHub Pages serves the main branch root. `.nojekyll` preserves static assets.

## TQQQ

Published at https://rishimaheshwari.github.io/tqqq-backtest/.

Approximate monthly screenshot IV, a TQQQ-specific one-date ORATS calibration,
yield-driven strikes without a 50%-spot preference, and the same portfolio rules.
34 starting-date accounts plus five inception sensitivity scenarios.
Raw vendor quotes and input snapshots are not published.
