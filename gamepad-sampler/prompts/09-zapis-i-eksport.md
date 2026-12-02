# 09 · Zapis, menu i eksport

**Wymaga:** 01–08 · **Tryb planowania:** tak · **Efekt:** projekty i sample zapisują się same w przeglądarce.
Menu otwierasz, przytrzymując Back. Eksportujesz WAV oraz projekt .zip i wczytujesz go z powrotem.

```text
Przeczytaj CLAUDE.md, PROGRESS.md i PLAN.md (§2: Zapis, §4, §5: Menu).

ZADANIE: etap 09, zapis, menu i eksport.

1. storage/db.ts (biblioteka idb)
   - Magazyny: projects (JSON projektu + nazwa + daty), samples (Blob WAV + SampleMeta), settings.
   - Biblioteka sampli z etapu 07 dostaje trwały zapis przez swój interfejs.
   - Sample "kit" nie są zapisywane, tylko generowane od nowa przy starcie.
   - Walidacja i migracja projektu po polu version (wczytanie uszkodzonego projektu nie wywraca aplikacji).

2. Autozapis
   - Odczekanie 2 s po zmianie (debounce) i zapis przy visibilitychange → hidden. Dyskretny wskaźnik
     „zapisano” w TransportBar.
   - Przy starcie wczytuje się ostatni projekt, a jeśli go nie ma, projekt demo.

3. Menu (Back przytrzymany 600 ms), ui/overlays/Menu.tsx
   - Nawigacja: D-pad, A wybór, B wstecz lub zamknięcie. Kiedy menu jest otwarte, przypisania trybów
     są wstrzymane (osobny zakres przypisań "menu").
   - Pozycje: Zapisz jako nowy · Wczytaj (lista: nazwa, data, miniatura patternu A) · Nowy projekt
     (potwierdzenie) · Zmień nazwę (pole tekstowe z klawiatury; z padem nazwa automatyczna
     „Projekt RRRR-MM-DD GG:MM”) · Usuń projekt (potwierdzenie) · Eksport patternu do WAV ·
     Eksport projektu .zip · Import projektu .zip · Ustawienia (na razie panel z etapu 06;
     etap 10 go rozbuduje) · Pomoc (etap 10).
   - Ustawienia z etapu 06 przenieś do menu.

4. Eksport WAV (audio/wav.ts)
   - Render przez OfflineAudioContext z TYM SAMYM AudioEngine (dlatego przyjmuje BaseAudioContext)
     i tym samym planowaniem zdarzeń (eventsInWindow). Do wyboru 1, 2 lub 4 przebiegi plus 2 s
     wybrzmienia, bez metronomu. Probability z ustalonym seedem.
   - WAV stereo 16-bit, częstotliwość jak w AudioContext. Pobieranie przez link. Jeśli przeglądarka
     zablokuje pobieranie wywołane padem, pokaż przycisk „Pobierz” do kliknięcia.

5. Eksport i import .zip (storage/projectIO.ts, biblioteka fflate)
   - Zawartość: project.json + samples/<id>.wav (tylko użyte sample) + krótki readme.txt.
   - Import przez menu (przycisk wyboru pliku dla myszy) albo przeciągnięcie .zip na okno.
     Konflikt identyfikatorów rozwiązany przez nowe id.

6. Porządki w bibliotece: opcja w menu „Usuń nieużywane sample” (z potwierdzeniem i liczbą MB).

7. Testy: kodowanie i dekodowanie WAV w obie strony, walidacja i migracja projektu, .zip w obie
   strony (fflate działa w Node), deterministyczna lista zdarzeń do renderu.

KRYTERIA UKOŃCZENIA
- Wszystkie testy, lint, typecheck i build przechodzą.
- Odświeżenie strony nie gubi pracy, łącznie z nagranymi sample'ami.
- Wyeksportowany WAV brzmi jak odsłuch na żywo.
- .zip wyeksportowany i zaimportowany daje identyczny projekt.

NA KONIEC: zaktualizuj PROGRESS.md (zaznacz, że menu powstało w tym etapie), zrób commit
i podaj mi listę ręcznych testów.
```
