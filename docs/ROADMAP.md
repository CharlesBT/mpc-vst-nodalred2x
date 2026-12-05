# Roadmap

Planned work, newest release first. Delete an item when it ships.

## Next release

- **Engine memory.** The MPC build now uses 4,096 frames per DSP audio queue (previously 32,768). The four queues across the two DSPs
  have 70.44 MiB less frame storage per instance. The Linux engine releases the entire DSP address range on teardown and leaves scratch views unlocked.
  The [0.3.0 qualification](tests/2026-12-05-release-0.3.0.md) covers the cold application A/B with one and two instances, the ARM64 harness, project reload and Arranger bounce.
  Sample-for-sample render equivalence and zero-dropout playback under a controlled two-instance load remain to be established for both capacities.
  Use `-DNR2X_DSP_AUDIO_RING_FRAMES=32768` to isolate the queue change from the Linux mapping fix.
