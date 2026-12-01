# Vendored source
- `gearmulator/` (framework/{baseLib,synthLib,hardwareLib}, 3rdparty/libresample, cpu/mc68k, cpu/dsp56300/*, claudia/n2x/n2xLib): from
  https://github.com/charlesvestal/gearmulator commit `69981792efa44114aaafda91bed69faa4c96fc64` (same snapshot as Xenia/Vavra for MPC). GPL-3.0.
- Local patches: `dsp56kBase/mmuarray.h` takes its vector fallback when DSP56K_NO_MMU_ARRAY is defined (the MMU path crashed the second Device torn down in a process on aarch64); `n2xdsp.cpp` includes dsp56kDebugger only `#if DSP56300_DEBUGGER`; `cpu/mc68k/logging.h` makes MCLOG a no-op unless MCLOG_ENABLED; `framework/baseLib/logging.h` and `cpu/dsp56300/dsp56kBase/logging.h` make LOG a no-op unless GM_LOG_ENABLED (the n2x firmware logs every I2C and port access).
- `src/dsp/fast_cores.h`: mpc-vst-plugins `wrapper/fast_cores.h`.
- `dsp56kBase` and `dsp56kEmu` select the constexpr evaluation limit flag by compiler, so Clang can cross-compile the ARM64 engine.
- The MPC build configures the DSP audio queues through `NR2X_DSP_AUDIO_RING_FRAMES` (4,096 by default). On Unix, `MmuHelper` releases the whole DSP reservation even after partial setup, and `MemoryBuffer` maps the out-of-range scratch aliases without locking them in RAM.
