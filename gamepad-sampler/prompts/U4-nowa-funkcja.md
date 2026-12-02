# U4 · Nowa funkcja (własny pomysł)

Opisz pomysł swoimi słowami w polu poniżej. Claude najpierw zaproponuje projekt, a dopiero po Twojej
akceptacji zacznie pisać kod.

```text
Przeczytaj CLAUDE.md, PROGRESS.md i PLAN.md (szczególnie §3 i §5).

POMYSŁ: [np. „chcę mieć tryb, w którym lewa gałka kręci kółkiem i wybiera, który z 8 padów gra
na przycisku A, jak w kole wyboru broni w grach”]

ZANIM NAPISZESZ KOD, zaproponuj mi:
1. Jak to działa z perspektywy gracza (2–4 zdania).
2. Przypisania przycisków: które, w jakim trybie, czy kolidują z PLAN.md §5. Jeśli tak, jak to rozwiązać.
3. Które moduły się zmienią lub powstaną (zgodnie z architekturą z PLAN.md §3).
4. Co przetestujesz automatycznie, a co ja ręcznie.
5. Szacowaną wielkość (mała / średnia / duża) i czy warto podzielić to na części.

ZATRZYMAJ SIĘ i poczekaj na moją akceptację. Potem: zaktualizuj PLAN.md, zaimplementuj, uruchom testy,
lint, typecheck i build, zaktualizuj PROGRESS.md (oraz INSTRUKCJA.md, jeśli istnieje), zrób commit
i podaj mi listę ręcznych testów.
```
