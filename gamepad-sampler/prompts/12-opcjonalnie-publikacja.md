# 12 · (Opcjonalnie) Publikacja na Twojej stronie

**Wymaga:** 01–10 · **Tryb planowania:** tak · **Efekt:** instrument dostępny pod adresem
`https://<twoja-domena>/sampler/` i działający offline (PWA).

> Strona publikuje się sama po zmianach na gałęzi `master` (workflow `.github/workflows/deploy.yml`).
> Ten prompt przygotowuje zmiany, ale **niczego nie wypycha na master bez Twojej zgody**.

```text
Przeczytaj CLAUDE.md, PROGRESS.md, a także w repo nadrzędnym: ../.github/workflows/deploy.yml,
../vite.config.ts, ../package.json i ../.eslintrc.cjs.

ZADANIE: etap 12, publikacja PadBox na stronie pod ścieżką /sampler/. W tym etapie WOLNO zmieniać pliki
poza gamepad-sampler/, ale tylko te wymienione niżej.

1. Build pod podścieżką
   - vite.config.ts w gamepad-sampler: base sterowane zmienną lub flagą, czyli "/" dla dev i "/sampler/"
     dla publikacji. Worker, manifest i ścieżki zasobów mają działać pod /sampler/.

2. PWA (offline)
   - manifest.webmanifest (nazwa PadBox, ikony 192/512 i maskable, theme_color, display "fullscreen"
     albo "standalone", orientacja landscape).
   - Własny, prosty service worker (bez nowych zależności; jeśli uważasz, że plugin jest lepszy,
     zapytaj): cache zasobów builda z wersjonowaniem, strategia cache-first dla zasobów i network-first
     dla index.html, czyszczenie starych cache.
   - Komunikat „Dostępna nowa wersja: odśwież” przy aktualizacji.

3. Workflow publikacji (../.github/workflows/deploy.yml)
   - Po buildzie głównej strony zbuduj gamepad-sampler (npm ci, build z base /sampler/) i skopiuj jego
     dist do dist/sampler/ przed wysłaniem artefaktu. Uruchom testy podprojektu przed buildem.
   - Zadbaj o cache npm dla podprojektu.

4. Repo nadrzędne
   - Upewnij się, że lint, tsc i build głównej strony nie obejmują gamepad-sampler/.
   - NIE dodawaj linku do samplera na stronie portfolio bez pytania. Zapytaj mnie, czy i gdzie
     go dodać (np. w sekcji projektów).

5. Sprawdzenie lokalne
   - Zbuduj oba projekty, złóż dist/ tak jak workflow i uruchom podgląd. Sprawdź, że /sampler/ działa,
     odświeżenie nie daje 404, a tryb offline działa (DevTools → Network → Offline).
   - Mikrofon wymaga HTTPS. GitHub Pages je zapewnia, a localhost jest dozwolony.

NA KONIEC: zaktualizuj PROGRESS.md, zrób commit na bieżącej gałęzi i NIE wypychaj na master.
Wyjaśnij mi po polsku, jak opublikować zmiany (Pull Request do master) i co sprawdzić po publikacji.
```
