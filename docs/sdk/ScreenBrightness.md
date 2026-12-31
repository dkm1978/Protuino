# Screen brightness and monotonic time — SDK source-level contract proposal (P95)

This implementation is for Goclever TQ700. Reference/UEFI and other ports
should adopt the same signatures after reviewing the common API; no other
platform implementation is claimed by this package.

## Screen

```cpp
bool Screen.setBrightness(int percent);
int Screen.getBrightness() const;
```

- Call after successful Screen.begin(). percent is an integer 0..100 inclusive.
  0 disables the backlight (not LCD scanout, sleep, or application execution);
  100 is maximum board-supported duty. Invalid values return false without
  changing brightness. No silent clamping.
- Return true only if the requested setting was applied; false for invalid
  input, unavailable hardware, uninitialized display or hardware failure.
- Getter returns the last confirmed percent, or -1 if unavailable/unknown.
  Native Goclever boot duty is 40%; mode change retains the setting.
- Other platforms must retain symbols, return false/-1 plus WARN on unsupported
  use according to SDK standard. Warn is not a successful emulation.
- PWM brightness is not calibrated perceived luminance. No extra framebuffer
  pass, dimming overlay, sleep or automatic dimming.
- Goclever calls the board HAL through the existing CPU1 mailbox (CPU0 fallback)
  and changes PWM0 active cycle count only, with bounded ready/readback checks.
  The external backlight gate is turned off at 0%. No change to PH07.
  Callback/ISR usage is not supported. Do not select 0% via a touch-only test
  unless there is a timed or physical way to restore it.

## System time

Existing signatures remain `uint64_t micros()`, `uint64_t millis()`.
Single monotonic uptime epoch for both CPUs, microseconds/milliseconds,
not calendar UTC, unaffected by CPU frequency changes. No change to
Application.update(), Timer callback scheduling, or delay busy-loop semantics.
Goclever probes the 24 MHz CPUCFG 64-bit latched oscillator counter without
clearing it; Timer0 remains the existing 24 MHz peripheral timebase. If the
probe fails or a later latch stalls/fails, use a shared software extension of
Timer0. The fallback needs at least one sample every 178.96 seconds, satisfied
by the running SDK loop. No IRQ/sleep, no new hardware timer allocation for
application timers. Clock source on HUD: CLK64 or CLK32+ (fallback).
Physical counter/PWM validation pending.
