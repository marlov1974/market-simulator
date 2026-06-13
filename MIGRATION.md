# P0061 Migration From Smart Home

Source repository:

```text
marlov1974/smart-home
```

Target repository:

```text
marlov74/Market-Simulator
```

The first migration intentionally preserves paths and imports. This repo now owns the Mac-side market simulator, spot-price forecast/history tooling, weather-history datasets, consumption forecasting diagnostics and weekly optimizer POC.

G2 Smart Home keeps Shelly/runtime artifacts unless a later package explicitly migrates or removes them.
