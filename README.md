# Frost Arrow - Archery Game

![Frost Arrow gameplay preview illustration](assets/frost-arrow-preview.svg)

Frost Arrow is a small, playable browser archery game created and maintained by **Amir Hamza** ([@amir19191212-dev](https://github.com/amir19191212-dev)), the primary maintainer of this repository.

This is a new open-source project. The game in this repository works today; bigger ideas such as multiplayer and an open-world map are future plans in the [roadmap](ROADMAP.md), not finished features.

## Play it

No build step or account is needed:

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Move the mouse or finger to aim.
4. Hold to charge power, then release to shoot.

You can also serve the folder with any static file server, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Features in the current version

- Canvas-based archery range with a snowy scene, pine trees, and a wind flag
- Mouse and touch controls
- Hold-to-charge shot power with an on-screen power bar
- Arrow physics with gravity and wind drift
- Target that changes height each round
- Ring scoring: 5, 10, 20, 30, or 50 points depending on accuracy
- Round, score, shot count, and wind shown in the HUD
- Restart button for a fresh round
- Single-file game (`index.html`) using plain HTML, CSS, and JavaScript - no dependencies

## How scoring works

| Ring hit | Points |
| --- | ---: |
| Outer ring | 5 |
| Black ring | 10 |
| Blue ring | 20 |
| Red ring | 30 |
| Gold centre | 50 |

Wind changes every round. A stronger wind pushes the arrow sideways, so aim a little against the wind.

## Project structure

```text
.
|-- index.html                         # The playable game
|-- assets/
|   `-- frost-arrow-preview.svg        # Preview artwork shown above
|-- README.md                          # This file
|-- ROADMAP.md                         # Honest plan for future work
`-- LICENSE                            # MIT license
```

## Roadmap

See [ROADMAP.md](ROADMAP.md). Planned next steps include sound, saved best scores, levels, keyboard controls, simple physics/scoring tests, and GitHub Pages publishing. Later ideas include a larger map, turn-based multiplayer with friends, and a separate West Bengal exam-practice website section.

## Contributing

Issues and small pull requests are welcome. Good first contributions:

- Improve accessibility or keyboard controls
- Add a level or weather variation
- Fix a scoring or physics bug and explain how you tested it
- Improve the artwork with original assets

Please do not add ads, tracking, or copyrighted game assets.

## Maintainer

- Primary maintainer: Amir Hamza
- GitHub: https://github.com/amir19191212-dev
- Repository: https://github.com/amir19191212-dev/frost-arrow-archery-game

## License

Released under the [MIT License](LICENSE).
