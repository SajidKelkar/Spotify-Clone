<div align="center">

# 🎧 Spotify Clone

**A polished, fully responsive Spotify web player built with plain HTML, CSS and JavaScript.**
No frameworks. No backend. No build step. Just open `index.html`.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Desktop%20%7C%20Tablet%20%7C%20Phone-1ED760?style=for-the-badge)
![Theme](https://img.shields.io/badge/Theme-Dark%20%26%20Light-121212?style=for-the-badge)

<br>

<img src="images/screenshots/desktop-home.jpg" alt="Spotify Clone home page on desktop" width="100%">

</div>

---

## 📑 Table of contents

- [Highlights](#-highlights)
- [Screenshots](#-screenshots)
- [Getting started](#-getting-started)
- [Project structure](#-project-structure)
- [How it works](#-how-it-works)
- [Keyboard shortcuts](#-keyboard-shortcuts)
- [Customize it](#-customize-it)
- [Responsive design](#-responsive-design)
- [Credits and disclaimer](#-credits-and-disclaimer)

---

## ✨ Highlights

### 🎵 A player that feels real
- Play, pause, next, previous, seek, volume, mute and shuffle, with a live progress bar and timer
- Queue you can open, jump around in and remove songs from
- Like and save songs, with the **Liked Songs** and **Saved Tracks** lists updating instantly
- Playback is **simulated**: every control works, but no audio is loaded or played

### 🏠 A home page with personality
- Time-aware greeting (*Good morning / afternoon / evening*)
- Quick-pick tiles and a rotating **featured banner** (with a working Follow button)
- Filter chips to focus on one section, plus **Show all** on every row
- **Recently Played** that fills with what you actually listen to
- A closing **listening stats** strip with animated counters, an artist ribbon, a Premium call to action and a footer

### 🃏 Five card styles
| Style | Look |
|---|---|
| **Song** | Real cover art, description and artist |
| **Mix** | Colour-tinted card with a big "Daily Mix 01" label |
| **Chart** | Rank number over the cover (#1, #2, #3...) |
| **Artist** | Round photo with a short bio line |
| **Mood** | Colourful tile with a tilted cover |

Every card has a ⋯ menu (play, add to queue, like, add to a playlist, new playlist, copy link) and an animated equalizer while it plays.

### 🔍 Search that is fun to use
- Compact search bar that **expands on focus** with a spinning rainbow ring
- Typewriter placeholder, live filtering, and a suggestions panel with recent and trending searches
- Finds songs, artists, mixes, charts and moods

### 📚 Your library
- Create and delete playlists, add songs from any card, filter by **Playlists** or **Artists**
- Everything (likes, playlists, theme, volume, last song) is remembered in the browser

### 🌗 Dark and light theme
- One tap in the sidebar header, with a smooth cross-fade between themes

### 📱 Built for phones too
- Bottom tab bar, swipeable card rows, a floating mini player and a **full-screen player**
- Card menus turn into bottom sheets

### ⚡ Smooth and accessible
- Animations use `transform` and `opacity` so they stay smooth
- Off-screen sections are skipped until you scroll near them (`content-visibility`)
- Lazy-loaded images, keyboard focus styles, ARIA labels and `prefers-reduced-motion` support

---

## 🖼 Screenshots

<table>
  <tr>
    <td width="50%"><img src="images/screenshots/desktop-cards.jpg" alt="Mix, chart and song cards while a song plays"><br><sub><b>Mix, chart and song cards</b> with a song playing</sub></td>
    <td width="50%"><img src="images/screenshots/desktop-search.jpg" alt="Search suggestions panel"><br><sub><b>Search</b> with live suggestions</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/screenshots/desktop-light.jpg" alt="Light theme"><br><sub><b>Light theme</b></sub></td>
    <td width="50%">
      <img src="images/screenshots/phone-home.jpg" alt="Phone home" width="32%">
      <img src="images/screenshots/phone-player.jpg" alt="Phone full-screen player" width="32%">
      <img src="images/screenshots/phone-library.jpg" alt="Phone library" width="32%">
      <br><sub><b>On a phone:</b> home, full-screen player, library</sub>
    </td>
  </tr>
</table>

---

## 🚀 Getting started

You do not need to install anything.

**Option 1: just open it**

1. Download or clone the repo
   ```bash
   git clone https://github.com/SajidKelkar/Spotify-Clone.git
   ```
2. Double-click `index.html`

**Option 2: use a local server** (optional)

```bash
# with Python
python -m http.server 8000
# then open http://localhost:8000
```

Or open the folder in VS Code and use the **Live Server** extension.

> An internet connection is only needed for the Font Awesome icons and the Montserrat font.

---

## 🗂 Project structure

```
Spotify-Clone/
├── index.html              page markup
├── css/
│   └── style.css           all styles: dark + light theme, tablet and phone layouts
├── js/
│   ├── meta.js             artist photos, descriptions and song cover paths
│   └── script.js           data, player, search, library, theme and UI logic
├── images/
│   ├── ui/                 favicon and default album art
│   ├── artists/            artist photos
│   ├── songs/              song cover art
│   ├── covers/             placeholder covers (used as a fallback)
│   ├── original-cards/     the six card images from the first version
│   └── screenshots/        images used in this README
├── tools/
│   └── fetch-media.ps1     optional script that re-downloads the artist and song images
└── README.md
```

---

## 🧠 How it works

- **Data driven.** `js/script.js` has a `SONGS` list and a `SECTIONS` list. The home page cards, quick picks, banner, library and search suggestions are all built from them, so adding content never means editing HTML.
- **Simulated playback.** A small timer advances the "current time" while a song is playing. It drives the progress bar, the mini progress line, the listening-time stat and the auto-advance to the next song.
- **State in `localStorage`.** Keys are prefixed with `sp_`: `theme`, `likedSongs`, `savedSongs`, `userPlaylists`, `recent`, `last`, `volume`, `following`, `recentSearches`, `playCount`, `listened` and `sidebarHidden`. The profile menu (top-right avatar) has a **Clear saved data** option that wipes them.
- **Theme with CSS variables.** Colours live in `:root` and are overridden under `html[data-theme="light"]`, so one switch restyles everything.

---

## ⌨️ Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Play or pause |
| `→` / `←` | Skip forward or back 5 seconds |
| `N` / `P` | Next or previous song |
| `/` | Jump to search |
| `Esc` | Close the menu, suggestions or full-screen player |

---

## 🛠 Customize it

**Add a song.** In `js/script.js`, add a row to `SONGS`:
```js
['Song title', 'Artist name', 215 /* seconds */, '2024 • Pop'],
```

**Add a card to a section.** Add an item to that section in `SECTIONS`, using the ids (positions) of songs in `SONGS`:
```js
{ type: 'mix', title: 'Road Trip Mix', num: 6, hue: 40, img: SONGS[4].img, songs: [4, 1, 8], info: 'Dua Lipa, The Weeknd and more' }
```

**Change the look.** Edit the variables at the top of `css/style.css` (`--green`, `--panel`, `--card`, and so on) and the `html[data-theme="light"]` block for the light theme.

**Refresh the images.** Run `tools/fetch-media.ps1` (PowerShell) to re-download artist photos and song covers and rebuild `js/meta.js`.

---

## 📐 Responsive design

| Width | Layout |
|---|---|
| **Above 1100px** | Full desktop: sidebar, three-column quick picks, floating player |
| **1000px and below** | Narrower sidebar, two-column quick picks |
| **768px and below** | Phone layout: bottom tab bar, swipeable rows, mini and full-screen player |

Checked at 1440, 1366, 390 and 360px wide in Edge, in both themes.

---

## 🙏 Credits and disclaimer

- Icons by [Font Awesome](https://fontawesome.com/) and the font is [Montserrat](https://fonts.google.com/specimen/Montserrat)
- Artist photos and cover art come from [Wikipedia](https://www.wikipedia.org/) and belong to their owners
- This is a learning project, **not affiliated with Spotify**. Please check image licences before using the site commercially.

---

<div align="center">

**Built by [Sajid Kelkar](https://github.com/SajidKelkar)**

If you like it, give the repo a ⭐

</div>
