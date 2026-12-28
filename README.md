# Loscillo... H12 ra-84  KLEPERO

## English

Interactive Kepler oscilloscope for the H12RA-84 arrangement: three waves
`[sin t, -cos t, sin(2t)]`, a Kepler planet with adjustable eccentricity, and
the exact discrete Gram threshold

> the Gram matrix on `t = 4πk/M` equals `(M/2)I₃` exactly iff
> `M = 5`, `M = 7`, or `M ≥ 9` (for `M > 0`).

Open `index.html`: one file, no external dependencies, works offline. The
Gram deviation is recomputed in the page for every `M` from 1 to 20, and the
planet solves `E - e sin E = M` at every frame.

Certified Lean 4 assembly: 6 modules, 96 theorems, 18 lemmas, 31 definitions,
2,407 lines, zero `sorry`. Public deposit:
[DOI 10.5281/zenodo.25647081](https://doi.org/10.5281/zenodo.25647081).

Contents (full source also inside `oscilloscopio-github-v1.0.zip`):

- `index.html` — the interactive oscilloscope.
- `paper/` — English paper first, Italian second (PDF and Markdown, 8 pages each).
- `lean/` — Lean 4 / Mathlib v4.37.1 source, build files and compile log.
- `data/dati-paper.json` — Gram deviations, module counts and reference values.
- `figures/` — paper figures, English and Italian.
- `test_oscilloscopio.py` — package checks (Gram threshold, Kepler solver,
  module totals, exact title, DOI, no external resources).

Honest limit: classical mathematics in the author's arrangement. The exact
discrete threshold for this basis is the most specific result. No new
celestial mechanics or new physics is claimed. No formal L² SVD, no proved singular values σ₁/σ₂ as operator
singular values, and no H12RA-84/ℤ₈₄ theorem in the Lean code. AI assistance
disclosed.

## Italiano

Oscilloscopio di Keplero interattivo per la disposizione H12RA-84: tre onde
`[sin t, −cos t, sin(2t)]`, un pianeta di Keplero con eccentricità regolabile
e la soglia discreta esatta di Gram

> la matrice di Gram su `t = 4πk/M` è esattamente `(M/2)I₃` se e solo se
> `M = 5`, `M = 7` oppure `M ≥ 9` (per `M > 0`).

Apri `index.html`: un solo file, nessuna dipendenza esterna, funziona senza
rete. Lo scarto di Gram viene ricalcolato in pagina per ogni `M` da 1 a 20 e
il pianeta risolve `E − e sin E = M` a ogni fotogramma.

Assemblaggio Lean 4 certificato: 6 moduli, 96 teoremi, 18 lemmi, 31
definizioni, 2.407 righe, zero `sorry`. Deposito pubblico:
[DOI 10.5281/zenodo.25647081](https://doi.org/10.5281/zenodo.25647081).

Limite onesto: matematica classica nella disposizione dell'autore. La soglia
discreta esatta per questa base è la parte più specifica. Nessuna nuova
meccanica celeste o nuova fisica è rivendicata. Nessuna SVD formale su L², nessun σ₁/σ₂ dimostrato come valore
singolare di operatore e nessun teorema H12RA-84/ℤ₈₄ nel codice Lean.
Assistenza IA dichiarata.
