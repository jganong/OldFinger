# OldFinger: the design

My goals for OldFinger are comfort, accuracy, less tension in my hands, less to keep track of in my head, and every keystroke I need within the [easy-reach zone](#glossary). Speed comes second to all of them.

This describes the layout independently of any one keyboard, so it can be rebuilt on keyboards other than the two it was made for. The two implementations, [kanata](kanata/oldfinger.kbd) for ordinary keyboards and [Oryx/QMK](https://configure.zsa.io/moonlander/layouts/70Qwy/latest/0) for the ZSA Moonlander, should behave the same in every respect described here. Anyone who wants to build the Moonlander firmware themselves, or port it to another QMK keyboard, can download its QMK source from that Oryx page (neither has been tried). The kanata version has been tested on ThinkPad and Dell laptop keyboards and an Apple Magic Keyboard. Linux is the reference system: everything here works there with either version. On macOS the typing, chords, layers and Clear Pending work, and kanata leaves the Moonlander alone. Screen brightness doesn't work there, and the media and mouse keys haven't been checked. Windows probably works too, with kanata or with the Moonlander (stop kanata while you use the Moonlander), but it hasn't been tested.

**Names differ between the tools.** On the Moonlander (in ZSA's Oryx configurator and in QMK), chords are called *combos* and sticky keys are called *one-shot* keys. kanata calls them chords and one-shots. This document mostly says chords and sticky keys.

## Glossary

- **Base layer:** what the keycaps do when no layer is on. See [Base layer](#base-layer).
- **Chord:** two or three keycaps of one hand tapped at the same moment, written with plus signs, like `d`+`f`. The keycaps can go down in any order within about 50 ms. Oryx and QMK call it a *combo*. See [Chords](#chords).
- **Clear Pending:** the `` ` `` keycap above Tab. It cancels any sticky modifier or layer that is waiting, and types nothing. See [The Clear Pending key](#the-clear-pending-key).
- **Combo:** the name for a chord in the Oryx and QMK docs. A combo works almost exactly like a chord here. The differences are in details, such as what happens when you tap the same layer chord twice, or tap another chord after a layer chord. See [Known bug: chords after a layer chord on the Moonlander](#known-bug-chords-after-a-layer-chord-on-the-moonlander).
- **Easy-reach zone:** the three rows with letters, from Tab to `[`, from Caps Lock to `'`, and from left Shift to right Shift. See [The shared-keys rule](#the-shared-keys-rule).
- **Keycap:** a physical key you press, named by the label printed on it on a standard US keyboard.
- **Keystroke:** what is sent to the computer when you press a keycap.
- **Layer:** a set of new keystrokes for some keycaps, turned on by a chord. Keycaps that a layer doesn't change keep their base-layer keystrokes. See [Layers](#layers).
- **Mirror image:** the same chord on the other hand. For example, `s`+`f` and `j`+`l` are both Shift. See [Chords](#chords).
- **Modifier:** Shift, Ctrl, Alt (Option on macOS) or Meta (Super, Windows or Command).
- **One-shot:** the name for a sticky key in the kanata, Oryx and QMK docs. A one-shot key works almost exactly like a sticky key here. The differences are in details, such as tapping the same sticky layer twice, which works in kanata but not on the Moonlander. See [Known bug: chords after a layer chord on the Moonlander](#known-bug-chords-after-a-layer-chord-on-the-moonlander).
- **Sticky:** a modifier or layer that stays on after you let go of it, until the next keystroke. Hold it instead to keep it on for several keystrokes. See [Sticky keys, not toggles](#sticky-keys-not-toggles).

## Goals

1. **No thumbs needed.** The thumbs are the problem joint, so nothing requires them.
2. **No holding.** Every modifier and layer, chord or key, is sticky (a "one-shot"): tap it, release, press the next key. It lasts for one key press, or for as long as you hold it.
3. **No pinky stretches.** Backspace, Space, Enter and Esc are all reachable without the pinky leaving its home position by more than one key.
4. **Everything within one row of the home row.** Modifiers and layers come from chords on the home row or the row just above or below it.
5. **Same habits on every keyboard.** See the shared-keys rule below.

## The shared-keys rule

The layout lives in the **easy-reach zone**: the three rows with letters, from Tab to `[`, from Caps Lock to `'`, and from left Shift to right Shift. One more key gets a special job: the `` ` `` key (above Tab) is Clear Pending. Every keyboard has all these keys. Keys that only some keyboards have keep their normal function or duplicate something. They never carry anything the layout depends on.

**Ctrl+Shift with one pinky.** Most keyboards have left Ctrl directly below left Shift, so the side of the left pinky can press both keys at once. Both are sticky, so a quick press is enough, and the next key gets Ctrl+Shift. Where right Ctrl sits below right Shift, the right pinky can do the same. That's handy for Ctrl+Shift+C and Ctrl+Shift+V, because `c` and `v` are on the other hand. On any keyboard, the chords `s`+`d` (Ctrl) and `j`+`l` (Shift) also work. OldFinger no longer remaps the key below right Shift: it is Right Ctrl on some keyboards, an arrow or a Copilot key on others, and missing on some, and I found no clean way to handle all of them.

## Base layer

Everything not listed types what is printed on it.

| Position | Types | Why |
|---|---|---|
| `` ` `` (above Tab) | **Clear Pending** (see below) | a "never mind" key for sticky keys |
| Caps Lock | Backspace | Backspace without a pinky stretch |
| Right of `p` (`[`) | Esc | Esc without leaving the letter rows |
| Right of `l` (`;`) | Space | Space without a thumb |
| Shift, Ctrl, Alt, Meta | sticky versions of themselves | no holding |

## Chords

Each chord uses two or three keys of one hand (Shift skips the key in between). Chords are order-independent: the keys just have to go down within about 50 ms of each other.

| Gives | Left | Right | Pattern |
|---|---|---|---|
| Numbers & Symbols layer | `d` `f` | `j` `k` | home row |
| Shifted Numbers & Symbols layer | `e` `r` | `u` `i` | the row above |
| MouseFN layer | `c` `v`, `x` `c` | `m` `,` | the row below |
| Cursor layer | `e` `f` | `j` `i` | the row above and the home row |
| Custom layer | `d` `c`, `d` `v` | `m` `k` | the home row and the row below |
| Ctrl | `s` `d` | `k` `l` | |
| Shift | `s` `f` | `j` `l` | skips `d` / `k` |
| Alt | `a` `s` `d` | `k` `l` `;` | |
| Meta | `s` `d` `f` | `j` `k` `l` | |

MouseFN is the two keys under `d` and `f`. On columnar keyboards like the Moonlander that's `c v`. On staggered laptop keyboards it can feel like `x c`, so both versions accept both. The right hand has only `m ,`: on the keyboards tried so far it lines up consistently under `j k`. Custom is `m`+`k` on the right hand; its left-hand mirror is `d`+`c` or `d`+`v`, depending on how the keyboard's rows are staggered, so both are accepted.

Every chord is typed with one hand, and every chord also has a mirror image on the other hand that does the same thing. The mirror images are there so that a sequence of chords can alternate hands, which the layout's author finds more comfortable than pressing several chords in a row with the same hand. Alternating is optional. Because every chord is sticky, each one can be tapped and released before the next, so any sequence can also be typed with one hand. For example, Ctrl+Shift+Left, which selects the word to the left of the cursor on Linux, can be typed with the hands taking turns: a right-hand chord, `k`+`l`, for Ctrl; a left-hand chord, `s`+`f`, for Shift; a right-hand chord, `j`+`i`, for Cursor; then `s` with the left hand for Left. It can also be typed with the left hand alone: `s`+`d` for Ctrl, `s`+`f` for Shift, `e`+`f` for Cursor, then `s`.

| Try it | What happens |
|---|---|
| In a text editor, tap `s`+`f` with your left hand, then `j`+`i` with your right, then `s`. | Shift+Left selects the character to the left of the cursor. `s` is Left on the Cursor layer. The hands alternate: left-hand chord, right-hand chord, left-hand key. |
| On Linux, in most terminal apps, such as [GNOME Terminal](https://help.gnome.org/gnome-terminal/txt-copy-paste.html), tap `s`+`d`, then `j`+`l`, then `c`. | Ctrl+Shift+C copies. Plain Ctrl+C usually interrupts the running program. The hands alternate: left-hand chord, right-hand chord, left-hand key. |

## Why not home row mods

With home row mods, a home row key types its letter when tapped and acts as a modifier when held. Holding keys down is the kind of strain OldFinger tries to avoid, and holding a modifier on the home row brought back the same hand fatigue for me.

Home row mods also worked well at first, but as I got faster I ran into timing problems: a letter held a little too long became a modifier I didn't mean. Those surprise modifiers made me tense, which is the opposite of what I want from a keyboard. OldFinger's chords haven't given me timing problems.

## Sticky keys, not toggles

Sticky keys can be stacked: Shift, then Alt, then a key gives Shift+Alt+that key. The cost is that the stack lasts for one key, so repeating Shift+Alt+key means chording the whole sequence again.

Toggles (press once to turn a modifier or layer on, press again to turn it off) would avoid that, but they were left out on purpose: with toggles you have to keep track of which modifiers and layers are on, and that mental load is exactly what this layout tries to remove. With a sticky key there is nothing to remember, because everything turns itself off after one key.

Tapping the same sticky modifier twice is harmless: it stays on for one key, just as with one tap. On the Moonlander that isn't true of layers; see [Known bug](#known-bug-chords-after-a-layer-chord-on-the-moonlander).

**Holding instead of repeating.** If your fingers stretch far enough, you can hold a modifier and a layer chord down at the same time and tap several keycaps, instead of tapping the whole sequence again for each keystroke. This mostly defeats the purpose of OldFinger, which is to avoid holding keys down, so whether it's worth it is up to you.

| Try it in a text editor | What happens |
|---|---|
| With your right hand, hold right Shift and `j`+`i` together. With your left hand, tap `s` three times. | Shift+Left three times selects the three characters to the left of the cursor. |
| Keep holding, and tap `e`. | Shift+Up extends the selection up one line. |
| Keep holding, and tap `f` twice. | Shift+Right twice shrinks the selection again. |

## Optional: sticky Ctrl below Shift

The kanata version makes the keys directly below each Shift sticky Ctrl. This can't be universal, because not every keyboard has a Ctrl key there: ThinkPads and Macs put Fn in the bottom-left corner, many laptops have no right Ctrl, and a keyboard such as the ZSA Voyager has no row below Shift at all. So it is optional. Ctrl always comes from the `s`+`d` and `k`+`l` chords, and nothing depends on these keys.

Where Ctrl sits directly below Shift, there's another way to type Ctrl+Shift: press both keys at once with the side of one pinky.

**Choosing the keys in kanata.** By default kanata makes left Ctrl and right Ctrl sticky. To use different keys, open `oldfinger.kbd`, find the comment marked `ADAPT TO YOUR KEYBOARD`, and replace `lctl` and `rctl` on the last line of `defsrc` with other key names, such as `rght` for the Right arrow.

## Layers

A key that a layer doesn't list types what it types on the base layer. For example, on Cursor, `q` still types `q`, and on every layer the unlisted letters type themselves. Positions are given by the key's normal (QWERTY) label.

### Numbers & Symbols (`d`+`f` or `j`+`k`)

- Right hand, a numpad: `7 8 9 0` on `u i o p`, `4 5 6` on `j k l`, `1 2 3` on `m , .`.
- Left hand: `` ` `` on `a`, `\` on `s`, `[` on `d`, `]` on `f`, `-` on `g`; `=` on `h`.
- `;` types `;` (on the base layer it is Space), and `'` types `'`.

### Shifted Numbers & Symbols (`e`+`r` or `u`+`i`)

Exactly the Numbers & Symbols layer with Shift held. That rule has no exceptions, which is what makes it easy to remember.

- Right hand: `& * ( )` on `u i o p`, `$ % ^` on `j k l`, `! @ #` on `m , .`.
- Left hand: `~` on `a`, `|` on `s`, `{` on `d`, `}` on `f`, `_` on `g`; `+` on `h`.
- `:` on `;` and `"` on `'`.

### MouseFN (`c`+`v`, `x`+`c` or `m`+`,`)

- Left hand, mouse movement on `e s d f`: `e` up, `s` left, `d` down, `f` right. Mouse clicks on `x c v`: left, middle, right.
- Right hand, function keys where Numbers & Symbols has its digits: F7 to F10 on `u i o p`, F4 to F6 on `j k l`, F1 to F3 on `m , .`. F11 is on `[` and F12 on `'`.
- Enter on `;`, so Enter is on the same key as Space, one chord away. See [Why Enter takes a chord](#why-enter-takes-a-chord).

Each function key is on the same keycap as its digit, the same "you already know it" pattern as Shifted Numbers & Symbols. For shifted function keys, tap Shift before the layer chord.

### Cursor (`e`+`f` or `j`+`i`)

- Left hand, arrows in an upside-down T, the same keycaps and directions as the mouse keys on MouseFN: `e` up, `s` left, `d` down, `f` right.
- Right hand, on the home row: Home on `h`, End on `j`, PgUp on `k`, PgDn on `l`, Insert on `;`, Delete on `'`.

The arrows have the shape of the arrow keys on a normal keyboard and of the mouse keys, so there is nothing new to learn.

### Custom (`m`+`k`, `d`+`c` or `d`+`v`)

- Right hand, on the home row: Volume up on `h`, Volume down on `j`, Mute on `k`, screen brightness up on `l` and down on `;`, Print Screen on `'`.
- Left hand: free for keystrokes of your own. See [Room for expansion](#room-for-expansion).
- Screen brightness is Linux only: macOS ignores these key codes, so on a Mac they do nothing in either version.
- Macs have no Print Screen key, so on macOS `'` does nothing. For a screenshot of part of the screen, use your system's own shortcut, built from sticky keys:
  - macOS, Cmd+Shift+4: Meta (`j k l`), then Shifted Numbers & Symbols (`e r`), then `j` ($, which is Shift+4).
  - Windows, Win+Shift+S: Meta (`s d f`), then Shift (`j l`), then `s`.

## Why Enter takes a chord

Everywhere else, the most common keystrokes get the easiest keycaps. Enter is the one deliberate exception. Enter is often the last step before something that's hard to undo, like sending a message, running a command or confirming a delete. An earlier version put Enter on `'`, and it was easy to hit Enter when an apostrophe was meant. Now Enter is on `;` in the MouseFN layer, so it takes a chord first and is hard to hit by accident, and `'` types an apostrophe again. A keyboard's own Enter key still works where there is one. The Moonlander has no key where Enter usually is, so on the Moonlander Enter is always `c`+`v`, then `;`.

## Lights on the Moonlander

The Moonlander's lights show which layer is on. When a layer turns on, only the keys that do something new on that layer light up, so the lit keys are the ones worth pressing. Each layer has its own color: green for Numbers & Symbols, red for Shifted Numbers & Symbols, magenta for MouseFN, blue for Cursor, and yellow for Custom. On the base layer the lights are off. The cheat sheet uses the same colors.

The lights only show layers, not modifiers, so nothing tells you that a sticky Shift or Ctrl is waiting for its key. Lighting a few keys while a sticky modifier is on would be a good project for a QMK hacker. It would mean editing `rgb_matrix_indicators_user` in `keymap.c` to check `get_oneshot_mods()`, and building from the QMK source that Oryx downloads. On a laptop, kanata has no lights to work with, so a Linux hacker might want to add an on-screen indicator that shows which layer or sticky modifier is on, much like the Moonlander lights. kanata can report layer changes over its TCP server (the `--port` option), which would be a place to start.

## The Clear Pending key

**Spec:** the `` ` `` key (above Tab) cancels any active sticky modifier or sticky layer, and types nothing. It does the same on every layer.

The two engines need different implementations of this spec:

- **kanata:** `XX` (a no-op) on every layer. In kanata, any key press ends a one-shot, including a key that does nothing.
- **QMK (Moonlander):** a macro that taps **Num Lock twice**. QMK ends a one-shot *layer* on any key press, but it only clears a one-shot *modifier* when a real key code is sent to the computer (`has_anykey()` in `quantum/action_util.c`). So `KC_NO` leaves a sticky Ctrl active, and so do the "one-shot off" key and toggling NKRO. Num Lock tapped twice is a real key and leaves Num Lock as it was. Other candidates fail: F24 shows up as a garbage escape sequence (`387u`) in terminals using the kitty keyboard protocol; Scroll Lock dims the screen on a Mac; Caps Lock is often remapped, and macOS ignores quick Caps Lock taps.

If you build OldFinger on another QMK keyboard, the Num Lock macro should work there too. In the Moonlander's QMK source from Oryx, it is `ST_MACRO_0` in `keymap.c`: `SEND_STRING(SS_TAP(X_NUM) SS_DELAY(35) SS_TAP(X_NUM))`.

## Timing

These are the kanata settings. On the Moonlander, sticky keys don't time out: they stay on until the next key press, or until you tap Clear Pending.

With kanata, a sticky key lapses if you wait too long. For example, tap **sf**, wait two seconds, then tap `a`: you get a plain `a`. If you're a slow, careful typist, raise the numbers in the `defvar` block at the top of `kanata/oldfinger.kbd`.

| Setting | Value | Notes |
|---|---|---|
| Sticky modifier timeout | 1000 ms | a forgotten Ctrl can fire a shortcut, so keep it short |
| Sticky layer timeout | 1500 ms | a forgotten layer only types a wrong character |
| Chord window | 50 ms | longer catches more accidental chords in fast typing (`er` in "there") |

## Known bug: chords after a layer chord on the Moonlander

On the Moonlander, a chord typed after a layer chord fails if its keycaps mean something else on that layer. The keycaps type their layer characters instead, and the first one uses up the sticky layer. For example:

- `d`+`f` then `d`+`f` types `[f` instead of keeping the Numbers & Symbols layer on. So tapping a sticky layer twice is not harmless there, though tapping a sticky modifier twice is.
- `d`+`f` then `s`+`f` then `j` types `\fj` instead of `$`, because on Numbers & Symbols `s` is `\` and `f` is `]`.

kanata doesn't have the bug, because its chords belong to physical keys whatever layer is on.

**Cause.** QMK matches a combo by the keycodes on the active layer, not by physical keys. On the Numbers & Symbols layer the `d` and `f` positions hold `[` and `]`, so the `KC_D, KC_F` combo no longer matches.

**Workaround.** Type each keystroke in this order: first every modifier you need, whether as modifier chords or as the usual modifier keycaps; then no more than one layer chord; then one final keycap. Because nothing but that final keycap ever follows the layer chord, the bug never comes up. For example, `j`+`l` then `d`+`f` then `j` types `$`. This is the order the README teaches in [Holding keys down](README.md#holding-keys-down).

**Fix, not applied.** Adding `#define COMBO_ONLY_FROM_LAYER 0` to `config.h` makes QMK match every combo against the base layer, as kanata does. Oryx doesn't offer that setting, so it means downloading the QMK source from Oryx, building the firmware with ZSA's QMK fork and flashing it with Keymapp, and re-adding the line after every Oryx change. A side effect, shared with kanata: on the Numbers & Symbols layer, `d` and `f` pressed together would turn Numbers & Symbols on again instead of typing `[]`.

## Room for expansion

OldFinger covers the basics without using your thumbs, but everyone also needs a few keystrokes of their own: shortcuts for the apps they use, symbols for their language, macros for their work.

The left hand of the Custom layer (`m`+`k`, `d`+`c` or `d`+`v`) is empty and ready for them, home row included. In kanata, fill in the blanks in `deflayer custom`; in Oryx, fill in the Custom layer.

If you have many keystrokes of your own, most of them are probably ones you rarely use, so it's fine to put them on keycaps that are hard to reach, such as the number row or the function-key row.

## How I tested it

I changed the design a little at a time, editing the Moonlander layout at [layout.new](https://layout.new) in Google Chrome. After each change I typed with it for about 20 minutes, then stopped and did a hand stretch. If I burped during the stretch, that told me the change was putting tension in my hands, so I undid it or tried something else. When I found a design I liked, Claude read the layout through ZSA's API and updated `oldfinger.kbd` to match, so the kanata version stayed in sync with the Moonlander. I only got access to Claude near the end of the project, though. Before that, I edited `oldfinger.kbd` by hand after each change, so if you don't have Claude or don't want to use it, keeping the two versions in sync by hand is definitely possible.

None of this is scientific, and I don't know whether it will work for anyone else. But it works for me: at the end of the day, my thumbs hurt less.
