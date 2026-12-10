<div align="center">

# Pizza Order Tool

**A small multilingual web app that collects pizza orders from a group and turns them into one summary.**

[![Live demo](https://img.shields.io/badge/live-demo-222?logo=github&logoColor=white)](https://luis-0508.github.io/pizza-order-tool/)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)](script.js)
[![License](https://img.shields.io/badge/license-MIT-4d6b2f)](LICENSE)

<img src="docs/images/summary.webp" alt="Order list and generated summary for three people" width="600">

</div>

## Overview

Made for small offices, events and casual meetups: each person enters a name and picks toppings, and the app groups identical orders into a list you can copy. Plain HTML, CSS and JavaScript, no build step and no backend.

## Features

**Ordering.** Size, quantity, preset pizzas, toppings, allergies and notes. Orders can be edited or removed.

**Summary.** Sorted by person, with identical orders grouped and a copy button.

**Languages.** German, English, Italian and Greek, switchable at any time. Translations are JSON files in `locales/`.

## Screenshots

<img src="docs/images/form.webp" alt="Order form with size, preset, topping buttons, allergies and notes" width="450">

## Quick start

Try the [live demo](https://luis-0508.github.io/pizza-order-tool/), or serve the folder with any local web server (opening `index.html` directly blocks loading the translations):

```bash
python -m http.server 8000
```

## Project status

The app works for collecting and summarising orders. Orders live only in the open tab and are lost on reload.

Ideas for later: more languages, saving orders in local storage, better mobile layout, a backend.

## Contributing

Issues and pull requests are welcome.

## License

[MIT](LICENSE)
