# GameModeDaemon 7.2 user guide

[Home](README.en.md) · [Русский](GUIDE.md)

## Install and uninstall

1. Download GameModeDaemon-7.2.0-Setup-x64.exe from [Releases](https://github.com/egor20130203-bit/GameModeDaemon/releases/tag/v7.2.0) and [verify the checksum](README.en.md#verify-the-installer).
2. Exit the old version via **Выход** (Exit). Remove any old portable startup shortcut. The installer preserves games.toml in the same folder but does not migrate settings from other folders.
3. Run the installer as a standard user. Startup and desktop shortcuts are optional.
4. Launch GameModeDaemon from Start. The default configuration is `%LOCALAPPDATA%\Programs\GameModeDaemon\games.toml`. See games.example.toml for examples.

To uninstall, exit the daemon and remove GameModeDaemon from Windows Installed apps. Profiles and reports remain in the installation folder. Delete them manually if no longer needed.

## Controls

Click the turquoise lightning bolt in the system tray. FPS monitoring starts disabled. Two GameModeDaemon processes are normal. The recovery helper waits for the main process to disconnect without collecting statistics.

## Add a game

1. Start the game. In Task Manager → Details, find the game process, for example `MyGame.exe`. The launcher may have a different name.
2. Select **Изменить профили…** (Edit profiles). Edit the existing entry or append this example. Replace MyGame with the process name without .exe.

```toml
[games."MyGame"]
priority = "high"
exclude_cpu = []
background_optimizer = true
```

3. Save, select **Перечитать настройки** (Reload settings) and return to the game. Hover over the tray icon to check the result.

This example keeps all available CPUs. Use `exclude_cpu = [0]` to exclude CPU 0. To inherit all defaults, use only `[games."MyGame"]`.

## Missing menu items

- **Все отчёты** (All reports) appears once the reports folder exists. Resume the daemon before starting your first recording.
- Test commands are hidden during recording. Choose **Выключить FPS и сохранить** (Stop FPS monitoring and save) to finish.
- The three profile switches are hidden during A/B and A/B/C tests.

## Game profiles

The daemon tracks foreground changes through SetWinEventHook with a backup timer. If only one listed game is running, the daemon can detect it without focus at startup. If several are running, focus the desired game.

By default, the daemon applies High priority and excludes CPU 0. On 16 threads, a full FFFF mask becomes FFFE. Existing exclusions remain. If only CPU 0 is available the mask stays unchanged. Realtime priority is preserved. The tooltip shows actual values. Windows restrictions on protected processes are respected.

Alt+Tab keeps the game’s priority and CPU mask but releases background apps. The daemon checks the profile every second and reapplies settings that reverted. Pause before making manual changes.

Switching games, pausing or exiting restores original values unless another program changed them. After a crash the helper attempts recovery after checking process IDs and start times. If both processes were forcibly stopped, restart affected apps.

The three tray switches last until restart. For persistent changes edit and reload profiles outside a test. Fields inherit from `defaults`. Supported priorities are `high`, `above_normal`, `normal` and `keep`. Set `background_optimizer = false` to disable background optimization for a game. A plain games.txt list with one name per line is also supported.

### Background apps

With a profile active, the daemon checks selected apps about every four seconds. Use `background` to select steamwebhelper, NVIDIA App, chrome, firefox, msedge, brave, opera or vivaldi. Use `protect` for exceptions.

Normal priority drops to Below Normal at 10% of one CPU thread, 20 MiB/s combined I/O (possibly including network traffic) or 15% of one GPU engine. Restoration requires all available metrics below 3%, 3 MiB/s and 4% respectively. CPU and I/O checks continue when GPU counters are unavailable. Set `gpu_scan = false` to disable GPU polling. Services, power plans and drivers stay unchanged.

## Record FPS

1. Choose **Включить мониторинг FPS** (Enable FPS monitoring) and approve elevation for the ETW helper. The main process keeps standard permissions.
2. Focus the game. The helper observes DXGI and Direct3D 9 events for the selected process without injection or an overlay. The tooltip summarizes the last 10,000 intervals.
3. Select **Выключить FPS и сохранить** (Stop and save) or switch away. Losing focus, about 15 seconds without frames or reaching 30 minutes ends recording. Enable it again for another session. Up to 600,000 recent intervals are retained. ETW buffering may delay data by about a second.
4. Open **Последний отчёт** (Latest report) or **Все отчёты** (All reports). Local HTML reports include a frame-time chart and statistics and work offline.

FPS uses intervals between Present calls on one swap chain. Physical display output and input lag are outside this measurement. Vulkan, OpenGL and multiple swap chains may give missing or inaccurate results. The 1% and 0.1% lows use the mean duration of the slowest corresponding intervals. Long intervals use a 16.67 ms threshold.

## CPU comparison

Choose **Тест CPU A/B/C** (CPU test) and keep the game focused for about 2½ minutes. At fixed High priority, A uses all available threads, B excludes CPU 0 and C excludes CPUs 0 and 1. Windows CPU restrictions remain in effect. CPUs 0 and 1 and at least one other logical CPU must be available.

The order is ABC / BCA / CAB. Each segment measures 10 seconds of Present intervals. The first four seconds after a mask change are skipped to allow for event delivery. Initial warm-up takes six seconds from the tray or 45 seconds with `--compare`. The report shows medians and nine individual results. Incomplete series are excluded from selection. The daemon restores the game profile, stops monitoring and leaves saved settings unchanged. Losing focus interrupts the test.

## Compare A/B

Select **Сравнить A/B** (Compare A/B) and keep the game focused. Phase A suspends daemon profiles. Phase B applies your switches and profile. Each phase allows about five seconds for transition and 30 seconds for recording. Monitoring then stops and the normal profile remains active. Repeat with the same scene. Loading screens and background activity affect results. Driver and third-party settings remain in effect.
