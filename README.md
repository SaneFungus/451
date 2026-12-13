# 451° Logo Studio

Prosty edytor logo 451° w przeglądarce, zaprojektowany najpierw pod telefon.
Logo jest gotowe (plik `logo.jpg`) — wybierasz tylko tło, kolor i podpis, a potem pobierasz plik.

**Aplikacja online:** https://sanefungus.github.io/451/

Nic nie jest wysyłane na serwer. Ustawienia zapisują się tylko w przeglądarce na tym urządzeniu.

## Jak to działa

Przy pierwszej wizycie otwiera się krótka **karta startowa** z listą 4 kroków.
Później otwiera ją przycisk **?** w górnym pasku.

U góry jest **podgląd** — każdą zmianę widać od razu. Pod nim są **4 kroki**.
Każdy krok ma po prawej przycisk **Rozwiń ▾**; po rozwinięciu zmienia się on w **Zwiń ▴**
(otwarty jest zawsze jeden krok). Tak samo oznaczony jest dodatkowy panel w kroku 3.

Suwaki reagują tylko na pomarańczową kropkę — trzeba ją chwycić i przesunąć.
Dotknięcie paska obok niej nic nie zmienia, więc przewijanie palcem nie przestawia
przypadkiem wartości.

**Górny pasek**

| Przycisk | Co robi |
|---|---|
| ? Pomoc | otwiera kartę startową z instrukcją |
| Pobierz | rozwija krok 4 „Pobierz plik” |

**Krok 1 — Zmień tło**

| Przycisk | Co robi |
|---|---|
| Kółka z nazwami | kolor tła; **Bez tła** (szachownica) = tło przezroczyste, najlepsze do nadruku |

**Krok 2 — Zmień kolor logo**

| Przycisk | Co robi |
|---|---|
| Kółka z nazwami | kolor logo; **Własny** otwiera paletę wszystkich kolorów |
| Kolory oryginalne | logo w kolorach z pliku źródłowego |
| ⇄ Zamień jasne i ciemne | jasne logo na ciemnym tle albo odwrotnie |

**Krok 3 — Zmień podpis**

Podpis to napis pod logo. Ma zawsze ten sam kolor co logo (przy „Kolorach oryginalnych” —
główny kolor pliku źródłowego).

| Przycisk | Co robi |
|---|---|
| 🎲 Losuj podpis (pod podglądem, zawsze widoczny) | wstawia losowe hasło z pliku `podpisy_451_f_zestaw_do_losowania.txt` |
| Pole tekstowe | wpisz swój tekst (zawsze wielkimi literami) |
| Wstaw • | dopisuje kropkę rozdzielającą |
| Ukryj / Pokaż podpis | chowa albo pokazuje podpis |
| Zmień wygląd podpisu (Rozwiń ▾) | wielkość liter, odstęp od logo, rozstrzelenie liter, czcionka |

**Krok 4 — Pobierz plik**

| Przycisk | Co robi |
|---|---|
| Na telefon — PNG | obrazek do galerii lub do wysłania |
| Do druku — PDF | plik dla drukarni: strona 30 cm szerokości, 300 dpi |

Oba pliki mają zawsze ten sam rozmiar: **3543 × 2067 px, czyli 30 × 17,5 cm w 300 dpi** —
wystarcza do druku w każdej wielkości do 30 cm szerokości. Wielkość logo w kadrze jest stała.
Tło „Bez tła” zostaje przezroczyste także w PDF.

## Pliki w repozytorium

| Plik | Do czego |
|---|---|
| `index.html` | cała aplikacja (wygląd i działanie w jednym pliku) |
| `logo.jpg` | plik źródłowy logo — jedyny obraz, na którym pracuje aplikacja (tło wycina się samo) |
| `podpisy_451_f_zestaw_do_losowania.txt` | hasła do losowania, po jednym w linii. Listę zmienia się tylko tutaj — w aplikacji nie da się jej edytować |

Żeby zmienić logo, podmień `logo.jpg` w repozytorium (albo dodaj `logo.png` z przezroczystym tłem —
ma pierwszeństwo).

## Uruchomienie na własnym komputerze

Otwórz `index.html` w przeglądarce. Przy otwarciu prosto z dysku przeglądarka może
zablokować wczytanie `logo.jpg` i listy haseł — wtedy pojawi się zastępczy znak
„451°F” i wbudowana kopia haseł. Wersja online działa bez tego ograniczenia.
