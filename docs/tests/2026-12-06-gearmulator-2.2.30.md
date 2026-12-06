# Gearmulator 2.2.30 migration · 2026-12-06

The candidate is based on `eb04d09` with the local source changes in this checkout. Gearmulator is pinned to `451e71abb1bd4c7edb35d7fc7d514456270c7218`. See [source provenance](../../src/VENDORED.md) for the scope of the import.

The two DSPs retain the MPC ring capacity and memory mapping policy. The host worker mask and accelerated-render adapter remain in use.

## Local verification

- **Source integration.** The upstream comparison matched the existing DSP56300, mc68k and AsmJit revisions. The Git whitespace check passed.
- **BLD-02 · ARM64 module.** **Pass.** The Linux AArch64 candidate exports only `VSTPluginMain`, requires glibc up to 2.34, and has no RPATH or RUNPATH. Module SHA-256 `c8d28b1d65488ce587eee79db34f83e17a2f76d854905da343583bde859eb88c`.
- **Native checks.** The imported shared synth library was exercised by the Windows x64 synthLib suite in the Xenia candidate. No Nord Lead 2x firmware render was run.

## MPC One Gen 2

**Not run.** The hardware session was deferred. On-device CPU, PSS and playable latency, saved-project recall, and Arrange Bounce to Audio Track (AUD-05) remain to be measured with the exact ARM64 module. For AUD-05, the bounced track must be verified after reopening with the source muted.
