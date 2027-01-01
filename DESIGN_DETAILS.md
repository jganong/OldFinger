# OldFinger: the design

My goals for OldFinger are comfort, accuracy, less tension in my hands, less to keep track of in my head, and every keystroke I need within the [easy-reach zone](#glossary).

Raw typing speed comes second to all of these goals. A sequence of [chords](#glossary) takes longer to type than the same shortcut with home row mods, where a home-row keycap types its letter when tapped and acts as a modifier when held down. But chords never need a keycap held down, and I haven't had timing problems with them. With home row mods I did: a letter held a little too long turned into a modifier I didn't mean, and those surprises made me tense, which is the opposite of what I want from a keyboard.

I love my Moonlander, but it's one more thing in my laptop bag, and sometimes I forget to bring it. That's why OldFinger works both ways: the Moonlander when I have it with me, and [kanata](kanata/oldfinger.kbd) on every other keyboard. With kanata, I can be productive with just my laptop, or with any keyboard at work. I keep kanata running all the time. It remaps every keyboard except the Moonlander, which already has OldFinger built in.

This document describes the layout independently of any one keyboard, so you can remake it with methods other than the ones I used: [kanata](kanata/oldfinger.kbd) for ordinary keyboards and [Oryx](https://configure.zsa.io/moonlander/layouts/70Qwy/latest/0) for the ZSA Moonlander. They should behave the same, apart from the difference noted in [Known bug](#known-bug-chords-after-a-layer-chord-on-the-moonlander). The kanata version has been tested on ThinkPad and Dell laptop keyboards and an Apple Magic Keyboard. Linux is the reference system: everything in this document works on Linux with either version. For macOS, see [the macOS section of KANATA-INSTALL.md](KANATA-INSTALL.md#macos). kanata itself runs on Microsoft Windows, and the Moonlander works with almost any computer, but I haven't tested OldFinger there.

## Glossary

- **Base layer:** what the keycaps do when no layer is on. See [Base layer](#base-layer).
- **Chord:** two or three keycaps of one hand tapped at the same moment, written with plus signs, like `d`+`f`. The keycaps can go down in any order. Oryx calls it a *combo*. See [Chords](#chords).
- **Clear Pending:** the `` ` `` keycap above Tab. It cancels any sticky modifier or layer that is waiting, and types nothing. See [The Clear Pending key](#the-clear-pending-key).
- **Combo:** the name for a chord in the Oryx docs. A combo works almost exactly like a chord here. The differences are in details, such as what happens when you tap the same layer chord twice, or tap another chord after a layer chord. See [Known bug: chords after a layer chord on the Moonlander](#known-bug-chords-after-a-layer-chord-on-the-moonlander).
- **Easy-reach zone:** the three rows with letters, from Tab to `[`, from Caps Lock to `'`, and from left Shift to right Shift.
- **Keycap:** a physical key you press, named by the label printed on it on a standard US keyboard.
- **Keystroke:** what is sent to the computer when you press a keycap.
- **Layer:** a set of new keystrokes for some keycaps, turned on by a chord. Keycaps that a layer doesn't change keep their base-layer keystrokes. See [Layers](#layers).
- **Mirror image:** the same chord on the other hand. For example, `s`+`f` and `j`+`l` are both Shift. See [Chords](#chords).
- **Modifier:** Shift, Ctrl, Alt (Option on macOS) or Meta (Super or Command).
- **One-shot:** the name for a sticky key in the kanata and Oryx docs. A one-shot key works almost exactly like a sticky key here. The differences are in details, such as tapping the same sticky layer twice, which works in kanata but not on the Moonlander. See [Known bug: chords after a layer chord on the Moonlander](#known-bug-chords-after-a-layer-chord-on-the-moonlander).
- **Sticky:** a modifier or layer that stays on after you let go of it, until the next keystroke. A single chord can be held instead, to keep it on for several keystrokes. See [Sticky keys](#sticky-keys).

## Design rules

These rules serve the goals above.

1. **No thumbs needed.** The thumbs are the problem joint, so nothing requires them.
2. **No holding.** Every modifier and layer is sticky (a "one-shot"), whether it comes from a chord or a keycap: tap it, release, press the next keycap. It lasts for one keystroke.
3. **No pinky stretches.** Backspace, Space, Enter and Esc are all on the pinky's home keycap or a keycap next to it, including diagonally.
4. **Everything within one row of the home row.** Modifiers and layers come from chords on the home row or the row just above or below it.
5. **Same habits on every keyboard.** See [the shared-keys rule](#the-shared-keys-rule) below.

## The shared-keys rule

The layout lives in the [easy-reach zone](#glossary). One more keycap gets a special job: the `` ` `` keycap (above Tab) is Clear Pending. Every keyboard has all these keycaps. Keycaps that only some keyboards have keep their normal function, and the layout never depends on them. Some of them, like the arrow keys, are too useful to go without, so the layout repeats them as keystrokes in the easy-reach zone, the same on every keyboard.

## Base layer

Everything not listed types what is printed on it.

| Position | Types | Why |
|---|---|---|
| `` ` `` (above Tab) | **Clear Pending** (see below) | a "never mind" key for sticky keys |
| Caps Lock | Backspace | Backspace without a pinky stretch |
| Right of `p` (`[`) | Esc | Esc without leaving the letter rows |
| Right of `l` (`;`) | Space | Space without a thumb |
| Shift, Ctrl, Alt, Meta | sticky versions of themselves | no holding |

Space is the most common keystroke, so I wanted it right under a finger: on `;`, where the right pinky already rests.

## Chords

Each chord uses two or three keycaps of one hand (Shift skips the keycap in between). Chords are order-independent.

| Gives | Left | Right | Pattern |
|---|---|---|---|
| NumbSym layer | `d` `f` | `j` `k` | home row |
| Shifted layer | `e` `r` | `u` `i` | the row above |
| MouseFN layer | `c` `v`, `x` `c` | `m` `,` | the row below |
| Cursor layer | `e` `f` | `j` `i` | the row above and the home row |
| Custom layer | `d` `v`, `d` `c` | `m` `k` | the home row and the row below |
| Ctrl | `s` `d` | `k` `l` | |
| Shift | `s` `f` | `j` `l` | skips `d` / `k` |
| Alt | `a` `s` `d` | `k` `l` `;` | |
| Meta | `s` `d` `f` | `j` `k` `l` | |

Two left-hand chords use keycaps from the row below the home row, and that row lines up differently on different keyboards. On columnar keyboards like the Moonlander, each keycap sits straight below the one above it. On staggered laptop keyboards, the bottom row is shifted sideways, so the keycap that feels like it's under a home-row keycap can be the one next to it. So both kanata and the Moonlander accept two versions of each of these chords:

- **MouseFN**, the two keycaps under `d` and `f`: `c`+`v` on a columnar keyboard, or `x`+`c` on a staggered one.
- **Custom**, `d` and the keycap under `f`: `d`+`v` on a columnar keyboard, or `d`+`c` on a staggered one.

The right hand needs only one version of each, `m`+`,` for MouseFN and `m`+`k` for Custom, because `m` and `,` line up under `j` and `k` on every keyboard I've tried.

Every chord is typed with one hand, and every chord also has a mirror image on the other hand that does the same thing. The mirror images are there so that a sequence of chords can alternate hands, which I find more comfortable than pressing several chords in a row with the same hand. Alternating is optional. Because every chord is sticky, each one can be tapped and released before the next, so any sequence can also be typed with one hand.

| Try it | What happens |
|---|---|
| In a text editor, tap `s`+`f` with your left hand, then `j`+`i` with your right, then `s`. | Shift+Left selects the character to the left of the cursor. `s` is Left on the Cursor layer. The hands alternate: left-hand chord, right-hand chord, left-hand key. |
| On Linux, in most terminal apps, such as [GNOME Terminal](https://help.gnome.org/gnome-terminal/txt-copy-paste.html), tap `s`+`d`, then `j`+`l`, then `c`. | Ctrl+Shift+C copies. Plain Ctrl+C usually interrupts the running program. The hands alternate: left-hand chord, right-hand chord, left-hand key. |

## Sticky keys

Sticky keys can be stacked: Shift, then Alt, then a keycap gives Shift+Alt+that keystroke. The cost is that the stack lasts for one keystroke, so repeating it means chording the whole sequence again.

Tapping the same sticky modifier twice is harmless. For sticky layers on the Moonlander, see [Known bug](#known-bug-chords-after-a-layer-chord-on-the-moonlander).

## Optional: sticky Ctrl below Shift

Some keyboards have a Ctrl keycap directly below each Shift keycap. On others that's true only on the left or only on the right, or on neither. Where a keyboard is laid out this way, Ctrl below Shift is handy for a pinky smash, so the kanata version makes those keycaps sticky Ctrl. Because it can't be universal, it's optional: Ctrl always comes from the `s`+`d` and `k`+`l` chords, and nothing depends on these keycaps.

For a pinky smash, press Ctrl and Shift at once with the side of one pinky. Both are sticky, so a quick press is enough, and the next keystroke gets Ctrl+Shift. With the right pinky that's handy for Ctrl+Shift+C and Ctrl+Shift+V, because `c` and `v` are on the other hand.

**Choosing the keys in kanata.** By default kanata makes left Ctrl and right Ctrl sticky. To use different keys, open `oldfinger.kbd`, find the comment marked `ADAPT TO YOUR KEYBOARD`, and replace `lctl` and `rctl` on the last line of `defsrc` with other key names, such as `rght` for the Right arrow.

## If you know this, you know that

One principle shaped the layout over and over: wherever possible, something you already know tells you where the next thing is, so there is less to memorize.

- **Number pad.** If you know the number pad on a computer keyboard, you know where the digits are on NumbSym: `7 8 9` on top, `1 2 3` on the bottom.
- **Mirror images.** If you know a chord on one hand, you know its mirror image on the other, which does the same thing.
- **Shifted digits.** If you know the symbols above the digits on the number row, you know them on the Shifted layer: each one is on the same keycap as its digit, so `$` is where `4` is.
- **Function keys.** If you know where a digit is on NumbSym, you know where its function key is on MouseFN: F5 is where `5` is.
- **Mouse and cursor.** If you know the mouse keys on MouseFN, you know the arrow keys on Cursor: both are on `e s d f`, in the same directions.

## Layers

A keycap that a layer doesn't list types what it types on the base layer. For example, on Cursor, `q` still types `q`, and on every layer the unlisted letters type themselves.

### NumbSym (`d`+`f` or `j`+`k`)

- Right hand, a number pad: `7 8 9 0` on `u i o p`, `4 5 6` on `j k l`, `1 2 3` on `m , .`.
- Left hand: `` ` `` on `a`, `\` on `s`, `[` on `d`, `]` on `f`, `-` on `g`; `=` on `h`.
- `;` types `;` (on the base layer it is Space), and `'` types `'`.

The number row still works, and it's still useful even though I can't touch type it. When I'm holding my phone in one hand, the number pad isn't practical: with one hand, every digit needs its own chord first. Instead I hunt and peck a long number on the number row with my other hand.

### Shifted (`e`+`r` or `u`+`i`)

Exactly the NumbSym layer with Shift held.

- Right hand: `& * ( )` on `u i o p`, `$ % ^` on `j k l`, `! @ #` on `m , .`.
- Left hand: `~` on `a`, `|` on `s`, `{` on `d`, `}` on `f`, `_` on `g`; `+` on `h`.
- `:` on `;` and `"` on `'`.

### MouseFN (`c`+`v`, `x`+`c` or `m`+`,`)

- Left hand, mouse movement on `e s d f`: `e` up, `s` left, `d` down, `f` right. Mouse clicks on `x c v`: left, middle, right.
- Right hand, function keys where NumbSym has its digits: F7 to F10 on `u i o p`, F4 to F6 on `j k l`, F1 to F3 on `m , .`. F11 is on `[` and F12 on `'`.
- Enter on `;`, so Enter is on the same keycap as Space, one chord away. See [Why Enter takes a chord](#why-enter-takes-a-chord).

For shifted function keys, tap Shift before the layer chord.

### Cursor (`e`+`f` or `j`+`i`)

- Left hand, arrows in an upside-down T, the same keycaps and directions as the mouse keys on MouseFN: `e` up, `s` left, `d` down, `f` right.
- Right hand, on the home row: Home on `h`, End on `j`, PgUp on `k`, PgDn on `l`, Insert on `;`, Delete on `'`.

### Custom (`m`+`k`, `d`+`v` or `d`+`c`)

- Right hand, on the home row: Volume up on `h`, Volume down on `j`, Mute on `k`, screen brightness up on `l` and down on `;`, Print Screen on `'`.
- Left hand: free for keystrokes of your own. See [Room for expansion](#room-for-expansion).
- Screen brightness is Linux only: macOS ignores these key codes, so on a Mac they do nothing in either version.
- Macs have no Print Screen key, so on macOS `'` does nothing. For a screenshot of part of the screen, use Cmd+Shift+4, built from sticky keys: Meta (`j k l`), then Shifted (`e r`), then `j` (`$`, which is Shift+4).

## Why Enter takes a chord

Everywhere else, the most common keystrokes get the easiest keycaps. Enter is the one deliberate exception. Enter is often the last step before something that's hard to undo, like sending a message, running a command or confirming a delete. An earlier version put Enter on `'`, and it was easy to hit Enter when an apostrophe was meant. Now Enter is on `;` on the MouseFN layer, so it takes a chord first and is hard to hit by accident, and `'` types an apostrophe again. A keyboard's own Enter key still works where there is one. The Moonlander has no key where Enter usually is, so on the Moonlander Enter is always `c`+`v`, then `;`.

## Lights on the Moonlander

The Moonlander's lights show which layer is on. When a layer turns on, only the keycaps that do something new on that layer light up, so the lit keycaps are the ones worth pressing. Each layer has its own color: green for NumbSym, red for Shifted, magenta for MouseFN, blue for Cursor, and yellow for Custom. On the base layer the lights are off. The cheat sheet uses the same colors. The lights only show layers, not modifiers, so nothing tells you that a sticky Shift or Ctrl is waiting for the final keycap that finishes the keystroke.

## The Clear Pending key

**Spec:** the `` ` `` key (above Tab) cancels any active sticky modifier or sticky layer, and types nothing. It does the same on every layer.

The two versions need different implementations of this spec:

- **kanata:** `XX` (a no-op) on every layer. In kanata, any key press ends a one-shot, including a key that does nothing.
- **Moonlander (Oryx):** a macro that taps **Num Lock twice**. The Moonlander ends a one-shot *layer* on any key press, but it only clears a one-shot *modifier* when a real key code is sent to the computer. So a key set to do nothing leaves a sticky Ctrl active, and so do the "one-shot off" key and toggling NKRO. Num Lock tapped twice is a real key and leaves Num Lock as it was. Other candidates fail: F24 shows up as a garbage escape sequence (`387u`) in terminals using the kitty keyboard protocol; Scroll Lock dims the screen on a Mac; Caps Lock is often remapped, and macOS ignores quick Caps Lock taps.

## Known bug: chords after a layer chord on the Moonlander

On the Moonlander, a chord typed after a layer chord fails if its keycaps mean something else on that layer. The keycaps type their layer characters instead, and the first one uses up the sticky layer. For example:

- `d`+`f` then `d`+`f` types `[f` instead of keeping the NumbSym layer on. So on the Moonlander, tapping a sticky layer twice breaks it, though tapping a sticky modifier twice is harmless.
- `d`+`f` then `s`+`f` then `j` types `\fj` instead of `$`, because on NumbSym `s` is `\` and `f` is `]`.

kanata doesn't have the bug, because its chords belong to physical keycaps whatever layer is on.

**Cause.** The Moonlander matches a chord by what the keycaps type on the active layer, not by which physical keycaps are pressed. On the NumbSym layer the `d` and `f` keycaps type `[` and `]`, so the `d`+`f` chord no longer matches.

**Workaround.** Type each keystroke in this order: first every modifier you need, whether as modifier chords or as the usual modifier keycaps; then no more than one layer chord; then one final keycap. Because nothing but that final keycap ever follows the layer chord, the bug never comes up. For example, `j`+`l` then `d`+`f` then `j` types `$`. This is the order the README teaches in [Holding keys down](README.md#holding-keys-down).

## Room for expansion

OldFinger covers the basics without using your thumbs, but everyone also needs a few keystrokes of their own: shortcuts for the apps they use, symbols for their language, macros for their work.

The left hand of the Custom layer (`m`+`k`, `d`+`v` or `d`+`c`) is empty and ready for them, home row included. In kanata, fill in the blanks in `deflayer custom`; in Oryx, fill in the Custom layer.

If you have many keystrokes of your own, most of them are probably ones you rarely use, so it's fine to put them on keycaps that are hard to reach, such as the number row or the function-key row.

## How I tested it

I changed the design a little at a time, editing the Moonlander layout at [layout.new](https://layout.new) in Google Chrome. After each change I typed with it for about 20 minutes, then stopped and did a hand stretch. If I burped during the stretch, that told me the change was putting tension in my hands, so I undid it or tried something else.

When I found a design I liked, Claude read the layout through ZSA's API and updated `oldfinger.kbd` to match, so the kanata version stayed in sync with the Moonlander. I only got access to Claude near the end of the project, though. Before that, I edited `oldfinger.kbd` by hand after each change, so if you don't have Claude or don't want to use it, keeping the two versions in sync by hand is definitely possible.

None of this is scientific, and I don't know whether it will work for anyone else. But it works for me: at the end of the day, my thumbs hurt less.
