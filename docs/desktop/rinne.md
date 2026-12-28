# Rinne

Rinne (輪廻, the cycle of death and rebirth) is an add-on of [The Line](/desktop/the-line): Conway's Game of Life as a living wallpaper. A world of cells lives on your screens, every cell born, surviving or dying by Life's three rules. You can draw on it, drop known patterns into it, or just let it run. It costs less than a video wallpaper: it only draws where the desktop shows, and it rests while a window covers it.

## Installing

Open **Settings › Add-ons**, then **Install** on Rinne (your password is asked once). Or:

```sh
sudo flux install kira-the-line-rinne
```

Removing it from the same page gives every screen that showed it its previous picture back.

## The wallpaper

Pick **Rinne** in the wallpaper picker (`Super+T`, the "Living" lane) or in **Settings › Appearance**, for one screen or every screen. Screens showing Rinne share one world: a glider leaving one screen enters the next, and the space between two screens of different sizes lives too, out of sight. In **Settings › Add-ons › Rinne › Linked worlds**, a click gives a screen a world of its own.

The world plays while the desktop shows, rests under windows, pauses on battery (or runs at half speed, or keeps going: your choice) and behind the lock screen, where it shows as it stopped (or goes on slowly, if you turn that on). When nothing new happens for a while, a methuselah lands where the world is quietest and life starts again. It is saved as you leave and comes back as it was.

`Super+Shift+G` plays or pauses it.

## Drawing and the patterns

On the bare desktop, the left button draws cells and the right button opens the **compass**: eight families of patterns around a square (spaceships, guns, puffers and rakes, growth, methuselahs, yours, still lifes and eaters, oscillators and reflectors). Point at a family and its ruler unrolls; release on a pattern to hold it, then click to drop it, the wheel to turn it, the middle button to flip it. A card says what each pattern is. A quick right click leaves the compass open: type to search every family, by a name, a group (`p3`, `c/4`) or a word of its card.

The patterns come from the [Life Lexicon](https://conwaylife.com/ref/lexicon/lex.htm), plus a few classics, small ones for the other rules, and Kira's own: "Kira Linux" and "The Line" written in cells, and the real line.

`Super+G` opens the **editor** over the screens: the world held still, a grid, and the keys:

| Key | What it does |
|---|---|
| `Space` | play or pause |
| `N` or `→` / `←` | one generation on / back, over the last few hundred (held: on and on) |
| `+` / `-` | faster / slower |
| `/` | the compass, to search it |
| `1` to `9`, `0` | your favourite patterns (set them in Settings), the last one held again |
| `R` / `F` | turn / flip the pattern you hold |
| `X` | a random soup under the pointer |
| `T` | text, in Kira's font (a still sign, or letters that burst into life) |
| `Ctrl` + drag | select: `Del` clears, `Ctrl+X` cuts, `Ctrl+C` copies as RLE, `Enter` picks up a copy, `M` moves, `X` fills with a soup, `Ctrl+S` saves it to your patterns |
| wheel | zoom at the pointer (`Ctrl` + wheel while you hold a pattern) |
| middle drag, or two fingers | move over the world |
| `Z` | the whole world, and back |
| `Ctrl+V` | a pattern from the clipboard (RLE or plaintext) |
| `Ctrl+Z` / `Ctrl+Shift+Z` | undo / redo |
| `C` held | clear the world |
| `Ctrl+Del` | wipe the screen you are on (the rest of its world stays) |
| `Esc` | leave |

Your own patterns live in `~/.local/share/the-line/rinne/yours/`: any `.rle` or `.cells` file there shows in the compass, under Yours.

## Settings

**Settings › Add-ons › Rinne** holds everything: on which screens, the speed, when it plays and what it does on battery, the cell size and the rule, how a new world starts, the colours (black and white, greys, or your accent), the grid, the trail, drawing on the desktop, your favourites, and the extras below. The settings search finds every row.

The rule can be Life, HighLife, Day & Night, Morley, 2x2, or any `B…/S…` you type. In the fading rules a dead cell takes a few generations to go: Brian's Brain, Star Wars, Faders, Fireworks, Spirals, or any `B…/S…/N` (`N` states, up to 128). The compass shows the patterns made for the rule you play.

## The extras

- **Figures**: the dashboard (`Super+P`) shows each world's generation, its live cells, the generations per second and the frames per second each screen draws.
- **Notification gliders**: each notification sends a glider in from under the line.
- **Music**: while the visualiser runs (`Super+M`), each bass hit drops a small flower of cells in.
- **The idle corruption**: in the 30 seconds before the screen dims, patterns land on every screen and burn it black, cell by cell. Touch anything and it all rolls back. A video playing or **Keep awake** holds it off, as they hold off the dim.

All but the figures can be turned off in Settings.

## Credits

The named patterns come from the Life Lexicon, Release 29, by Stephen A. Silver, Dave Greene and David Bell, under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). The Game of Life is John Horton Conway's (1970). Rinne itself is GPL-3.0-or-later: [github.com/shinigami-os/the-line-rinne](https://github.com/shinigami-os/the-line-rinne).
