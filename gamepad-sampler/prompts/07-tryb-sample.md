# 07 · Tryb SAMPLE: edycja dźwięków, mikrofon i import

**Wymaga:** 01–06 · **Tryb planowania:** tak · **Efekt:** edytujesz sample padem na waveformie, nagrywasz
własne dźwięki z mikrofonu (trzymasz X) i wrzucasz pliki przeciąganiem.

```text
Przeczytaj CLAUDE.md, PROGRESS.md i PLAN.md (§4: Track i SampleMeta, §5: tryb SAMPLE).

ZADANIE: etap 07, tryb SAMPLE.

1. Biblioteka sampli (audio/sampleLibrary.ts albo podobnie)
   - Rejestr: SampleMeta i AudioBuffer w pamięci. Źródła: "kit" (syntetyczne z etapu 01), "import", "mic".
   - Interfejs zaprojektowany tak, żeby w etapie 09 łatwo dodać trwały zapis (IndexedDB), bez
     przepisywania reszty.

2. Przypisania w trybie SAMPLE według PLAN.md §5
   - LB/RB wybiera ścieżkę. D-pad ↑↓ wybiera parametr. D-pad ←→ zmienia wartość z auto-powtarzaniem;
     z trzymanym RT krok jest ×10.
   - Prawa gałka X przesuwa start, lewa gałka X przesuwa end. Ruch ciągły z przyspieszeniem przy
     dłuższym wychyleniu; start zawsze < end − 5 ms.
   - A: odsłuch. Y: przeglądarka sampli. B + X: normalizacja. B + Y: przycięcie ciszy.
   - Parametry: Sample, Start, End, Pitch (półtony), Gain (dB), Attack, Release (ms), Reverse,
     Play mode, Choke (0–4), Cutoff (Hz, skala wykładnicza). Wartości czytelnie sformatowane.

3. Nagrywanie z mikrofonu (audio/recorder.ts): X trzymany nagrywa, puszczenie kończy
   - getUserMedia z wyłączonymi echoCancellation, noiseSuppression i autoGainControl.
   - Przechwytywanie przez AudioWorklet do surowego PCM (preferowane) albo, jeśli uznasz to za
     lepsze, MediaRecorder z dekodowaniem. Uzasadnij wybór.
   - Limit 30 s, miernik poziomu w trakcie, odsłuch wejścia domyślnie wyłączony.
   - Po nagraniu (czyste funkcje w audio/sampleOps.ts): przycięcie ciszy (próg −50 dBFS, 5 ms zapasu
     przed dźwiękiem), normalizacja do −1 dBFS, fade 2 ms na brzegach. Nowy sampel trafia do biblioteki
     i zostaje przypisany do ścieżki (stary zostaje w bibliotece).
   - Brak zgody na mikrofon albo brak mikrofonu: czytelny komunikat, bez wywracania aplikacji.

4. Import plików
   - Przeciągnięcie plików audio (WAV, MP3, OGG, FLAC) na okno, plus przycisk dla myszy.
     Dekodowanie przez decodeAudioData.
   - Limit 60 s (dłuższe przycięte z ostrzeżeniem). Nazwa z nazwy pliku.
   - Plik upuszczony na pad lub wiersz trafia do tej ścieżki, a upuszczony gdzie indziej trafia do biblioteki.

5. Przeglądarka sampli (Y)
   - Lista pogrupowana na Kit, Imported i Recorded. ↑↓ przewija z automatycznym odsłuchem,
     A przypisuje do ścieżki, B anuluje.

6. UI: ui/sample/SampleView.tsx i Waveform.tsx (canvas)
   - Duży waveform: szczyty liczone raz na bufor (min/max na piksel, w cache), obszar poza start/end
     przyciemniony, znaczniki start i end, playhead odsłuchu, widok odwrócony przy reverse.
   - Lista parametrów obok z podświetleniem wybranego i nazwa ścieżki w jej kolorze.

7. Testy: przycięcie ciszy, normalizacja, fade, liczenie szczytów, krok, zakresy i formatowanie
   parametrów, ograniczenie start < end.

KRYTERIA UKOŃCZENIA
- Wszystkie testy, lint, typecheck i build przechodzą.
- Nagrywam padem własny dźwięk (np. klaśnięcie), a ten od razu gra na padzie i w sekwencerze.
- Przeciągnięty plik WAV/MP3 trafia do wybranej ścieżki.

NA KONIEC: zaktualizuj PROGRESS.md, zrób commit i podaj mi listę ręcznych testów z padem i mikrofonem.
```
