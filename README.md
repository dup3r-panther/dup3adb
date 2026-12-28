# Dup3ADB

**Dup3ADB** is an Android ADB mod menu for **Gorilla Tag**. The phone app connects over local ADB and shows a feature overlay in your headset. You can change movement, player size, camera, visuals and network options, and your choices stay set while you play.

![Platform](https://img.shields.io/badge/platform-Android%208%2B-3ddc84)
![Version](https://img.shields.io/badge/version-4.0-a78bfa)
![Size](https://img.shields.io/badge/size-96%20KB-60a5fa)

## Download

**[Download Dup3ADB.apk](Dup3ADB.apk)** from this repo, or open the [website](https://dup3r-panther.github.io/dup3adb/).

### Mobile build: Dup3ADB-M

**[Download Dup3ADB-M.apk](Dup3ADB-M.apk)** for the phone. This build has a normal full-screen phone menu and no VR overlay. Connect to the headset over Wi-Fi ADB: enter the headset IP and port (for example `192.168.1.50:5555`) in the field at the top of the menu and tap **Connect**. It does not use headset overlay windows, head tracking or Oculus props.

> The APK uses a new signing key. **Uninstall the old app first**, then install the new APK.

## Install

1. Uninstall any older copy of Dup3ADB.
2. Copy `Dup3ADB.apk` to your Android phone.
3. Open it and allow "install unknown apps" when Android asks.
4. Install and open the app.
5. Turn on wireless debugging (or USB debugging) and connect the app to ADB.
6. Open the overlay in your headset and enable the features you want.

## Features

### Movement
- **Fly**, **Velocity Fly**, **Hover Fly**, **Glide** and **Noclip Fly**
- **Joystick Fly** and **Stick Strafe**
- **Auto Forward**, **Slow Fall** and **Air Brake**
- **Dash**, **Blink TP**, **Phase Step**, **Rocket Launch**, **Moon Jump** and **Ledge Boost**
- **Save Recall Point** and **Return To Recall**
- **Climb Assist**, **Wall Run**, **Surf**, **Bunny Hop**, **Swim Mode**, **Zig Zag Run** and **Orbit Spot**
- **Speed** presets: Slow, Medium, Fast, Extreme, Max, Ludicrous and the new **Supersonic (45x)**
- **Acceleration**, **Climb rate** and **Smoothing** tuning

### Player
- **Long Arms** (Arm reach: Slight, Long, Very Long, Gibbon, Insane)
- **Tiny Monke**, **Giant Monke**, **Taller**, **Shorter** and **Side Shift**
- **Ghost Monke**, **Freeze Body** and **Anchor**
- Camera modes: **Third Person**, **Over Shoulder**, **Top Down**, **Low Angle** and **Spectate Cam**
- **Flips**: Backflip, Frontflip, Side Flip and 360 Spin
- **Spin and shake**: Spin Bot, Spin Pitch, Barrel Roll, Chaos Spin, Spaz Rig, Wobble, Earthquake, Head Bang, Micro Vibrate, Upside Down, Dutch Tilt and Auto Lean

### Overpowered
- **Void Launch**, **Yeet**, **Ground Stomp**, **Sky Base**, **Under Map** and **Charge**
- **Tag Dodge**, **Panic Escape**, **Panic Up**, **Juke**, **Strobe Step**, **Speed Demon** and **Rubberband**
- **Network blips** (Micro, Short, Medium, Long and Pulse Mode)
- **Vision**: Wireframe World, Depth Vision, No Lens Mask, Angle Grid, Pause Guardian and Brightness
- **Game actions**: Launch Gorilla Tag, Force Rejoin and Force Stop

### Stump Simulator
- **Activate Stump Sim** with RT and LT walking and a step bob
- **Walk speed**: Slow, Normal, Fast, Sprint
- **Coordinates**: position, precise position, facing, copy to clipboard and reset
- **Helpers**: Hold Position and Slow Fall

### Settings
- 24 accent themes, 14 fonts and 5 window sizes
- Compact rows, input tags and coordinate display
- Open, close and tab animations with speed control
- Performance options: refresh rate, render width and height, foveation, late latch pose and GPU level 5
- Reset, reconnect and controller relearn actions

## Requirements

- Android 8.0 or newer (min SDK 26, target SDK 34)
- Gorilla Tag on the same headset
- ADB access to the headset (wireless debugging or USB)

## Build

This APK is version 4.0 (version code 4), package `com.delta.app`.

## Disclaimer

This project is for personal and educational use. You are responsible for how you use it. Modding games may break the game or violate its rules. Use at your own risk.

## Links

- Repository: https://github.com/dup3r-panther/dup3adb
- Website: https://dup3r-panther.github.io/dup3adb/
