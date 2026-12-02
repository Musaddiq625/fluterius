# 🚀 Fluterius — 3D Space Tunnel Shooter

A retro 3D space tunnel shooter inspired by [Operius](https://gx.games/games/8z54je/operius/) (the [Opera GX](https://www.opera.com/gx) offline game, originally by Mors) — built with **Flutter** and a hand-rolled pseudo-3D renderer. No game engine: every frame of the tunnel is projected in pure Dart.

## 🎮 [Play Fluterius in your browser](https://musaddiq625.github.io/fluterius) — no install, runs on web and mobile browser

## 🔥 Features

- 🌌 **3D tunnel effect** — immersive cylindrical tunnel with dynamic depth
- 💥 **Space combat** — navigate an endless tunnel while fighting enemies
- ⚡ **Dynamic difficulty** — enemy spawn rate increases over time
- ✨ **Particle effects** — explosive visual feedback with depth-based rendering
- 🔊 **Audio immersion** — space soundtrack with sound effects
- ❤️ **Lives system** — 3 lives with invincibility mechanics
- ⏱️ **Time challenge** — 60-second survival mode
- 🏆 **Score tracking** — real-time scoring system

## ⚙️ Technical highlights

- **Custom pseudo-3D renderer** (`lib/src/game/game_renderer.dart`) — perspective projection with depth-sorted tunnel geometry, hand-rolled in Dart rather than delegated to a game engine
- **Particle and explosion systems as first-class models** — every hit, death and pickup spawns physics-driven debris with depth-based scaling
- **Object-type driven world** — enemies, pickups and projectiles share one polymorphic pipeline (`game_logic_manager.dart`)
- **Sound design** wired through `just_audio` behind a central audio manager — music and effects mixed independently

## 🎮 How to play

1. 🕹️ **Navigate** — hold & drag to move through the 3D tunnel
2. 🔫 **Shoot** — single tap/click to fire at enemies
3. 🛡️ **Survive** — avoid collisions and survive for 60 seconds
4. 🏅 **Score** — build your high score by destroying enemies

## 💻 Runs on

- 🌐 Web
- 📱 Mobile app
- 📲 Mobile browser
- 🖥️ Desktop

## 🚀 Run locally

```bash
flutter pub get
flutter run -d chrome
```

---

Made with ❤️ by [Musaddiq625](https://github.com/musaddiq625)
