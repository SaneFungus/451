# 451° Logo Studio

Edytor i wizualizator logo działający w przeglądarce, projektowany najpierw pod telefon.

**Aplikacja online:** https://sanefungus.github.io/451/

## Co robi

- wczytuje logo z pliku PNG/JPG/WebP (lub domyślnie `logo.jpg` z tego repozytorium) i automatycznie wycina tło,
- pozwala zmienić kolor i wielkość znaku oraz nałożyć efekty degradacji (wypalenie, piksele, sitodruk, glitch),
- dodaje podpis pod znakiem z wyborem czcionki, rozstrzelenia liter i koloru,
- losuje podpis z własnej puli haseł,
- pokazuje znak na sylwetce bluzy (nadruk można przesuwać palcem),
- eksportuje gotowy obraz PNG w szerokości 2400 px.

Wszystko dzieje się w przeglądarce — wgrane pliki nie są nigdzie wysyłane.
Wgrane logo i pula haseł są zapamiętywane lokalnie na urządzeniu.

## Uruchomienie lokalne

Otwórz `index.html` w przeglądarce. Uwaga: przy otwarciu pliku prosto z dysku
przeglądarka może zablokować wczytanie `logo.jpg` — wtedy pojawi się zastępczy
znak „451°F”. Wersja online działa bez tego ograniczenia.
