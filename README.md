# Projector cleanup notes: E Gate Atom 4X (EO9022), Android 12

My notes from debloating an E Gate Atom 4X projector and replacing its home screen with the
[Clean Your TV](https://github.com/Gathin23/cleanyourtv) launcher, so I can undo or redo it later.
Everything was done over network ADB from a Windows PC, with the repo's own tools. Nothing was rooted or flashed,
and nothing was uninstalled.

| File | What it is |
|---|---|
| `lists/debloat.txt` | The 7 packages disabled |
| `lists/stock-launcher.txt` | The stock Zeasn launcher, disabled once the new launcher was installed |
| `launcher-config.patch` | My changes to the launcher's `config.xml` (dock, apps, labels) |

## The projector

- E Gate Atom 4X, model EO9022 ("ZUI Smart projection"), firmware V1.0.0.2 (2025-10-09).
- Android 12 (SDK 31), 1 GB RAM, 1920x1080 at density 240.
- Board: Newlink LT6XX, HiSilicon Hi3751V553 ("bigfish"), `userdebug` build.
- Stock home screen: Zeasn "Whale" (`com.zeasn.whale.saas`).
- ADB listens on port 5555 out of the box, with **no authorisation prompt** (`ro.adb.secure` empty): anyone on
  the same Wi-Fi can get a shell. There is no Developer options menu.

## What I changed

1. Backed up package lists, getprop and all settings (kept offline, not in this repo).
2. Disabled 7 packages (`lists/debloat.txt`). I kept every streaming app, TCL MovieArk, phone mirroring
   (`com.newlink.cast`), Bluetooth speaker mode, the ijkplayer video player, keystone and autofocus, input sources,
   every HiSilicon package, the factory and test apps (never opened) and the firmware updater.
3. Built and installed the Clean Your TV launcher (`com.gathin.tvhome`, shown as "Home").
4. Disabled the Zeasn launcher (`lists/stock-launcher.txt`). This is what makes the Home button work (see below).
5. Theme `scenes` (illustrated landscapes, a new one every hour).
6. Closed network ADB (`settings put global adb_enabled 0`), restarted, and checked the port refuses connections.

## Things specific to this projector

- **Home button:** `com.newlink.nlprovision` (priority 29, persistent: never disable it) catches the Home
  key and opens the launcher saved in its own settings. `cmd package set-home-activity` prints Success
  and changes nothing. With Zeasn disabled, it falls back to the new launcher: Home, boot and holding volume all work.
- The launcher's Home-key helper (`-HomeKeyService`) also makes Home work, but on this firmware it turns
  a held volume button into single steps, and the firmware switches it off at every boot. Not used.
- Settings has no visible launcher picker. It does have a hidden ADB switch behind a password.
- Netflix and JioHotstar from Play here are the phone versions (no TV entry), so the launcher needs them in
  `library_apps` and `dock_apps` (`com.netflix.mediaclient`, `in.startv.hotstar`).
- Never try hidden remote key sequences: on these boards they open keystone, focus or factory calibration screens.
- Screenshots come out tilted, because the keystone correction is applied to the picture itself.

## Undo

**Without a PC:** a factory reset from the projector's Settings. It re-enables everything, removes the launcher
and brings Zeasn back, but signs you out of every app. ADB was open from the factory, so it probably reopens.
**From a PC (keeps logins):** needs ADB open first. Then, in a clone of the Clean Your TV repo:

```powershell
$env:TV_HOST = "<projector ip>"
powershell -ExecutionPolicy Bypass -File tools\restore.ps1 -TvHost $env:TV_HOST <this repo>\lists\stock-launcher.txt
powershell -ExecutionPolicy Bypass -File tools\restore.ps1 -TvHost $env:TV_HOST <this repo>\lists\debloat.txt
powershell -ExecutionPolicy Bypass -File tools\theme.ps1  -TvHost $env:TV_HOST -Reset
```

## Redo from scratch

**PC (Windows):** Git, Python 3.12, JDK 17 (`winget install --id EclipseAdoptium.Temurin.17.JDK -e`) and the
Android "command line tools only" zip, unzipped to `%LOCALAPPDATA%\Android\Sdk\cmdline-tools\latest\`.

- **New Android CLI:** `sdkmanager` now hands off to the new `android` CLI, which writes packages with `/`:
  `android.exe sdk install --no-metrics platform-tools "platforms/android-34" "build-tools/34.0.0"`.
- **If the Gradle wrapper times out** downloading `gradle-8.9-bin.zip` (Java couldn't reach some GitHub
  addresses on my connection): download it with `curl.exe -L`, check its SHA-256 against
  `distributionSha256Sum` in `gradle-wrapper.properties`, and put it in
  `%USERPROFILE%\.gradle\wrapper\dists\gradle-8.9-bin\<hash>\` (the folder the wrapper made, without its `.part` file).

**Find the projector:** ping every address in your subnet once, then look for its MAC in `arp -a`
(it does not answer ping itself). Check with `Test-NetConnection <ip> -Port 5555`.

**Then, from the Clean Your TV repo, with `$env:TV_HOST` set:**

```powershell
tools\venv\Scripts\python.exe -I tools\tv.py --probe                       # back up before changing anything
powershell -ExecutionPolicy Bypass -File tools\disable.ps1 -TvHost $env:TV_HOST <this repo>\lists\debloat.txt
git apply --unidiff-zero <this repo>\launcher-config.patch                  # or make the edits by hand
powershell -ExecutionPolicy Bypass -File launcher\build-and-install.ps1 -TvHost $env:TV_HOST -StockLauncher none
#   ends with "Home resolves to 'com.newlink.nlprovision'" after installing: expected on this projector
powershell -ExecutionPolicy Bypass -File tools\disable.ps1 -TvHost $env:TV_HOST <this repo>\lists\stock-launcher.txt
powershell -ExecutionPolicy Bypass -File tools\theme.ps1 -TvHost $env:TV_HOST themes\scenes
# restart; check Home, Back, holding volume, voice in YouTube, keystone and focus; then close ADB:
tools\venv\Scripts\python.exe -I tools\tv.py "settings put global adb_enabled 0"
tools\venv\Scripts\python.exe -I tools\adb-closed.py <projector ip>         # must say the connection was refused
```

The patch was made against the `oneplus-home-cleanup` branch of my copy of the launcher repo. On another
version, make the same edits by hand:

- `dock_apps`: YouTube, Netflix, Crunchyroll, Prime Video, JioHotstar.
- `library_apps`: `com.netflix.mediaclient`, `in.startv.hotstar`.
- `dock_taglines`: empty, so the dock shows app names.
- `cricket_follow`: empty.
- Netflix logo and glow for `com.netflix.mediaclient`.
- `weather_latitude` / `weather_longitude`: set to your own city.
