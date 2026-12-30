# PhoenixHovaN — Multi-Domain Creative Portfolio

An original body of creative and technical work spanning music, film, visual
art, technology, and sports. Every project ships under a randomized working
codename. Code is MIT. The creative works are free for non-commercial use
under CC BY-NC 4.0, and commercial licenses are for sale.

## Projects

| Domain | Codename | What it is | License |
|---|---|---|---|
| 🎵 Music | [Neon Echo](music/neon-echo/) | Original synthwave/alt-pop song: full lyrics, chords, and production notes. | CC BY-NC 4.0 |
| 🎬 Film | [Copper Comet](film/copper-comet/) | Original ~9-minute short-film screenplay. | CC BY-NC 4.0 |
| 🎨 Art | [Glass Horizon](art/glass-horizon/) | Generative art piece (Python script rendering seeded SVG artworks). | Art CC BY-NC 4.0 · script MIT |
| 💻 Tech | [Silent Static](tech/silent-static/) | A working, tested CLI that generates randomized codenames + creative briefs across all five domains. | MIT |
| 🏅 Sports | [Wild Marathon](sports/wild-marathon/) | An original invented team sport with a full rulebook. | CC BY-NC 4.0 |

Each project folder has its own `README.md` with details, and its own
primary content file (song, script, art generator, code, or rulebook).

## Licensing

- **Code: MIT.** [LICENSES/MIT.txt](LICENSES/MIT.txt) covers `tech/`,
  `.vscode/` and `art/glass-horizon/generate_art.py`.
- **Creative works: CC BY-NC 4.0.**
  [LICENSES/CC-BY-NC-4.0.txt](LICENSES/CC-BY-NC-4.0.txt) covers everything
  else. They are free to share and adapt for non-commercial purposes with
  credit.
- **Commercial use** of a creative work needs a paid license: see
  [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md) and
  [TERMS-OF-SALE.md](TERMS-OF-SALE.md), or buy at
  https://phoenixhovan.ample.run/buy.html.
- Versions through commit `9cc0972` (October 30, 2026) were all-MIT and stay
  MIT. See [LICENSING.md](LICENSING.md) for the full path-by-path table.

## Distribution

See [DISTRIBUTION.md](DISTRIBUTION.md) for how to credit and release each
type of work, both non-commercially and under a commercial license.

## Generating more ideas

Want a new randomized project name and brief in any of these five domains?
```bash
cd tech/silent-static
python3 -m silent_static.cli          # one brief per domain
python3 -m silent_static.cli music --seed 123   # a specific domain, reproducible
```
