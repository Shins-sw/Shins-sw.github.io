# PadBox: zasady dla Claude Code

Budujesz **PadBox**: sampler i sekwencer krokowy w przeglądarce, obsługiwany gamepadem.
Pełna specyfikacja jest w `PLAN.md`, a stan prac w `PROGRESS.md`.
**Na początku każdego zadania przeczytaj `PROGRESS.md`** oraz te sekcje `PLAN.md`, których dotyczy zadanie.

## Komunikacja
- Z użytkownikiem rozmawiaj **po polsku**, prostym językiem. Nie zakładaj, że zna Web Audio API.
- Kod, nazwy, komentarze i commity piszesz **po angielsku**. Etykiety w UI są po angielsku (PLAY, SEQ, SAMPLE, MIX…).
- Na końcu każdego etapu podaj **listę ręcznych testów z padem** (co nacisnąć, co powinno się stać).

## Polecenia
Uruchamiane w katalogu `gamepad-sampler/`:
- `npm run dev`: serwer deweloperski (http://localhost:5173)
- `npm test`: Vitest (jednorazowo, bez trybu watch)
- `npm run lint`: ESLint
- `npm run typecheck`: `tsc --noEmit`
- `npm run build`: build produkcyjny

Przed zgłoszeniem, że etap jest skończony, **muszą przejść `npm test`, `npm run lint`, `npm run typecheck` i `npm run build`**.
Jeśli coś nie przechodzi, napisz o tym wprost i pokaż błąd.

## Architektura (nie łam tych zasad)
- Przepływ jest jednokierunkowy: `input/` → `Action` → `state/` → (`ui/`, `audio/`). Szczegóły w PLAN.md §3.
- `audio/` i `sequencer/` **nie importują Reacta** ani niczego z `ui/`.
- UI nie tworzy ani nie modyfikuje węzłów Web Audio. Robi to tylko `AudioEngine`.
- Uderzenie w pad na żywo idzie skrótem do `AudioEngine.trigger()` z czasem `ctx.currentTime`, równolegle z akcją do store.
- **Nigdy nie odtwarzaj nut przez `setTimeout` ani `setInterval`.** Wszystkie dźwięki sekwencera planuje scheduler na czasie `AudioContext`.
- `input/` nie zna logiki trybów. Tryby to tabele przypisań w `input/mapping.ts`.
- Obliczenia (czasy kroków, swing, nudge, ratchet, kwantyzacja, operacje na patternach, zbocza przycisków, strefy martwe) piszesz jako **czyste funkcje z testami**.
- Stan projektu jest niemutowalny (nowe obiekty przy zmianie), żeby undo/redo i zapis były proste.
- Rzeczy odświeżane co klatkę (playhead, waveform, mierniki, błyski padów) rysujesz w canvasie albo przez refy w `requestAnimationFrame`, a nie przez `setState` co klatkę.

## Gamepad
- Używaj indeksów **standard mapping** (tabela w PLAN.md §5). Nie używaj przycisku 16 (Home/PS).
- Pad czytaj co ~4 ms. Licz zbocza (wciśnięcie, puszczenie), przytrzymanie, długie wciśnięcie (600 ms) i auto-powtarzanie (300 ms, potem co 70 ms).
- Strefa martwa gałek: radialna, domyślnie 0.15. Dla triggerów: 0.05.
- `navigator.getGamepads` musi być **wstrzykiwane**, żeby dało się je podmienić w testach.
- Wibracje tylko przez `haptics.ts`, z bezpiecznym brakiem działania, gdy przeglądarka ich nie obsługuje.
- Przycisk pada **nie odblokowuje** AudioContext. Potrzebny jest ekran startowy z kliknięciem lub klawiszem.

## Zależności
Dozwolone: `react`, `react-dom`, `idb`, `fflate`; dev: `vite`, `@vitejs/plugin-react`, `typescript`,
`vitest`, `eslint` z pluginami dla TS i Reacta. **Każdą inną zależność najpierw zaproponuj i zapytaj.**
Bierz aktualne stabilne wersje.

## Styl kodu
- TypeScript `strict`, bez `any` (wyjątki tylko z komentarzem, dlaczego).
- Małe moduły, jedna odpowiedzialność. Nazwane eksporty.
- Stałe muzyczne i czasowe w jednym miejscu (`sequencer/timing.ts`, `input/virtual.ts`), bez magicznych liczb rozsianych po kodzie.
- Bez trzasków: każde ucięcie głosu robi krótki fade-out (~5 ms). Żadnych skoków wartości gain, zawsze `setTargetAtTime` albo rampy.

## Zakres i git
- Rób **tylko** to, czego dotyczy bieżący prompt. Pomysły spoza zakresu zapisz w `PROGRESS.md` w sekcji „Pomysły na później”.
- Nie zmieniaj plików poza `gamepad-sampler/` (wyjątek: etap 12 i ignorowanie folderu w lincie głównego projektu).
- Po skończonym etapie zaktualizuj `PROGRESS.md` (odhacz punkty, dopisz uwagi i znane problemy) i zrób **commit** z opisowym komunikatem.
  Nie pushuj, dopóki użytkownik nie poprosi.
- Jeśli specyfikacja w PLAN.md okaże się zła albo niewykonalna, **zatrzymaj się i zaproponuj zmianę**. Po akceptacji zaktualizuj PLAN.md.
