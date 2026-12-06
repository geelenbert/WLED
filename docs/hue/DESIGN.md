# Native Philips Hue digital strip support — design (draft)

Branch `feature/hue-digital-strip` of geelenbert/WLED. **Design only, no code
yet.** Independent community work, not affiliated with Philips Hue / Signify.
Based on upstream wled/WLED `main` at 54ad04b (2026-12-04).

## What the Hue strips need (from hue-strip-research / hue-digital-strip)

| Property | Value | Evidence |
|---|---|---|
| Unit | 5 channels × 16 bit, big-endian, order R, G, B, WW, CW | layout verified by captures; channel semantics hypothesis |
| Frame | N units + 6-byte tail (`03 75 d7 7b ec 08` on one OmniGlow controller) | observed; tail meaning unknown |
| Line coding | 1250 ns slot, ~250 / ~950 ns high, idle low | observed / upstream measurement |
| Refresh | original controller ~50 frames/s, ~17.5 ms gap | observed |
| Unit length | 12.5 cm (OmniGlow) | owner observation, consistent with captures |

## Findings in upstream WLED relevant to the design

- `TYPE_SM16825` (bus_wrapper.h) already drives 5 × 16-bit RGB+CW+WW units via
  `WLEDpixelBus`, using layout `rgbcww` = {R, G, B, CW, WW} — note **CW/WW order
  differs from Hue** (Hue: WW before CW).
- `WLEDpixelBus` supports per-frame framing data (`prefixLen`/`suffixLen`,
  `suffixData`), used for the 4-byte SM16825 configuration suffix. The Hue tail
  is a 6-byte suffix of the same kind.
- `WLEDpixelBus` has RMT and parallel back-ends (`WLEDpixelBus_RMT.h`,
  `WLEDpixelBus_Parallel.h`) with per-type timings (`WLEDpixelBus_Timings.h`).
- Non-NeoPixel buses are supported as separate `Bus` subclasses
  (e.g. `BusHub75Matrix`), created in `BusManager`.

## Proposed integration

1. **New LED types** in `const.h` within the digital range (`TYPE_DIGITAL_MIN..MAX`),
   e.g. `TYPE_HUE_OMNIGLOW`, `TYPE_HUE_FLUX` (Flux only after a Flux capture).
2. **Protocol/transport: reuse WLEDpixelBus** — 16-bit 5-channel layout with Hue
   channel order, Hue timing entry, and the profile tail as `suffixData`.
   Timing, order and tail values are taken from the generated profile header of
   `hue-digital-strip` (single source), not duplicated by hand.
3. **Colour: shared colour engine.** WLED's RGB+CCT → 16-bit conversion for this
   type is replaced by `hue_strip::ColorEngine` (selected per output: original
   Hue profile, generic, raw). WLED gamma/white extraction must be bypassed for
   these outputs to avoid double application.
4. **UI:** types appear in LED Preferences like other digital types; length =
   number of 12.5 cm units; optional colour-profile selector per output.
5. **Minimal patch set** against upstream; aim to upstream once validated.

## Open questions

- Hook point for the colour engine: inside `BusDigital::setPixelColor`
  (8-bit RGBW + CCT input) vs. a dedicated `BusHue` subclass wrapping
  `WLEDpixelBus`. To be decided after reading `BusDigital` in detail.
- Whether the strip needs continuous refresh (WLED refreshes only on change
  unless `mustRefresh`).
- Licensing: WLED is EUPL-1.2; hue-digital-strip is MIT (compatible for
  inclusion as a dependency).

## Status

Nothing implemented in this fork yet. Prerequisites: validated Hue colour
profile (measurement session S1 running) and a hardware test of the protocol
on a strip.
