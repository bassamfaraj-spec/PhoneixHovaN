# Glass Horizon (Art)

An original generative art piece: a city skyline glowing under a sunburst of
translucent glass shards. Deterministic and reproducible via a seed.

## Regenerate
```bash
python3 generate_art.py --seed 42 --out artwork_001.svg
```

Included renders:
- [artwork_001.svg](./artwork_001.svg) (seed 42)
- [artwork_002.svg](./artwork_002.svg) (seed 7)

Change `--seed` for infinite variations of the same concept.

The rendered artworks (`artwork_*.svg`) are licensed under
[CC BY-NC 4.0](../../LICENSES/CC-BY-NC-4.0.txt) — free for non-commercial use
with credit; prints, merch and other commercial use need a paid license
([COMMERCIAL-LICENSE.md](../../COMMERCIAL-LICENSE.md)). The generator script
`generate_art.py` is [MIT](../../LICENSES/MIT.txt). See
[LICENSING.md](../../LICENSING.md).
