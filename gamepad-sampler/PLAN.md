# PadBox: plan projektu

## 1. Cel

Instrument muzyczny w przeglądarce, na którym **grasz i programujesz wyłącznie padem**,
siedząc na kanapie. Wszystko ma być czytelne z 2 metrów od ekranu.

**Zakres wersji 1.0 (etapy 01–10):**
- 8 ścieżek, każda z jednym samplem i własnymi parametrami;
- domyślny zestaw perkusyjny **syntezowany w kodzie** (brak plików, brak problemów z licencją);
- granie na żywo z dynamiką, note repeat, mute'ami i filtrem DJ;
- sekwencer krokowy: 8 patternów (A–H) po 1–64 kroków, swing, a w każdym kroku
  głośność, pitch, prawdopodobieństwo, przesunięcie w czasie i ratchet;
- nagrywanie gry na żywo do patternu z kwantyzacją;
- edycja sampla (start i koniec, pitch, odwrócenie, attack i release, choke) oraz nagrywanie z mikrofonu;
- mikser z wysyłkami na delay i pogłos, kompresor i limiter na sumie;
- zapis projektów w przeglądarce (IndexedDB), eksport WAV, eksport i import projektu jako .zip;
- zmiana przypisań przycisków, strefy martwe gałek, ikony Xbox lub PlayStation, legenda przycisków na ekranie.

**Poza zakresem 1.0** (etap 11 albo później): song mode, chop pętli, MIDI, automatyzacja, wiele projektów naraz.

---

## 2. Technologia i powody wyboru

| Warstwa | Wybór | Dlaczego |
|---|---|---|
| Platforma | **Przeglądarka (Chrome/Edge)** | Gamepad API i Web Audio API są wbudowane: zero instalacji, działa na Windows, Mac i Linux, można opublikować na Twojej stronie GitHub Pages |
| Build | **Vite + TypeScript (strict)** | Szybko, tak samo jak reszta Twojego repo |
| UI | **React 18** + CSS (bez bibliotek UI) | Znasz z portfolio. Elementy odświeżane 60 razy na sekundę (playhead, waveform, mierniki) idą na **canvas lub refy**, nie przez stan Reacta |
| Audio | **Web Audio API**: `AudioBufferSourceNode`, `GainNode`, `BiquadFilterNode`, `ConvolverNode`, `DynamicsCompressorNode` | Precyzyjne planowanie dźwięku w czasie `AudioContext.currentTime` |
| Zegar sekwencera | Wzorzec **lookahead scheduler** („A Tale of Two Clocks”): tyknięcie co 25 ms z Web Workera, planowanie 100 ms do przodu | Timing co do próbki, odporny na zacinanie się UI i na zminimalizowaną kartę |
| Wejście | **Gamepad API** (`mapping === "standard"`), własny poller z wykrywaniem zboczy | Jednakowe indeksy przycisków dla Xbox i PS |
| Zapis | **IndexedDB** przez bibliotekę `idb`; .zip przez `fflate` | Sample to duże bloby, `localStorage` się do tego nie nadaje |
| Testy | **Vitest** dla czystej logiki | Zegar, kwantyzacja, operacje na patternach, wykrywanie zboczy przycisków (z atrapą `getGamepads`) |

Dozwolone zależności: `react`, `react-dom`, `idb`, `fflate`; dev: `vite`, `@vitejs/plugin-react`,
`typescript`, `vitest`, `eslint` i jego pluginy. Każda inna zależność wymaga pytania do użytkownika.

---

## 3. Architektura

Przepływ danych idzie **w jedną stronę**:

```
 Gamepad / klawiatura
        │  (odczyt co ~4 ms)
        ▼
 input/   InputManager: stan przycisków, zbocza (wciśnięcie, puszczenie, przytrzymanie, długie wciśnięcie, auto-powtarzanie), strefy martwe
        │  VirtualButton + tryb  →  bindings (mapping.ts)
        ▼
 Action  (np. {type:"pad.hit", track:3, velocity:0.9})
        │
        ▼
 state/   Store: projekt + stan UI (tryb, kursor, zaznaczenie), historia undo/redo
        │  subskrypcje
        ├──────────────► ui/      React: widoki trybów, legenda, nakładki
        └──────────────► audio/   AudioEngine: ścieżki, głosy, efekty, master
                         sequencer/ Scheduler planuje kroki na czasie AudioContext
```

