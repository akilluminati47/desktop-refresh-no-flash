# Desktop Refresh Without Flash

Windhawk mod. Turns the desktop's refresh into a crossfade, so the icons never blink out or flash white.

When you press F5 on the desktop or pick Refresh from its menu, Explorer clears the icon list and fills it again, and for a few frames the icons disappear or the desktop flashes white. Explorer does something similar by itself a few seconds after you sign in (unlock the PC): it reloads the icons' images and briefly shows them half-loaded. This mod keeps the icons you are looking at on screen as a snapshot while Explorer works out of sight, then fades the snapshot into the new icons.

- **Icons only:** the snapshot holds just the icons, with their transparency, so an animated or video wallpaper keeps playing behind them
- **Nothing changes that didn't change:** identical icons stay exactly as they were; only what changed fades
- Covers F5, right-click > Refresh, and the icon reload after signing in
- **Settings:** fade duration (0 swaps at once), quiet time, start timeout, and a maximum hold that always brings the live icons back

Install: paste `desktop-refresh-no-flash.wh.cpp` into Windhawk → Create a new mod → Compile.
