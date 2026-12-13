# 451° Logo Studio

Prosty edytor logo 451° w przeglądarce, zaprojektowany najpierw pod telefon.
Logo jest gotowe (plik `logo.jpg`) — wybierasz tylko tło, kolor i podpis, a potem pobierasz plik.

**Aplikacja online:** https://sanefungus.github.io/451/

Nic nie jest wysyłane na serwer. Ustawienia zapisują się tylko w przeglądarce na tym urządzeniu.

## Jak to działa

Przy pierwszej wizycie otwiera się krótka **karta startowa** z listą 4 kroków.
Później otwiera ją przycisk **?** w górnym pasku.

U góry jest **podgląd** — każdą zmianę widać od razu. Logo z podpisem leży na nim zawsze
w ramce o proporcjach pliku (12:7), więc podpis ma względem logo tę samą wielkość
na ekranie i w pobranym pliku. Pod podglądem są **4 kroki**.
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
| 🎲 Losuj podpis (pod podglądem, zawsze widoczny) | wstawia losowy cytat — z wbudowanej listy albo z Twojej (patrz niżej) |
| Pole tekstowe | wpisz swój tekst (zawsze wielkimi literami) |
| Wstaw • | dopisuje kropkę rozdzielającą |
| Ukryj / Pokaż podpis | chowa albo pokazuje podpis |
| Zmień wygląd podpisu (Rozwiń ▾) | wielkość liter, odstęp od logo, rozstrzelenie liter, czcionka |
| Moje cytaty do losowania (Rozwiń ▾) | własna lista cytatów do 🎲 — opis niżej |

**Moje cytaty do losowania.** Na start 🎲 losuje z wbudowanej listy (plik
`podpisy_451_f_zestaw_do_losowania.txt`). Gdy dopiszesz cytat albo wczytasz plik .txt,
Twoja lista **zastępuje** wbudowaną i zapisuje się w tej przeglądarce na tym urządzeniu.

| Przycisk | Co robi |
|---|---|
| Dopisz cytat + Dodaj (albo Enter) | dodaje cytat do Twojej listy; powtórki są pomijane |
| Dotknięcie cytatu na liście | wstawia go jako podpis |
| ✕ | usuwa cytat z listy |
| 📂 Wczytaj plik .txt | Twoja lista = cytaty z pliku, jeden w linii (działa też plik ze starego Notatnika) |
| 💾 Zapisz jako .txt | zapisuje obecną listę jako `moje-cytaty-451.txt` — np. żeby przenieść ją na inne urządzenie |
| ✏️ Zmieniaj wbudowaną listę | kopiuje wbudowaną listę do Twojej, żeby dopisywać i usuwać |
| ↺ Wróć do wbudowanej listy | usuwa Twoją listę z przeglądarki i losuje znowu z wbudowanej |

**Krok 4 — Pobierz plik**

| Przycisk | Co robi |
|---|---|
| Na telefon — PNG | obrazek do galerii lub do wysłania |
| Do druku — PDF | plik dla drukarni, 300 dpi |
| 👕 Na koszulkę — plik dla drukarni (Rozwiń ▾) | plik PNG dla drukarni robiącej nadruki na ubraniach (DTF / DTG) |

PNG i PDF mają zawsze **30 × 17,5 cm w 300 dpi (3543 × 2067 px)**. Można drukować
w każdej mniejszej wielkości. Tło „Bez tła” zostaje przezroczyste także w PDF.

**Na koszulkę** — plik ma dokładnie taki rozmiar, jak nadruk na ubraniu:

| Ustawienie | Co robi |
|---|---|
| Miejsce nadruku | przód (do 28 × 35 cm), plecy (do 30 × 40 cm), lewa pierś (do 10 × 10 cm), rękaw (do 8 × 8 cm), dziecięca (do 20 × 25 cm) |
| Kolor koszulki | biała, czarna, szara, granatowa — do podglądu i ostrzeżenia, gdy logo zlewa się z materiałem |
| Szerokość nadruku | w cm; na start największa, jaka mieści się w polu; wysokość liczy się sama |
| Podgląd | koszulka w skali, pole nadruku (przerywana ramka) i nadruk |
| Skopiuj opis zlecenia | kopiuje tekst dla drukarni: miejsce, rozmiar, dpi, kolor koszulki |

Plik na koszulkę: PNG, 300 dpi (zapisane w pliku), zawsze bez tła, przycięty dokładnie
do logo i podpisu, bez spadów (nadruku na ubraniu się nie przycina). Gdy podpis wyszedłby
mniejszy niż ok. 2 mm, panel ostrzega, że może się rozmyć.

## Pliki w repozytorium

| Plik | Do czego |
|---|---|
| `index.html` | cała aplikacja (wygląd i działanie w jednym pliku) |
| `logo.jpg` | plik źródłowy logo — jedyny obraz, na którym pracuje aplikacja (tło wycina się samo) |
| `podpisy_451_f_zestaw_do_losowania.txt` | wbudowana lista cytatów do losowania podpisu, po jednym w linii. Własną listę można też zrobić w aplikacji (krok 3) — wtedy ten plik się nie zmienia |

Żeby zmienić logo, podmień `logo.jpg` w repozytorium (albo dodaj `logo.png` z przezroczystym tłem —
ma pierwszeństwo).

## Uruchomienie na własnym komputerze

Otwórz `index.html` w przeglądarce. Przy otwarciu prosto z dysku przeglądarka może
zablokować wczytanie `logo.jpg` i listy haseł — wtedy pojawi się zastępczy znak
„451°F” i wbudowana kopia haseł. Wersja online działa bez tego ograniczenia.
