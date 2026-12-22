# Pokédex

A responsive Pokédex in vanilla JavaScript. It loads live data from the PokéAPI and shows it as a
searchable, filterable card grid with a detail view.

This is a learning project of the Developer Akademie.

**Live:** https://pokedex.denis-bode.de

## Features

- **Live data:** Pokémon are fetched from the PokéAPI, 20 at a time, with a "Load more" button and a spinner
  while a request is running.
- **Type filter:** One or more types can be combined. The results are merged without duplicates.
- **Search:** Name search from 3 characters on, with a button that clears the field.
- **Detail dialog:** A native `<dialog>` with the tabs About, Base Stats, Moves and Evolution, and
  previous/next navigation through the visible list.
- **Stat bars:** Each base stat is scaled against the highest value loaded so far.
- **Caching:** Loaded Pokémon are kept in memory and detail images are preloaded, so filter, search and the
  dialog need no repeated requests.
- **Responsive:** Works from desktop down to 320 px without horizontal scrolling.

## Tech stack

- HTML
- CSS
- JavaScript (no framework, no build step)
- [PokéAPI](https://pokeapi.co/) (REST)

## Getting started

```bash
git clone https://github.com/DenisBode/Pokedex.git
cd Pokedex
```

Open `index.html` in the browser, or serve the folder locally:

```bash
python -m http.server 5500
```

Then open http://localhost:5500. The app needs an internet connection for the PokéAPI.

## Project structure

```text
assets/        Images and icons
legal/         Legal notice and privacy policy
scripts/       filter.js, search.js
styles/        One CSS file per topic (cards, types, filter, responsive)
index.html     Start page
script.js      State, loading and rendering
templates.js   HTML templates
style.css      Global styles
```

## License and disclaimer

The source code of this repository is released under the MIT License, see `LICENSE`.

This is a non-commercial learning project. Pokémon and all related names, artwork and sprites are trademarks
of Nintendo / Game Freak / The Pokémon Company and are used for educational purposes only. Data and images
come from the [PokéAPI](https://pokeapi.co/). This project is not affiliated with or endorsed by Nintendo.

## Contact

- Portfolio: https://denis-bode.de
- LinkedIn: https://www.linkedin.com/in/denis-sven-bode-981b4223b
- GitHub: https://github.com/DenisBode
