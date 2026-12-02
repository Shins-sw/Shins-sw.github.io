# 10 · Ustawienia, przypisania przycisków, pomoc i szlify

**Wymaga:** 01–09 · **Tryb planowania:** tak · **Efekt:** wersja 1.0: zmiana przypisań przycisków, strefy
martwe, ikony Xbox/PS, pomoc, instrukcja dla gracza i porządki wydajnościowe.

```text
Przeczytaj CLAUDE.md, PROGRESS.md i PLAN.md (§5, §6 pkt 8–10, §7, §9).

ZADANIE: etap 10, ustawienia, przypisania, pomoc i szlify do wersji 1.0.

1. Ustawienia (w menu), zapisywane w IndexedDB (magazyn settings)
   - Kontroler: styl ikon (auto / Xbox / PlayStation), strefa martwa gałek i triggerów z podglądem
     na żywo (koło z punktem jak w diagnostyce), diagnostyka pada (nakładka z etapu 02).
   - Zmiana przypisań: lista akcji per tryb → „naciśnij nowy przycisk” → ostrzeżenie o konflikcie
     (z możliwością zamiany) → zapis. Przycisk „Przywróć domyślne”. Przypisania globalne START
     i BACK są zablokowane, żeby nie dało się zamknąć sobie drogi do menu.
   - Pad niestandardowy (mapping ≠ "standard"): przy pierwszym podłączeniu kreator „naciśnij A,
     naciśnij B…”, który zbuduje mapę indeksów.
   - Wibracje: wł./wył., siła, metronom w dłoniach.
   - Audio: opóźnienia (baseLatency, outputLatency, łącznie w ms) z poradą przy dużych wartościach
     (Bluetooth), wybór urządzenia wyjściowego, jeśli przeglądarka ma setSinkId.
   - Nagrywanie: kwantyzacja, odliczanie.
   - Wyświetlanie: skala UI 100/125/150% (granie na TV), ograniczenie animacji.

2. Pomoc (menu → Pomoc)
   - Pełna mapa przycisków aktywnego trybu i globalnych, generowana z tabeli przypisań
     (uwzględnia zmiany użytkownika), z ikonami Xbox/PS. Przełączanie trybów w pomocy przez LB/RB.

3. Szlify
   - Legenda na dole jest zawsze aktualna, także po zmianie przypisań i przy trzymanym modyfikatorze.
   - Toasty: pad podłączony/odłączony, zapisano, błędy. Bez blokujących alertów.
   - Odzyskiwanie audio: AudioContext "suspended"/"interrupted" (np. zmiana słuchawek) pokazuje ekran
     „kliknij, aby wznowić dźwięk”.
   - Error boundary w React z możliwością przeładowania bez utraty projektu (autozapis).
   - Przegląd wydajności: żadnych renderów Reacta co klatkę, stałe 60 fps przy grającym sekwencerze
     z otwartym trybem SEQ i mikserem; sprawdź wycieki (nasłuchiwacze, workery, węzły audio).
   - Konsola przeglądarki bez ostrzeżeń i błędów.

4. Dokumentacja dla gracza: utwórz gamepad-sampler/INSTRUKCJA.md po polsku
   - Pierwsze kroki, tryby, wszystkie przypisania w tabelach z ikonami Xbox i PS, 3 krótkie
     „ćwiczenia” (zagraj bit na żywo, zaprogramuj pattern, nagraj własny sampel), rozwiązywanie
     problemów (pad niewykrywany, opóźnienie, brak dźwięku, mikrofon).

5. Testy: zapis i wczytanie zmienionych przypisań, wykrywanie konfliktów, blokada START/BACK,
   kreator mapy niestandardowego pada (na atrapie).

KRYTERIA UKOŃCZENIA
- Wszystkie testy, lint, typecheck i build przechodzą.
- Wszystkie kryteria etapów 01–09 nadal spełnione (przejdź po nich i napisz, co sprawdziłeś automatycznie,
  a co muszę sprawdzić ręcznie).
- Zamień przycisk w ustawieniach, sprawdź legendę i pomoc, przywróć domyślne.

NA KONIEC: zaktualizuj PROGRESS.md (wersja 1.0), zrób commit i podaj mi końcową listę ręcznych testów.
```
