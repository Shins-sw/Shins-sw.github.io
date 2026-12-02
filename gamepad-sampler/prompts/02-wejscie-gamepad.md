# 02 · Warstwa wejścia: gamepad i klawiatura

**Wymaga:** 01 · **Tryb planowania:** tak · **Efekt:** pad jest wykrywany, ekran diagnostyczny pokazuje na żywo
wszystkie przyciski i gałki, a cała logika wejścia ma testy.

> Podłącz pad **przed** testowaniem. Chrome pokazuje pad dopiero po pierwszym naciśnięciu dowolnego przycisku.

```text
Przeczytaj CLAUDE.md, PROGRESS.md i PLAN.md (§3 oraz §5, a w nim tabelę indeksów, §6 pkt 2 i 9–10).

ZADANIE: etap 02, warstwa wejścia (gamepad i klawiatura), bez logiki trybów.

1. input/virtual.ts
   - Typy VirtualButton: A, B, X, Y, LB, RB, LT, RT, BACK, START, L3, R3, UP, DOWN, LEFT, RIGHT
     oraz VirtualAxis: LX, LY, RX, RY. Tabela indeksów standard mapping według PLAN.md §5.
   - Stałe czasowe w jednym miejscu: długie wciśnięcie 600 ms, auto-powtarzanie 300 ms, potem co 70 ms,
     strefa martwa gałek 0.15 (radialna, z przeskalowaniem), triggerów 0.05,
     histereza triggera jako przycisku: 0.55 wciśnięcie / 0.45 puszczenie.

2. input/gamepad.ts, czyli GamepadPoller
   - getGamepads i zegar (now) wstrzykiwane w konstruktorze, żeby testy mogły je podmienić.
   - Wybiera aktywny pad (pierwszy z mapping "standard", inaczej pierwszy dostępny z ostrzeżeniem),
     obsługuje podłączenie i odłączenie, rozpoznaje rodzinę pada z gamepad.id (xbox / playstation / generic).
   - Każdy odczyt daje ramkę stanu: dla przycisku pressed, value (analog), justPressed, justReleased i heldMs;
     dla osi wartość po strefie martwej.

3. input/keyboard.ts
   - Klawiatura emituje TE SAME VirtualButton według tabeli z PLAN.md §5. Strzałki to oś prawej gałki
     (wartości ±1), a Shift trzymany ze strzałkami daje oś lewej gałki.
   - preventDefault dla Tab, spacji i strzałek. Ignoruj e.repeat. Nie przechwytuj klawiszy, gdy fokus
     jest w polu tekstowym.

4. input/InputManager (plik według uznania)
   - Odczyt co ~4 ms (setInterval). Łączy pad i klawiaturę w jeden stan.
   - Generuje zdarzenia: press, release, tap (puszczenie przed długim wciśnięciem), hold (po 600 ms),
     repeat (auto-powtarzanie dla D-pada i dla gałek użytych jako kierunek, próg 0.5).
   - Udostępnia bieżące wartości osi i triggerów (do sterowania ciągłego w kolejnych etapach).

5. input/mapping.ts
   - Tabela przypisań: { scope: tryb albo "global", button, modifiers?: VirtualButton[],
     on: "press" | "release" | "tap" | "hold" | "repeat", action, label (krótki opis do legendy) }.
   - Rozstrzyganie: wygrywa przypisanie z większą liczbą modyfikatorów. Jeśli modyfikator
     (np. B w SEQ) został użyty w kombinacji, jego własne tap i release są „zużyte” i nic nie robią.
   - Akcje to unia typów w state/actions.ts. Na razie dodaj tylko globalne: START tap → transport.toggle
     (na razie no-op z logiem), BACK tap → mode.next, BACK hold → menu.open (no-op).
   - Stan trybu (PLAY/SEQ/SAMPLE/MIX) w store, choć na razie bez widoków.

6. state/store.ts i state/actions.ts
   - Prosty store z useSyncExternalStore i reducerem. Projekt niemutowalny.

7. input/haptics.ts i input/glyphs.ts
   - pulse(strength, ms) przez vibrationActuator.playEffect("dual-rumble"), bezpieczny no-op przy braku wsparcia.
   - Etykiety przycisków dla Xbox (A/B/X/Y, LB, RT…), PlayStation (✕ ○ □ △, L1, R2…) i klawiatury.

8. ui/overlays/GamepadDebug.tsx
   - Nakładka otwierana klawiszem F1 (później także z menu). Pokazuje: id pada, mapping, rodzinę,
     wszystkie przyciski (podświetlenie i wartości analogowe), obie gałki jako punkty w kole
     (surowo i po strefie martwej), triggery jako paski, ostatnie 10 zdarzeń (press/tap/hold/repeat),
     rzeczywistą częstotliwość odczytu w Hz oraz przycisk testu wibracji.
   - Odświeżanie przez requestAnimationFrame i refy, bez setState co klatkę.
   - Toast przy podłączeniu i odłączeniu pada.

9. Testy (Vitest) z atrapą getGamepads i sztucznym zegarem
   - zbocza, tap kontra hold, auto-powtarzanie (czasy), gałka jako kierunek, radialna strefa martwa
     z przeskalowaniem, histereza triggerów, rozstrzyganie przypisań z modyfikatorami i „zużycie”
     modyfikatora, mapowanie klawiatury, odłączenie pada w trakcie trzymania przycisku
     (wszystko ma dostać release).

Tymczasowe klawisze 1–8 z etapu 01 zostają do etapu 03.

KRYTERIA UKOŃCZENIA
- Wszystkie testy, lint, typecheck i build przechodzą.
- Na ekranie diagnostyki każdy przycisk i oś mojego pada reagują poprawnie, a odczyt ma co najmniej 200 Hz.
- Back krótko przełącza tryb (widać nazwę trybu), Back przytrzymany nie przełącza trybu.

NA KONIEC: zaktualizuj PROGRESS.md, zrób commit i podaj mi listę ręcznych testów z padem.
```
