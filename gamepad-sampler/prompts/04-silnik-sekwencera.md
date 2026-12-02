# 04 · Silnik sekwencera

**Wymaga:** 01–03 · **Tryb planowania:** tak · **Efekt:** precyzyjny zegar, patterny A–H, swing, nudge,
ratchet i prawdopodobieństwo, a wszystko pokryte testami. Start włącza i wyłącza odtwarzanie.

```text
Przeczytaj CLAUDE.md, PROGRESS.md i PLAN.md (§2: wiersz „Zegar sekwencera”, §4, §6 pkt 4).

ZADANIE: etap 04, silnik sekwencera (bez edycji kroków, ta będzie w etapie 05).

1. sequencer/model.ts
   - Pełne typy Project, Pattern i Step według PLAN.md §4 oraz fabryki domyślnych wartości.
   - Pattern zawsze przechowuje 64 kroki na ścieżkę. length tylko ogranicza odtwarzanie,
     więc skrócenie nie kasuje danych.
   - Projekt demo: pattern A ma prosty bit (kick, snare, hi-haty, trochę ghost note'ów o niższej sile),
     pattern B jest jego wariacją, reszta jest pusta.

2. sequencer/timing.ts (czyste funkcje, serce etapu)
   - stepDuration(bpm) = 60 / bpm / 4.
   - Swing 0–0.75: nieparzyste szesnastki opóźnione o swing × stepDuration × 0.5
     (0.667 to shuffle triolowy). Popraw komentarz przy swing w PLAN.md §4, żeby to opisywał.
   - nudge ±0.5 kroku. Ujemny nudge kroku 0 ma zabrzmieć na końcu poprzedniego przebiegu patternu.
   - ratchet n: n równych uderzeń w obrębie kroku.
   - probability z wstrzykiwanym, deterministycznym generatorem losowym (seed) do testów.
   - Główna funkcja eventsInWindow(state, from, to) zwraca listę zdarzeń
     { track, time, velocity, pitch, stepIndex } dla okna czasu AudioContext.
     Uwzględnia mute i solo, długość patternu, swing, nudge i ratchet.
   - Model pozycji odporny na zmianę tempa w trakcie grania: kotwica (pozycja w krokach, czas),
     przekotwiczana przy zmianie BPM, więc nie ma skoku.
   - Kolejka zmiany patternu: queuedPattern przełącza się dokładnie na końcu bieżącego przebiegu.
   - Zmiana długości patternu w trakcie grania: pozycja zawija się poprawnie.

3. sequencer/scheduler.ts
   - Ticker w Web Workerze co 25 ms (Vite: new Worker(new URL(...), { type: "module" })).
     Na każdym ticku planuje zdarzenia z okna [ostatnio zaplanowane, ctx.currentTime + 0.1]
     przez AudioEngine.trigger z dokładnym czasem.
   - Każde zdarzenie planowane jest dokładnie raz, bez dziur i duplikatów między oknami.
   - Udostępnia kolejkę „który krok gra o której godzinie AudioContext” dla UI (playhead czytany w rAF).

4. sequencer/transport.ts
   - play() startuje od kroku 0, stop() przestaje planować (wybrzmiewające głosy grają do końca).
   - Przypięcie akcji globalnej START tap (z etapu 02) do transport.toggle.
   - Note repeat z etapu 03: gdy transport gra, ClockSource korzysta z siatki transportu
     (powtórzenia trafiają w siatkę), a gdy stoi, zostaje własna siatka.

5. Tymczasowy podgląd w UI
   - TransportBar na górze: Play/Stop, BPM, swing, nazwa patternu, licznik kroku, rząd 16 „diod”
     kroku (rAF, bez setState co klatkę). Pełna siatka powstanie w etapie 05.

6. Testy (to najważniejsza część etapu)
   - stepDuration; pozycje kroków ze swingiem; ujemny nudge kroku 0 przez granicę przebiegu;
     liczba i czasy uderzeń ratcheta; probability z seedem.
   - Ciągłość przy zmianie tempa (brak skoku pozycji); zmiana długości w trakcie grania;
     czas przełączenia patternu z kolejki.
   - Test własności: dla losowego patternu i losowego podziału czasu na okna suma zdarzeń ze wszystkich
     okien równa się zdarzeniom z jednego dużego okna (każde dokładnie raz).
   - mute i solo.

KRYTERIA UKOŃCZENIA
- Wszystkie testy, lint, typecheck i build przechodzą.
- Pattern demo gra równo. Przy zminimalizowanej karcie przez 5 minut nie ma zacięć ani rozjazdu.
- Zmiana tempa w trakcie grania nie powoduje przeskoku.

NA KONIEC: zaktualizuj PROGRESS.md, zrób commit i podaj mi listę ręcznych testów
(w tym jak sprawdzić równość rytmu na słuch).
```
