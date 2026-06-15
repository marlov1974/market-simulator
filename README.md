# Market-Simulator

Northern Europe energy market simulator and forecasting lab.

This repository owns the market-side experiments that were moved out of `marlov1974/smart-home`:

- spot price history and forecast tooling
- weather history datasets used by market models
- consumption and price-response diagnostics
- weekly heat/PPM/RH optimizer experiments
- package evidence for market-model lab runs

## Migration state

P0061 preserves the original Python import paths such as `src.mac.services.spotprice_model_diagnostics`.

That keeps the first migration mechanical and testable. A later package can rename modules to a dedicated `market_simulator` namespace if useful.

## Layout

Tracked repository paths are listed in [REPOSITORY_FILES.md](REPOSITORY_FILES.md) for GitHub/chat review flows that cannot enumerate files directly.

```text
src/           migrated source code with preserved import paths
tests/         migrated tests and smoke coverage
data/          local fixtures and small market/calendar datasets
docs/          function catalog entries for migrated components
memory/        durable market-simulator notes
requirements/ migrated package specs and package-run evidence
```
