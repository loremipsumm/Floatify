# Floatify

Floating, always-on-top synced-lyrics overlay for the **Spotify desktop app on Windows** (WPF, .NET 10).
Repo: https://github.com/loremipsumm/Floatify (private). The user writes in Indonesian; app UI text and README are English.

## Layout
- `src/LyricsFloat.Core/` — pure logic, unit-tested: LRC parser, `LyricsTimeline`, `PlaybackClock` (extrapolates SMTC's sparse position samples), `LrcLibClient` (+ `LookupRetry`), `LyricsCache`, `LyricsService`.
- `src/LyricsFloat.App/` — WPF app (`Floatify.exe`): `MainWindow` (all UI/animation), `SpotifyWatcher` (Windows SMTC: track, position, artwork, play/skip/seek/shuffle/repeat), `TrayIcon`, `AutoStart` (HKCU Run, `--background`), `AppSettings` (`%LOCALAPPDATA%\Floatify\settings.json`), `NativeMethods`.
- `tests/LyricsFloat.Core.Tests/` — xUnit. Use dummy lyric text only; never put real song lyrics in code, tests or docs.
- `tools/SmtcProbe/` — prints what Spotify publishes via SMTC (`dotnet run --project tools\SmtcProbe -- 10`).

## Build, test, run
The app must run on Windows, not in WSL. In a session running natively on Windows, call `dotnet`, `git`, `gh`
and `publish.cmd` directly from the project folder. From WSL, use the Windows tools as below (paths under `/mnt/c/...`).
```bash
"/mnt/c/Program Files/dotnet/dotnet.exe" build SpotifyLyricsFloat.slnx
"/mnt/c/Program Files/dotnet/dotnet.exe" test tests/LyricsFloat.Core.Tests
cmd.exe /c 'C:\Users\erixsupucketa\Projects\spotify-lyrics-float\publish.cmd'   # -> publish\Floatify.exe
```
- Stop the running app before publishing (`taskkill.exe /IM Floatify.exe /F`), then start it with `powershell.exe -NoProfile -Command "Start-Process '...\publish\Floatify.exe'"` (`cmd.exe /c start` hangs the WSL call).
- Log: `%LOCALAPPDATA%\Floatify\app.log`.
- Use Windows Git (`/mnt/c/Program Files/Git/cmd/git.exe`) and GitHub CLI (`/mnt/c/Program Files/GitHub CLI/gh.exe`). Commit/push only when asked.

## Things learned the hard way
- **Window**: layered (`AllowsTransparency`), `WindowChrome` with `CornerRadius="0"`; corners come from DWM (`DWMWA_WINDOW_CORNER_PREFERENCE` = round, 8 px) because the accent blur (`SetWindowCompositionAttribute`) ignores window regions. DWM border hidden. Maximize is disabled (style + `SC_MAXIMIZE` + state guard). The window may be dragged partly off screen (the old bounce-back into the work area was removed on request); only a saved position that is fully off the virtual screen resets on start.
- **Lyrics list**: `StackPanel` inside a `Canvas` (a Grid cell would layout-clip the tall list). The edge-fade `OpacityMask` lives on a viewport-sized wrapper (a mask on the list maps to the whole list). Far lines are `Hidden` for performance, except while wheel-browsing.
- **Hover footer**: the window grows by the footer height; `CardContent` has a pinned height and the footer is placed below it, so the lyrics never reflow. Card height changes only on real user resizes (`WM_ENTERSIZEMOVE`/`WM_EXITSIZEMOVE`), never from size events of the footer animation.
- **Clicks vs drags**: lyric lines seek on release without movement; moving past the system drag threshold drags the window. The header always drags. The scrubber handles its own press.
- **Window drag** is custom (`BeginWindowDrag`: mouse capture + `GetCursorPos` + `SetWindowPos` in physical pixels), not `DragMove()`: the system move loop brings Windows Snap, which pulled the window towards screen edges (the "magnet" effect). Edge resizing still uses the system loop (`WM_ENTERSIZEMOVE`/`WM_EXITSIZEMOVE`); both end in `EndSizeMove`.
- **Hover-out**: the `WindowChrome` resize border is non-client, so WPF raises `MouseLeave` when the cursor reaches it; closing the footer then moved the edge away from the cursor. `MouseLeave` only starts `_hoverOutCheck`, which closes the hover once the real cursor (`GetCursorPos` vs `GetWindowRect`, 4 px slack) is outside and no resize runs. Nothing may set `IsHitTestVisibleInChrome` near the edges, or it blocks resizing there.
- **Sliders** fire `ValueChanged` while XAML loads; handlers ignore it until `IsInitialized`.
- **LRCLIB**: returns `503` with `Retry-After: 1` under load. Client tries `get-cached`, searches, then `get`; one busy endpoint doesn't fail the lookup; "not found" when endpoints answer cleanly. Some entries carry timestamps of a different recording (right-click sync fixes per song).
- **SMTC** can briefly return null playback info during track changes; skip that read.
- Accent green for active shuffle/repeat is Apple's `#30D158`, not Spotify's brand green; app name avoids "Spotify" (developer policy).
