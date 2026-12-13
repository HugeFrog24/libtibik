# libtibik

**English** &middot; [Deutsch](README.de.md) &middot; [Bahasa Indonesia](README.id.md) &middot; [Português (Brasil)](README.pt_BR.md) &middot; [Русский](README.ru.md) &middot; [简体中文](README.zh_CN.md)

<p align="center">
  <img src="icon.png" alt="Tibik icon" width="128">
</p>

<p align="center">
  <img src="assets/powered-by-autism.en.svg" alt="Powered by autism" height="28">
</p>

A quality-of-life mod for Sky: CotL on Android and Windows. It automates the repetitive parts. Candle farming, dye butterfly collection, world teleport, and adds in-game controls for position, energy, shouts, and chat encryption.

## <img src="assets/android.svg" alt="" height="18"> Quick start - Android

1. Install Canvas, the framework that loads Sky mods on Android:<br>
   https://github.com/skyprotocol/canvas-distribution/releases/latest
2. Download `libtibik.so` from the latest release:<br>
   https://github.com/HugeFrog24/libtibik/releases/latest
3. Open Canvas.
4. Add `libtibik.so` as a mod. Tap "Add mod".<br>
   _Don't open the `.so` with another app (notepad, gallery, archiver); only Canvas can load it._
5. Launch Sky from there.
6. Tibik appears in Canvas's mod palette once Sky is running.

## <img src="assets/windows.svg" alt="" height="18"> Windows / PC

<p align="center">
  <img src="assets/windows-unavailable.en.svg" alt="Windows temporarily unavailable" width="720">
</p>

Windows support is temporarily unavailable. The installation steps below are kept for reference only.

<details>
<summary><b>Previous installation steps (for reference only)</b></summary>

You need Sky from Steam. Sky on PC is Windows only.

There are two ways in. Pick the first one if you are not sure.

### The easy way: let the app do it

Tibik Launcher puts the mod in for you, and takes it out again later.

1. Go to the latest release:<br>
   https://github.com/HugeFrog24/libtibik/releases/latest
2. Download the file whose name starts with `Tibik-Launcher-Setup`.
3. Open the file you just downloaded.<br>
   Windows may show a blue window saying **Windows protected your PC**. Click
   **More info**, then **Run anyway**. Windows says that because the app is new,
   not because something is wrong.
4. It sets itself up and opens. Windows does not ask you for permission.
5. It looks for your Sky folder by itself. If it cannot find it, open
   **Settings** and choose the folder yourself.
6. If a yellow bar says *Sky can't use mods yet*, click **Set up**. Read what it
   tells you, then click **Set up** again.
7. On the Tibik card, click **Install**. Read what it tells you, then click
   **Add**.
8. Start Sky from Steam, the way you always do.
9. Tibik appears once you are in the game.

To take it out later, open the app and click **Remove** on the Tibik card. You
do not need these instructions again.

### What this changes on your computer

This puts a file called `winhttp.dll` next to the game. Windows opens that file
when Sky starts. That is how the mod gets in.

Some antivirus programs do not like this. Yours may delete the file, or show a
warning. That is the antivirus doing its job, not a sign that something went
wrong. You can undo everything - see below.

This is the same either way. The app just does the copying for you.

<details>
<summary><b>Or do it by hand</b></summary>

Use this if you would rather not run another app.

1. Download `Tibik-Windows.zip` from the latest release:<br>
   https://github.com/HugeFrog24/libtibik/releases/latest
2. Close Sky if it is open.
3. Find your Sky folder. In Steam, right-click **Sky: Children of the Light**.
   Choose **Manage**, then **Browse local files**. A folder opens. `Sky.exe` is
   inside it.
4. Unzip the file you downloaded.
5. Copy everything out of the zip into that folder. Keep the smaller folders as
   they are. When you are done, your Sky folder holds these:

   ```
   Sky.exe
   winhttp.dll
   html-config.json
   htmodloader\mods\tibik\tibik.dll
   ```

6. Start Sky from Steam, the way you always do.
7. Tibik appears once you are in the game.

</details>

</details>

### Turning it off again

If you used the app, open it and click **Remove**. It does the rest.

By hand, close Sky, then delete this one file:

```
htmodloader\mods\tibik\tibik.dll
```

Sky then starts without Tibik.

Leave the rest of that folder where it is. It holds your settings, waypoints,
heart targets and music sheets. It also holds `identity.json`, which is your Tibik
sign-in on this PC. Delete that without a recovery phrase, and with no other
device still signed in, and the account cannot be brought back. You make a
recovery phrase in the mod, under "About" → "Account" → "Recovery phrase". To
start over, use "Reset settings" in the mod's "About" tab instead of deleting
files.

Do not delete the `htmodloader` folder either. The folder above is inside it.

`winhttp.dll` and `html-config.json` are the mod loader. It runs Tibik and
nothing else, so you can delete those two as well if you want the loader gone
too.

## Languages

**We speak your language!**

<!-- coverage:start -->
| Language | Coverage | Translator |
| --- | --- | --- |
| 🇺🇸 English | 100% (1665/1665) | [HugeFrog24](https://github.com/HugeFrog24) |
| 🇮🇩 Bahasa Indonesia | 99% (1664/1665) | - |
| 🇧🇷 Português (Brasil) | 99% (1658/1665) | Zixzto |
| 🇻🇳 Tiếng Việt | 99% (1664/1665) | [vulogah](https://github.com/vulogah), HugeFrog24 |
| 🇨🇳 简体中文 | 98% (1632/1665) | ciyun415, zzj123 |
| 🇩🇪 Deutsch | 95% (1575/1665) | [HugeFrog24](https://github.com/HugeFrog24) |
| 🇷🇺 Русский | 95% (1575/1665) | [HugeFrog24](https://github.com/HugeFrog24) |
| 🇬🇪 ქართული | 92% (1534/1665) | [HugeFrog24](https://github.com/HugeFrog24) |
<!-- coverage:end -->

**To switch languages:**<br>
Open the "About" tab → scroll to Language → Manage translation packs.

**Contributing a translation:**<br>
Grab the strings template → translate → test locally (import from device) → open a PR (pull request). Once merged, it ships to everyone via the in-game language manager.

New to pull requests? See GitHub's [guide](https://docs.github.com/en/pull-requests).

## Roadmap

| Status | Feature                       | What it does                                                                                                                       |
| ------ | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| ⏳     | Friend actions with strangers | Offer hugs, high fives and other friendship actions to players you are not friends with. These already work with existing friends |

## Bugs and suggestions

Found a bug or have a suggestion? [Open an issue](https://github.com/HugeFrog24/libtibik/issues). For a bug, describe what happened and what you expected, and include:

- Device model
- Sky version
- Screenshots (if applicable)

**A screenshot can help find your log.** Open Tibik's **Log → Share** and send a screenshot showing the whole **diagnostic halo**, the square ring of coloured dots. If it is already visible around your menu icon, you can include it in a screenshot of the problem instead.

<p align="center">
  <img src="assets/diagnostics/halo-example.png" alt="Example diagnostic halo: four square rings of coloured dots around the Tibik icon" width="240">
</p>

*Illustration only - invented device and run IDs. Send a screenshot from your own Tibik.*

The halo identifies your Tibik installation and current run, so the developer can look for its uploaded log. It contains no password. If the halo is unavailable or a log file is requested, use **Log → Share → Save to device / Send file**, or **Log → Copy log**.
