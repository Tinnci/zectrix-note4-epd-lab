# Zectrix Note 4 EPD Lab

Public tools and protocols for reproducible SSD2683 E-Ink experiments on the
black-and-white Zectrix Note 4.

This repository answers measurement questions. Product firmware and platform
services belong in [`Tinnci/zectrix-note4-platform`](https://github.com/Tinnci/zectrix-note4-platform).
Factory images, NVS data, eFuse dumps and device identifiers are private and
must not be committed here.

## Scope

- standard 1 bpp and 4 bpp test patterns;
- capture and optical-analysis tools;
- experiment manifests and waveform identifiers;
- gray-level, latency, repeatability and ghosting measurements;
- reviewed `QUALITY`, `BALANCED` and `FAST` profile candidates.

The repository does not host unreviewed analog-voltage experiments, a product
UI, an application framework or private raw device data.

## First milestone

Measure the existing upstream 1 bpp full, 1 bpp partial and 16-gray refresh
behavior without changing the waveform. See
[`docs/EXPERIMENT_PROTOCOL.md`](docs/EXPERIMENT_PROTOCOL.md).
