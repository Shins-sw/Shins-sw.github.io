# 06 · Nagrywanie na żywo, metronom i wibracje

**Wymaga:** 01–05 · **Tryb planowania:** tak · **Efekt:** uzbrajasz REC, grasz w trybie PLAY, a uderzenia
lądują w patternie z kwantyzacją. Dochodzą metronom, odliczanie i wibracja na „raz”.

```text
Przeczytaj CLAUDE.md, PROGRESS.md i PLAN.md (§5: globalne L3/R3, §6 pkt 5).

ZADANIE: etap 06, nagrywanie na żywo, metronom i wibracje.

1. Nagrywanie (L3 = uzbrojenie REC)
   - Gdy REC jest uzbrojony i transport gra, każde uderzenie w trybie PLAY (także note repeat i tryb
     melodyczny, który zapisuje wtedy pitch kroku) trafia do bieżącego patternu.
   - Kwantyzacja w czystej funkcji w sequencer/timing.ts: czas uderzenia minus outputLatency,
     zaokrąglony do najbliższego kroku, z zawinięciem (uderzenie tuż przed „jedynką” trafia na krok 0,
     a nie na koniec patternu). Uwzględnij swing.
   - Ustawienie kwantyzacji: "1/16" (domyślne) albo "off". Przy "off" krok dostaje nudge równy
     odchyłce od siatki.
   - Tryb overdub: nagranie dopisuje kroki i nie kasuje istniejących (siła nadpisuje istniejący krok).
   - Brak podwójnego dźwięku: jeśli uderzenie zostało skwantyzowane na krok, którego scheduler jeszcze
     nie zagrał w tym przebiegu, scheduler ma go pominąć do następnego przebiegu.
   - Jeden przebieg nagrywania (od włączenia do wyłączenia REC albo Stop) to jeden wpis w historii
     undo, czyli B + LB w SEQ cofa całe nagranie.
   - Odliczanie: gdy REC jest uzbrojony, a wciskasz Start, najpierw gra 1 takt metronomu
     (ustawienie wł./wył., domyślnie wł.).

2. Metronom (R3 wł./wył.)
   - Syntetyczny klik z akcentem na pierwszy krok patternu i zwykłym klikiem co 4 kroki.
   - Planowany przez scheduler (czas AudioContext). Idzie osobną ścieżką z pominięciem efektów
     i limitera sumy, z własną głośnością. W eksporcie WAV (etap 09) ma go nie być.

3. Wibracje (input/haptics.ts)
   - Opcjonalny „metronom w dłoniach”: mocny impuls na „raz”, słaby na pozostałe ćwierćnuty,
     wyłączony domyślnie. Synchronizacja z czasem audio przez obliczenie opóźnienia
     (to nie dźwięk, więc timer jest tu w porządku).
   - Krótkie potwierdzenia: uzbrojenie REC, przełączenie patternu z kolejki.

4. UI
   - TransportBar: czerwony wskaźnik REC (mruga przy uzbrojonym, świeci przy nagrywaniu),
     wskaźnik metronomu, odliczanie (duże „4 3 2 1”).
   - W trybie PLAY przy REC pady zostawiają krótki „ślad” po zapisanym uderzeniu.
   - Ustawienia kwantyzacji, odliczania i wibracji tymczasowo w prostym panelu
     (do menu trafią w etapie 09/10).

5. Testy: kwantyzacja (opóźnienie, zawijanie, swing, tryb "off" z nudge), logika pomijania podwójnego
   dźwięku, czasy odliczania, scalanie przebiegu nagrania w jeden wpis historii.

KRYTERIA UKOŃCZENIA
- Wszystkie testy, lint, typecheck i build przechodzą.
- Zagrany na żywo prosty bit odtwarza się w następnym przebiegu w tym samym miejscu i nie gra
  podwójnie w przebiegu, w którym go nagrano.

NA KONIEC: zaktualizuj PROGRESS.md, zrób commit i podaj mi listę ręcznych testów z padem.
```
