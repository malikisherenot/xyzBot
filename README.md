<p align="center">
  <img src="logo.png" alt="xyzBot logo" width="160">
</p>

# xyzBot v2.2.0

A macro bot for [Geometry Dash](https://store.steampowered.com/app/322170/Geometry_Dash/) 2.2091, built with [Geode](https://geode-sdk.org). Your average macrobot but with all your needs :3

## Disclaimer

xyzBot is made for showcase purposes, it is not made for illegitimate completions.

## Features

**Recording and playback**
- Basic recording and playback with a lot of cool stuff (listed below!) :D

**Assist**
- Click Orbs & Pads
- Autoclicker & Input Mirror
- Instant Respawn
- Trajectory Autoclicker
- Freecam & Lock Menu Exit
- Custom UI Themes
and more that I probably forgot
  
**Visuals**
- Labels (21+)
- Hitboxes & Hitborders (a lot of settings included)

**Rendering**

- Advanced Video rendering
- Bulit-in fade-in/out

## Controls

| Key | Action |
| --- | --- |
| F6 | Open or close the menu |
| F7 | Advance one frame (frame stepper) |
| F9 | Step one frame back |


## Macro formats

Use **Import** on the Macros tab.

| Format | Extension |
| --- | --- |
| xyzBot | `.xyz` |
| GDR1 / GDR2 | `.gdr`, `.gdr.json`, `.gdr2`, `.json` |
| xdBot legacy | `.xd` |
| Silicate | `.slc` |
| TCBot | `.tcm` |
| Echo | `.echo`, `.echo.json` |
| Omega | `.omega` |
| Text | `.txt`, `.csv` |

## Platforms

- Windows
- Android (x32 & x64)
- macOS

## Building

Follow the [Geode setup guide](https://docs.geode-sdk.org/getting-started/), then:

```sh
geode build
```

## Reporting bugs

Open an [issue](https://github.com/malikisherenot/xyzBot/issues) with your platform

Make sure to specify your version & platform!

## Credits

xyzBot adapts work from several GPL-3.0 projects. See [about.md](about.md) for the list, and please check each project for its own license.

Bundled third-party files: [JSON for Modern C++](https://github.com/nlohmann/json) (MIT, `src/third_party/json.hpp`) and DejaVu Sans Condensed Oblique (Bitstream Vera license, [licenses/DejaVu-Fonts.txt](licenses/DejaVu-Fonts.txt)).

## License

GPL-3.0, see [LICENSE](LICENSE).
