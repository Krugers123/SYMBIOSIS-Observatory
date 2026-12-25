[SYMBIOSIS](../README.pl.md)　/　04　/　[English](measurements.md)

# Dziennik pomiarów

**Pytanie 01 · Czy grupowanie doświadczeń pomaga przewidywać wynik?**

W roku 796 licznik World 1 pokazuje 27 589 977 prób uogólniania. W każdej z nich obserwatorium zestawia dwie prognozy dla tej samej czynności. Jedna korzysta z kategorii doświadczeń, druga z wcześniejszych wyników tej czynności bez podziału na kategorie. Obie porównujemy z faktycznym wynikiem. Mniejszy błąd oznacza trafniejszą prognozę.

| Od spisu do spisu | Próby w okresie | Błąd z kategorią | Błąd odniesienia | Względny spadek błędu |
|---|---:|---:|---:|---:|
| 0 → 300 | 5 403 197 | 2,105 | 3,022 | 30,4% |
| 300 → 366 | 1 757 385 | 2,290 | 3,337 | 31,4% |
| 366 → 417 | 1 440 381 | 2,546 | 3,801 | 33,0% |
| 417 → 500 | 2 311 317 | 2,604 | 3,883 | 32,9% |
| 500 → 600 | 3 902 859 | 2,720 | 4,007 | 32,1% |
| 600 → 700 | 5 519 769 | 2,787 | 4,078 | 31,7% |
| 700 → 796 | 7 255 069 | 2,840 | 4,131 | 31,3% |

W całym okresie średni błąd wyniósł **2,598** wobec **3,797**. Daje to **31,6%** mniejszy błąd względem odniesienia. Zarazem od pierwszego do ostatniego przedziału wzrosły błędy obu prognoz. W tych danych przewaga kategorii współistnieje z coraz większą skalą pomyłek.

## Jak sprawdzić wynik

1. W [spisach World 1](data/world1.csv) wybierz dwie daty. Dla każdej sumy odejmij odczyt wcześniejszy od późniejszego.
2. Przyrosty sum błędów podziel przez przyrost liczby prób. Błąd jednej próby to suma bezwzględnych odchyleń prognozy energii i wody od wyniku.
3. Odejmij od jedności iloraz błędu z kategorią i błędu odniesienia. Pomnóż przez 100. [Tabela obliczeń](data/intervals.csv) zaokrągla dopiero wyniki końcowe.

Każda próba ma taką samą wagę. Jeden mieszkaniec może dostarczyć wiele prób. Wynik nie podaje odsetka osób, którym pomogły kategorie. Warunki, struktura wieku i rodzaj podejmowanych działań mogły się zmieniać.

## Co dokładnie liczymy

- [World 0](data/world0.csv) obejmuje dziewięć spisów. Poziom populacji, liczba grup i budowli dotyczą chwili spisu. Kopie, budowy, zaniki i powroty liczymy narastająco. Późniejsze pokolenie może otrzymać projekt także od kogoś spoza rodziny.
- [World 1](data/world1.csv) obejmuje trzynaście spisów. Liczba kategorii jest sumą indywidualnych zapisów. Numer pokolenia to maksimum wśród żyjących. Próby, sygnały, narodziny, zgony i sumy błędów narastają od początku. W każdym spisie sprawdzono bilans 256 założycieli plus narodziny minus zgony.
- Źródłem są archiwalne spisy dwóch oddzielnych symulacji SYMBIOSIS. Wykresy łączą wybrane punkty, nie odtwarzają lat pomiędzy nimi. Każdy świat ma własny zegar. To opis pojedynczych przebiegów, bez niezależnych powtórzeń i bez walidacji na danych o ludziach.

---

← [World 1 · Co widzi mieszkaniec?](world-1.pl.md)　·　[SYMBIOSIS](../README.pl.md)　·　[Następny eksperyment](next.pl.md) →