Zasady:
- **`audio/` i `sequencer/` nie importują Reacta.** UI nigdy nie dotyka węzłów audio bezpośrednio.
- **Wejście nie zna logiki.** `input/` produkuje akcje; tryby to tylko inne tabele przypisań.
- **Akcje „na żywo” (uderzenie w pad) idą skrótem** prosto do `AudioEngine.trigger()`, a do store
  trafiają równolegle. Dźwięk nie może czekać na Reacta.
- Cała logika, która da się wyliczyć bez przeglądarki (czasy kroków, swing, kwantyzacja, operacje na
  patternach, wykrywanie zboczy), jest w **czystych funkcjach z testami**.

### Struktura katalogów

```
gamepad-sampler/
  index.html
  package.json, vite.config.ts, tsconfig.json, vitest.config.ts (albo w vite.config)
  src/
    main.tsx, App.tsx
    audio/
      context.ts        // jeden AudioContext, odblokowanie gestem użytkownika, informacje o opóźnieniu
      engine.ts         // AudioEngine: ścieżki (channel strips), trigger(), master bus
      voice.ts          // pojedynczy głos: source + obwiednia; limit polifonii, kradzież głosów, choke
      defaultKit.ts     // synteza 8 dźwięków przez OfflineAudioContext
      fx.ts             // delay synchronizowany z tempem, pogłos (generowana odpowiedź impulsowa), filtr DJ
      recorder.ts       // nagrywanie z mikrofonu → AudioBuffer
      wav.ts            // kodowanie i dekodowanie WAV, eksport przez OfflineAudioContext
      sampleOps.ts      // normalizacja, przycinanie ciszy, odwracanie (czyste funkcje na Float32Array)
    sequencer/
      model.ts          // typy Project/Track/Pattern/Step + fabryki domyślne
      timing.ts         // czyste funkcje: długość kroku, swing, nudge, ratchet, kwantyzacja
      scheduler.ts      // lookahead scheduler (ticker w Web Workerze)
      transport.ts      // play/stop, pozycja, kolejka zmiany patternu, metronom
      patternOps.ts     // toggle/clear/rotate/copy/paste/resize (niemutujące)
    input/
      gamepad.ts        // GamepadPoller (wstrzykiwane getGamepads), stan i zbocza
      keyboard.ts       // klawiatura emituje te same VirtualButton
      virtual.ts        // typ VirtualButton/VirtualAxis + indeksy standard mapping
      mapping.ts        // tabele przypisań per tryb, zapis zmian przypisań
      repeat.ts         // auto-powtarzanie D-pada i gałek
      haptics.ts        // wibracje (vibrationActuator), bezpieczne gdy brak wsparcia
      glyphs.ts         // etykiety Xbox / PlayStation / klawiatura
    state/
      store.ts          // mały store + useSyncExternalStore
      actions.ts        // unia typów Action + reducer
      history.ts        // undo/redo (snapshoty patternów i ścieżek)
    storage/
      db.ts             // IndexedDB: projects, samples (Blob WAV), settings
      projectIO.ts      // eksport i import .zip (project.json + samples/*.wav)
    ui/
      ModeBar.tsx, TransportBar.tsx, ButtonLegend.tsx
      play/PadView.tsx                 // dwa „diamenty” jak na padzie
      seq/StepGrid.tsx (canvas)        // siatka 8×N + playhead
      sample/SampleView.tsx, Waveform.tsx (canvas)
      mix/MixerView.tsx
      overlays/StartOverlay.tsx, Menu.tsx, Settings.tsx, GamepadDebug.tsx, Toast.tsx
      theme.css
  tests/ (albo *.test.ts obok plików)
```

---

## 4. Model danych

```ts
type Project = {
  version: 1;
  id: string; name: string;
  bpm: number;            // 40–240
  swing: number;          // 0–0.75: nieparzyste 1/16 opóźnione o swing × krok × 0.5 (0 = prosto, 0.667 = shuffle triolowy)
  tracks: Track[];        // zawsze 8
  patterns: Pattern[];    // zawsze 8 (A–H)
  currentPattern: number;
  songChain: number[];    // etap 11
};

type Track = {
  id: string; name: string; color: string;
  sampleId: string | null;
  gain: number;           // 0–1.5
  pan: number;            // -1..1
  mute: boolean; solo: boolean;
  pitch: number;          // półtony -24..24
  start: number; end: number;   // 0–1, ułamek długości sampla
  reverse: boolean;
  attack: number; release: number;  // sekundy
  playMode: "oneshot" | "gate";
  chokeGroup: 0 | 1 | 2 | 3 | 4;    // 0 = brak (np. otwarty i zamknięty hi-hat w tej samej grupie)
  cutoff: number;         // Hz, filtr dolnoprzepustowy ścieżki
  delaySend: number; reverbSend: number; // 0–1
};

type Step = {
  on: boolean;
  velocity: number;       // 0–1
  pitch: number;          // przesunięcie w półtonach, dodawane do Track.pitch
  probability: number;    // 0–1
  nudge: number;          // -0.5..0.5 długości kroku
  ratchet: 1 | 2 | 3 | 4; // ile razy uderzyć w obrębie kroku
};

type Pattern = {
  id: string; name: string;  // "A".."H"
  length: number;            // 1–64 kroków (krok = 1/16)
  steps: Step[][];           // [track][step], zawsze 64 kroki (zmiana długości nie kasuje danych)
};

type SampleMeta = { id: string; name: string; duration: number; sampleRate: number; source: "kit" | "import" | "mic" };
// Dane audio: Blob WAV w IndexedDB, w pamięci AudioBuffer w cache silnika.
```

