# Changelog

## Unreleased

### Features

- Provide artwork comparison options in the native skin generator and SDK staging, including the original reference artwork, a 33-frame strip and a rotating pointer. [Skin validation](docs/tests/2026-12-02-skin.md)

### Fixes

- Route MPC editor control changes directly to synth part A, independently of incoming MIDI channel routing. [Engine test scope](docs/GEARMULATOR_PERF.md#couverture-des-changements-en-cours)

### Optimizations

- Let the host's inherited worker mask schedule the DSP and MC68331 threads by default. Set `NR_SPREAD=1` to opt back into fixed placement. [Engine test scope](docs/GEARMULATOR_PERF.md#couverture-des-changements-en-cours)
- Reuse favourite-keyboard assets and crop panel artwork around native fills while retaining the original 101-frame knobs by default. [Skin validation](docs/tests/2026-12-02-skin.md)
