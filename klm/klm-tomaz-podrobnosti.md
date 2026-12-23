
# KLM analiza – Pregled podrobnosti izdelka

**Avtor:** Tomaž Halužan
**ID testa:** TS-01

## Ocena izvedbe testnega scenarija

Pri ocenjevanju predpostavljamo, da je spletni brskalnik že zagnan.
Pri vnosu spletnega naslova štejemo en operator K na znak.

| Korak | Operatorji | Čas (s) |
|---|---|---:|
| 1. Odpiranje brskalnika | M + P + 2B | 2,650 |
| 2. Vnos spletnega naslova in nalaganje strani | H + M + 47K + R | 15,850 |
| 3. Iskanje izdelka TUX Original | M | 1,350 |
| 4. Klik na Podrobnosti | H + M + P + 2B + R | 3,837 |
| 5. Preverjanje šestih podatkov o izdelku | 6M | 8,100 |
| 6. Klik na Katalog | M + P + 2B + R | 3,418 |
| 7. Preverjanje ponovnega prikaza kataloga | M | 1,350 |

## Meritve odzivnega časa

Odzivni čas je bil izmerjen v konzoli brskalnika
z uporabo Navigation Timing API.

- Naložitev kataloga: 0,940 s
- Naložitev podrobnosti izdelka: 0,787 s
- Vrnitev v katalog: 0,768 s

## Skupni predvideni čas

36,56 sekunde.

## Komentar

Največ časa zahteva ročni vnos spletnega naslova.
Izvedbo bi lahko pospešili z uporabo zaznamka,
s katerim bi uporabnik hitreje dostopal do spletne strani.
