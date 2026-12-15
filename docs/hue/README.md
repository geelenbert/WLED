# Philips Hue digital strips in WLED (OmniGlow, Flux, gradient lightstrip)

This fork adds native support for Philips Hue OmniGlow, Flux and gradient (LCX004) lightstrips. It uses the
shared library [hue-digital-strip](https://github.com/geelenbert/hue-digital-strip), which
holds the calibration measured on genuine Hue controllers. WLED effects, palettes,
segments, presets, playlists, sync and the Home Assistant WLED integration all work on top.

> Independent community work, not affiliated with Philips Hue / Signify. Experimental:
> builds in CI. The same library and frames are verified on hardware with the ESPHome
> component. The WLED bus itself still needs its first hardware run.

## How it works

```mermaid
flowchart LR
  FX[WLED effects / palettes / segments] --> BH[BusHue<br/>one pixel per strip segment]
  BH --> M{per pixel}
  M -- RGB --> XY[RGB → CIE xy → measured table]
  M -- white + CCT slider --> CT[colour temperature table]
  XY --> F[5 × 16-bit + tail]
  CT --> F
  F --> RMT[ESP32 RMT, re-sent continuously] --> S[Hue strip]
```

- **Pixels and segments:** one WLED pixel is one cuttable strip segment (OmniGlow
  12.5 cm, Flux 16.6 cm; the 2 m gradient lightstrip has 16 units of 12.5 cm). Pixel 0 is
  the segment at the controller end.
- **Brightness:** WLED brightness and the pixel level map to Hue brightness, and the
  measured per-channel dimming curve and brightness clamp are applied.
- **Gamma:** WLED's colour gamma is not used for this bus, because the table already
  holds the Hue curve.
- **White channel:** it uses the Hue colour-temperature table, at the temperature set by
  the CCT slider (0 = 2000 K warm, 255 = 6500 K cold, or Kelvin).

## Build

Two build environments (classic ESP32, 4 MB flash, 1.8 MB app partition):

| Environment | Strip types |
|---|---|
| `esp32dev_hue` | OmniGlow, Flux |
| `esp32dev_hue_gradient` | gradient lightstrip (LCX004), OmniGlow |

```
pio run -e esp32dev_hue            # or esp32dev_hue_gradient
```

The CI workflow `Hue strip build` builds both on every push to this branch and keeps the
firmware as an artifact. All three types do not fit next to WLED in one 1.8 MB partition:
- OmniGlow and Flux cost about 160 KB of flash each;
- the gradient lightstrip costs about 250 KB, because its controller needs a larger model.

A type is left out with `-D HUE_STRIP_EXCLUDE_HUE_OMNIGLOW_TABLE`,
`-D HUE_STRIP_EXCLUDE_HUE_FLUX_TABLE` or `-D HUE_STRIP_EXCLUDE_HUE_GRADIENT_TABLE`. It then
disappears from the LED type list. Both environments leave out Hue-bridge sync and Loxone
for space.

To use another board, add `-D WLED_ENABLE_HUE_STRIP` and the `hue-digital-strip` library
to its environment.

## Setup

1. In **LED Preferences**, add an output and set:
   - **Type:** "Philips Hue OmniGlow", "Philips Hue Flux" or "Philips Hue gradient lightstrip"
     (2 m LCX004: length 16);
   - **Data GPIO;**
   - **Length:** the number of segments (strip length / segment length).
2. Leave **Color order**, **Auto white** and **LED current** as they are; this bus does
   not use them.
3. **Gledopto GL-C-017WL-D:**
   - Data outputs are on GPIO16, 12, 4 and 2.
   - The strip supply is switched by **GPIO18, high = on**. Set it as the **Relay GPIO
     18**, *not* inverted, so WLED switches the strip power with the lights.
4. **Power supply:** Hue strips run on 24 V. Plan about 1.7 W per segment (mains side,
   measured at neutral white and full brightness).

## Limits

- **Pixel depth:** effects work with WLED's 8-bit pixels. Each pixel goes through the Hue
  table, but colours are slightly less precise at very low brightness.
- **Hue's own scenes and effects:** the 75 built-in gradient scenes are in the library but
  not yet exposed in WLED; palettes are the WLED way to do gradients.
- **Frame tail:** each controller uses its own 6-byte tail. The profile default works on
  both strip types.
- **No current estimate:** ABL does not estimate current for this bus, so set the power
  supply by the figure above.

Background and measurements: [hue-strip-research](https://github.com/geelenbert/hue-strip-research)
([how the colours are made](https://github.com/geelenbert/hue-strip-research/blob/main/docs/colour-model.md)).
