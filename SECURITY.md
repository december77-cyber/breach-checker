# Raport bezpieczeństwa obrazów

- **Data skanu:** 2026-12-10
- **Skaner:** Trivy `0.76.0` (`aquasec/trivy:0.76.0`)

## Podsumowanie podatności (`HIGH` / `CRITICAL`)

| Obraz | Rozmiar | Wszystkie (`HIGH` / `CRITICAL`) | Z dostępną poprawką (`--ignore-unfixed`) |
| --- | --- | --- | --- |
| `breach-checker-backend:dev` | 254 MB | 56 (HIGH: 56, CRITICAL: 0) | 9 (HIGH: 9, CRITICAL: 0) |
| `breach-checker-backend:prod` | 238 MB | 56 (HIGH: 56, CRITICAL: 0) | 9 (HIGH: 9, CRITICAL: 0) |
| `breach-checker-frontend:przed` | 93.3 MB | 24 (HIGH: 23, CRITICAL: 1) | 24 (HIGH: 23, CRITICAL: 1) |
| `breach-checker-frontend:prod` | 102 MB | 3 (HIGH: 3, CRITICAL: 0) | 3 (HIGH: 3, CRITICAL: 0) |

## Decyzje i plan działań

Dla obrazu frontendu zastosowano budowanie wieloetapowe (multi-stage build), dzięki czemu Node.js, npm i `htmlhint` zostały usunięte z obrazu końcowego, a przebudowanie obu obrazów z flagą `--pull` pobrało zaktualizowaną bazę `nginx:alpine` i ograniczyło liczbę podatności frontendu z 13 do 3. W obrazie `backend:prod` pozostało 47 podatności bez dostępnej poprawki (pochodzących z pakietów systemowych Debiana 13.8 w obrazie bazowym `python:3.12-slim`), których nie da się dziś usunąć przebudowaniem obrazu bez zmiany obrazu bazowego, oraz 9 podatności z poprawką oczekujących na wydanie zaktualizowanego obrazu bazowego lub ręczną aktualizację pakietów `apt`. Zależności Pythona (`flask`, `gunicorn`, `psycopg2-binary`) nie wykazują żadnych podatności `HIGH` ani `CRITICAL`. Skanowanie będzie powtarzane automatycznie przy każdej zmianie zależności lub obrazu bazowego oraz cyklicznie raz w tygodniu, aby wykrywać nowo publikowane CVE.
