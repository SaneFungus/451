# 451° Logo Studio

Prosty edytor logo 451° w przeglądarce, zaprojektowany najpierw pod telefon.
Logo jest gotowe (plik `logo.jpg`) — wybierasz tylko tło, kolor i napis, a potem pobierasz plik.

**Aplikacja online:** https://sanefungus.github.io/451/

Nic nie jest wysyłane na serwer. Ustawienia i lista haseł zapisują się tylko
w przeglądarce na tym urządzeniu.

## Jak to działa

Przy pierwszej wizycie otwiera się **karta startowa**, która tłumaczy, gdzie patrzeć
i co robić. Później otwiera ją przycisk **?** w górnym pasku.

U góry jest **podgląd** — każda zmiana widać od razu. Pod nim są **4 kroki**;
dotknięcie nazwy kroku rozwija go (otwarty jest zawsze jeden).

**Górny pasek**

| Przycisk | Co robi |
|---|---|
| Logo / Na bluzie | podgląd samego logo albo nadruku na bluzie (nadruk przesuwa się palcem) |
| ? Pomoc | otwiera kartę startową z instrukcją |
| Pobierz | rozwija krok 4 „Pobierz plik” |

**Krok 1 — Zmień tło** (na bluzie: **Zmień kolor bluzy**)

| Przycisk | Co robi |
|---|---|
| Kółka z nazwami | kolor tła; **Bez tła** (szachownica) = tło przezroczyste, najlepsze do nadruku |
| Wyśrodkuj nadruk na bluzie | tylko na bluzie: ustawia nadruk z powrotem na środku |

**Krok 2 — Zmień kolor logo**

| Przycisk | Co robi |
|---|---|
| Kółka z nazwami | kolor logo; **Własny** otwiera paletę wszystkich kolorów |
| Kolory oryginalne | logo w kolorach z pliku źródłowego |
| ⇄ Zamień jasne i ciemne | jasne logo na ciemnym tle albo odwrotnie |

**Krok 3 — Wpisz swój tekst**

| Przycisk | Co robi |
|---|---|
| Pole tekstowe | napis pod logo (zawsze wielkimi literami) |
| 🎲 Wylosuj hasło | losowy napis z listy haseł |
| Wstaw • | dopisuje kropkę rozdzielającą |
| Ukryj / Pokaż napis | chowa albo pokazuje napis |
| Zmień wygląd napisu ▾ | rozwija: wielkość liter, odstęp od logo, rozstrzelenie liter, czcionka, kolor napisu („Jak logo” = ten sam kolor co logo) |
| Hasła do losowania ▾ | rozwija: dodawanie haseł, wklejanie całej listy, dotknięcie hasła = użycie, **×** = usunięcie |

**Krok 4 — Pobierz plik**

| Przycisk | Co robi |
|---|---|
| Na telefon — PNG | obrazek do galerii lub do wysłania |
| Do druku — PDF | plik dla drukarni: strona 30 cm szerokości, 300 dpi |

Oba pliki mają zawsze ten sam rozmiar: **3543 × 2067 px, czyli 30 × 17,5 cm w 300 dpi** —
wystarcza do druku w każdej wielkości do 30 cm szerokości. Wielkość logo w kadrze jest stała.
Tło „Bez tła” zostaje przezroczyste także w PDF. Na podglądzie bluzy pobierany jest
sam nadruk (bez bluzy i bez tła).

## Pliki w repozytorium

| Plik | Do czego |
|---|---|
| `index.html` | cała aplikacja (wygląd i działanie w jednym pliku) |
| `logo.jpg` | plik źródłowy logo — jedyny obraz, na którym pracuje aplikacja (tło wycina się samo) |
| `podpisy_451_f_zestaw_do_losowania.txt` | hasła do losowania, po jednym w linii — wczytywane przy pierwszej wizycie (kto ma już zapisaną listę, widzi swoją) |

Żeby zmienić logo, podmień `logo.jpg` w repozytorium (albo dodaj `logo.png` z przezroczystym tłem —
ma pierwszeństwo).

## Uruchomienie na własnym komputerze

Otwórz `index.html` w przeglądarce. Przy otwarciu prosto z dysku przeglądarka może
zablokować wczytanie `logo.jpg` i listy haseł — wtedy pojawi się zastępczy znak
„451°F” i wbudowana kopia haseł. Wersja online działa bez tego ograniczenia.
