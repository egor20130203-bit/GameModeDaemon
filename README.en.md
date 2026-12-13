![GameModeDaemon for Windows x64](assets/banner.svg)

[Русский](README.md) · **English**

**Game profiles for Windows 10 and 11 x64** · Rust · Version 7.2.0

[Download installer](https://github.com/egor20130203-bit/GameModeDaemon/releases/download/v7.2.0/GameModeDaemon-7.2.0-Setup-x64.exe) · [Releases](https://github.com/egor20130203-bit/GameModeDaemon/releases) · [User guide](GUIDE.en.md) · [Report an issue](https://github.com/egor20130203-bit/GameModeDaemon/issues)

GameModeDaemon runs in the system tray and applies a profile when it detects a listed game. By default it sets High priority, excludes logical CPU 0 and lowers the priority of selected busy background apps. When the game closes, it attempts to restore the previous settings.

## Getting started

1. Download the **.exe** and verify its checksum below. GitHub’s source archives contain the public documentation only. The application source is private.
2. Exit any previous version from the tray and run the installer. Starting with Windows is optional.
3. Click the lightning bolt in the tray. The interface is in Russian. Choose **Изменить профили…** (Edit profiles) to add a game. Save and choose **Перечитать настройки** (Reload settings).

## Tray menu

<img align="right" width="298" src="assets/menu.png" alt="Russian tray menu while waiting for a game">

**Ожидание игры** (Waiting for a game) means the daemon is running. Start a listed game such as CS2 and hover over the icon to check its status.

Check marks enable features. The game profile supplies the values.

- **Приоритет по профилю** sets game priority.
- **Исключение CPU по профилю** restricts the logical CPUs available to the game. CPU 0 is excluded by default.
- **Оптимизация фона** lowers the priority of selected apps under load.

**Пауза** (Pause) stops recording and restores process settings. Click it again to resume.

[Add a game](GUIDE.en.md#add-a-game) · [Record FPS](GUIDE.en.md#record-fps)

<br clear="right">

## Verify the installer

The installer is unsigned and runs with standard user permissions. A second GameModeDaemon process handles recovery. FPS monitoring is off by default. Enabling it prompts for elevation for a separate helper that reads Windows ETW events. Reports stay on your PC.

Run this in PowerShell in your download folder.

```powershell
Get-FileHash .\GameModeDaemon-7.2.0-Setup-x64.exe -Algorithm SHA256
```

Expected SHA-256 for 7.2.0

```text
E3AC9F0D3F55CA45BCDB91876FF6301F6CEC3B5FEF9983C7EAC0FE79006500C4
```

[Look up the hash on VirusTotal](https://www.virustotal.com/gui/file/e3ac9f0d3f55ca45bcdb91876ff6301f6cec3b5fef9983c7eac0fe79006500c4). A report may be unavailable. A matching hash confirms file integrity but cannot guarantee safety.

## Measure the effect

Choose **Сравнить A/B** (Compare A/B), approve the Windows prompt and return to the game. Keep the same scene in focus for about 70 seconds. Phase A disables the profile and phase B enables it. Open **Последний отчёт** (Latest report). Repeat several times. Excluding CPU 0 may reduce FPS on some systems.

One CS2 FPS Benchmark Mirage run on a Ryzen 7 9800X3D and RTX 5080 produced these results.

| Average FPS (VProf) | P1 (VProf) | Map score | Stutters reported by map |
|---:|---:|---:|---:|
| 770.1 | 418.1 | 97/100 | 0 |

A single run describes this PC. Measuring the daemon’s contribution requires a paired comparison.

## Rights

© 2026 [egor20130203-bit](https://github.com/egor20130203-bit). [Terms of use](TERMS.en.md) · [Third-party notices](THIRD-PARTY-NOTICES.txt)
