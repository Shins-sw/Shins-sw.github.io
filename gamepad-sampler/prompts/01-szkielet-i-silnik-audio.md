# 01 · Szkielet projektu i silnik audio

**Wymaga:** nic (pierwszy etap) · **Tryb planowania:** tak (Shift+Tab) · **Efekt:** aplikacja startuje,
a 8 syntetycznych dźwięków gra z klawiszy 1–8 i po kliknięciu myszą.

```text
Zaczynamy projekt PadBox. Przeczytaj CLAUDE.md, PROGRESS.md oraz PLAN.md (szczególnie §2, §3, §4 i §6).

ZADANIE: etap 01, szkielet projektu i silnik audio.

1. Projekt
   - Załóż projekt Vite + React 18 + TypeScript (strict) bezpośrednio w bieżącym folderze gamepad-sampler/.
     Folder nie jest pusty (są w nim pliki .md i prompts/), więc NIE używaj interaktywnego kreatora,
     który mógłby je nadpisać. Utwórz pliki ręcznie.
   - Skrypty w package.json: dev, build, preview, test (vitest run), test:watch, lint, typecheck (tsc --noEmit).
   - Konfiguracja ESLint dla tego podprojektu ma być samodzielna i nie dziedziczyć z repo nadrzędnego.
   - Utwórz strukturę katalogów z PLAN.md §3. Pustych plików na zapas nie twórz, foldery powstaną wraz z kodem.

2. audio/context.ts
   - Jeden AudioContext z latencyHint "interactive", tworzony leniwie.
   - Funkcja unlock() wołana z gestu użytkownika (klik lub klawisz), która robi resume().
   - Funkcja zwracająca informacje o opóźnieniach: baseLatency, outputLatency (jeśli dostępne) i sampleRate.
   - Obsługa stanu "suspended"/"interrupted": UI ma móc pokazać ekran ponownego odblokowania.

3. sequencer/model.ts (na razie tylko Track)
   - Typ Track dokładnie jak w PLAN.md §4 oraz fabryka 8 domyślnych ścieżek:
     Kick, Snare, Clap, Tom, Closed hat, Open hat, Rim, Perc.
     Każda ma stały, dobrze widoczny na ciemnym tle kolor. Closed i Open hat są w chokeGroup 1.

4. audio/defaultKit.ts
   - Zsyntetyzuj 8 dźwięków przez OfflineAudioContext (bez plików i bez sampli z internetu):
     kick (sinus z opadającą wysokością ~150→45 Hz plus krótki klik), snare (szum przez filtr pasmowy
     plus ton ~180 Hz), clap (3–4 krótkie wybuchy szumu plus ogon), tom (sinus ~130→80 Hz),
     closed hat (krótki szum przez górnoprzepustowy ~7 kHz), open hat (to samo, dłuższe),
     rim (krótki klik i ton), perc/cowbell (dwa prostokąty ~540 Hz i ~800 Hz przez filtr pasmowy).
   - Mają brzmieć sensownie i być znormalizowane do około −1 dBFS.

5. audio/voice.ts i audio/engine.ts
   - AudioEngine przyjmuje BaseAudioContext (a nie tylko AudioContext), bo w etapie 09 posłuży też do
     renderowania offline.
   - Metoda trigger(trackIndex, { time, velocity, pitch }) uwzględnia już WSZYSTKIE parametry ścieżki
     z modelu: start/end, pitch (playbackRate z półtonów), reverse (odwrócony bufor w cache),
     attack/release (obwiednia na GainNode), gain, pan, cutoff (filtr dolnoprzepustowy),
     playMode (oneshot; gate na razie działa jak oneshot, z komentarzem TODO na etap 03), chokeGroup.
   - Limit 32 głosów z kradzieżą najstarszego. Każde ucięcie głosu (choke albo kradzież) robi
     fade-out ~5 ms, bez trzasków.
   - Master: suma → master gain → limiter (DynamicsCompressorNode: próg −1 dB, szybki atak,
     wysoki ratio) → wyjście. Delay i pogłos będą w etapie 08, ale zostaw na nie miejsce w grafie.
   - Logikę, którą da się wyliczyć bez przeglądarki (półtony na playbackRate, wybór głosu do
     ukradzenia, decyzje choke), wydziel do czystych funkcji.

6. UI (tymczasowe, ale estetyczne)
   - ui/overlays/StartOverlay.tsx: pełnoekranowy napis „Kliknij lub naciśnij dowolny klawisz, aby włączyć dźwięk”
     z krótkim wyjaśnieniem, że przycisk pada nie wystarczy (ograniczenie przeglądarki).
   - Ekran z 8 kolorowymi padami. Klik myszą albo klawisze 1–8 grają dźwięk, a pad błyska.
     Klawisze 1–8 są TYMCZASOWE i znikną w etapie 03, kiedy przejmie je warstwa wejścia.
   - ui/theme.css: ciemny motyw, duże czytelne fonty (PLAN.md §7).

7. Testy (Vitest)
   - Czyste funkcje: półtony na playbackRate, wybór głosu do kradzieży, choke, odwracanie i normalizacja
     tablic (audio/sampleOps.ts).

KRYTERIA UKOŃCZENIA
- npm test, npm run lint, npm run typecheck i npm run build przechodzą bez błędów i ostrzeżeń.
- Po kliknięciu wszystkie 8 dźwięków gra; open hat ucina się po uderzeniu w closed hat.
- Szybkie bębnienie w klawisz (ponad 20 uderzeń na sekundę) nie powoduje trzasków.

NA KONIEC
- Zaktualizuj PROGRESS.md (odhacz etap 01, dopisz uwagi), zrób commit.
- Napisz mi po polsku, jak uruchomić aplikację i co dokładnie sprawdzić ręcznie.
```
