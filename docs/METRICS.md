# Measurement definitions

## Normalized optical state

For a measured value `Y`, black reference `Y_black` and white reference
`Y_white`:

```text
Y_norm = (Y - Y_black) / (Y_white - Y_black)
```

Black approaches 0. White approaches 1.

## Required metrics

- Gray RMSE against declared target levels.
- Minimum adjacent-level separation, `delta_min`.
- Monotonicity across levels 0 through 15.
- Per-level standard deviation across repeated runs.
- Residual contrast after a high-contrast predecessor for ghosting.
- Refresh latency and pass count.
- Battery voltage, temperature and optional energy measurement.

An experiment report must retain individual measurements. A summary value
alone is insufficient for reproduction.

## Profile selection

Do not declare one universal best waveform. Preserve the latency/error Pareto
frontier and select named profiles only after repeated measurements:

- `QUALITY`: prioritize optical accuracy and repeatability;
- `BALANCED`: select a central Pareto candidate;
- `FAST`: prioritize latency while satisfying minimum quality limits.
