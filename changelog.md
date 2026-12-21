# Changelog ＼⁠(⁠^⁠o⁠^⁠)⁠／
## v2.2.0
- Added Install FFmpeg
- Android loads the downloaded FFmpeg libraries
- Added Fade In and Fade Out
- Added Hide Pause Button
- The render end message now shows how long the render took and the level length
- Fixed renders saying Saved when no video file was written, failures now show the reason
- Fixed the Render Check popup disappearing after Auto Exit, Auto Exit now waits for the render to finish
- Added Instant Respawn (always on while botting)
- Added Checkpoint State Fix
- Added Hitborders
- Fixed FC not moving with drag and removed its zoom buttons
- Fixed the "No recording is waiting for a name" error when saving a macro after stopping a recording
- Removed the platform and status badges from the menu header
- New renderer, rewritten for xyzBot (settings come from the existing Render options, Audio Preview added)
- Rendering no longer needs the FFmpeg API mod
- Android uses the
FFmpeg built into the mod and Windows loads FFmpeg DLLs from the mod folder
- Added the FC button to the pause menu to move around the level
- Fixed macros breaking after pausing and returning to the level
- Added Safe Mode
- Added Macrobuff Tint in the editor
- Recording now saves TPS changes made while recording
- Added Step Audit (log)
- Added Capture Game Sound
- Added GPU color conversion
- Fixed the render shrinking into the corner
- Fixed macros not saving
- Added the built-in Lua editor
- Added the Animations toggle
- Re-made the Paper UI
- 
## v2.1.0
- Linux Support 
- Added small icons for each tab
- Refined Paper UI
- Added Lua scripting 
- Added Clickbot

## v2.0.0
- Added Noclip Tint
- Fixed Slope hitboxes
- Fixed render results
- Removed Anchor Fixes
- Added Delta Fixes
- Removed FFmpeg API dependency
## v1.19.0
- Manual video height setting
- Logging
- Custom macro names
- Frame stepper redesign
- Removed Take Over and Continue After Finish
- Macros and renders save to geode-persistent
- Removed the in-game installer
- Replaced the bundled Arial font
- The Discord button is now "Report a bug"
- The floating button and frame stepper bar are attached once at startup
- Removed the Geode node IDs dependency
- The FFmpeg API mod is now a suggested dependency

## v1.17.0-beta.2
- Added the Macro Editor (Edit button in the Macros tab)
- Added a Back button to the frame stepper (now at the bottom right)
- Added the GD Small font
- Redesigned the Glass UI
- Added a Discord button to the menu
- Removed the auto updater
- Fixed the menu animation playing twice
- Fixed the menu reopening when text changes

## v1.17.0
- Added the auto updater (shows the changelog, then downloads in-game)
- Added the Paper UI style (switch it in the Theme tab)
- The menu font is saved per style (GD for Glass, Arial for Paper)

## v1.16.1
- Fixed the button not opening again after a transition
- Fixed a crash with the trajectory in the editor playtest
- Better Profiler estimates
- Render tab shows the video height

## v1.16.0
- Improved Profiler (added 3 labels)
- Added Render Speed and Render Time labels

## v1.15.2
- Trajectory Autoclicker now follows Echo's rules

## v1.15.1
- Faster rendering (encoding runs on its own thread)
- Faster frame capture on Windows

## v1.15.0
- Added Trajectory Autoclicker

## v1.14.2
- Render tries hardware encoders first
- Vsync is off while rendering (Windows)
- Render no longer drops ticks

## v1.14.1
- More macro formats: Silicate v2/v3, TCBot, old Echo, Echo json and plain text

## v1.14.0
- Added Vanilla, Input Fixes and Frame Fixes accuracy
- More macro formats: xdBot .gdr, .xd, Silicate v1
- Added macro search
- Faster high TPS

## v1.13.0
- Added Wave Drag Fix

## v1.12.1
- FFmpeg rendering works on Android

## v1.12.0
- Added rendering (Render tab)
- Render options: macro, resolution, FPS, bitrate, codec, end tail, song audio

## v1.11.0
- Tap a number to type an exact value

## v1.10.0
- Added Take Over and Continue After Finish
- Continued macros save under their own name

## v1.9.0
- Added Fix Rotation Bug (from Echo)
- Added Record Players, Play Players, Auto Name Replay, No Overwrite
- Added Macro Merge, Sequence, Swap Player Input, Inverse Input

## v1.8.0
- Added click helpers: orbs, pads, straight fly, auto swift, extra clicks, flip input on death
- Added No Death Effect, No Effects, Hide Endscreen, Hide New Best, Stacked Orb Optimization, Restart First Frame
- Added fades, layout colors, noclip per player, swift autoclicker

## v1.7.0
- Prevent Death and trajectory ignore the hidden spike at level start
- Added on-screen frame stepper controls

## v1.6.2
- Macros save under the level name
- Smaller file size text
- Added menu font switch

## v1.6.1
- Fixed a build error
- Fixed tiny Arial text

## v1.6.0
- Fixed a build error and the Arial font not loading
- Added (?) tooltips
- Added an option to hide the button while playing
- Removed the pause-menu button

## v1.5.0
- Added editor playtest support
- Added StartPos support and the Start Position label
- New .xyz format (v3)

## v1.4.0
- Fixed stray lines and white panels
- Added Theme tab (7 presets, custom colors)
- Added label colors and Arial Italic font
- Added menu animations

## v1.3.0
- Added SSB Factor and SSB Event labels
- Added SSB Fix
- Added Legacy Ship Weight

## v1.2.1
- Fixed invalid dependencies
- Clearer OFF switches and gear buttons
- Fixed the floating button disappearing

## v1.2.0
- Added glass UI and the draggable XYZ button
- Smaller .xyz format (v2)
- Fixed circular hitboxes

## v1.1.0
- Added labels, layout mode, Prevent Death, Maintain Gravity, mirror options
- Added autoclicker, CPS, autosave, auto exit

## v1.0.0
- First release
