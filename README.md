<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1e2e,50:302b63,100:6c5ce7&height=200&section=header&text=wemre3131&fontSize=70&fontColor=ffffff&fontAlignY=38&desc=Self-taught%20dev%20%C2%B7%20small%20tools%2C%20dark%20UIs%2C%20shipped&descAlignY=58&descSize=18" width="100%" />

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=8B7CF6&center=true&vCenter=true&width=700&lines=I+build+tools+I+actually+want+to+use.;Python+%C2%B7+C%23+%C2%B7+TypeScript;Downloaders%2C+Discord+mods%2C+Jellyfin+plugins.)](https://git.io/typing-svg)

<a href="https://instagram.com/kkavasaki__"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" /></a>
<a href="https://twitch.tv/rearvertz"><img src="https://img.shields.io/badge/Twitch-9146FF?style=for-the-badge&logo=twitch&logoColor=white" /></a>
<a href="https://paypal.me/kkavasaki"><img src="https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" /></a>
<img src="https://komarev.com/ghpvc/?username=wemre3131&style=for-the-badge&color=6c5ce7&label=VISITORS" />

</div>

## 👋 About me

I'm a self-taught developer who spends way too much free time building, breaking, and testing things — usually tools that fix a small annoyance I ran into myself. I care about the details most people skip: a UI that doesn't look like a default Tkinter window, an install that's one line instead of ten, and a README that actually tells you how to run the thing.

Most of what I ship falls into three buckets: **media tooling**, **Discord**, and **self-hosted / Jellyfin**. Everything below is open source, and most of it has a one-command install.

> 🔭 Currently building **DarknessClient** — a Discord client mod that merges the full Vencord + Equicord plugin sets into a single build.

---

## 🚀 Featured projects

### 🎮 [DarknessClient](https://github.com/wemre3131/DarknessClient)

> One Discord client mod with **380 plugins** — every plugin from Vencord *and* Equicord, in a single build.

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://github.com/wemre3131/DarknessClient)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square)](https://github.com/wemre3131/DarknessClient/blob/main/LICENSE)
![Plugins](https://img.shields.io/badge/plugins-380-6c5ce7?style=flat-square)

A downstream fork of Equicord (itself a Vencord fork) that adds back the four Vencord plugins Equicord drops — `EditUsers`, `oneko`, `SpotifyControls`, `VencordToolbox` — and ships desktop, Equibop, browser extension, and userscript targets from one codebase.

- **380 registered plugins** across `src/plugins/` and `src/equicordplugins/`
- One-line install/uninstall scripts for Windows, macOS, and Linux
- Standalone patcher + browser extension + Tampermonkey userscript
- Full rebrand (identity, tray, settings, data dir) without breaking upstream plugin imports

```
pnpm install --frozen-lockfile
pnpm buildStandalone     # desktop + equibop + patcher
pnpm buildWebStandalone  # browser extension + userscript
```

---

### 📺 [Kavasaki Presence — CustomRPC for Jellyfin](https://github.com/wemre3131/CustomRPC-Jellyfin)

> Discord Rich Presence for Jellyfin, with IMDB ratings and links — **and no API key required.**

[![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)](https://github.com/wemre3131/CustomRPC-Jellyfin)
[![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://github.com/wemre3131/CustomRPC-Jellyfin)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](https://github.com/wemre3131/CustomRPC-Jellyfin/blob/main/LICENSE)

A Jellyfin server plugin that shows what you're watching on Discord. It only needs your Discord token — everything else is handled for you.

- Movie/show title, year, media type, and `S01E04 - Episode Name` for TV
- ⭐ IMDB rating scraped from IMDB's own suggestion API + JSON-LD (no third-party service, no key)
- Clickable IMDB and "Watch on Jellyfin" buttons
- Every feature individually toggleable from a config page in the Jellyfin dashboard
- Installable through a Jellyfin plugin repository URL

---

### 🎬 [Serenity — YouTube Downloader](https://github.com/wemre3131/Serenity-Youtube-Downloader)

> A sleek, dark-themed Python GUI for downloading YouTube videos — 4K/1080p/720p to MP4.

[![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)](https://github.com/wemre3131/Serenity-Youtube-Downloader)
[![CustomTkinter](https://img.shields.io/badge/UI-CustomTkinter-6c5ce7?style=flat-square)](https://github.com/wemre3131/Serenity-Youtube-Downloader)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](https://github.com/wemre3131/Serenity-Youtube-Downloader/blob/main/LICENSE)

- Smart paste: pulls the video title and thumbnail the moment you drop a link
- Live speed, percentage, and ETA while downloading
- Forces MP4 output by merging the best video + audio streams via FFmpeg
- Auto-organizes downloads into a `Serenity` folder on your Desktop

```
git clone https://github.com/wemre3131/Serenity-Youtube-Downloader
cd Serenity-Youtube-Downloader && python downloader.py
```

---

### 🎵 [Serenity — Spotify Downloader](https://github.com/wemre3131/Serenity-Spotify-Downloader)

> Turn an Exportify Spotify playlist CSV into local 192 kbps MP3s, in batch.

[![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)](https://github.com/wemre3131/Serenity-Spotify-Downloader)
[![yt-dlp](https://img.shields.io/badge/yt--dlp-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://github.com/wemre3131/Serenity-Spotify-Downloader)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](https://github.com/wemre3131/Serenity-Spotify-Downloader/blob/main/LICENSE)

- Batch processing for entire playlists
- Matches each track with yt-dlp, then converts via FFmpeg to high-quality 192 kbps MP3
- Serenity Spa palette: gold, sage, and charcoal
- Also available as a web app → **[serenity-downloader.vercel.app](https://serenity-downloader.vercel.app)**

---

## 🧰 Tech stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)

![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-000000?style=for-the-badge&logo=netlify&logoColor=00C7B7)
![After Effects](https://img.shields.io/badge/After%20Effects-9999FF?style=for-the-badge&logo=adobeaftereffects&logoColor=white)
![GIMP](https://img.shields.io/badge/GIMP-657D8B?style=for-the-badge&logo=gimp&logoColor=white)
![Canva](https://img.shields.io/badge/Canva-00C4CC?style=for-the-badge&logo=canva&logoColor=white)

</div>

## 📊 GitHub stats

<div align="center">

<img height="170" src="https://github-readme-stats.shion.dev/api?username=wemre3131&theme=discord_old_blurple&hide_border=true&include_all_commits=true&count_private=false" />
<img height="170" src="https://github-readme-stats.shion.dev/api/top-langs/?username=wemre3131&theme=discord_old_blurple&hide_border=true&include_all_commits=true&count_private=false&layout=compact" />

<img src="https://streak-stats.demolab.com/?user=wemre3131&theme=discord_old_blurple&hide_border=true" />

</div>

## 💜 Support

If something I built saved you five minutes, you can buy me a coffee:

<div align="center">

<a href="https://paypal.me/kkavasaki"><img src="https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" /></a>

</div>

<div align="center">

### *"Built it because nobody else would. Shipped it because I could."*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6c5ce7,50:302b63,100:1e1e2e&height=100&section=footer" width="100%" />

</div>
