# Silent Hill 3 Multiplayer Mod
![Banner](media/sh3mod.png)

2-player online co-op mod for Silent Hill 3 on PC. Play through the whole story together with a friend — synced puzzles, all 5 bosses, 3D item drops, manual revive, native costumes, and a bilingual launcher (English / Spanish).

> **This repository does not include any original game files.** You need your own copy of Silent Hill 3 PC.

## Download

Grab the latest **`SH3 Multiplayer Mod.zip`** from the **[Releases](../../releases)** page.

- **SHA-256:** `E071815F618E2DF1C9993A6557AF7AC077238B577BF00E082B501CDBF8AA8170`

## Screenshots

<!-- Drop your images into the media/ folder and update the filenames below -->
<!-- ![Banner](media/banner.png) -->
<!-- ![Gameplay 1](media/screen1.jpg) ![Gameplay 2](media/screen2.jpg) -->

## Requirements

- **Silent Hill 3 PC** (both players need the same game version)
- **Ultimate ASI Loader (Win32 / x86)** — `dinput8.dll` placed next to `sh3.exe`
  Download from [ThirteenAG/Ultimate-ASI-Loader releases](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases) *(pick the Win32 version, not x64)*
- **Radmin VPN**, **ZeroTier**, or **Tailscale** to play online *(the launcher detects them automatically)*, or forward ports **TCP 27830** and **UDP 27831**
- Same version of this mod on both PCs

## How to install

1. Put `dinput8.dll` (Ultimate ASI Loader Win32) next to `sh3.exe`.
2. Extract **`SH3 Multiplayer Mod.zip`** directly into your Silent Hill 3 game folder (`SH3CoopLauncher.exe` and `SH3Coop.ini` next to `sh3.exe`, and `SH3Coop.asi` inside `scripts\`).
3. Open `SH3CoopLauncher.exe`, pick your language (**EN / ES**) in the top-right corner, and check the **Diagnostics** tab to make sure everything shows `[OK]`.
4. **Host:** open a lobby, copy the `SH3C-...` invite code and send it to your friend.  
   **Client:** paste the code, join the lobby and click Ready.

## Controls

| Control | Action |
| --- | --- |
| **Inventory → Drop / Soltar** | Drop ammo or healing items on the floor in 3D |
| **J** | Pick up dropped items / Hold near a downed partner to revive (2.5s) |
| **ESC / Start** | Vote to skip cutscenes together |
| **Ctrl + Shift + Home** | Toggle optional session status panel |
| **Ctrl + Shift + F12** | Disconnect manually |

## Notes

- Because the launcher (`.exe`) and plugin (`.asi`) aren't code-signed, Windows Defender or a couple of antivirus engines may show a false positive. Add the game folder to your exclusions if that happens.
- On high ping (>120 ms), enemies may briefly stutter when changing animations.
- Personal saves are never overwritten (the host's save syncs automatically to the client's Slot 40).

---

## Español (LATAM)

Mod cooperativo para 2 jugadores de Silent Hill 3 en PC, para pasarse toda la historia con un amigo (puzzles y los 5 jefes sincronizados, soltar balas/curas en 3D desde el inventario, revivir manual con `J`, trajes nativos con vista 3D y launcher bilingüe ES/EN).

### Descarga
Descarga **`SH3 Multiplayer Mod.zip`** desde la sección **[Releases](../../releases)**.

### Requisitos
- Silent Hill 3 de PC (los dos con la misma versión del juego)
- **Ultimate ASI Loader Win32** (`dinput8.dll`) junto a `sh3.exe` *(baja la versión Win32, no la x64)*
- **Radmin VPN**, **ZeroTier** o **Tailscale** para jugar en línea *(el launcher los detecta solo)*
- Los dos con la misma versión de este mod

### Cómo instalarlo
1. Pon `dinput8.dll` junto a `sh3.exe`.
2. Descomprime el contenido de **`SH3 Multiplayer Mod.zip`** en la carpeta del juego.
3. Abre `SH3CoopLauncher.exe`, elige idioma arriba a la derecha y revisa en **Diagnóstico** que todo salga `[OK]`.
4. Crea sala, pásale el código a tu amigo y a jugar.

---

## Credits

- Mod by **xstayyl** (YouTube: `xstayyl`)
- MinHook (license included in `licenses/MinHook-LICENSE.txt`)
- Ultimate ASI Loader by ThirteenAG *(not included)*
