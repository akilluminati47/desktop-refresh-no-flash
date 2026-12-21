# Desktop Refresh Without Flash

Windhawk mod. Turns the desktop's refresh into a crossfade, so the icons never blink out or flash white.

![F5 on the desktop without the mod, then with it (half speed)](demo.gif)

**Requires Windows 11 version 24H2 or later.** The mod relies on the newer desktop layout, where the icons are drawn on a transparent layer of their own. On older versions it does nothing.

When you press F5 on the desktop or pick Refresh from its menu, Explorer clears the icon list and fills it again, and for a few frames the icons disappear or the desktop flashes white. Explorer also reloads the icons' images by itself now and then (a few seconds after you sign in, or when a program changes file associations) and briefly shows them half-loaded. This mod keeps the icons you are looking at on screen as a snapshot while Explorer works out of sight, then fades the snapshot into the new icons.

- **Icons only:** the snapshot holds just the icons, with their transparency, so an animated or video wallpaper keeps playing behind them
- **Nothing changes that didn't change:** identical icons stay exactly as they were; only what changed fades
- Covers F5, right-click > Refresh, a program that makes Explorer empty and refill the icon list, and the image reloads after signing in, file association changes, display changes, waking from sleep and the screen turning back on
- **The icons stay clickable:** clicking or typing on the desktop during a crossfade shows the result as soon as the icons are stable
- **Settings:** fade duration (0 swaps at once), quiet time, start timeout, and a maximum hold that always brings the live icons back

Install: paste `desktop-refresh-no-flash.wh.cpp` into Windhawk → Create a new mod → Compile.
