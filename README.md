# Dino Run

A Chrome-dino style runner game in a **single HTML file** — pure HTML5 Canvas + WebAudio, zero dependencies, no build step.

一个单文件版 Chrome 小恐龙跑酷游戏，纯 HTML5 Canvas + WebAudio 实现，零依赖，下载即玩。

![Day](screenshots/day.png)

## Play

- **Online**: open `index.html` in any browser, or visit the GitHub Pages site of this repo.
- **Local**: download / clone this repo and double-click `index.html`. That's it.

## Controls

| Key | Action |
| --- | --- |
| `Space` / `↑` / `W` / tap | Jump (release early for a short hop) |
| `↓` / `S` | Duck (hold in mid-air to fast-fall) |
| `R` | Restart |

## Features

- **Endless runner** with gradually increasing speed
- **Cacti and pterodactyls** — birds fly at three heights: jump the low ones, duck under the middle ones, and don't jump into the high ones
- **Day/night cycle** every 700 points, with twinkling stars, a crescent moon and shooting stars
- **Dynamic weather** — clear / cloudy / rain, rotating automatically
- **Parallax scenery** — mountains, dunes and clouds drifting at different speeds
- **Sound effects** synthesized with WebAudio (jump, score milestone, game over) — no audio files
- **High score** saved in `localStorage`

![Rain](screenshots/rain.png)
![Night](screenshots/night.png)

## Tech

Everything lives in `index.html`: pixel-art sprites defined as string maps, AABB collision, fixed-timestep-ish `requestAnimationFrame` loop, palette-based theming.

## License

MIT