Stan UI (nie zapisywany w projekcie): `mode`, `cursor {track, step}`, `selectedTrack`,
`sampleParamIndex`, `recordArmed`, `metronome`, `queuedPattern`, `overlay`.

---

## 5. Mapa przycisków pada

Indeksy według Gamepad API, standard mapping:

| Idx | Xbox | PlayStation | Klawiatura (zastępczo) |
|---|---|---|---|
| 0 | A | ✕ Cross | K |
| 1 | B | ○ Circle | L |
| 2 | X | □ Square | J |
| 3 | Y | △ Triangle | I |
| 4 | LB | L1 | Q |
| 5 | RB | R1 | E |
| 6 | LT (analog) | L2 (analog) | 1 |
| 7 | RT (analog) | R2 (analog) | 3 |
| 8 | View / Back | Share / Create | Tab |
| 9 | Menu / Start | Options | Spacja |
| 10 | L3 | L3 | Z |
| 11 | R3 | R3 | C |
| 12–15 | D-pad ↑ ↓ ← → | D-pad ↑ ↓ ← → | W S A D |
| osie 0/1 | lewa gałka X/Y | lewa gałka X/Y | Shift + strzałki |
| osie 2/3 | prawa gałka X/Y | prawa gałka X/Y | strzałki |

Klawiatura tworzy dwa „diamenty” jak na padzie: W/A/S/D po lewej i I/J/K/L po prawej.

### Globalne (w każdym trybie)

| Przycisk | Akcja |
|---|---|
| **Start** | Play / Stop |
| **Back** (krótko) | Następny tryb: PLAY → SEQ → SAMPLE → MIX → PLAY |
| **Back** (przytrzymanie 600 ms) | Menu: zapis, wczytanie, eksport, ustawienia, pomoc |
| **L3** | Uzbrojenie nagrywania (REC) |
| **R3** | Metronom wł./wył. |

### Tryb PLAY: granie na żywo

Układ padów na ekranie odwzorowuje kontroler: **lewy „diament” to D-pad, prawy to przyciski akcji.**

| Przycisk | Pad (domyślny dźwięk) |
|---|---|
| D-pad ↓ | 1 Kick |
| D-pad ← | 2 Snare |
| D-pad → | 3 Clap |
| D-pad ↑ | 4 Tom |
| A | 5 Closed hat |
| X | 6 Open hat (ta sama grupa choke co 5) |
| B | 7 Rim |
| Y | 8 Perc / cowbell |

| Modyfikator | Działanie |
|---|---|
| **RT** (analog) | Dynamika: bez RT siła = 0.8; z RT siła = 0.3 + 0.7 × głębokość wciśnięcia |
| **LT** (analog) | Note repeat trzymanych padów, zsynchronizowany z tempem: płytko 1/8, średnio 1/16, do końca 1/32 |
| **LB** (trzymany) | Tryb melodyczny: 8 przycisków gra **wybraną ścieżkę** na 8 stopniach skali (domyślnie moll pentatoniczna, 2 oktawy) |
| **RB** + pad | Wycisza lub przywraca tę ścieżkę (mute na żywo) |
| Prawa gałka X | Filtr DJ na sumie: w lewo dolnoprzepustowy, w prawo górnoprzepustowy, środek wyłączony |
| Prawa gałka Y | W górę: wrzut na delay; w dół: wrzut na pogłos (chwilowo, póki trzymasz) |
| Lewa gałka X | Pitch bend ±2 półtony dla grających głosów wybranej ścieżki |

Ostatnio uderzony pad staje się **wybraną ścieżką** (używaną w trybach SEQ, SAMPLE i MIX).

### Tryb SEQ: programowanie kroków

