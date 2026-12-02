# 11 · (Opcjonalnie) Song mode, chop pętli i MIDI

**Wymaga:** 01–10 · **Tryb planowania:** tak · Trzy niezależne funkcje. Możesz wkleić cały prompt albo usunąć
z niego punkty, których nie chcesz.

```text
Przeczytaj CLAUDE.md, PROGRESS.md i PLAN.md.

ZADANIE: etap 11, funkcje dodatkowe. Zanim zaczniesz, zaproponuj przypisania przycisków dla nowych
funkcji, które NIE kolidują z PLAN.md §5, i zaktualizuj PLAN.md po mojej akceptacji.
Każdą część (A, B, C) kończ osobnym commitem.

A. Song mode
   - Project.songChain: lista patternów (np. A A B A C), maksymalnie 64 pozycje.
   - Przełącznik w TransportBar: LOOP (pętla bieżącego patternu) albo SONG (odtwarzanie łańcucha
     z zatrzymaniem lub zapętleniem na końcu, do ustawienia).
   - Edytor łańcucha jako podwidok trybu SEQ albo pozycja menu: dodaj/usuń/przesuń element padem.
   - Eksport WAV całej piosenki.
   - Testy: przejścia między patternami o różnych długościach, ujemny nudge na granicy patternów.

B. Chop (cięcie pętli na pady) w trybie SAMPLE
   - Wybrany sampel (np. pętla perkusyjna) dzielony na 8 kawałków: równo albo według wykrytych
     transjentów (prosta detekcja energii, czysta funkcja z testami).
   - Wynik: 8 ścieżek dostaje ten sam sampel z różnymi start/end. Potwierdzenie przed nadpisaniem
     ścieżek, cała operacja jako jeden wpis undo.
   - Opcja: dopasowanie tempa projektu do długości pętli (przy podanej liczbie taktów).

C. MIDI (Web MIDI API, za zgodą przeglądarki)
   - Wyjście zegara MIDI (24 PPQN, Start/Stop/Continue) zsynchronizowane z transportem, z kompensacją
     opóźnienia do ustawienia w ms.
   - Opcjonalne wyjście nut: każda ścieżka wysyła nutę na wybranym kanale.
   - Wejście nut MIDI wyzwalające pady (np. z klawiatury MIDI), z nauką przypisań.
   - Wybór urządzeń w ustawieniach. Brak wsparcia ukrywa opcje.

NA KONIEC: zaktualizuj PROGRESS.md i INSTRUKCJA.md, a potem podaj mi listę ręcznych testów dla każdej części.
```
