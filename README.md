# The Lost Claim — Playtest Download

This is the install and help guide for the **The Lost Claim** playtest. There is no source code or game files here: the game downloads from thelostclaim.com with your tester key.

> **You need a tester key to play.** Sign up at **[thelostclaim.com/playtest](https://thelostclaim.com/playtest)**. Your key is on your tester page.

### ⬇️ [Download the latest playtest](https://thelostclaim.com/api/playtest/download)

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
| Free disk space | About **18 GB**: 9 GB for the download plus about the same again for the game. You can delete the download once the game is unzipped. |
| Other | Steam running, only if you want to play co-op |

The game runs on PCs below this, but it may be slow or close while the map loads.

## 2. Download

1. Open the **[download page](https://thelostclaim.com/api/playtest/download)** (the **Download the game** button on your tester page goes there too).
2. Type your **tester key** and click **Download**.
3. You get **one** `.zip` file of about 9 GB. Let it finish before you open it.

## 3. Unzip

No WinRAR or 7-Zip needed: Windows unzips this file by itself.

1. Right-click the `.zip` > **Extract All...**
2. Pick a folder like **`C:\Games\TheLostClaim`** and click **Extract**.

Don't unzip to the **Desktop** or a **OneDrive** folder. OneDrive can lock or remove game files while it syncs.

**Extract All says the file is damaged or empty?** The download didn't finish. Download it again from the [download page](https://thelostclaim.com/api/playtest/download) and let it finish (it's about 9 GB).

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

The game is **code-signed** (publisher: Kodian Anderson). If Windows still shows **"Windows protected your PC"** (it does that for a new publisher until enough people have run it), click **More info**, check that the publisher says **Kodian Anderson**, then **Run anyway**. Publisher **"Unknown"** means it is not our file: delete it and download again from your tester page.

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
| *Extract All* says the file is damaged, or the download page says your key is unknown | The download didn't finish: get it again and let it finish. Unknown key: copy the whole key from your tester page (`GO-XXXX-XXXX-XXXX`). |
| *"Windows cannot find 'Windows\TheLostClaim.exe'"* | Don't type the path. Open the game folder > **Windows** and double-click **TheLostClaim.exe** (see [step 4](#4-start-the-game)). |
| Game closes straight away, or *"ICU data directory was not discovered"* | The game wasn't fully unzipped, or it was started from inside the zip. Delete the game folder, right-click the `.zip` > **Extract All...** again, and start the exe from the unzipped **Windows** folder. |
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
