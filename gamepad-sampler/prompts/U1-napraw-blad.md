# U1 · Napraw błąd

Wypełnij pola w nawiasach kwadratowych. Błędy z konsoli przeglądarki znajdziesz pod **F12 → Console**.
Skopiuj je w całości.

```text
Przeczytaj CLAUDE.md i PROGRESS.md.

BŁĄD
- Tryb / ekran: [np. SEQ]
- Co zrobiłem: [np. trzymałem Y i ruszałem prawą gałką na pustym kroku]
- Czego się spodziewałem: [np. krok się włączy i zmieni siłę]
- Co się stało: [np. nic, a po chwili aplikacja przestała reagować na pad]
- Pad i przeglądarka: [np. Xbox przez USB, Chrome]
- Błędy z konsoli: [wklej albo napisz „brak”]

JAK DZIAŁAĆ
1. Znajdź przyczynę, a nie tylko objaw. Napisz mi w 2–3 zdaniach, co jest źle i dlaczego.
2. Jeśli błąd dotyczy logiki, którą da się testować (czyste funkcje), NAJPIERW napisz test, który go
   odtwarza i nie przechodzi, a dopiero potem napraw kod.
3. Napraw najmniejszą możliwą zmianą, zgodnie z zasadami architektury z CLAUDE.md.
4. Uruchom npm test, lint, typecheck i build.
5. Dopisz krótką notkę w PROGRESS.md (albo usuń problem z „Znanych problemów”), zrób commit
   z komunikatem "fix: ...".
6. Powiedz mi, jak sprawdzić ręcznie, że jest naprawione.
```
