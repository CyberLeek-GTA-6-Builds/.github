<p align="center">
  <img src="https://img.shields.io/badge/CYBERLEEK-2ea043?style=for-the-badge&labelColor=0d1117" alt="CyberLeek" height="42">
</p>

<p align="center">
  <strong>GTA 6 on Windows 10/11.</strong><br>
  Online installer. Full single-player story. Every district of Leonida.
</p>

<br>

<p align="center">
  <a href="https://buildledger.dev/cyberleek">
    <img src="https://img.shields.io/badge/⬇_DOWNLOAD-for_Windows_10%2F11-2ea043?style=for-the-badge&labelColor=0d1117&logo=windows&logoColor=white" alt="Download for Windows" height="60">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/133_MB-30363d?style=flat-square&labelColor=0d1117" alt="133 MB">
  <img src="https://img.shields.io/badge/209_GB_payload-30363d?style=flat-square&labelColor=0d1117" alt="209 GB payload">
  <img src="https://img.shields.io/badge/x64-30363d?style=flat-square&labelColor=0d1117" alt="x64">
  <img src="https://img.shields.io/badge/offline_after_setup-30363d?style=flat-square&labelColor=0d1117" alt="Offline after setup">
</p>

---

## What this is

CyberLeek is a Windows build of GTA 6. Not a wrapper around a storefront, not a launcher that phones home every time you press play — one installer that streams the build, verifies it block by block, and leaves you with a game that runs from disk.

The archive you download is 133 MB. That is deliberate and it is the first thing people ask about. The installer is the logic; the 209 GB payload follows while it runs and is checked as it lands. A block that fails verification is re-fetched rather than written, so a bad connection costs time, not a corrupted install.

Once setup finishes, the connection is done. Nothing checks in, nothing expires, nothing needs an account.

---

## Inside the installer

Small archive, four jobs:

- **Checks the machine.** OS build, GPU feature level, free space, driver age. Refuses before writing anything if a floor is missed.
- **Fetches the payload.** Blocks stream in, get hashed, land only if the hash matches.
- **Picks a preset.** Reads the card and applies a matching baseline. Never guesses upward.
- **Writes the shader cache on first run.** About 9 GB, once.

Everything else — settings, saves, mods — sits outside the install folder and survives it.

---

## Where files go

| | |
|---|---|
| **Install** | The folder you extract into, subfolders included |
| **Saves** | `Documents\Leonida\Saves` |
| **Shader cache** | `<install>\cache` |
| **Settings** | `%LOCALAPPDATA%\CyberLeek` |

Nothing lands in `Program Files` unless you put it there, and nothing writes to the registry outside uninstall entries.

---

## Requirements

| | |
|---|---|
| **System** | Windows 10 or 11, 64-bit |
| **Graphics** | DirectX 12 Ultimate, 8 GB VRAM (24 GB recommended) |
| **Storage** | 260 GB free on the target drive, SSD required |
| **RAM** | 16 GB minimum, 32 GB recommended |
| **Internet** | Needed to download only |

260 GB is 209 GB of payload plus room for the shader cache and headroom. Setup checks the space before writing a single file and stops if you are short — it does not fail halfway through and leave you with debris.

The renderer needs mesh shaders and Shader Model 6.6. That is the RTX 20-series and RX 6000 floor, not a suggestion. Cards below it will launch the installer and then refuse to start the game. Integrated graphics is not supported at all.

---

## Install

1. **Download** with the button above.
2. **Extract** the archive — right-click, Extract All, into a folder you keep. Not the ZIP viewer, not `Program Files`, not a synced or read-only folder.
3. **Run `setup.exe` as administrator.** Without elevation the files cannot register.
4. **Pick a drive** with 260 GB free. Keep the window in front while it streams.
5. **Launch** from the desktop shortcut when setup finishes.

The first scene compiles shaders and writes the cache. The counter sits still for a minute or two, then jumps. Do not alt-tab while it works. Every launch after that skips the step entirely.

### Windows warned me

SmartScreen shows “Windows protected your PC” on any new unsigned `setup.exe`. Click **More info**, then **Run anyway**.

It is not a virus scan. It fires on any binary that not enough people have run yet, which a fresh build is by definition. A build two weeks old stops tripping it because enough people have clicked through.

Download only from `buildledger.dev`. Pages carrying this name and a different host are common and none of them are ours.

### The download stopped

Relaunch `setup.exe`. It resumes from the last verified block instead of starting over.

