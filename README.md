# Counter-Strike: Global Offensive for PlayStation 4

**CS:GO, running natively on PlayStation 4.**

Counter-Strike: Global Offensive never had a native PlayStation 4 version. This one is not an emulator and not a stream: it is the Source engine and Valve's own game code, running on the PS4's CPU and GPU, with your DualShock 4 in hand. de_dust2, from one app on your home screen.

> 🧪 **Early release.** This port has not been through full testing. Expect bugs: crashes, graphical glitches, a mode that misbehaves. Reports help a lot (see *Contact* below).

---

## ⚡ What You Get

* **The real game.** Valve's menus, Panorama UI, maps and loading, the way they play on PC.
* **Offline matches with bots** on the maps that ship with the game.
* **A controller layout made for a shooter.** Radial dead zones, a response curve and turn acceleration for the right stick. Gyro aiming with the DualShock 4.
* **Your settings, on the console.** The gear in the main menu opens the port's Options: sticks, gyro, rumble, frame rate, sound, crosshair.
* **Your name.** Typed with the console's own on-screen keyboard.

The PC controls, mapped to the pad:

* Left stick moves, right stick looks. Tilt the left stick lightly to walk.
* **R2** fires, **L2** or **Circle** crouches, **L1** or **Cross** jumps.
* **R1** cycles weapons, **R3** is the knife, **L3** is secondary fire / scope.
* **D-pad** picks weapons: up primary, right pistol, left grenades, down C4.
* **Square** reloads; hold it to use. **Triangle** switches to the last weapon; hold it to inspect.
* Touchpad: left half shows the scoreboard, right half opens the buy menu.

---

## ⚠️ Read Before Installing: No Game Content Included

The PKG contains **only** the port's launcher, fonts, and the home-screen icon.
* **No game content** (maps, models, textures, sounds, Valve libraries) is included.
* You **must** use your own files from **Counter-Strike: Global Offensive** on Steam. The game is free: add it to your Steam library if it is not there yet.

This port runs CS:GO **1.38.8.1**, the last Source 1 build. Steam now lists that game as its own app, separate from Counter-Strike 2.

---

## 🚀 Installation

You need: a PS4 with **GoldHEN**, a Windows PC or a Mac, a Steam account, and about **40 GB** free on the computer (the download is about 33 GB).

### The easy way: the installer (recommended)

1. From the **Releases** section of this repository download `SourceEngCSGOValve.pkg` and the installer for your computer:
   `CSGO-PS4-Installer-Windows.exe` or `CSGO-PS4-Installer-Mac.zip`.
2. Install the PKG on the PS4 with GoldHEN: **Settings → Debug Settings → Game → Package Installer**.
3. On the PS4, turn on the GoldHEN **FTP server** (GoldHEN menu → Server Settings → FTP).
4. Run the installer on your computer and answer its questions. It:
   * finds your PS4 on the network by itself;
   * downloads CS:GO with **SteamCMD**, Valve's official command-line Steam client.
     You type your Steam password and Steam Guard code into SteamCMD itself: the installer never sees or keeps them;
   * checks that the files are CS:GO 1.38.8.1 and uploads them to the PS4, then the port's runtime files.
     If something breaks off, run it again: it continues where it stopped.
5. Start **CS GO** on the PS4.

The upload over Wi-Fi takes a long time. The next time the installer remembers your answers (never your password). Saves already on the console are left alone.

> **Windows:** SmartScreen may say *"Windows protected your PC"*, because the installer is not signed. Click
> **More info → Run anyway**.
>
> **Mac (Apple Silicon):** unzip, then right-click the file → **Open** → **Open**. If macOS still blocks it:
> System Settings → Privacy & Security → **Open Anyway**. SteamCMD needs Rosetta; the installer tells you if it is
> missing. On an Intel Mac, or if you prefer, run `installer/install_mac.command` from this repository (needs Python 3).

### The manual way

You can do the same by hand.

In the end the console must have this:

```
/data/csgo/bin          ← CS:GO Linux libraries
/data/csgo/csgo         ← maps, models, sounds, game libraries
/data/csgo/platform     ← CS:GO
/data/csgo/chrome.pak   ← CS:GO
```

plus the port runtime from the `runtime` folder of this repository, copied on top of the same tree.

Do **not** copy a Windows install. The PS4 runs the Linux build.

### Step 1. Download the LINUX version of CS:GO
Steam on Windows downloads the Windows files. Use **SteamCMD**, Valve's official command-line Steam client:

1. Download SteamCMD for Windows: <https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip>
2. Unpack it to `C:\steamcmd`.
3. Open **Command Prompt** (press Win+R, type `cmd`, press Enter) and run:
   ```
   cd C:\steamcmd
   steamcmd +@sSteamCmdForcePlatformType linux +force_install_dir C:\csgo_linux +login YOUR_STEAM_LOGIN +app_update 4465480 validate +quit
   ```
   Replace `YOUR_STEAM_LOGIN` with your Steam login. SteamCMD asks for your password and, if you use it, the Steam Guard code.
