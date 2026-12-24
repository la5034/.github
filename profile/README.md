## Hantek LA5034 — sigrok support

Open-source support for the **Hantek LA5034** USB logic analyzer: a libsigrok
driver and a PulseView trigger UI.

| repo | what |
|---|---|
| **[libsigrok](https://github.com/la5034/libsigrok)** | the `hantek-la5034` driver — capture, triggers, clocking |
| **[pulseview](https://github.com/la5034/pulseview)** | trigger-pattern builder, and surfacing `SR_CONF_TRIGGER_PATTERN` |

Both are forks of [sigrokproject](https://github.com/sigrokproject), each
carrying a single commit on top of upstream.

### The device

```
34 channels    two pods of 16, plus ACLK and BCLK -- all usable as inputs
18 rates       6.104 kHz to 500 MS/s
2048 samples   one shot; there is no streaming mode
thresholds     selectable, per pod
ext. clock     on ACLK or BCLK
triggers       edge, value, range, duration -- two banks, AND or OR
pre-trigger    anywhere from 1 to 99 % of the buffer
```

### Triggers

Two hardware banks, one term in each, so **two terms is the hardware maximum**.

```sh
# an edge
sigrok-cli --driver hantek-la5034 --config 'triggerpattern=B13=r' --samples 2048

# a bus value, with 25 % of the buffer kept as pre-trigger history
sigrok-cli --driver hantek-la5034 --config samplerate=1m \
  --config captureratio=25 \
  --config 'triggerpattern=B13+B8+B2+B4+B6+B9=0x25' --samples 2048

# a value strictly inside a window, AND an edge in the other bank
sigrok-cli --driver hantek-la5034 \
  --config 'triggerpattern=range A7-A0=0x10..0x20-in & B13=r' --samples 2048
```

Write specs with `-`, not `:` — `sigrok-cli` splits `--config` on colons with no
escape, so a colon form fails before libsigrok ever sees it.

### Notes worth knowing

- **Sample rates are true values, not the vendor's labels.** The vendor GUI's
  "800 KS/s" is 781.25 kHz and its "12 MS/s" is 12.5 MHz.
- **500 MS/s is dense here.** The register that controls whether a capture holds
  2048 distinct samples or 1025 follows no derivable rule; the driver looks it
  up from a measured table.
- **Channels are interleaved**: `ACLK`, `BCLK`, then `A0 B0 A1 B1 …`. In a
  multi-channel group the value is *compact* — bit 0 is the lowest-numbered
  channel in the group, not the first one you typed.
- **A15, B15 and B14 work.** The vendor's DLL scatters masks with a 32-bit
  shift, so those three wrap onto the clock lines; this driver does not have
  that bug.

### Status

Capture, all four trigger term types, both banks, external clocking on ACLK and
BCLK, and pre-trigger positioning are implemented and bench-verified. PulseView
has been run against the hardware end-to-end, including a negative control that
confirms the trigger genuinely gates rather than free-running.

**Normal (repeating-triggered) mode** is a loop, not a missing feature.
PulseView has no repeat button — its manual and man page list only Run/Stop —
but `sigrok-cli` in a shell loop is exactly capture, show, re-arm, repeat:

```sh
while :; do
  sigrok-cli --driver hantek-la5034 --config samplerate=1m \
    --config captureratio=25 --config 'triggerpattern=B13=r' \
    --samples 2048 -O bits
done
```

Measured at ~0.39 s per iteration, about 2.5 triggered captures a second, with
the trigger still gating — stop the signal and it waits rather than free-running.
