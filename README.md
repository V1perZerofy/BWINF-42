# BWINF 42 – Round 1

My solutions for the first round of the 42nd [Bundeswettbewerb Informatik](https://bwinf.de) (2023).

| Task | Folder | Write-up |
|------|--------|----------|
| Aufgabe 1: Arukone | [arukone](arukone) | [A1.pdf](A1.pdf) |
| Aufgabe 4: Nandu | [nandu](nandu) | [A4.pdf](A4.pdf) |

## Aufgabe 1: Arukone

Generates Arukone puzzles: number pairs are placed on an n×n grid so that every pair can be connected by a path (checked with a path search) without crossing other paths. The puzzle and its solution are saved as JSON/text and drawn with matplotlib (`drawArukone.py`). Example output is in [`arukone/exports`](arukone/exports).

```bash
cd arukone
python arukone.py
```

## Aufgabe 4: Nandu

Simulates Nandu constructions: light sources at the top pass through rows of blocks (white, red, blue) down to the LEDs at the bottom. For every combination of light sources, the program prints which LEDs light up. Inputs are in [`nandu/Input`](nandu/Input).

```bash
cd nandu
python Nandu.py
```

## Requirements

Python 3, `matplotlib` for drawing the Arukone puzzles.
