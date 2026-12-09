# Rejestr muzyki i efektów dźwiękowych

Stan na wersję 2.1.1, 23 listopada 2026.

## Pliki zewnętrzne

W projekcie nie ma żadnych plików muzyki ani efektów dźwiękowych. Foldery `src/assets/music` i `src/assets/sounds` zawierają tylko puste pliki `.gitkeep`, które utrzymują strukturę folderów w repozytorium i nie trafiają do wersji produkcyjnej. Plik `src/js/config/audio-config.js` nie wskazuje żadnego pliku.

| Plik | Autor | Źródło i adres | Licencja | Data pobrania | Stan |
| --- | --- | --- | --- | --- | --- |
| brak | | | | | |

## Dźwięk tworzony przez grę

Cała muzyka i wszystkie efekty w obecnej wersji powstają w czasie gry w syntezatorze Web Audio (`src/js/audio/synth.js`). Syntezator nie korzysta z próbek, nagrań ani cudzych utworów. To oryginalny materiał projektu, objęty informacją w pliku LICENSE, z zastrzeżeniem opisanym w LICENSE-PL.md (udział narzędzi AI w tworzeniu kodu).

Dane muzyki (akordy, motyw przewodni INHUMACHINE i układ sekcji) są oryginalnym materiałem projektu w `src/js/audio/music-patterns.js` i nie są oparte na żadnym konkretnym utworze. Od 1 grudnia 2026 syntezator gra osobne utwory dla menu, bazy, eksploracji, walk, minibossa i ekranów wyniku, nadal bez żadnego pliku zewnętrznego. Opis, plan nagrań na pełną wersję i zestawienie licencji narzędzi AI są w [docs/techniczne/MUZYKA_I_AUDIO.md](docs/techniczne/MUZYKA_I_AUDIO.md).

## Jak dodać wpis

Wpis dodaj w tej samej chwili, w której dodajesz plik do `src/assets`, jeszcze przed commitem.

| Plik | Autor | Źródło i adres | Licencja | Data pobrania | Stan |
| --- | --- | --- | --- | --- | --- |
| `src/assets/sounds/player/jump.ogg` (przykład) | imię lub pseudonim autora | nazwa serwisu i pełny adres strony pliku | dokładna nazwa i wersja licencji, na przykład CC0 1.0 | rrrr.mm.dd | sprawdzony albo do weryfikacji |

Zasady

* Nie wpisuj autora ani licencji z pamięci. Jeśli nie da się ich ustalić, wpisz „do weryfikacji” i nie publikuj pliku, dopóki tego nie wyjaśnisz.
* Zachowaj kopię strony z licencją (zrzut ekranu albo zapis strony) w prywatnym folderze z dowodami, poza repozytorium.
* Licencje z dopiskiem NC (bez użycia komercyjnego) wykluczają sprzedaż gry. Licencje ND zabraniają przeróbek, czyli także cięcia i miksowania.
* Licencja CC BY wymaga podania autora w miejscu widocznym dla graczy. Gra nie ma jeszcze ekranu z autorami, więc przed dodaniem takiego pliku trzeba go przygotować.
* Własne nagrania i utwory oznacz jako materiał własny, z datą powstania.
* Dźwięki wygenerowane narzędziem AI oznacz nazwą narzędzia, datą i odnośnikiem do jego warunków korzystania. Wygenerowanie pliku nie oznacza automatycznie pełnych praw autorskich do niego.
