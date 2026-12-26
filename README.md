<div align="center">

<img src="island-compact.png" width="180" alt="Windows Island in compact mode with the clock and mascot">

# Windows Island

**Control playback, start a focus session, or check your calendar without leaving the window you’re in.**

[**Download for Windows 11 · x64**](https://github.com/adadogand/WindowsIsland/releases/download/v1.5.0/WindowsIsland-Setup.exe) &nbsp; · &nbsp; [Release notes](https://github.com/adadogand/WindowsIsland/releases/tag/v1.5.0) &nbsp; · &nbsp; [Report a bug](https://github.com/adadogand/WindowsIsland/issues/new)

<sub>v1.6.0 · Public beta · Unsigned installer</sub>

</div>

## From clock to control panel

Hover over the clock at the top of your screen to expand the island. Use the icons along the bottom to switch panels. Move the pointer away to return to the compact clock.

| Playback | Calendar |
| :---: | :---: |
| <img src="island-playback.png" width="360" alt="Idle media player with previous, play, next and volume controls"> | <img src="island-calendar.png" width="360" alt="Monthly calendar with the current day highlighted"> |
| Pause or skip a track when your player shares controls with Windows. | Browse months using the arrows above the calendar. |

| Today | Crosshair |
| :---: | :---: |
| <img src="island-today.png" width="360" alt="Today panel with a focus timer, water tracker and task list"> | <img src="island-crosshair.png" width="360" alt="Crosshair preview with shape, color, size and opacity settings"> |
| Start a 25-minute focus session, track water intake and check off tasks. | Adjust shape, color and opacity, then choose a display for the overlay. |

<sub>These previews show the Turkish interface in a development build. The published version may look different.</sub>

## Get started

1. Download **WindowsIsland-Setup.exe** from [the v1.5.0 release](https://github.com/adadogand/WindowsIsland/releases/tag/v1.5.0) under **Assets**.
2. Run the installer on Windows 11 (64-bit). Windows may display a SmartScreen warning because the installer is unsigned.
3. Open **Windows Island** from the Start menu and look for the clock at the top of your screen.

<details>
<summary>Verify the v1.5.0 download</summary>

Open PowerShell in the download folder and run:

```powershell
Get-FileHash .\WindowsIsland-Setup.exe -Algorithm SHA256
```

Compare the result with the SHA-256 digest on the GitHub release page. If they differ, do not run the file.

</details>

## Make it yours

- **Layout** — Choose a display, adjust the width and distance from the top edge, and change the animation speed.
- **Navigation** — Reorder the panels you use most and hide the ones you rarely open.
- **Alarms** — Set repeating alarms for selected weekdays. Keep the app running and your computer awake for alarms to sound.

## Common questions

**Why does the player say “Not Playing”?**  
Start playback in your media app. The island relies on the media session that the player shares with Windows. Available controls vary by player.

**Why is my headset or mouse battery missing?**  
Battery readings depend on what the device exposes to Windows. Some Bluetooth devices and USB wireless receivers do not provide a battery percentage.

**Can I hide message previews?**  
Open **Ada ayarları** (Island settings) and enable **Bildirim önizlemelerini gizle** (Hide notification previews). Notification access depends on Windows permissions and package configuration.

## Feedback

[Open an issue](https://github.com/adadogand/WindowsIsland/issues/new) with your Windows version, the app version and the steps that reproduce the problem. Hide personal details in any screenshots you share.
