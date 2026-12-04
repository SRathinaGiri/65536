<div align="center">

# 🔢 65536: Reverse 2048

**2048 turned upside down. Tiles never merge: you start with a giant number and smash it down to nothing.**

[![Play online](https://img.shields.io/badge/▶%20Play%20online-srathinagiri.github.io%2F65536-00b8d9?style=flat-square)](https://srathinagiri.github.io/65536/)
[![Version](https://img.shields.io/badge/version-1.33-8b5cf6?style=flat-square)](https://github.com/SRathinaGiri/65536)
[![Platforms](https://img.shields.io/badge/runs%20on-Android%20%7C%20iOS%20%7C%20Windows%20%7C%20Mac-64748b?style=flat-square)](#-install-as-an-app)
[![Offline](https://img.shields.io/badge/works-offline-10b981?style=flat-square)](#-install-as-an-app)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

### [▶ Play now in your browser](https://srathinagiri.github.io/65536/)

<img src="assets/screenshot.png" alt="65536 gameplay" width="420">

🪔 *Part of the [Diwali Mega Gift Week 2026](https://srathinagiri.github.io/#gift-week): one free app every day, 6–12 November.*

</div>

---

## 🎮 How to play

1. The board holds big **number tiles** and exactly **one breaker tile** (`÷2`, `÷4` or `÷8`).
2. **Swipe** (or use the arrow keys) to send the breaker sliding until it hits a wall or a number.
3. When it hits a number, that number **splits**: `÷2` makes 2 pieces, `÷4` makes 4, `÷8` makes 8. The blast also **pushes nearby tiles** outward.
4. Any tile reduced to **16 or less shatters** and disappears.
5. **Clear every tile** to win the level. If the board fills up, the game is over.

A live **preview** shows what each swipe will do before you commit: green = a tile will be cleared, amber = a normal split, red = risky, the board is getting crowded.

| Breaker | Chance | Effect |
|:---:|:---:|---|
| **÷2** | 75% | Splits the target into 2 halves |
| **÷4** | 15% | Splits into 4 pieces along the four directions |
| **÷8** | 10% | Splits into 8 pieces with a radial shockwave |
| **÷16** | optional | Turn on the 4-breaker set in ⚙️ Settings for even bigger blasts |

**Watch out:** every **50 moves**, one of the biggest tiles splits in two on its own. It shakes and shows a countdown for 5 moves before it does.

## 🏆 Levels

| Level | Target to break |
|:---:|---|
| 1 | 4,096 |
| 2 | 8,192 |
| 3 | 16,384 |
| 4 | 32,768 |
| 5 | **65,536** |

Your game is saved automatically, so you can close the app and carry on later.

## 🛠 Power-ups

- 🔨 **Shatter Hammer:** smash any tile of 256 or less. You start with 1 and earn another every 25,000 points and on every level cleared.
- ⚡ **Breaker Warp:** move the breaker to any empty cell. You start with 1 and earn another every 50,000 points.

## ✨ Extras

- 🎬 **Replay:** watch any game back move by move, with play, pause, step and speed controls. Export and import replays as `.json` files.
- 💥 **Big Bang finish:** once only small tiles are left and you can no longer lose, the remaining tiles blow up in one cascade instead of a slow clean-up (can be turned off in Settings).
- 🔊 All sounds are generated live in the browser. There are no audio files.

## ⌨️ Controls

| Action | Touch | Keyboard |
|---|---|---|
| Move the breaker | Swipe | Arrow keys or W A S D |
| Preview a move | Tap a direction chip above the board | Hold `Shift` + arrow |
| Undo | ↩ Undo | `Ctrl + Z` or `U` |
| New game | 🔄 New | `R` |

In ⚙️ Settings you can pick the board size (8 × 8 default, down to 4 × 4 for hardcore) and turn on an on-screen D-pad for one-handed play.

## 📲 Install as an app

65536 installs like a normal app and then works offline.

- **Android (Chrome or Edge):** tap **Install App** on the banner at the top, or browser menu `⋮` → **Install app**.
- **iPhone / iPad (Safari):** Share → **Add to Home Screen**.
- **Windows / Mac (Chrome, Edge or Brave):** click the install icon in the address bar.

No account, no ads, no tracking. Your progress is stored only on your device.

---

## 📱 Android app

Download the `.apk` from the [latest release](https://github.com/SRathinaGiri/65536/releases/latest) and open it on your phone (allow installing from your browser when asked). Later APKs install over it and keep your progress.

<sub>For developers: `npm run sync` copies the game into the Capacitor project in `android/`. Every push to `main` runs `.github/workflows/android-apk.yml`, which builds a signed APK and an `.aab` for Google Play and publishes them as a release; it needs the repository secrets `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD` and, if needed, `ANDROID_KEY_ALIAS`. Without them it only checks that the app builds.</sub>

## 🛠 For developers

<details>
<summary><b>Run locally</b></summary>

```bash
git clone https://github.com/SRathinaGiri/65536.git
cd 65536
python -m http.server 8080      # or: npx serve .   (Windows: run.bat)
```

Open <http://localhost:8080>. There is no build step and no external dependency: all logic, graphics and sound are local.

</details>

<details>
<summary><b>Exact rules</b></summary>

- Tiles never merge, and breakers never combine with each other.
- Exactly one breaker is on the board. A new one appears in a random empty cell only after the current one is used.
- A breaker divides the target `T` by its value `B` into `B` pieces of `T / B`. If `T` isn't divisible, it is reduced to the nearest lower power of two.
- Pieces of 16 or less are removed. Explosions push neighbouring tiles outward along open corridors.
- **Spontaneous fission:** every 50 moves, exactly one of the highest tiles (chosen at random among ties) splits into two halves. The twin pushes neighbours along until it finds a free cell. Warning tremors and a countdown run on moves 45–49.
- **Big Bang** unlocks only when every tile is 256 or less **and** the remaining pieces can no longer fill the grid. Tiles detonate from smallest to largest and all remaining points are awarded.

</details>

## 📄 License

[MIT](LICENSE) © 2026 S. Rathinagiri.
