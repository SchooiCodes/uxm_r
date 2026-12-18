# UXM_R

**U\* XMRig Injection Miner Remover** — a Windows batch script for detecting and removing a specific XMRig-based cryptomining infection (the "u\*" injection miner). It targets the Windows-side service/DLL payload this variant installs in `System32` and the hidden folder/shortcut trick it uses to spread through USB drives.

```
██╗   ██╗██╗  ██╗███╗   ███╗        ██████╗  U* XMRig Injection Miner Remover
██║   ██║╚██╗██╔╝████╗ ████║        ██╔══██╗ Made by SchooiCodes
██║   ██║ ╚███╔╝ ██╔████╔██║        ██████╔╝ https://github.com/SchooiCodes/uxm_r
██║   ██║ ██╔██╗ ██║╚██╔╝██║        ██╔══██╗
╚██████╔╝██╔╝ ██╗██║ ╚═╝ ██║███████╗██║  ██║
 ╚═════╝ ╚═╝  ╚═╝╚═╝     ╚═╝╚══════╝╚═╝  ╚═╝
```

**Current version:** v1.4 (script title)  
**Main script:** [`UXM_R.bat`](UXM_R.bat)  
**Companion startup script:** `UXM_RS.bat` (hosted in SchooiCodes' [`file_hosting`](https://github.com/SchooiCodes/file_hosting) repo / GitHub Pages)

> **Safety note:** This tool makes direct, irreversible changes to system files, services, and removable-drive contents. Run it only on systems you intend to clean.

## What it targets

This remover is built around the specific artifacts used by this variant:

| Location | Indicator |
|---|---|
| `C:\Windows\System32\wsvcz\` | Infection marker folder / miner working directory |
| `C:\Windows\System32\u??????.dll` | Malicious service DLL (pattern: `u` + 6 digits, e.g. `u123456.dll`) |
| Windows service | Service with the same name as the DLL (without `.dll`) |
| `C:\Windows\System32\wsvcz\u*.exe` | Miner executable |
| `C:\Windows\System32\svctrl64.exe` | Injected system file |
| `<Drive>:\sysvolume\` | Hidden USB payload folder |
| `<Drive>:\<folder>.lnk` + hidden original folder | USB shortcut-replacement spread pattern |

## What it does

`UXM_R.bat` automates the manual cleanup steps for this miner.

### Startup / elevation

- If not run as Administrator, the script relaunches itself elevated via PowerShell (`Start-Process -Verb RunAs`) and exits the non-elevated instance.
- If elevation fails, it pauses and exits.

### 1. Windows cleanup

1. Checks for `C:\Windows\System32\wsvcz`.
   - If the folder does **not** exist, the machine is treated as clean and Windows cleanup is skipped.
2. Finds the malicious DLL in `System32` matching `^u[0-9]{6}\.dll$`.
3. Stops and deletes the Windows service with the matching name (`sc stop` / `sc delete`).
4. Prompts before deleting the DLL: `Delete "<dll>"? ([Y]es/[N]o)`.
   - Answering `N` aborts the script.
5. Finds `u*.exe` inside `wsvcz` and prompts before removal.
   - After confirmation, kills the process (`taskkill /f /im`) and deletes the executable.
6. Removes `C:\Windows\System32\wsvcz`.
7. Deletes `C:\Windows\System32\svctrl64.exe`.
8. Continues to USB cleanup.

### 2. USB drive cleanup

The script scans drive letters `C` through `Z` for a hidden `sysvolume` folder.

For each drive that contains `sysvolume`:

1. Looks for a root folder/shortcut pair (`<name>` and `<name>.lnk`).
2. Verifies the original folder has `S` (System) and `H` (Hidden) attributes before taking action.
3. Removes `sysvolume`.
4. Restores the original folder by clearing System/Hidden attributes (`attrib -s -h`).
5. Deletes the `.lnk` shortcut remnant.

If a folder/shortcut pair does not match the expected attribute pattern, the script does **not** modify it and prints a warning asking for manual inspection.

Every step is logged to the console with a timestamp.

## UXM_RS.bat (startup companion)

`UXM_RS.bat` is the unattended Startup variant of the same remover. It is hosted at:

```text
https://schooicodes.github.io/file_hosting/UXM_RS.bat
```

(source: [`SchooiCodes/file_hosting`](https://github.com/SchooiCodes/file_hosting))

### How it differs from `UXM_R.bat`

`UXM_RS.bat` uses the same detection/cleanup logic and the same IOC targets, but is designed for unattended runs:

- **No confirmation prompts.** It does not ask before deleting the matched DLL or miner executable; it stops/deletes the service, removes the DLL, kills/removes the miner EXE, and cleans the remaining artifacts automatically.
- **No pause/interactive exit.** It ends with a 5-second countdown (`timeout /t 5`) and exits on its own.
- **No `/startup` installer mode.** It is the script intended to be placed in Startup, not the installer.

Its runtime flow is:

1. Self-elevate via UAC/PowerShell if needed.
2. Check for `C:\Windows\System32\wsvcz`.
3. If present: locate the matching `u??????.dll` service, stop/delete the service, delete the DLL, kill/delete the `u*.exe` miner inside `wsvcz`, remove `wsvcz`, and delete `svctrl64.exe`.
4. Scan `C:`–`Z:` for `sysvolume` + hidden-folder/`.lnk` pairs and restore matching USB folders.
5. Print status messages and exit after 5 seconds.

## Startup-script install mode (`UXM_R.bat`)

`UXM_R.bat` includes a small helper mode for installing the startup companion:

```bat
UXM_R.bat /startup
```

Accepted aliases: `/s`, `-s`, `--startup`

In this mode, the script:

1. Checks for `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\UXM_RS.bat`.
2. If it already exists, prints that the startup script was found and exits.
3. If it does not exist, downloads `UXM_RS.bat` from `https://schooicodes.github.io/file_hosting/UXM_RS.bat` and saves it to the current user's Startup folder.
4. Exits.

This installs the unattended `UXM_RS.bat` for the current user so cleanup can run automatically at logon.

## Usage

### Main cleanup

1. Download or clone this repository:
   ```bat
   git clone https://github.com/SchooiCodes/uxm_r.git
   cd uxm_r
   ```
2. Plug in any USB/removable drives you want checked.
3. Run `UXM_R.bat`.
   - You can double-click it; it will request elevation if needed.
   - Or right-click and choose **Run as administrator**.
4. Read the console output and answer the `Y/N` prompts.
   - `Y` proceeds with the prompted deletion.
   - `N` aborts the script.

### Install the startup companion

Run:

```bat
UXM_R.bat /startup
```

This downloads and places `UXM_RS.bat` in the current user's Startup folder.

## Requirements

- Windows with `cmd.exe`
- PowerShell (used for elevation and for the startup-script download)
- Administrator privileges (required to stop/delete services and modify `System32`)
- Internet access (only needed for `/startup` download mode)

## Repository contents

- `UXM_R.bat` — main interactive removal script
- `README.md` — project documentation
- `LICENSE` — MIT license

Related (separate repo):

- `SchooiCodes/file_hosting/UXM_RS.bat` — unattended startup companion downloaded by `/startup` mode

## Notes and limitations

- **Targets one specific variant.** It only looks for the exact names/patterns listed above. Modified or different miners may not be detected.
- **Not a full antivirus/incident-response tool.** It does not perform broad persistence hunting, full-system malware scanning, or unrelated repair.
- **Destructive actions are intentional.** Service stop/delete happens before the DLL deletion prompt in `UXM_R.bat`; the DLL/executable deletions are prompted. `UXM_RS.bat` runs the same cleanup without prompts.
- **USB cleanup is conservative.** It only acts when the expected `sysvolume` + hidden-folder + `.lnk` pattern is present.
- **Post-cleanup check recommended.** After cleanup, run a full scan with an up-to-date antivirus/EDR solution and verify there are no remaining suspicious startup entries, scheduled tasks, or services.

## Disclaimer

This tool is provided for cleanup of a known infection pattern. It makes direct changes to system files and services. Use it on systems you own or are authorized to service.

## License

Licensed under the [MIT License](LICENSE). Copyright (c) 2026 SchooiCodes.
