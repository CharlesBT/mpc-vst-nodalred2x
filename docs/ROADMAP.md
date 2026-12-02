# Roadmap

Planned work, newest release first. Delete an item when it ships.

## Next release

- **Engine memory.** The MPC build now uses 4,096 frames per DSP audio queue (previously 32,768). The four queues across the two DSPs
  have 70.44 MiB less frame storage per instance. The Linux engine releases the entire DSP address range on teardown and leaves scratch views unlocked.
  The remaining release check is a cold A/B on Gen2 with the same ROM, skin and project. Capture startup and settled memory with one and two
  instances, then repeat track removal and sample again after 60 seconds. Record PSS, locked pages, hugetlb and the image cache separately.
  Check for zero dropouts under the same playback load, compare deterministic note renders, and verify project reload and track bounce.
  Use `-DNR2X_DSP_AUDIO_RING_FRAMES=32768` to isolate the queue change from the Linux mapping fix.
