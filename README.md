# OldFinger

**A keyboard layout for people whose thumbs hurt when they type on a standard US keyboard.**

I'm a senior, and my thumbs hurt when I type. OldFinger lets me type without using my thumbs unless I want to.

## Cheat sheet

[![OldFinger keyboard layout showing the base layer, modifiers, and NumbSym, Shifted, MouseFN, Cursor, and Custom layers](cheatsheet.png?v=oldfinger8)](https://jganong.github.io/OldFinger/cheatsheet.html)

[Print the cheat sheet](https://jganong.github.io/OldFinger/cheatsheet.html) or [read the key assignments as text](DESIGN_DETAILS.md).

## Installation overview

There are two versions of OldFinger. Which one you use depends on your keyboard:

- **ZSA Moonlander.** The Moonlander is a split ergonomic keyboard. If you have one, this is the easy path: open the [OldFinger layout in Oryx](https://configure.zsa.io/moonlander/layouts/70Qwy/latest/0) in Google Chrome, which can flash it to the keyboard from the web page. The layout runs on the keyboard itself, so there's no software to install on the computer. That means it can also work where kanata can't: on Chromebooks, and on computers that belong to someone else and are locked down, like work or library computers. To use a Moonlander on another computer, just plug it in. You don't need to remake the layout unless that computer needs different keystrokes.
- **kanata, for any keyboard.** [kanata](https://github.com/jtroo/kanata) is a free program that remaps your keyboard. To set it up, follow [INSTALL.md](INSTALL.md), which uses [`kanata/oldfinger.kbd`](kanata/oldfinger.kbd).

I love my Moonlander, but it's one more thing in my laptop bag, and sometimes I forget to bring it. That's why OldFinger works both ways: use the Moonlander when you have it with you, and kanata on every other keyboard. With kanata, I can be productive with just my laptop, or with any keyboard at work. I keep kanata running all the time. It remaps every keyboard except the Moonlander, which already has OldFinger built in.

I've tested both versions on **Linux**. OldFinger also works on **macOS**, but [parts of the Custom layer don't work there](DESIGN_DETAILS.md). kanata itself runs on **Microsoft Windows**, and the Moonlander works with almost any computer, but I haven't tested OldFinger there.

## The semicolon key

**Gripe:** Hitting Space with my thumb hurts, and so does the long pinky reach to Enter.

**Solution:** I put Space and Enter on the semicolon key, where my right pinky rests.

In this guide, a [**keycap**](DESIGN_DETAILS.md#glossary) is a physical key you press, named by the label printed on it, and a [**keystroke**](DESIGN_DETAILS.md#glossary) is what OldFinger sends to the computer when you press it.

Moving Space, and moving Enter to the semicolon key too, may be the hardest changes to get used to. Space is the most common keystroke, so I wanted it right under a finger. When my thumbs feel up to it, I can also still use the space bar, or, on the Moonlander, the top thumb keycap on either side, so my pinky doesn't do all the work. A laptop's Enter key still works too.

Tapping two or three keycaps of one hand at the same moment is called a [**chord**](DESIGN_DETAILS.md#glossary). I write a chord with plus signs: `d`+`f` turns on the NumbSym [layer](DESIGN_DETAILS.md#glossary), where the semicolon key types a real semicolon instead of Space.

The [cheat sheet](#cheat-sheet) has a picture of each layer, and the heading above each picture gives the chords that turn that layer on.

Enter takes a chord on purpose: it often confirms something that's hard to undo, so it should be hard to hit by accident. See [Why Enter takes a chord](DESIGN_DETAILS.md#why-enter-takes-a-chord).

| Try it in a text editor | What happens |
|---|---|
| Tap `a`, then `;`, then `b`. | You get a space: <code>a&nbsp;b</code>. |
| Tap `d`+`f`, then `;`. | You get a semicolon: `;`, from the NumbSym layer. |
| Tap `e`+`r`, then `;`. | You get a colon: `:`, from the Shifted layer. |
| Tap `c`+`v`, then `;`. | Enter starts a new line, from the MouseFN layer. |

## Backspace

**Gripe:** The long pinky reach to Backspace hurts.

**Solution:** I made Caps Lock a Backspace, right next to where my left pinky rests. On the Moonlander, it's the keycap to the left of `a`.

| Try it in a text editor | What happens |
|---|---|
| Tap `j`, then Caps Lock. | Backspace erases the `j` you just typed. |

## Modifier keys

**Gripe:** Reaching for Ctrl, Alt and Meta on either side of the space bar hurts my thumbs.

**Solution:** I made one-handed chords for all four modifiers, including Shift. The Modifier Chords section of the [cheat sheet](#cheat-sheet) shows them all.

| Try it | What happens |
|---|---|
| Tap `j`+`l` with your right hand, let go, then tap `a` with your left. | Shift gives you a capital `A`. |
| Tap `s`+`f` with your left hand, let go, then tap `j` with your right. | Shift gives you a capital `J`. `s`+`f` is the [mirror image](DESIGN_DETAILS.md#glossary) of `j`+`l`. |
| In a text editor, tap `s`+`f` with your left hand, then `j`+`i` with your right, then `s`. | Shift+Left selects the character to the left of the cursor. `s` is Left on the Cursor layer. |
| Tap `j`+`l`, then `/`. | Shift gives you a question mark: `?`. |
| On Linux, in most apps, tap `k`+`l`, then `a`. | Ctrl+A selects everything. |
| On Linux, in a web browser, tap `a`+`s`+`d`, then `j`+`i`, then `s`. | Alt+Left goes back a page. |
| Tap `j`+`k`+`l`, then Tab. | Meta+Tab usually switches to another app or window. On a Mac, that's Command+Tab. |

## Holding keys down

**Gripe:** My pinky gets tired holding Shift.

**Solution:** I made the modifier chords, the modifier keycaps and the layer chords sticky. A [**sticky**](DESIGN_DETAILS.md#glossary) key stays on after you let go of it, until you press the next key.

- **Hold** a single chord to use it for several keystrokes in a row, such as several digits. Release it when you're done.
- If you tap a sticky key by mistake, tap [**Clear Pending**](DESIGN_DETAILS.md#glossary) to cancel it. Clear Pending is the backtick keycap (`` ` ``) above Tab on a US keyboard. It types nothing.

You can combine sticky keys. **Tap the modifiers first, then one layer if you need it, then one final keycap.** The order matters because of a [Moonlander bug with chords after a layer chord](DESIGN_DETAILS.md#known-bug-chords-after-a-layer-chord-on-the-moonlander).

When each keystroke needs a sequence of chords, the bullet-proof way is to tap the whole sequence again for each one.

| Try it | What happens |
|---|---|
| Tap right Shift, let go, then tap `a`. | `A`, the same as with the `j`+`l` chord. |
| In a web browser on Linux, tap `k`+`l`, then `j`+`l`, then `t`. | Ctrl+Shift+T reopens the tab you just closed. |
| In a web browser on a Mac, tap `j`+`k`+`l`, then `j`+`l`, then `t`. | Command+Shift+T reopens the tab you just closed. |
| In a text editor, tap `s`+`f`, then `j`+`i`, then `s`. Then tap `s`+`f`, then `j`+`i`, then `s` again. | Shift+Left twice selects the two characters to the left of the cursor. `s` is Left on the Cursor layer. Each Shift+Left needs the whole sequence. |
| In a text editor on Linux, tap `k`+`l`, then `j`+`l`, then `j`+`i`, then `s`. | Ctrl+Shift+Left selects the word to the left of the cursor. |
| In a text editor on a Mac, tap `a`+`s`+`d`, then `j`+`l`, then `j`+`i`, then `s`. | Option+Shift+Left selects the word to the left of the cursor. |
| Tap `j`+`l`, then `d`+`f`, then `j`. | Shift turns the NumbSym layer's `4` into `$`. The shorter way is `e`+`r`, then `j`. |
| Tap `k`+`l`, then Clear Pending, then `j`. | Clear Pending cancels Ctrl, so you get a plain `j`. |

## Numbers and symbols

**Gripe:** Even after 50 years of typing, I still can't reliably hit the keycaps on the number row.

**Solution:** I put a number pad under my right hand. Tap `d`+`f` with your left hand to type one digit, or hold it to type several.

| Right-hand keycaps | Digits |
|---|---|
| `u` `i` `o` `p` | `7` `8` `9` `0` |
| `j` `k` `l` | `4` `5` `6` |
| `m` `,` `.` | `1` `2` `3` |

The Shifted layer gives you the shifted versions of the digits. If you know where `4` is, you know where `$` is. Both are on `j`.

| Try it in a text editor | What happens |
|---|---|
| Tap `d`+`f`, then `j`. | You get `4`. |
| Hold `d`+`f` and tap `m`, `,` and `.` in order, then let go of `d`+`f`. | You get `123`, and the keycaps go back to typing letters. |
| Tap `e`+`r`, then `j`. | You get `$`. |

The number row still works. When I'm holding my phone in my left hand, I can type a long phone number with just my right hand.

## Function keys

**Gripe:** I rarely use the function keys, and their keycaps are hard to reach when I do need them.

**Solution:** I put the function keys on the MouseFN layer, on the same keycaps as the digits on the NumbSym layer. If you know where `5` is, you know where F5 is. F10 is on `p`, where `0` is. F11 and F12 have no matching digit, so I put them on keycaps to the right of the number pad. OldFinger only sends the keystroke; each app decides what it does.

| Try it in Firefox on Linux | What happens |
|---|---|
| Tap `c`+`v`, then `k`. | F5 reloads the page. |
| Tap `c`+`v`, then `p`. | F10 shows the menu bar. |
| Tap `c`+`v`, then `[`. | F11 toggles full screen. |
| Tap `c`+`v`, then `'`. | F12 toggles the developer tools. |

## The mouse

**Gripe:** Reaching for the mouse strains my elbow.

**Solution:** I use the MouseFN layer to move the pointer and click.

| Try it anywhere | What happens |
|---|---|
| Hold `m`+`,`, then hold `e`. | The pointer moves up. The longer you hold `e`, the faster it goes. |
| Hold `m`+`,`, then hold `s`. | The pointer moves left. |
| Hold `m`+`,`, then hold `d`. | The pointer moves down. |
| Hold `m`+`,`, then hold `f`. | The pointer moves right. |
| Tap `m`+`,`, then `x`. | Left click. |
| Tap `m`+`,`, then `c`. | Middle click. |
| Tap `m`+`,`, then `v`. | Right click. |

## Arrow keys

**Gripe:** Reaching for the arrow keycaps takes my right hand off the home row. They're in a different place on every keyboard I've tried.

**Solution:** I put the arrows on the Cursor layer. They keep the upside-down T shape of the arrow keycaps on most keyboards, but sit in the same place on every keyboard, in the left hand's [easy-reach zone](DESIGN_DETAILS.md#glossary): `e` up, `s` left, `d` down, `f` right. The mouse keys on MouseFN use the same keycaps, so the cursor and the pointer move the same way.

Home, End, Page Up, Page Down, Insert and Delete are on the Cursor layer too, on the right hand's home row, so each hand can stay on the home row.

| Try it in a text editor | What happens |
|---|---|
| Tap `j`+`i`, then `s`. | The cursor moves left one character. |
| Tap `j`+`i`, then `d`. | The cursor moves down one line. |
| Tap `j`+`i`, then `e`. | The cursor moves up one line. |
| Tap `j`+`i`, then `f`. | The cursor moves right one character. |
| Hold `j`+`i` and tap `s` three times. | The cursor moves left three characters. |
| Tap `e`+`f`, then `h`. | Home: the cursor moves to the start of the line. |
| Tap `e`+`f`, then `j`. | End: the cursor moves to the end of the line. |

## Media keys

**Gripe:** Media keycaps move around from keyboard to keyboard, and some keyboards don't have them at all, so I never got in the habit of using them.

**Solution:** I put my media keys on the right hand's home row of the Custom layer, and left its left hand free for your own keystrokes. I've tested the media keys on Linux. On a Mac, brightness doesn't work, and I haven't checked the volume keys.

| Try it | Keystroke sent |
|---|---|
| Tap `m`+`k`, then `h`. | Volume up |
| Tap `m`+`k`, then `j`. | Volume down |
| Tap `m`+`k`, then `k`. | Mute or unmute |
| On Linux, tap `m`+`k`, then `l`. | Brightness up |
| On Linux, tap `m`+`k`, then `;`. | Brightness down |
| On Linux, tap `m`+`k`, then `'`. | Print Screen |
| On a Mac, tap `j`+`k`+`l` for Command, then `e`+`r` for Shifted, then `j` for Shift+4. | Command+Shift+4, which captures part of the screen |

## Copy and paste

**Gripe:** Copying and pasting in a terminal needs Ctrl and Shift together, which is two awkward reaches.

**Solution:** Because the modifier chords are sticky, I never have to hold Ctrl down. I tap a modifier chord, let go, then type `c` or `v`. In a terminal that uses Ctrl+Shift, I tap both chords in turn, and both stay on for the next keystroke.

Select a word and try the copy sequence. Then put the cursor where you want the word and try the paste sequence.

| Try it | What happens |
|---|---|
| On Linux, in a web browser or most other apps (not a terminal), tap `k`+`l`, then `c`. | Ctrl+C copies. |
| On Linux, in a web browser or most other apps (not a terminal), tap `k`+`l`, then `v`. | Ctrl+V pastes. |
| On Linux, in most terminal apps, such as [GNOME Terminal](https://help.gnome.org/gnome-terminal/txt-copy-paste.html), tap `s`+`d`, then `j`+`l`, then `c`. | Ctrl+Shift+C copies. Plain Ctrl+C usually interrupts the running program. |
| On Linux, in most terminal apps, tap `s`+`d`, then `j`+`l`, then `v`. | Ctrl+Shift+V pastes. |
| On a Mac, in most apps, tap `j`+`k`+`l`, then `c`. | Command+C copies. |
| On a Mac, in most apps, tap `j`+`k`+`l`, then `v`. | Command+V pastes. |
| On Linux, select a word, move the pointer where you want to paste it, then tap `m`+`,`, then `c`. | A middle click pastes the selection without copying it first, if your desktop and app support middle-click paste. Some apps paste at the pointer, others at the text cursor. |

## Credits and license

I built OldFinger with [kanata](https://github.com/jtroo/kanata) by jtroo and ZSA's Oryx. OldFinger is released under the [MIT license](LICENSE).
