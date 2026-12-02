# 05 · Tryb SEQ: programowanie kroków padem

**Wymaga:** 01–04 · **Tryb planowania:** tak · **Efekt:** siatka 8×16 z kursorem, pełna edycja kroków padem,
zmiana patternów, tempo, swing oraz cofanie i ponawianie zmian.

> Po tym etapie masz już **grywalny instrument**: możesz grać na żywo i programować rytmy.

```text
Przeczytaj CLAUDE.md, PROGRESS.md i PLAN.md (§5: tryb SEQ, §7).

ZADANIE: etap 05, tryb SEQ.

1. sequencer/patternOps.ts (czyste, niemutujące funkcje)
   - toggleStep, setStepParams, clearTrack, rotateTrack(kierunek), copyPattern i pastePattern
     (schowek w stanie UI), setLength (1–64).

2. state/history.ts: undo/redo
   - Snapshoty patternów, limit 100 wpisów.
   - Ciągła edycja (gałka trzymana z Y, tempo trzymane na LT/RT, swing gałką) zapisuje się jako JEDEN
     wpis na jedno przytrzymanie, a nie setki.

3. Przypisania w trybie SEQ dokładnie według PLAN.md §5
   - D-pad i lewa gałka przesuwają kursor z auto-powtarzaniem. Kursor przewija strony po 16 kroków
     przy patternach dłuższych niż 16.
   - A przełącza krok (nowy krok: velocity 0.8, probability 1, ratchet 1). X odsłuchuje ścieżkę.
   - Y trzymany: prawa gałka Y zmienia siłę, prawa gałka X pitch (±12); Y + LB/RB to prawdopodobieństwo,
     Y + LT/RT to nudge, Y + A to ratchet. Zmiany z gałki są ciągłe, szybkość zależy od wychylenia.
     Edycja kroku wyłączonego najpierw go włącza.
   - B trzymany (SHIFT): ←/→ obraca ścieżkę, LT/RT zmienia długość, A czyści ścieżkę, X kopiuje
     pattern, Y wkleja pattern, LB cofa, RB ponawia.
   - LB/RB zmienia pattern. Podczas grania zmiana jest kolejkowana (silnik z etapu 04), a nazwa
     następnego patternu mruga w TransportBar.
   - LT/RT zmienia tempo o ±1 z auto-powtarzaniem. Prawa gałka X bez modyfikatora zmienia swing.

4. UI: ui/seq/StepGrid.tsx na canvasie
   - 8 wierszy (kolor i nazwa ścieżki po lewej, wyróżniona wybrana ścieżka) × 16 widocznych kroków,
     znaczniki co 4 kroki, wskaźnik strony (np. „1/4”) przy długich patternach, wyszarzone kroki
     poza length.
   - Komórka kroku: wypełnienie lub jasność według siły, mała liczba przy pitch ≠ 0, przezroczystość
     lub kropkowanie przy probability < 1, kropki dla ratchet, przesunięcie znacznika przy nudge.
   - Wyraźny kursor i płynny playhead (rAF, czas z kolejki schedulera).
   - Gdy Y jest trzymany, duży panel z wartościami kroku pod kursorem.
   - Legenda (ButtonLegend) pokazuje kombinacje, gdy trzymasz B lub Y.
   - Wybrana ścieżka jest wspólna z trybem PLAY (ostatnio uderzony pad = wiersz kursora i odwrotnie).
   - Usuń tymczasowe „diody” z etapu 04 z TransportBar (zostaw BPM, swing, pattern i pozycję).

5. Testy: wszystkie patternOps, historia (w tym scalanie ciągłej edycji), nawigacja kursora
   ze stronami i granicami.

KRYTERIA UKOŃCZENIA
- Wszystkie testy, lint, typecheck i build przechodzą.
- Bez myszy i klawiatury da się zaprogramować 2 różne patterny, przełączać je w trakcie grania i cofnąć zmiany.
- Playhead jest płynny i zgadza się z dźwiękiem.

NA KONIEC: zaktualizuj PROGRESS.md, zrób commit i podaj mi listę ręcznych testów z padem
(krok po kroku: jak zaprogramować prosty bit).
```
