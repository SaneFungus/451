# 451° Logo Studio

Prosty edytor logo w przeglądarce, zaprojektowany najpierw pod telefon.
Wgraj logo, ustaw kolor i podpis, pobierz PNG do druku.

**Aplikacja online:** https://sanefungus.github.io/451/

Nic nie jest wysyłane na serwer. Wgrane logo, hasła i ustawienia zapisują się
tylko w przeglądarce na tym urządzeniu.

## Co robi każdy przycisk

Ta sama ściągawka jest w aplikacji pod przyciskiem **?** i otwiera się sama przy pierwszej wizycie.

**Górny pasek**

| Przycisk | Co robi |
|---|---|
| Logo / Bluza | podgląd samego logo albo nadruku na bluzie |
| Wgraj | wczytuje własne logo (PNG, JPG); tło wycina się samo. Na komputerze można też przeciągnąć plik na okno |
| PNG | pobiera plik do druku: 300 dpi, szerokość 10, 20 lub 30 cm |
| ? | pomoc |

**Pod podglądem**

| Przycisk | Co robi |
|---|---|
| Kółka | kolor tła (szachownica = tło przezroczyste); w trybie Bluza — kolor bluzy |
| ⇄ Negatyw | zamienia jasne z ciemnym |
| 🎲 Losuj | losowy podpis z listy haseł |
| (Bluza) | przeciągnij palcem nadruk, żeby go przesunąć |

**Zakładka Logo**

| Przycisk | Co robi |
|---|---|
| Wielkość | rozmiar logo |
| ↺ Oryginał | wraca do kolorów z pliku i wielkości 100% (na bluzie tylko do wielkości) |
| Kolor | kółka lub własny kolor (ostatnie kółko); **Kolory pliku** zostawia oryginalne barwy |

**Zakładka Podpis**

| Przycisk | Co robi |
|---|---|
| Tekst | napis pod logo; **Wstaw •** dodaje kropkę, **Widoczny** chowa lub pokazuje podpis |
| Suwaki | wielkość liter, odstęp od logo, rozstrzelenie liter |
| Jak logo | podpis w kolorze logo; kółka obok ustawiają inny kolor |
| Czcionki | 4 kroje do wyboru |

**Zakładka Losuj**

| Przycisk | Co robi |
|---|---|
| + | dodaje hasło do listy |
| Lista | wklejenie wielu haseł naraz, po jednym w linii |
| Hasło | dotknij, by użyć; **×** usuwa je z listy |

**Zakładka Plik**

| Przycisk | Co robi |
|---|---|
| Logo z repo | wraca do logo dołączonego do aplikacji (`logo.jpg`) |
| Usuń białe / czarne | które tło wyciąć; **Zachowaj alfę** — plik ma już przezroczyste tło |
| Próg tła | jak mocno wycinać tło (gdy zostają resztki albo znikają fragmenty logo) |
| Przytnij dół | odcina dół obrazka, np. stary napis |
| Wyśrodkuj nadruk | ustawia nadruk z powrotem na środku bluzy |

## Pliki w repozytorium

| Plik | Do czego |
|---|---|
| `index.html` | cała aplikacja (wygląd i działanie w jednym pliku) |
| `logo.jpg` | logo wczytywane domyślnie |
| `podpisy_451_f_zestaw_do_losowania.txt` | hasła do losowania, po jednym w linii — wczytywane przy pierwszej wizycie (kto ma już zapisaną listę, widzi swoją) |

## Uruchomienie na własnym komputerze

Otwórz `index.html` w przeglądarce. Przy otwarciu prosto z dysku przeglądarka może
zablokować wczytanie `logo.jpg` i listy haseł — wtedy pojawi się zastępczy znak
„451°F” i wbudowana kopia haseł. Wersja online działa bez tego ograniczenia.