4. Wait until it says `Success! App '4465480' fully installed.` In `C:\csgo_linux` you now have `bin`, `csgo`, `platform` and `chrome.pak`. `csgo\steam.inf` must say `PatchVersion=1.38.8.1`.

### Step 2. Install the PKG on the PS4
1. Download `SourceEngCSGOValve.pkg` from the **Releases** section of this repository.
2. Put it on a USB stick (FAT32 or exFAT) or send it to the console over FTP.
3. Install it with GoldHEN: **Settings → Debug Settings → Game → Package Installer**.

### Step 3. Copy the game files to the PS4
1. On the PS4, enable the GoldHEN **FTP server** (GoldHEN menu → Server Settings → FTP).
2. Find the console's IP address: **Settings → Network → View Connection Status**.
3. On the PC, open an FTP client such as [FileZilla](https://filezilla-project.org/) and connect:
   * Host: the PS4's IP address
   * Port: `2121`
   * No user name or password.
4. Go to `/data/` and create a folder named **`csgo`**.
5. Upload `bin`, `csgo`, `platform` and `chrome.pak` from `C:\csgo_linux` into `/data/csgo/`.
6. Upload the contents of this repository's `runtime` folder into `/data/csgo/` as well, keeping the same paths (`bin/linux64/…`, `csgo/cfg/ps4pad.cfg`, `.sourceeng-runtime/…`).

   This is tens of gigabytes. Wait until FileZilla reports that every transfer finished.

If an earlier install put the files in `/data/csgo_13873`, move that folder to `/data/csgo`, or run the installer again.

**Prefer USB?** FTP is not required: the game only needs the files in `/data/csgo/`, however they get there.
Copy them to a USB stick (FAT32 or exFAT), plug it into the PS4 and use a homebrew file manager (for example
Itemzflow) to copy them from `/mnt/usb0/` into `/data/csgo/`, keeping the same folder names. The game cannot
run straight from the USB stick. The installer from *The easy way* always uploads over FTP.

### Step 4. Play
1. Start **CS GO** from the PS4 home screen.
2. Open Play, pick a map, and start a match with bots.

### Something went wrong?

| What you see | What to do |
|---|---|
| The game starts and then stops | The copy is incomplete, or `steam.inf` is not 1.38.8.1. Run the installer again. |
| *"missing … .vpk"* from the installer | The SteamCMD download did not finish. Run the installer again. |
| *"need the Linux version of CS:GO"* | Steam downloaded the Windows files. Repeat Step 1 with `+@sSteamCmdForcePlatformType linux`. |
| The installer cannot find the PS4 | Turn on GoldHEN FTP, and keep the PC and the PS4 on the same network. |
| SteamCMD says *No subscription* | Add CS:GO to this Steam library (it is free), then run the installer again. |

---

## 🛠️ Status & Compatibility

* **PlayStation 4 Slim (GoldHEN):** tested.
* **Other consoles (original PS4, PS4 Pro, PS5):** not tested. It may work, but nobody has tried yet. If you run it on one of them, please let me know how it went.
* **Known issues:** this is an early release. Some maps can drop below 60 fps, and there are graphical glitches on some materials. Official matchmaking is not available. Community server browsing is unfinished. Co-op Strike workshop maps are not part of the Steam download.

The other Source games live in their own apps: [Orange Box SP for PS4](https://github.com/sausage88/OrangeBox-PS4), [Counter-Strike: Source for PS4](https://github.com/sausage88/CSS-PS4) and [Portal 2 for PS4](https://github.com/sausage88/PORTAL2-PS4).

---

## 🗺️ Roadmap

What we want to work on next. These are directions, not promises or dates.

* **Stability and graphics.** Fewer crashes, fewer material glitches, steadier frame rate on busy maps.
* **Community servers.**
* **Trophies** for the game's achievements.
* **More hardware.** Testing on the original PS4, PS4 Pro and PS5; 4K output on PS4 Pro and PS5.
* **Keyboard and mouse** support.

---

## ✉️ Contact
Questions, bug reports, results on other consoles: **apsausage@gmail.com**

---

## ⚖️ Disclaimer
This is a non-commercial fan project. It is not affiliated with, endorsed by, or connected to Valve Corporation or Sony Interactive Entertainment. Counter-Strike, Counter-Strike: Global Offensive and Steam are trademarks of Valve Corporation. PlayStation is a trademark of Sony Interactive Entertainment.

---

## Support the Project ☕
If you appreciate my work and want to support the development of this port and future homebrew projects for the PlayStation scene, feel free to drop a donation! It is completely optional but highly appreciated.

* USDT (Network: TRC-20): `TTWDNBNeMJmLyzf5CxhUqrgQynZDgAUZCz`
* Bitcoin (Network: BTC): `1NbMq2pqSR8zdFpLB4H4nQXbxPwzZctaVL`
* Ethereum (Network: ERC-20): `0x93cd7ebc2204a59d6ddd14870470b9069d3666ad`
* Litecoin (Network: LTC): `LN4L3zbrkmGyGKJjG97oWwQXq8ojZSWJAC`

Thank you for supporting the PlayStation Homebrew community! 🎮