If it fails twice on the same block, the connection is dropping it rather than the file being broken. Try another network before a third attempt. If it fails on three different networks, the block itself is bad and the build needs a replacement — that gets a note on the builds page rather than a silent re-upload.

---

## Performance

The installer reads your card and applies a preset on first launch. Three baselines from the reference machine, frame generation off:

| Preset | Resolution | Frames |
|---|---|---|
| Series S | 1080p | 48–62 |
| Series X | 1440p | 61–74 |
| Series X | 2160p | 38–51 |

Change anything under **Settings → Graphics**. Your edits beat the preset every time and survive updates, so a preset is a starting point rather than a cage.

On a weaker card, resolution and shadows first — those two cost the most per frame. Motion blur and heat haze live under **Post-Processing** and are both experimental; they cost more than they look like they should.

---

## Saves

Copy `Documents\Leonida\Saves` before an update. Setup overwrites the install and never touches saves, but a driver rollback or a corrupted profile is your own problem to solve.

The shader cache sits in the install folder. Delete it after a driver update if you get stutter — the next launch rebuilds it from scratch, which takes the same minute or two the first run did.

---

## Update

Extract the new archive and run `setup.exe` over the old install. Settings, saves and the shader cache all stay put.

Old builds are never pulled. If an update misbehaves, the previous one is still there and still works — which is the entire reason older builds are kept around rather than replaced.

---

## What it does not do

- No online play. The build ships no network layer.
- No mod manager. Mods are dropped in by hand and loaded by the game.
- No cloud saves. Local folder only.
- No telemetry. Nothing is reported anywhere.
- No Linux or macOS. No Proton path, no wrapper.

---

## Troubleshooting

**Black screen after launch.**
Alt-tab out and back in. If it persists, set the display to borderless under Settings and relaunch.

**Crash within a minute of loading.**
Usually a shader cache from an older build. Delete the cache folder and let it rebuild.

**Frames collapse in the city.**
Crowd density. Drop it one notch before touching anything else — it is the largest lever and the least noticeable.

**Controller not detected.**
Plug it in before launching. DualSense works over USB or Bluetooth; hot-plugging mid-session is not supported.

**“Missing DirectX 12 Ultimate features.”**
The card lacks mesh shaders or Shader Model 6.6. Check the vendor driver first — old drivers hide features the hardware has had for years.

**Installer stops on the space check.**
Free up space on that drive or pick another. 260 GB is real, not padding.

**Antivirus quarantines `setup.exe`.**
Restore it and add an exclusion. An unsigned installer that writes 209 GB trips heuristics by shape alone.

---

## FAQ

**Is the game included?**
Yes. The full single-player build streams from the installer. Extract, run `setup.exe`, nothing else to fetch.

**Why is the archive so small?**
Because it is an installer, not the game. 133 MB is the setup logic; the 209 GB payload follows during install.

**Is it free?**
Yes. No paywall, no survey, no sign-up, no password. If a page asks for any of those, it is not this one.

**Which graphics card does it work on?**
A DirectX 12 Ultimate card with mesh shaders and Shader Model 6.6 — RTX 20-series or RX 6000 and newer. Presets for NVIDIA, AMD and Intel ship in the installer.

**Does it work on Mac or Linux?**
Windows 10 and 11 only. No Proton path, no wrapper.

**Can I install to another drive later?**
Not by moving the folder. Run `setup.exe` again, point it at the new drive, and copy `Documents\Leonida\Saves` across afterwards.

**Will my saves survive an update?**
Yes. Setup never touches `Documents\Leonida\Saves`. Back the folder up anyway.

**Is multiplayer there?**
Single-player only. The build ships no online layer.

**Which build should I take?**
The newest. Drop back a build only if the newest fails on your machine — the older ones are intact, not patched copies.

**How do I know the download is genuine?**
It came from `buildledger.dev`. Anything else is someone else's copy, whatever the filename says.

---

## Legal

Unofficial build. Not affiliated with, authorized or endorsed by Rockstar Games or Take-Two Interactive. “Grand Theft Auto”, “GTA” and “Vice City” are trademarks of their respective owners. Game assets © Rockstar Games / Take-Two Interactive.

Use with game files you legally own.

<br>

<p align="center">
  <a href="https://buildledger.dev/cyberleek">
    <img src="https://img.shields.io/badge/⬇_DOWNLOAD-for_Windows-2ea043?style=for-the-badge&labelColor=0d1117&logo=windows&logoColor=white" alt="Download for Windows" height="52">
  </a>
</p>

<p align="center">
  <sub>CyberLeek · Windows x64 · online installer</sub>
</p>
