# The Lost Claim — Playtest Download

This is the download page for the **The Lost Claim** playtest. There is no source code here, only the game files.

> **You need a tester key to play.** Sign up at **[thelostclaim.com/playtest](https://thelostclaim.com/playtest)**. Your key is on your tester page.

### ⬇️ [Download the latest playtest](https://github.com/itschaoticdev/the-lost-claim-download/releases/latest)

---

## Contents

1. [Can my PC run it?](#1-can-my-pc-run-it)
2. [Download](#2-download)
3. [Unzip](#3-unzip)
4. [Start the game](#4-start-the-game)
5. [Updates and keeping your claim](#5-updates-and-keeping-your-claim)
6. [Playing with friends (co-op)](#6-playing-with-friends-co-op)
7. [Basic controls](#7-basic-controls)
8. [Problems and fixes](#8-problems-and-fixes)
9. [Reporting bugs and getting help](#9-reporting-bugs-and-getting-help)

---

## 1. Can my PC run it?

| | Minimum |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Processor | 6 cores |
| Memory (RAM) | 16 GB |
| Graphics card | 6 GB of video memory, DirectX 12 |
| Free disk space | About **18 GB**: 8.4 GB for the download plus 8.8 GB for the game. You can delete the download once the game is unzipped. |
| Other | Steam running, only if you want to play co-op |

The game runs on PCs below this, but it may be slow or close while the map loads.

## 2. Download

1. Open the **[latest release](https://github.com/itschaoticdev/the-lost-claim-download/releases/latest)**.
2. Under **Assets**, download **every part**: `TheLostClaim_Playtest39.zip.001`, `.002`, `.003`, `.004` and `.005`.
3. Put all the parts **in the same folder**, for example `Downloads`.

GitHub slow or blocked where you are? Your tester page at thelostclaim.com has a slower mirror that gives you the whole game as **one** `.zip` file.

## 3. Unzip

The game comes in parts, so you need **[WinRAR](https://www.win-rar.com/download.html)** (free). Windows' own zip tool **can't** join the parts and gives you a broken game.

1. Install WinRAR. It may pop up a box asking you to buy it: just close it. **You do NOT need to pay anything.**
2. Right-click **`TheLostClaim_Playtest39.zip.001`** > **WinRAR** > **Extract files...** (on Windows 11, click **Show more options** first).
3. Pick a folder like **`C:\Games\TheLostClaim`** and click **OK**. WinRAR joins all the parts by itself.

Don't unzip to the **Desktop** or a **OneDrive** folder. OneDrive can lock or remove game files while it syncs.

*Got the one-file `.zip` from the mirror?* Right-click it > **Extract All...**. You don't need WinRAR for that one.

**WinRAR shows an error?** (*"Unexpected end of archive"*, *"The archive is either in unknown format or damaged"*, *"Cannot find volume"* or *"Checksum error"*) One of the parts is missing or didn't finish downloading:

- All five parts must be in the **same folder**, named exactly `TheLostClaim_Playtest39.zip.001` to `.005`. Downloaded a part twice? Your browser saves the second copy with **(1)** in its name. Delete the extra copies so there's one of each with the exact name.
- Check the sizes (right-click the file > **Properties** > *Size*): `.001` to `.004` are **1,992,294,400 bytes** each, `.005` is **462,676,486 bytes**. A part that's smaller didn't finish: download just that part again.
- Or skip WinRAR: get the one-file `.zip` from your tester page and right-click it > **Extract All...**.

When it's done, your game folder looks like this:

```
C:\Games\TheLostClaim\
└── Windows\
    ├── TheLostClaim.exe      <- start the game with this one
    ├── TheLostClaimGame.exe
    └── TheLostClaim\         (game data, don't move or rename)
```

## 4. Start the game

1. Open your game folder (for example `C:\Games\TheLostClaim`).
2. Open the **`Windows`** folder.
3. **Double-click `TheLostClaim.exe`**.
4. Type in your **tester key** from thelostclaim.com. You only do this once.

**Don't type `Windows\TheLostClaim.exe` into the Run box or Start search.** Windows can't find it that way and shows *"Windows cannot find 'Windows\TheLostClaim.exe'"*. Open the folder and double-click the file instead.

**Desktop shortcut:** right-click `TheLostClaim.exe` > **Show more options** > **Send to** > **Desktop (create shortcut)**. Don't move or copy the exe itself out of the folder, because it can't run without the files next to it.

**"Windows protected your PC"?** Click **More info** > **Run anyway**. Windows shows this for new programs that not many people have downloaded yet.

## 5. Updates and keeping your claim

- **Small fixes download by themselves.** When you start the game, a small window may download an update first. Let it finish.
- **New playtests** are announced on Discord. To **keep your claim**, unzip the new playtest **over your old game folder** (same folder, say yes to replacing files).
- This playtest stops working on **12 January 2027**. A new one will be out before then.

## 6. Playing with friends (co-op)

Co-op goes through **Steam**. Up to **4 players**, and everyone has to be on the same playtest.

1. Everyone starts Steam and logs in, then starts the game.
2. The host presses **Esc** > **Co-op** > **Invite on Steam**.
3. The friend accepts the invite inside the game (**Shift+Tab** opens Steam).

For now Steam shows the game as **"Spacewar"**. That's normal.

## 7. Basic controls

These are the default keys. Press **`\`** (backslash) in the game to see the controls for whatever you're doing, and change any key in **Esc** > **Controls**. Gamepads work too.

| Key | What it does |
|---|---|
| **W A S D** | Move / drive |
| **E** | Get in or out, interact |
| **C** | Cab view or outside view |
| **T** | Start or stop the engine |
| **Left Alt** (hold) | Quick wheel: machine controls and tools |
| **Tab** | Get into the nearest empty machine |
| **R** | Refuel (near a fuel tank, pump or fuel truck) |
| **Backspace** (hold 2 s) | Lift a stuck or tipped machine out (costs money) |
| **M** | Map |
| **F6** | GroundOS tablet |
| **F5** | Quick save |
| **Caps Lock** (hold) | Voice chat in co-op |
| **Esc** | Pause menu: settings, co-op, report a bug |

## 8. Problems and fixes

| What happens | What to do |
|---|---|
| WinRAR error while unzipping (*"Unexpected end of archive"*, *"Checksum error"*, *"Cannot find volume"*) | A part is missing or didn't finish downloading. See [the WinRAR fix list](#3-unzip), or use the one-file `.zip` from your tester page with **Extract All...**. |
| *"Windows cannot find 'Windows\TheLostClaim.exe'"* | Don't type the path. Open the game folder > **Windows** and double-click **TheLostClaim.exe** (see [step 4](#4-start-the-game)). |
| Game closes straight away, or *"ICU data directory was not discovered"* | The game wasn't fully unzipped, or it was started from inside the zip. Delete the game folder and unzip the **.001** again with **WinRAR**, with all parts in the same folder. |
| *"VCRUNTIME140.dll was not found"* or another missing `.dll` | Install the [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe), restart the PC and try again. |
| *DirectX 12* or *shader model* error | Update your graphics driver (NVIDIA App, AMD Adrenalin or Intel) and run Windows Update. Some old or built-in laptop graphics can't run DirectX 12. |
| Antivirus removed or blocked the exe | Restore it from the antivirus quarantine and add the game folder as an exclusion. Only do this for the game you downloaded from here or from your tester page. |
| Game closes while the map is loading | Close other programs and overlays (MSI Afterburner / RivaTuner, Discord or NVIDIA overlay, Xbox Game Bar, Overwolf) and try again. The game needs about 10 GB of free RAM while it loads. |
| Very slow / low FPS | **Esc** > **Graphics & Display**: Graphics Medium or Low, and a lower resolution. On a laptop, plug in the charger and make sure the game uses the NVIDIA or AMD graphics card. |
| After a crash the game looks worse | It starts in **Safe mode** (Low graphics) after a crash. Leave it on (**Esc** > **Graphics & Display**) if the game keeps crashing without it. |
| Key not accepted | Copy the key straight from your tester page at thelostclaim.com, with no spaces. Still stuck? Open a ticket on Discord. |

## 9. Reporting bugs and getting help

- **In the game:** **Esc** > **Report a bug**. It sends us a screenshot and the game's logs, so we can see what went wrong.
- **Discord:** **[discord.thelostclaim.com](https://discord.thelostclaim.com)**. Open a ticket in **#tickets** for help, or talk to other testers.
- **Website:** [thelostclaim.com](https://thelostclaim.com)

The playtest build is locked to tester keys. Please don't share your key or re-upload the game.

© BreakNeck LLC. All rights reserved.
