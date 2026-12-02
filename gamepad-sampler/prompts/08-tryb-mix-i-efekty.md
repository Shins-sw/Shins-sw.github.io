# 08 · Tryb MIX i efekty

**Wymaga:** 01–07 · **Tryb planowania:** tak · **Efekt:** mikser 8 ścieżek z miernikami, delay synchronizowany
z tempem, pogłos, kompresor i limiter na sumie oraz działające „wrzuty” w trybie PLAY.

```text
Przeczytaj CLAUDE.md, PROGRESS.md i PLAN.md (§4: Track, §5: tryb MIX i prawa gałka Y w PLAY).

ZADANIE: etap 08, tryb MIX i efekty.

1. Graf audio w AudioEngine
   - Ścieżka: głos → filtr ścieżki (cutoff) → gain ścieżki → StereoPanner → suma, a z tego samego
     punktu wysyłki delaySend i reverbSend do szyn efektów.
   - Mute i solo w czystej funkcji (solo którejkolwiek ścieżki wycisza resztę), zmiany gain wygładzone.
   - Delay: czas synchronizowany z tempem (podziały 1/16, 1/8, 1/8 z kropką (domyślnie), 1/4),
     feedback z filtrami HP/LP w pętli, aktualizacja przy zmianie BPM bez trzasków.
   - Pogłos: ConvolverNode z generowaną odpowiedzią impulsową (stereo, wykładniczo zanikający szum,
     długość 0.5–6 s, regulowana „jasność”), regenerowana z opóźnieniem (debounce) przy zmianie.
   - Suma: efekty → filtr DJ (z etapu 03) → kompresor „sklejający” (łagodny) → limiter → master gain
     → analyser → wyjście. Metronom omija to wszystko.
   - Wrzuty z trybu PLAY (prawa gałka Y: w górę delay, w dół pogłos) dodają chwilową wysyłkę z całej
     sumy do szyny efektu, płynnie. Usuń wyszarzenie „etap 08” z legendy.

2. Przypisania w trybie MIX według PLAN.md §5
   - D-pad ←→ wybiera ścieżkę, a dziewiąta kolumna to „FX”. ↑↓ zmienia głośność ścieżki.
   - A: mute, B: solo, X: reset miksu ścieżki. Prawa gałka X: panorama.
     Y + prawa gałka: Y = delay send, X = reverb send. LT/RT: głośność główna.
   - Na kolumnie FX: ↑↓ wybiera parametr (delay: podział, feedback, ton; pogłos: długość, jasność,
     głośność powrotu), a prawa gałka X zmienia wartość.

3. UI: ui/mix/MixerView.tsx
   - 8 pasków w kolorach ścieżek: nazwa, suwak głośności (dB), panorama, dwie małe wysyłki,
     wskaźniki M i S, miernik szczytowy ścieżki (rAF), a obok kolumna FX i miernik sumy
     ze wskaźnikiem przesterowania.
   - Mierniki rysowane w canvasie lub przez refy, bez setState co klatkę.

4. Testy: krzywe głośności (dB) i panoramy, rozstrzyganie mute/solo, czas delaya z BPM i podziału,
   długość i kształt generowanej odpowiedzi impulsowej.

KRYTERIA UKOŃCZENIA
- Wszystkie testy, lint, typecheck i build przechodzą.
- Głośne granie wszystkich ścieżek z efektami nie przesterowuje wyjścia (limiter).
- Zmiana tempa zmienia czas delaya bez trzasków.

NA KONIEC: zaktualizuj PROGRESS.md, zrób commit i podaj mi listę ręcznych testów z padem.
```
