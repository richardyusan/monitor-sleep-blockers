<p align="center">
  <img src="data/icons/hicolor/scalable/apps/io.github.richardyusan.MonitorSleepBlockers.svg" width="96" alt="Monitor Sleep Blockers icon">
</p>

<h1 align="center">Monitor Sleep Blockers</h1>

<p align="center">
  See which apps and services keep your <b>Linux</b> computer awake or its screen on.<br>
  The counterpart of <code>powercfg /requests</code> on Windows, with a window and a <b>Refresh</b> button.
</p>

<p align="center">
  <a href="https://github.com/richardyusan/monitor-sleep-blockers/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/richardyusan/monitor-sleep-blockers"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
  <img alt="platform: Linux" src="https://img.shields.io/badge/platform-Linux-FCC624?logo=linux&logoColor=white">
  <img alt="GTK: 4" src="https://img.shields.io/badge/GTK-4-4A86CF?logo=gtk&logoColor=white">
  <img alt="Python: 3.9+" src="https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white">
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#understanding-the-results">Understanding the results</a> ·
  <a href="#command-line-equivalents">Command line</a>
</p>

![Screenshot of Monitor Sleep Blockers](docs/screenshot.png)

> **Linux only.** This tool uses systemd-logind and the GNOME Session Manager
> over D-Bus. It does not work on Windows or macOS. On an IdeaPad with Windows,
> the [IdeaPad 14ALC6 Toolkit](https://github.com/richardyusan/ideapad-14alc6-toolkit)
> has the same kind of list.

## Features

- Lists desktop inhibitors from the **GNOME Session Manager**: apps that stop
  idle sleep or screen blanking, such as browsers, video players and Electron
  apps.
- Lists system inhibitors from **systemd-logind**: sleep, shutdown and
  power-key locks held by services, with process ID and process name.
- Shows at a glance whether screen blanking and automatic suspend are
  currently blocked.
- Highlights rows that actually **block** an action in red. "Delay" locks,
  which only postpone sleep for a moment, are shown in grey.
- "Show blocking only" filter and optional 5-second auto-refresh.
- Keyboard shortcuts: **F5** or **Ctrl+R** to refresh, **Ctrl+Q** to quit.
- Native GTK 4 look, with an app icon and an app-menu entry.

## Requirements

- A Linux distribution with systemd, for example Ubuntu, Debian, Fedora or
  Arch Linux
- Python 3.9 or newer
- PyGObject and GTK 4 (already installed on most GNOME desktops)
- GNOME, for the desktop inhibitor list (the system list works on any desktop)

Tested on Ubuntu 26.04 with GNOME on Wayland.

If PyGObject or GTK 4 is missing, install it with your package manager:

```bash
# Debian / Ubuntu
sudo apt install python3-gi gir1.2-gtk-4.0

# Fedora
sudo dnf install python3-gobject gtk4

# Arch Linux
sudo pacman -S python-gobject gtk4
```

## Installation

```bash
git clone https://github.com/richardyusan/monitor-sleep-blockers.git
cd monitor-sleep-blockers
./install.sh
```

This installs the app for the current user under `~/.local`. Afterwards,
open **Monitor Sleep Blockers** from your app menu, or run
`monitor-sleep-blockers` in a terminal.

To install for all users instead:

```bash
sudo ./install.sh /usr/local
```

To remove it again:

```bash
./uninstall.sh
```

You can also run it straight from the source folder without installing:

```bash
python3 monitor_sleep_blockers.py
```

## Understanding the results

| Column      | Meaning                                                        |
|-------------|----------------------------------------------------------------|
| Source      | `Desktop` (GNOME session) or `System` (systemd-logind)         |
| Application | Name the application registered the lock under                 |
| Inhibits    | What is being held off: idle, suspend, sleep, shutdown, keys   |
| Mode        | `block` prevents the action; `delay` only postpones it briefly |
| PID/Process | The process holding the lock (system locks only)               |
| Reason      | The explanation given by the application                       |

### "mutter (a visible window)"

On Wayland, an application can ask the compositor directly to keep the screen
on, for example while playing a video or running a video call. GNOME reports
this only as `mutter / idle-inhibit` and does not say which application asked.
To find it, minimize your windows one at a time and press **Refresh**. When the
row disappears, the last window you minimized is the one keeping the screen
awake.

## Command-line equivalents

```bash
# System-level locks
systemd-inhibit --list

# Is idle (screen blanking) inhibited in GNOME? (true/false)
gdbus call --session --dest org.gnome.SessionManager \
  --object-path /org/gnome/SessionManager \
  --method org.gnome.SessionManager.IsInhibited 8
```

## More tools like this

| Project | What it does | Runs on |
|---|---|---|
| [ideapad-14alc6-toolkit](https://github.com/richardyusan/ideapad-14alc6-toolkit) | Conservation Mode, fan control and a list of what keeps the laptop awake, in one app | Windows |
| [ideapad-fan-control](https://github.com/richardyusan/ideapad-fan-control) | Set the cooling fan speed: automatic, manual or dust cleaning | Linux, Windows |
| [ideapad-conservation-mode](https://github.com/richardyusan/ideapad-conservation-mode) | Stop charging at about 60% to spare the battery, with a GNOME toggle | Linux, Windows |
| [ideapad-linux-wifi-powersave-settings](https://github.com/richardyusan/ideapad-linux-wifi-powersave-settings) | Fix Wi-Fi dropouts: power save, connection timeouts, Realtek workarounds | Linux |

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 richardyusan.
