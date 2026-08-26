# 🚀 Pokédex

![License](https://img.shields.io/badge/license-MIT-blue)
![Build](https://img.shields.io/badge/build-passing-brightgreen)
![Stack](https://img.shields.io/badge/stack-Vanilla%20JS-yellow)

A responsive **vanilla JavaScript** Pokédex that pulls live data from the **PokeAPI** and renders it as a searchable, filterable card grid with a detailed overlay view.

## ✨ Features
- **Live data** – Fetches Pokémon directly from the **PokeAPI**, 20 at a time, with a **Load more** button and an inline spinner during requests.
- **Type filter** – Filter by one or more **combinable** types; results merge and deduplicate across selected types.
- **Search** – Name search that activates from **3 characters**, with an inline clear button.
- **Detail dialog** – Native `<dialog>` overlay with **About, Base Stats, Moves and Evolution** tabs, plus **Previous/Next** navigation across the visible list.
- **Smart stat bars** – Each base stat is scaled against the **highest value loaded so far**, updating as more Pokémon come in.
- **Performance** – Loaded Pokémon are **cached in memory** and detail images are **preloaded**, so filtering, search and the overlay avoid redundant requests.
- **Responsive** – Works cleanly from desktop down to **320px** with no horizontal scroll.

## 📦 Prerequisites
Ensure you have the following installed:
- A modern web browser (Chrome, Firefox, Edge or Safari)
- *(Optional)* A local static server such as the **VS Code Live Server** extension or Python's `http.server`

No build step, package manager or dependencies are required.

## 🚀 Getting Started

### Installation
```bash
git clone https://github.com/DenisBode/Pokedex.git
cd Pokedex
```

### Running the Application
Open `index.html` directly in your browser, or serve the folder locally:

```bash
# Option A: VS Code Live Server extension → "Go Live"

# Option B: Python built-in server
python -m http.server 5500
# then open http://localhost:5500
```

## 💡 Usage
The app initializes automatically via `<body onload="init()">`. Data flows through a central in-memory state and a single render pipeline:

```javascript
// Build the API request from the current paging state
function getPokemonListUrl() {
    return BASE_URL + `pokemon?limit=${pokemonLimit}&offset=${currentOffset}`;
}

// Filter the cached list by active type + search, then re-render the grid
function getVisiblePokemon() {
    return loadedPokemon.filter(hasSelectedType).filter(matchesSearch);
}
```

## 🗂️ Project Structure
```text
.
├── assets/
│   └── pokeball.svg
├── legal/
│   ├── impressum.html
│   └── datenschutz.html
├── scripts/
│   ├── filter.js
│   └── search.js
├── styles/
│   ├── pokemon-card.css
│   ├── pokemon-types.css
│   ├── responsive.css
│   ├── standard.css
│   └── type-filter.css
├── index.html
├── script.js
├── templates.js
└── style.css
```

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!
Please open an issue to discuss any significant change before submitting a Pull Request.

## 📄 License
Distributed under the MIT License. See `LICENSE` for more information.

## ⚠️ Disclaimer
This is a non-commercial **learning project**. The MIT license covers **this repository's own source code only** — it does not grant any rights to third-party content. Pokémon and all related names, artwork and sprites are trademarks of **Nintendo / Game Freak / The Pokémon Company** and are used here for **educational purposes only**. Pokémon data and images are provided by the [PokeAPI](https://pokeapi.co/). This project is **not affiliated with or endorsed by Nintendo**.
