# U2 · Przegląd i porządki

Używaj co 2–3 etapy albo przed etapem 10.

```text
Przeczytaj CLAUDE.md, PROGRESS.md i PLAN.md.

ZADANIE: przegląd kodu. Na razie bez zmian w kodzie.

Sprawdź i opisz mi w liście (od najważniejszych):
1. Złamania zasad z CLAUDE.md: import Reacta w audio/ lub sequencer/, węzły audio tworzone w UI,
   setTimeout do odtwarzania nut, setState co klatkę, mutowanie stanu projektu.
2. Ryzyka timingu: miejsca, gdzie dźwięk mógłby się opóźnić albo zagrać podwójnie.
3. Czyste funkcje bez testów albo testy, które niczego realnie nie sprawdzają.
4. Wycieki: nasłuchiwacze, interwały, workery, węzły audio i bufory, których nikt nie zwalnia.
5. Martwy kod, duplikacje, zbyt duże pliki do podziału.
6. Rozbieżności między kodem a PLAN.md (co zaktualizować: kod czy plan).

Przy każdym punkcie podaj plik:linię, wagę (wysoka / średnia / niska) i propozycję poprawki.
Potem ZATRZYMAJ SIĘ i zapytaj, które punkty mam naprawić. Po mojej odpowiedzi napraw je
(każda grupa jako osobny commit), uruchom testy, lint, typecheck i build, i zaktualizuj PROGRESS.md.
```
