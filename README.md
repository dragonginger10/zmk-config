# Cradio (Sweep) ZMK Config

A 34-key ZMK keymap for the Cradio / Ferris Sweep on nice!nano v2 controllers.
QWERTY base with home row mods, two thumb layers, and a tri layer for system keys.

The source of truth is [`config/cradio.keymap`](config/cradio.keymap).

## Layers at a glance

| # | Layer   | How to reach it                     | What's on it                          |
|---|---------|-------------------------------------|---------------------------------------|
| 0 | Base    | Default                             | QWERTY + home row mods                |
| 1 | Left    | Hold left thumb (inner)             | Symbols, navigation, editing          |
| 2 | Right   | Hold right thumb (inner)            | Numbers, brackets, punctuation        |
| 3 | Tri     | Hold **both** thumb layer keys      | F-keys, Bluetooth, reset/bootloader   |

Blank keys are transparent: they fall through to the layer below.

---

### 0 · Base

```
╭─────┬─────┬─────┬─────┬─────╮   ╭─────┬─────┬─────┬─────┬─────╮
│  Q  │  W  │  E  │  R  │  T  │   │  Y  │  U  │  I  │  O  │  P  │
├─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┤
│  A  │  S  │  D  │  F  │  G  │   │  H  │  J  │  K  │  L  │  ;  │
│ Sft │ Alt │ Ctl │ Gui │     │   │     │ Gui │ Ctl │ Alt │ Sft │
├─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┤
│  Z  │  X  │  C  │  V  │  B  │   │  N  │  M  │  ,  │  .  │  /  │
╰─────┴─────┴─────┼─────┼─────┤   ├─────┼─────┼─────┴─────┴─────╯
                  │LEFT │ Spc │   │ Ent │RIGHT│
                  ╰─────┴─────╯   ╰─────┴─────╯
```

The second line on the home row is the modifier you get when **holding** that key.

### 1 · Left (hold left thumb)

```
╭─────┬─────┬─────┬─────┬─────╮   ╭─────┬─────┬─────┬─────┬─────╮
│  !  │  @  │  #  │  $  │  %  │   │  ^  │  &  │  *  │  (  │  )  │
├─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┤
│ Esc │ Tab │     │     │Bksp │   │  ←  │  ↓  │  ↑  │  →  │PrtSc│
├─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┤
│     │     │     │     │ Del │   │Home │PgDn │PgUp │ End │     │
╰─────┴─────┴─────┼─────┼─────┤   ├─────┼─────┼─────┴─────┴─────╯
                  │ ▓▓▓ │     │   │     │     │
                  ╰─────┴─────╯   ╰─────┴─────╯
```

### 2 · Right (hold right thumb)

```
╭─────┬─────┬─────┬─────┬─────╮   ╭─────┬─────┬─────┬─────┬─────╮
│  1  │  2  │  3  │  4  │  5  │   │  6  │  7  │  8  │  9  │  0  │
├─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┤
│  `  │  \  │     │     │Bksp │   │  -  │  =  │  [  │  ]  │  '  │
├─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┤
│  ~  │  |  │     │     │ Del │   │  _  │  +  │  {  │  }  │  "  │
╰─────┴─────┴─────┼─────┼─────┤   ├─────┼─────┼─────┴─────┴─────╯
                  │     │     │   │     │ ▓▓▓ │
                  ╰─────┴─────╯   ╰─────┴─────╯
```

### 3 · Tri (hold both thumbs)

```
╭─────┬─────┬─────┬─────┬─────╮   ╭─────┬─────┬─────┬─────┬─────╮
│Reset│     │     │     │ BT0 │   │ F1  │ F2  │ F3  │ F4  │     │
├─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┤
│Boot │     │     │     │ BT1 │   │ F5  │ F6  │ F7  │ F8  │     │
├─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┤
│     │     │     │BTClr│ BT2 │   │ F9  │ F10 │ F11 │ F12 │     │
╰─────┴─────┴─────┼─────┼─────┤   ├─────┼─────┼─────┴─────┴─────╯
                  │ ▓▓▓ │     │   │     │ ▓▓▓ │
                  ╰─────┴─────╯   ╰─────┴─────╯
```

- **Reset** restarts the keyboard half; **Boot** puts it into the bootloader for flashing.
- **BT0–BT2** pick a Bluetooth profile; **BTClr** forgets the pairing on the current profile.
- Reset and Boot only act on the half they're pressed on (the left). To flash the right half, double-tap its reset button.

## Home row mod timing

| Setting                  | Value  | Meaning                                                   |
|--------------------------|--------|-----------------------------------------------------------|
| Flavor                   | tap-preferred | Holds only when held past the tapping term         |
| Tapping term             | 220 ms | How long to hold before it becomes a modifier             |
| Quick tap                | 150 ms | Tap then hold again quickly to repeat the letter          |
| Require prior idle       | 100 ms | While typing fast, keys always act as letters             |

## Building and flashing

Firmware builds on GitHub Actions for every push (`cradio_left` and `cradio_right` on `nice_nano_v2`).
Download the `firmware` artifact from the Actions run, or, for a version tag (`v*`), grab the `.uf2` files from the GitHub release.

To flash each half:

1. Plug in the half and double-tap its reset button (for the left half, **Boot** on the Tri layer also works).
2. Copy the matching `.uf2` (`cradio_left…` or `cradio_right…`) onto the drive that appears.