| Przycisk | Akcja |
|---|---|
| D-pad / lewa gałka | Kursor: ↑↓ ścieżka, ←→ krok (auto-powtarzanie po 300 ms, co 70 ms) |
| **A** | Włącza lub wyłącza krok |
| **X** | Odsłuch ścieżki pod kursorem |
| **Y** (trzymany) + prawa gałka | Edycja kroku: oś Y = siła, oś X = pitch (±12 półtonów) |
| **Y** + LB / RB | Prawdopodobieństwo −/+ 10% |
| **Y** + LT / RT | Nudge −/+ (przesunięcie w czasie) |
| **Y** + A | Ratchet 1 → 2 → 3 → 4 → 1 |
| **B** (trzymany) = SHIFT | B + ←/→: obrót kroków ścieżki · B + LT/RT: długość patternu −/+ 1 · B + A: wyczyść ścieżkę · B + X: kopiuj pattern · B + Y: wklej pattern · B + LB: cofnij · B + RB: ponów |
| **LB / RB** | Poprzedni / następny pattern (A–H). Podczas odtwarzania zmiana wchodzi od początku następnego taktu patternu |
| **LT / RT** | Tempo −/+ 1 BPM (auto-powtarzanie) |
| Prawa gałka X | Swing (zmiana ciągła, szybkość zależna od wychylenia) |

Patterny dłuższe niż 16 kroków: siatka pokazuje stronę 16 kroków, a kursor przewija strony automatycznie.

### Tryb SAMPLE: edycja dźwięku wybranej ścieżki

| Przycisk | Akcja |
|---|---|
| **LB / RB** | Poprzednia / następna ścieżka |
| D-pad ↑↓ | Wybór parametru: Sample, Start, End, Pitch, Gain, Attack, Release, Reverse, Play mode, Choke, Cutoff |
| D-pad ←→ | Zmiana wartości (z **RT** trzymanym: krok ×10) |
| Prawa gałka X | Przesuwanie punktu **start** na waveformie |
| Lewa gałka X | Przesuwanie punktu **end** |
| **A** | Odsłuch |
| **X** (trzymany) | **Nagrywanie z mikrofonu**; puszczenie kończy nagranie. Automatycznie przycina ciszę, normalizuje i przypisuje sampel do ścieżki |
| **Y** | Przeglądarka sampli: ↑↓ wybór, A przypisz, B anuluj (podgląd przy przewijaniu) |
| **B** + X / Y | Normalizuj / przytnij ciszę |

Import plików (WAV, MP3, OGG, FLAC): przeciągnij je na okno albo użyj przycisku myszą.
Przeglądarka nie pozwala otworzyć okna wyboru pliku przyciskiem pada.

### Tryb MIX

| Przycisk | Akcja |
|---|---|
| D-pad ←→ | Wybór ścieżki |
| D-pad ↑↓ | Głośność ścieżki |
| **A / B** | Mute / Solo |
| Prawa gałka X | Panorama |
| **Y** (trzymany) + prawa gałka | Oś Y = wysyłka na delay, oś X = wysyłka na pogłos |
| **LT / RT** | Głośność główna −/+ |
| **X** | Reset ścieżki do ustawień domyślnych miksu |

### Menu (przytrzymaj Back)

D-pad nawigacja, A wybór, B wstecz. Pozycje: Zapisz · Wczytaj · Nowy projekt · Eksport patternu do WAV ·
Eksport projektu .zip · Ustawienia (przypisania przycisków, strefy martwe, ikony Xbox/PS, wibracje,
podgląd opóźnień, diagnostyka pada) · Pomoc.

---

## 6. Kluczowe decyzje techniczne (do pilnowania)

1. **Odblokowanie audio.** `AudioContext` startuje dopiero po kliknięciu lub klawiszu, bo przyciski pada
   **nie są** gestem użytkownika dla przeglądarki. Ekran startowy: „Kliknij lub naciśnij dowolny klawisz”.
2. **Odczyt pada co ~4 ms** (`setInterval`, zatrzymywany gdy karta jest niewidoczna), a nie tylko co
   klatkę rAF (16 ms). Mniejsze opóźnienie przy graniu na żywo.
3. **Uderzenie na żywo** gra natychmiast (`ctx.currentTime`), bez czekania na scheduler.
4. **Sekwencer planuje** na `AudioContext.currentTime` z wyprzedzeniem 100 ms; ticker działa w Web Workerze,
   więc nie zwalnia w tle. Nigdy nie wolno odtwarzać nut z `setTimeout`.
