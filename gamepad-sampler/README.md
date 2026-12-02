# PadBox: sampler i sekwencer sterowany gamepadem

Instrument w przeglądarce: **8 ścieżek z samplami, sekwencer krokowy 16–64 kroków,
granie na żywo** i edycja wszystkiego **padem od Xboxa lub PlayStation**.
Projekt budujesz sam na swoim komputerze z pomocą **Claude Code**, wklejając po kolei
gotowe prompty z folderu [`prompts/`](prompts/).

| Plik | Do czego służy |
|---|---|
| [`PLAN.md`](PLAN.md) | Pełny plan: technologia, architektura, model danych, **mapa przycisków pada**, etapy |
| [`CLAUDE.md`](CLAUDE.md) | Zasady dla Claude Code. Wczytuje się sam przy starcie, więc nie musisz go wklejać |
| [`PROGRESS.md`](PROGRESS.md) | Lista etapów. Claude odhacza je po każdym prompcie, więc wie, gdzie skończyliście |
| [`prompts/`](prompts/) | Prompty do wklejenia, po jednym na etap |

---

## 1. Co przygotować na PC (jednorazowo)

1. **Node.js 22 LTS** (albo 20+): https://nodejs.org. Sprawdź wersję: `node -v`
2. **Git**: `git --version`
3. **Claude Code**: instrukcja instalacji na https://code.claude.com/docs. Potem uruchom `claude` i się zaloguj.
4. **Chrome albo Edge**. Mają najlepszą obsługę Gamepad API, wibracji i niskich opóźnień audio.
5. **Gamepad**:
   - Pad Xbox (USB lub Bluetooth) działa od razu.
   - DualSense i DualShock 4 działają w Chrome i Edge przez USB lub Bluetooth.
   - 8BitDo i inne: przełącz w tryb **X-input**.
6. Opcjonalnie **mikrofon**, jeśli chcesz nagrywać własne sample.

## 2. Pobranie projektu

```bash
git clone https://github.com/Shins-sw/Shins-sw.github.io.git
cd Shins-sw.github.io
git checkout claude/sampler-sequencer-gamepad-nps3mm
cd gamepad-sampler
claude
```

> **Uruchamiaj `claude` z wnętrza folderu `gamepad-sampler/`.** Wtedy Claude od razu
> wczytuje tutejszy `CLAUDE.md` z zasadami projektu.

## 3. Jak pracować z promptami

Masz dwa sposoby:

- **A. Wklejasz.** Otwórz plik promptu, skopiuj blok tekstu (na GitHubie jest przycisk kopiowania) i wklej do Claude Code.
- **B. Odsyłasz do pliku.** Wpisz w Claude Code na przykład:
  `Wykonaj polecenia z pliku prompts/01-szkielet-i-silnik-audio.md`
  To krótsze i działa tak samo.

**Rytm pracy przy każdym etapie:**

1. Wpisz `/clear`, żeby zacząć etap od czystego kontekstu. Wiedza o projekcie zostaje w `CLAUDE.md`, `PLAN.md` i `PROGRESS.md`.
2. Naciśnij **Shift+Tab** i włącz **tryb planowania** (plan mode). Wklej prompt.
3. Przeczytaj plan od Claude. Popraw go albo zatwierdź.
4. Claude pisze kod, uruchamia testy i zapisuje zmiany w gicie (commit).
5. **Ty testujesz padem:** `npm run dev`, a potem otwierasz adres z terminala (zwykle http://localhost:5173).
   Claude na końcu etapu poda listę rzeczy do sprawdzenia.
6. Jeśli coś nie działa, użyj promptu [`U1-napraw-blad.md`](prompts/U1-napraw-blad.md).

## 4. Kolejność promptów

| # | Prompt | Efekt po etapie |
|---|---|---|
| 01 | [Szkielet i silnik audio](prompts/01-szkielet-i-silnik-audio.md) | Aplikacja startuje, 8 syntetycznych dźwięków gra z klawiatury |
| 02 | [Wejście: gamepad i klawiatura](prompts/02-wejscie-gamepad.md) | Pad jest wykrywany, ekran diagnostyczny pokazuje przyciski i gałki |
| 03 | [Tryb PLAY](prompts/03-tryb-play.md) | **Grasz na padzie**: 8 padów, dynamika na RT, note repeat na LT, filtr na gałce |
| 04 | [Silnik sekwencera](prompts/04-silnik-sekwencera.md) | Precyzyjny zegar, patterny, swing, testy |
| 05 | [Tryb SEQ](prompts/05-tryb-seq.md) | Programujesz rytm padem na siatce 8×16, z cofaniem zmian |
| 06 | [Nagrywanie na żywo](prompts/06-nagrywanie-na-zywo.md) | Nagrywasz grę do patternu z kwantyzacją; metronom; wibracje |
| 07 | [Tryb SAMPLE](prompts/07-tryb-sample.md) | Wycinanie fragmentu, pitch, odwracanie, obwiednia, **nagrywanie z mikrofonu**, import plików |
| 08 | [Tryb MIX i efekty](prompts/08-tryb-mix-i-efekty.md) | Mikser, delay, pogłos, kompresor i limiter |
| 09 | [Zapis, menu i eksport](prompts/09-zapis-i-eksport.md) | Autozapis w przeglądarce, menu pod przytrzymanym Back, eksport WAV i .zip |
| 10 | [Ustawienia i szlify](prompts/10-menu-ustawienia-szlify.md) | Zmiana przypisań przycisków, strefy martwe, ikony Xbox/PS, pomoc, instrukcja gry |
| 11 | [Opcjonalnie: song mode, chop, MIDI](prompts/11-opcjonalnie-song-chop-midi.md) | Łańcuch patternów, cięcie pętli na pady, zegar MIDI |
| 12 | [Opcjonalnie: publikacja na stronie](prompts/12-opcjonalnie-publikacja.md) | Instrument pod adresem `twojastrona/sampler/`, działa też offline |

**Prompty pomocnicze:**
[U1 Napraw błąd](prompts/U1-napraw-blad.md) ·
[U2 Przegląd i porządki](prompts/U2-przeglad-i-porzadki.md) ·
[U3 Wznowienie po przerwie](prompts/U3-wznowienie-pracy.md) ·
[U4 Nowa funkcja](prompts/U4-nowa-funkcja.md)

## 5. Wskazówki

- **Najpierw kliknij.** Przeglądarka nie pozwala włączyć dźwięku samym przyciskiem pada.
  Po otwarciu strony trzeba raz kliknąć myszą albo nacisnąć klawisz. Aplikacja wyświetli o tym komunikat.
- Do grania na żywo podłącz **pad przez USB i słuchawki przewodowe**.
  Bluetooth w obu miejscach dodaje wyczuwalne opóźnienie.
- Etapy 01–05 to minimum, żeby **grać i programować rytmy**. Potem możesz przerwać i wrócić później
  z promptem U3.
- Prompty są szczegółowe, ale to Ty decydujesz. Jeśli plan Claude Ci nie pasuje, napisz mu, co zmienić,
  zanim go zatwierdzisz.
