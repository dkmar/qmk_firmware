# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

Note: we run from directory `~/Projects/qmk_firmware/keyboards/system76/launch_lite_1`

Build the dkmar keymap:
```bash
just compile
```

Flash to keyboard:
```bash
just flash
```

## Bootloader Entry

Three methods to enter DFU bootloader for flashing:
1. **Bootmagic**: Hold Escape while plugging in USB
2. **Keycode**: Press QK_BOOT (mapped to Escape on FN layer)
3. **ISP**: Short RST and GND pads on PCB back

## Architecture

**Hardware**: System76 Launch Lite with at90usb646 AVR processor (8MHz, 3.3V), 70 WS2812 RGB LEDs, qmk-dfu bootloader.

**Key Matrix**: 5 rows × 14 columns, COL2ROW diode direction.

### File Purposes

| File | Purpose |
|------|---------|
| `config.h` | Pin assignments, timing (tapping term, one-shot timeout), RGB/EEPROM settings |
| `rules.mk` | Build features (TAP_DANCE, CAPS_WORD, RGB_MATRIX, etc.) |
| `launch_lite_1.c` | LED position mapping for RGB effects, EEPROM validation, bootmagic |
| `launch_lite_1.h` | LAYOUT macro bridging physical keys to matrix coordinates |
| `rgb_matrix_kb.inc` | Custom RGB effects (active_keys, raw_rgb, unlocked) |
| `info.json` | USB IDs, processor info, physical key layout coordinates |

### dkmar Keymap Layers

- **Layer 0 (_BASE)**: QWERTY with advanced mods
- **Layer 1**: Unused (transparent)
- **Layer 2 (_FN)**: Function keys, symbols, media controls, NAV activation
- **Layer 3 (_NAV)**: Sticky HJKL arrow navigation

### Notable Custom Behaviors

**Caps key** (`LCAG_T(KC_ESC)`): Tap = Escape, Hold = Hyper (Ctrl+Alt+Gui)

**Left Shift** (Tap Dance):
- Single tap: One-shot shift
- Single hold: Normal shift
- Double tap: Cmd+Shift+Space (Ghostty quick terminal)

**Backspace** (`OSL(2)`): One-shot FN layer activation

**NAV Layer**: Custom sticky implementation where HJKL becomes arrow keys. Pressing NAV_H/J/K/L from FN layer activates navigation mode that persists until a non-nav key is pressed. Allows modifier combinations (Ctrl+arrow, Shift+arrow).

## Timing Configuration

- Tapping term: 200ms default
- One-shot timeout: 550ms
- Per-key tapping term overrides in `get_tapping_term()`
- Retro-tapping enabled for LCAG_T and OSL keys

## Enabled Features (rules.mk)

TAP_DANCE, CAPS_WORD, EXTRAKEY (media), DYNAMIC_KEYMAP, NKRO, RGB_MATRIX, LTO optimization. Most RGB animations disabled to save firmware space.
