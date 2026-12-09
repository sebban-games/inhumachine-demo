# Rejestr grafik, fontów, ikon i pozostałych zasobów

Stan na wersję 2.1.1, 23 listopada 2026.

## 1. Materiały własne projektu

| Materiał | Gdzie jest | Jak powstał | Stan |
| --- | --- | --- | --- |
| Postaci (technik, SPARCAT, LADY LOUD) | `src/js/player/player-render.js`, `src/js/bosses/volt/volt-render.js`, `src/js/bosses/madame-static/madame-render.js` | rysowane kodem na płótnie Canvas w czasie gry | własne, z udziałem AI (punkt 2) |
| Areny, podesty, tło menu | `*-arena.js` w folderach bossów, `src/js/render/menu-scene.js` | rysowane kodem | własne, z udziałem AI |
| Efekty ataków, pociski, cząsteczki, interfejs w grze | `*-effects.js`, `src/js/systems/`, `src/js/render/hud.js` | rysowane kodem | własne, z udziałem AI |
| Wygląd menu i ekranów | `src/css/` | arkusze stylów | własne, z udziałem AI |
| Ikony aplikacji `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | `src/assets/images/icons/` | wygenerowane z rysunku technika z gry (`player-render.js`), z błyskawicą i pierścieniem dorysowanymi kodem | własne, z udziałem AI |

W grze nie ma obrazków, zdjęć ani tekstur pobranych z zewnątrz.

## 2. Materiały wygenerowane z pomocą AI

| Materiał | Narzędzie | Data | Czy jest w grze | Stan |
| --- | --- | --- | --- | --- |
| Arkusze koncepcyjne „production asset sheet” technika, SPARCATA i LADY LOUD | generator obrazów AI użyty przez autora, nazwa do uzupełnienia | do uzupełnienia | nie, posłużyły tylko jako wzór wyglądu postaci i ataków, nie ma ich w repozytorium ani w wersji produkcyjnej | do weryfikacji |
| Kod gry, grafika rysowana kodem, dokumentacja | asystent AI Claude (Anthropic), według specyfikacji, decyzji i arkuszy autora | 2026 | tak | do weryfikacji |

Wygenerowanie materiału przez AI nie oznacza automatycznie pełnych praw autorskich do niego. Do sprawdzenia są warunki korzystania z użytych narzędzi oraz zakres własnego, twórczego wkładu autora (szczegóły w LICENSE-PL.md). Arkusze koncepcyjne warto przechowywać prywatnie razem z datą powstania i opisem, jak je przygotowano.

## 3. Materiały osób trzecich

| Materiał | Autor | Źródło | Licencja | Czy jest w grze | Stan |
| --- | --- | --- | --- | --- | --- |
| Fonty systemowe (system-ui, Segoe UI, Roboto, Helvetica Neue, Arial, Arial Black, SF Mono, Menlo, Consolas) | producenci systemów operacyjnych | czcionki zainstalowane na urządzeniu gracza | licencje systemów | nie, gra nie zawiera plików fontów, tylko je wskazuje w CSS | sprawdzony |
| esbuild 0.28.2 | Evan Wallace i współtwórcy | npmjs.com/package/esbuild | MIT | nie, narzędzie do budowania | sprawdzony |
| Node.js | OpenJS Foundation i współtwórcy | nodejs.org | MIT i inne licencje składników | nie, środowisko uruchamiania skryptów | sprawdzony |

Gra nie korzysta z żadnych bibliotek, zewnętrznych serwerów ani usług. Wygląd napisów zależy od fontów dostępnych na urządzeniu gracza.

## Jak dodać wpis

Wpis dodaj razem z plikiem, jeszcze przed commitem, w odpowiedniej części (materiał własny, wygenerowany z pomocą AI albo osoby trzeciej).

| Plik | Autor | Źródło i adres | Licencja | Data pobrania | Stan |
| --- | --- | --- | --- | --- | --- |
| `src/assets/images/...` | imię lub pseudonim autora | pełny adres strony pliku | dokładna nazwa i wersja licencji | rrrr.mm.dd | sprawdzony albo do weryfikacji |

Zasady

* Nie wpisuj autora ani licencji z pamięci. Jeśli nie da się ich ustalić, oznacz materiał „do weryfikacji” i nie publikuj go, dopóki tego nie wyjaśnisz.
* Zachowaj kopię strony z licencją w prywatnym folderze z dowodami, poza repozytorium.
* Licencje NC wykluczają użycie komercyjne, licencje ND zabraniają przeróbek, a CC BY wymaga podania autora w grze.
* Fonty dołączane jako pliki muszą mieć licencję pozwalającą na osadzanie w aplikacji (na przykład SIL Open Font License). Plik licencji fontu trzeba wtedy dołączyć razem z fontem.
