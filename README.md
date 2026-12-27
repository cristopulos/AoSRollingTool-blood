# AoS4 Combat Roller (terminal)

A keyboard-driven combat roller for **Age of Sigmar 4th Edition**, written in [Blood](https://github.com/anomalyco/blood). It is a terminal version of the [Rust desktop app](https://github.com/cristopulos/AoSRollingTool), with the same rules, unit data and shortcuts.

- Rolls several weapons at once, each with its own model count
- Shows average damage and the usual range as you change settings
- Shows every die per step. Lit dice count for the attacker, gold dice are crits
- Colors each result by how lucky it was, with its percentile
- Shows models slain, a chart of all outcomes, and saves for your opponent to roll

## Run

Needs Blood 0.0.25 and Clang 16 or newer.

```sh
blood build --release -o bin/aosroller
bin/aosroller
```

Units come from the first usable file among:

1. the file named by `AOS_UNITS_JSON`
2. `resources/units.json` in the current folder
3. `resources/units.json` beside the program, or one folder up

A broken file is skipped, and the problem is shown at the top of the screen.

## Keyboard

A typical attack: type part of the unit's name, `Enter`, number of models, `Enter`, save, `Enter`.

| Key | Action |
|-----|--------|
| `A` or `/` | Choose attacker (the previous one comes first, so `A` `Enter` switches back) |
| `Enter` | Roll, or finish the number being typed |
| `Up` / `Down`, `Space` | Select a weapon, use it or not |
| `M`, or `Left` / `Right` | Type the model count, or change it by 1 (5 with `Shift`) |
| `2`–`7` | Save (`7` = none) |
| `Shift` + `2`–`7` | Ward (`7` = none) |
| `B` | Next recent target |
| `H` `W` `R` `D` `T` `S` | +1 to hit, wound, rend, damage, attacks, save (`Shift` for -1) |
| `X` | Override crit effect |
| `0` | Reset modifiers |
| `C` | Champion +1 attack for the selected weapon |
| `G` | All-out Attack (+1 to hit, including Companion weapons) |
| `F` | Bonuses skip the selected weapon (already set for Companion weapons) |
| `E` | Target ignores rend |
| `O` | Opponent rolls saves |
| `L` | Target's health per model |
| `V` | Chart (always shown beside the dice from about 134 columns) |
| `Page Up` / `Page Down` | Scroll the result |
| `Ctrl` + `C` | Quit |

Terminals with the Kitty keyboard protocol (Ghostty, kitty, foot, WezTerm and others) report `Shift` + digit on any layout. Elsewhere the ward keys expect a US layout, where `Shift` + `6` types `^`. Caps lock counts as `Shift` for the letter keys.

## Differences from the desktop app

- No mouse and no zoom: use your terminal's own zoom, for example on a TV. The layout uses the room it gets: taller buttons and dice, and a larger result, when they fit.
- Very large attacks use fewer simulations (1,000 to 10,000) so typing stays fluid. They run on every core.
- Unit data is not built into the program, so it needs `units.json`.

## Test

```sh
blood test
blood check
blood lint
```

## Layout

| File | Contents |
|------|----------|
| `src/models.blood`, `src/loader.blood` | Unit data, finding and checking it |
| `src/dice.blood`, `src/engine.blood` | Dice, combat rules and odds |
| `src/state.blood` | The setup and every action that changes it |
| `src/keys.blood`, `src/format.blood` | Shortcuts, and all wording |
| `src/ui.blood`, `src/main.blood` | Drawing and startup |