5. **Kwantyzacja nagrania na żywo**: czas uderzenia minus `outputLatency`, zaokrąglony do najbliższego
   kroku. Uderzenie tuż przed „jedynką” trafia na krok 1, a nie na koniec patternu.
6. **Głosy**: limit 32, kradzież najstarszego głosu, choke groups, krótki fade-out (5 ms) przy ucięciu
   (bez trzasków).
7. **Waveform i playhead** rysowane na canvasie w rAF. React renderuje tylko przy zmianie stanu.
8. **Kontext audio** z `latencyHint: "interactive"`. W ustawieniach widać `baseLatency` i `outputLatency`.
9. **Brak pada** albo rozłączenie: toast, a cała obsługa działa dalej z klawiatury.
10. **Pad niestandardowy** (`mapping !== "standard"`): ostrzeżenie i propozycja przypisania przycisków od nowa w ustawieniach.

---

## 7. Wygląd

- Ciemny motyw, duży kontrast, czcionki co najmniej 18 px. Czytelne z kanapy.
- Każda ścieżka ma stały kolor (pad, wiersz siatki, pasek miksera).
- Na górze: tryb (PLAY / SEQ / SAMPLE / MIX), pattern, BPM, swing, REC i metronom, pozycja.
- Na dole zawsze **legenda przycisków** dla aktywnego trybu, z ikonami Xbox albo PS (wykrywane z
  `gamepad.id`, do zmiany w ustawieniach). Gdy trzymasz modyfikator (B, Y, LB, RB), legenda pokazuje,
  co on zmienia.
- Pady błyskają przy uderzeniu z jasnością proporcjonalną do siły.
- Działa także na ekranie 1280×720 (laptop podłączony do TV).

---

## 8. Etapy i kryteria ukończenia

| # | Etap | Gotowe, gdy… |
|---|---|---|
| 01 | Szkielet i silnik audio | `npm run dev` startuje; po kliknięciu klawisze 1–8 grają 8 syntetycznych dźwięków; choke hi-hatów działa; `npm test`, `lint` i `build` przechodzą |
| 02 | Wejście | Ekran diagnostyki pokazuje na żywo wszystkie przyciski i osie; zbocza, przytrzymanie, długie wciśnięcie i auto-powtarzanie mają testy; klawiatura emituje te same zdarzenia |
| 03 | Tryb PLAY | Wszystkie przypisania z §5 PLAY działają; odczuwalnie brak opóźnienia (USB) |
| 04 | Silnik sekwencera | Testy timing.ts (swing, nudge, ratchet, kwantyzacja); pattern gra równo przez 5 minut przy zminimalizowanej karcie |
| 05 | Tryb SEQ | Pełna edycja padem według §5 SEQ; undo/redo; playhead płynny |
| 06 | Nagrywanie na żywo | REC + Play nagrywa uderzenia z kwantyzacją; metronom z akcentem na „raz”; wibracja na „raz” (opcja); kolejka patternów |
| 07 | Tryb SAMPLE | Edycja parametrów z waveformem; mikrofon; import plików przeciąganiem; przeglądarka sampli |
| 08 | Tryb MIX i efekty | Mikser z §5; delay zsynchronizowany z tempem; pogłos; limiter chroni przed przesterowaniem |
| 09 | Zapis, menu i eksport | Autozapis; menu pod przytrzymanym Back; zapis, wczytanie i nowy projekt; eksport WAV identyczny z odsłuchem; .zip w obie strony |
| 10 | Ustawienia i szlify | Zmiana przypisań, strefy martwe, ikony, legenda kontekstowa, pomoc, INSTRUKCJA.md; brak ostrzeżeń w konsoli |
| 11 | Opcjonalnie | Song mode, chop na 8 padów, MIDI clock out |
| 12 | Opcjonalnie | Build pod `/sampler/` na stronie, PWA offline |

---

## 9. Ryzyka

| Ryzyko | Co robimy |
|---|---|
| Opóźnienie Bluetooth (pad i słuchawki) | Zalecamy USB i przewodowe słuchawki; pokazujemy opóźnienie w ustawieniach |
| Firefox: inne indeksy, brak wibracji | Cel: Chrome/Edge; w Firefoxie tylko „best effort” plus zmiana przypisań |
| Przycisk Home/PS (indeks 16) często niedostępny | Nie używamy go |
| Duże sample zapychają pamięć | Limit długości nagrania z mikrofonu (30 s) i importu (60 s), z ostrzeżeniem |
| Zamieszanie stanu między Reactem a audio | Jednokierunkowy przepływ (§3), audio nie importuje Reacta |
