# 03 · Tryb PLAY: granie na żywo

**Wymaga:** 01–02 · **Tryb planowania:** tak · **Efekt:** grasz na padzie: 8 padów, dynamika, note repeat,
tryb melodyczny, mute'y na żywo, filtr DJ i pitch bend.

```text
Przeczytaj CLAUDE.md, PROGRESS.md i PLAN.md (§5: tryb PLAY i globalne, §6 pkt 3, §7).

ZADANIE: etap 03, tryb PLAY.

1. Przypisania w input/mapping.ts dla trybu PLAY, dokładnie według tabel z PLAN.md §5:
   - D-pad ↓ ← → ↑ to pady 1–4, a A X B Y to pady 5–8.
   - Uderzenie idzie skrótem do AudioEngine.trigger() z czasem ctx.currentTime prosto z ticka wejścia
     (bez czekania na React). Równolegle akcja pad.hit trafia do store: wybrana ścieżka i błysk.
   - RT: dynamika (bez RT 0.8; z RT 0.3 + 0.7 × wartość).
   - LT: note repeat trzymanych padów. Strefy: do 0.33 to 1/8, do 0.66 to 1/16, wyżej 1/32.
     Zmiana strefy w trakcie działa płynnie. Planuj uderzenia na czasie AudioContext z małym
     wyprzedzeniem, nigdy setTimeout. Zrób to przez interfejs ClockSource: teraz z własną siatką
     (zaczynającą się w chwili wciśnięcia), a w etapie 04 podepniemy pod nią siatkę transportu.
     Tempo bierz z projektu (na razie stałe 120 BPM w modelu).
   - LB trzymany: tryb melodyczny. 8 przycisków gra wybraną ścieżkę na stopniach molowej pentatoniki,
     2 oktawy: 0, 3, 5, 7, 10, 12, 15, 17 półtonów. Kolejność: D-pad ↓ ← → ↑, potem A X B Y.
   - RB + pad: mute lub unmute tej ścieżki (bez grania dźwięku).
   - Prawa gałka X: filtr DJ na sumie (lewo LP, prawo HP, środek przepuszcza wszystko).
     Mapowanie częstotliwości wykładnicze, zmiany wygładzone (setTargetAtTime).
   - Lewa gałka X: pitch bend ±2 półtony przez AudioParam detune grających głosów wybranej ścieżki
     oraz nowych uderzeń.
   - Prawa gałka Y (wrzut na delay lub pogłos): efekty powstaną w etapie 08. Przypisanie ma istnieć,
     ale w legendzie ma być wyszarzone z dopiskiem „etap 08”.
   - playMode "gate": głos gra, póki trzymasz przycisk, a puszczenie robi release z obwiedni.
     Zaimplementuj teraz (TODO z etapu 01).

2. UI: ui/play/PadView.tsx
   - Dwa „diamenty” ułożone jak przyciski na padzie: lewy dla D-pada, prawy dla A/B/X/Y.
   - Każdy pad pokazuje kolor ścieżki, nazwę, ikonę przycisku (Xbox lub PS z glyphs.ts) i stan mute
     (przekreślenie lub wyszarzenie). Wybrana ścieżka ma obwódkę.
   - Błysk przy uderzeniu z jasnością zależną od siły, przez rAF i refy, nie setState co klatkę.
   - W trybie melodycznym pady pokazują nazwy nut zamiast nazw ścieżek.
   - Na górze ModeBar (PLAY / SEQ / SAMPLE / MIX; nieaktywne tryby z dopiskiem „wkrótce”).

3. ui/ButtonLegend.tsx
   - Pasek legendy na dole, generowany automatycznie z tabeli przypisań (pole label) dla aktywnego
     trybu i przycisków globalnych.
   - Gdy trzymasz modyfikator (LB, RB, LT, RT), legenda pokazuje, co on zmienia.

4. Usuń tymczasowe klawisze 1–8 z etapu 01, bo klawiatura działa teraz przez warstwę wejścia
   (W A S D oraz I J K L według PLAN.md §5).

5. Testy: krzywa dynamiki, strefy note repeat, mapowanie skali na przyciski, mapowanie gałki na
   częstotliwość filtra (w tym martwy środek), siatka note repeat (czasy uderzeń przy zmianie strefy).

KRYTERIA UKOŃCZENIA
- Wszystkie testy, lint, typecheck i build przechodzą.
- Gra na padzie przez USB nie ma wyczuwalnego opóźnienia, a szybkie bębnienie dwoma kciukami działa bez zgubionych uderzeń.
- Note repeat jest równy i przyspiesza wraz z głębokością LT.

NA KONIEC: zaktualizuj PROGRESS.md, zrób commit i podaj mi listę ręcznych testów z padem
(z krótkim „ćwiczeniem”, np. prosty rytm do zagrania).
```
