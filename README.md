# Spotify Clone

A front-end only Spotify web player built with plain HTML, CSS and JavaScript. There is no backend and no build step.
Playback is simulated: the progress bar, timers, queue and controls all work, but no audio is played.

## Run it

Open `index.html` in any modern browser. An internet connection is only needed for the Font Awesome icons and the Montserrat font.

## Project structure

```
Spotify-Clone/
â”œâ”€â”€ index.html            page markup
â”œâ”€â”€ css/
â”‚   â””â”€â”€ style.css         all styles (dark + light theme, tablet, phone)
â”œâ”€â”€ js/
â”‚   â”œâ”€â”€ meta.js           artist photos, descriptions and song cover paths
â”‚   â””â”€â”€ script.js         data, player, search, library, theme and UI logic
â”œâ”€â”€ images/
â”‚   â”œâ”€â”€ ui/               favicon and default album art
â”‚   â”œâ”€â”€ artists/          artist photos
â”‚   â”œâ”€â”€ songs/            song cover art
â”‚   â”œâ”€â”€ covers/           placeholder covers (used as a fallback)
â”‚   â””â”€â”€ original-cards/   the original six card images
â””â”€â”€ tools/
    â””â”€â”€ fetch-media.ps1   optional script that re-downloads the artist and song images
```

## Features

- Responsive layout for desktop and phones (bottom tab bar, mini player and full-screen player)
- Dark and light theme, remembered between visits
- Player controls, queue, shuffle, like and save, with listening stats
- Live search with suggestions, filter chips, playlists and a library panel
- Everything you create (likes, playlists, theme) is saved in the browser's local storage

Artist photos and cover art come from Wikipedia and belong to their owners. Check the licences before publishing the site.