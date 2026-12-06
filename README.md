# BWINF 42 – Round 1

Our team's solutions for the first round of the 42nd [Bundeswettbewerb Informatik](https://bwinf.de) (2023).

| Task | Folder | Write-up |
|------|--------|----------|
| Aufgabe 1: Arukone | [arukone](arukone) | [A1.pdf](A1.pdf) |
| Aufgabe 3: Zauberschule | [Aufgabe_3](Aufgabe_3) | [Aufgabe3.pdf](Aufgabe3.pdf) |
| Aufgabe 4: Nandu | [nandu](nandu) | [A4.pdf](A4.pdf) |
| Aufgabe 5: Stadtführung | [Aufgabe_5](Aufgabe_5) | [Aufgabe5.pdf](Aufgabe5.pdf) |

Aufgaben 1 and 4 by Niels, Aufgaben 3 and 5 by [@jademaennchen](https://github.com/jademaennchen).

## Aufgabe 1: Arukone

Generates Arukone puzzles: number pairs are placed on an n×n grid so that every pair can be connected by a path (checked with A*) without crossing other paths. The puzzle and its solution are saved as JSON/text and drawn with matplotlib (`drawArukone.py`). Example output is in [`arukone/exports`](arukone/exports).

```bash
cd arukone
python arukone.py
```

## Aufgabe 4: Nandu

Simulates Nandu constructions: light sources at the top pass through rows of white and red blocks down to the LEDs at the bottom. For every combination of light sources, the program prints which LEDs light up. Inputs are in [`nandu/Input`](nandu/Input).

```bash
cd nandu
python Nandu.py
```

## Aufgabe 3: Zauberschule

Finds the fastest way through a two-floor building with Dijkstra's algorithm and prints the floor plan with the route marked. Inputs and example outputs are in [`Aufgabe_3`](Aufgabe_3).

```bash
python Aufgabe_3/Zauberschule.py   # run from the repo root; input file is set at the bottom of the script
```

## Aufgabe 5: Stadtführung

Shortens a city tour by cutting out loops between repeated stops while keeping the essential stops, then prints the shortest route.

```bash
python "Aufgabe_5/Stadtführung.py"   # run from the repo root
```

## Requirements

Python 3, `matplotlib` for drawing the Arukone puzzles, `numpy` for Aufgabe 3.
