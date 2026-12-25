# SYMBIOSIS

Niezależny projekt badawczy · Mieczysław Kusowski · [English](README.md)

Dziesięć lat temu pomyślałem, że gdybyśmy kiedyś potrafili zbudować idealną symulację naszego świata, ktoś inny mógłby już mieć to za sobą.

**A co, jeśli ta historia się powtarza? Jeśli nas też ktoś zbudował?**

![SYMBIOSIS. Człowiek obserwuje świat, w którym ktoś tworzy własny świat. W tle widać oko kolejnego obserwatora.](symbiosis.png)

## Od pytania do dwóch działających światów

Przez lata to było moje „co, gdyby?”. Obserwowałem, jak ludzie uczą się od siebie, i zastanawiałem się, ile z tego, co dziś robimy, ma swój początek w doświadczeniu kogoś, kogo dawno już nie ma.

Wyobraź sobie, że ktoś znajduje krótszą drogę do wody. Pokazuje ją drugiej osobie. Sto lat później tą samą drogą chodzą ich wnuki. Nikt już nie pamięta, kto pierwszy tamtędy przeszedł.

**W którym momencie odkrycie jednej osoby stało się wiedzą całej społeczności?**

Chciałem móc cofnąć się do pierwszego spotkania i zobaczyć, co wydarzyło się później, pokolenie po pokoleniu. Brakowało mi mocy obliczeniowej. Dostępne programy były za wolne. Najdłużej wracałem do problemu, jak zapisać doświadczenie jednego mieszkańca tak, żeby mogło wpłynąć na decyzję drugiego.

Dwa lata temu zacząłem budować. Od prostych symulacji doszedłem do dwóch niezależnych światów. Każdy ma własny zegar i własną historię. W jednym mogę obserwować tysiące lat przemian. W drugim mogę zatrzymać się przy jednej decyzji.

[Jak zaczynałem →](lab/origins.pl.md)

## World 0 · Ta sama linia brzegowa 11 600 lat później

W moim pierwszym laboratorium wracam do roku zero. Widzę 16 skupisk. Przesuwam czas o 11 600 lat. Spróbuj odnaleźć na obu mapach tę samą zatokę i zobacz, kto mieszka wokół niej.

| Rok 0 | Rok 11 600 |
|:---:|:---:|
| ![Szesnaście skupisk na początku symulacji](world0-start.jpg) | ![Mieszkańcy rozproszeni na tej samej mapie](world0-11600.jpg) |
| 1024 mieszkańców · 16 grup założycielskich · 0 budowli | 1203 mieszkańców · 6 z 16 grup założycielskich · 2738 budowli |

Najbardziej zaskoczyły mnie dwa spisy. W roku 3000 i w roku 11 600 żyły dokładnie **1203 osoby**. Za pierwszym razem reprezentowały 13 grup założycielskich. Za drugim już tylko 6.

Kolor na mapie śledzi pochodzenie w linii jednego rodzica. Wiedza może przejść do sąsiada. Kiedy znika ostatnia kropka danego koloru, ktoś z innej grupy wciąż może budować według projektu, którego się od niej nauczył.

W archiwum mogę szukać śladów takich przekazów. Do roku 11 600 odnotowałem **212 534 budowy** na podstawie wiernych kopii projektów przekazanych do późniejszych pokoleń. Ile z tych projektów przetrwało grupę, w której powstały? To wciąż otwarte pytanie.

[Historia World 0 i dziewięć spisów →](lab/world-0.pl.md) · [Zobacz laboratorium](prototype.jpg)

## World 1 · Co widzi jedna z 9078 osób?

W World 0 mogłem sprawdzić, czy ktoś powtórzył cudzą konstrukcję. Chciałem też zobaczyć, jak mieszkaniec wykorzysta własne doświadczenie w sytuacji, której wcześniej nie znał.

W obserwatorium World 1 otwieram rok 796. Na lewo od środka mapy jest biały okrąg. Zaznaczyłem nim **mieszkańca nr 37802**. Po prawej widzę jego model poznawczy, w którym zapisano osiem kategorii i 1293 wspomnienia.

![World 1 w roku 796. Mapa populacji i model poznawczy mieszkańca nr 37802.](overview.jpg)

Ja widzę całą mapę. Do mieszkańca docierają pomiary z jego pola i czterech sąsiednich. Nie zna swoich współrzędnych. Nie wie też, że właśnie kończy się rok 796.

![Pięć pól dostępnych mieszkańcowi, jego wybór i wynik zbierania zasobów.](perception.jpg)

W ostatnim kroku tego roku nr 37802 pozostał na miejscu i zbierał zasoby. Spodziewał się **9,8 jednostki energii**. Uzyskał **7**.

Następnym razem wybierze inaczej? A jeśli ruszy w drogę i spotka kogoś, kogo inaczej nigdy by nie spotkał?

[Historia World 1, zmiany środowiska i porównanie dwóch mieszkańców →](lab/world-1.pl.md)

## Jeden sygnał, dwie historie

Wracam do drogi do wody. Na mapie widzę dwóch mieszkańców idących tą samą trasą. Jeden mógł pokazać ją drugiemu. Równie dobrze obaj mogli odkryć ją sami.

Chciałbym uruchomić dwie wersje świata od tej samej chwili, tuż przed wysłaniem sygnału. W jednej wiadomość dociera do odbiorcy. W drugiej przepada. Najpierw porównałbym kolejny krok odbiorcy. Potem sprawdziłbym, gdzie po dziesięciu pokoleniach mieszkają jego potomkowie.

**Jak długo w historii świata można dostrzec ślad jednego spotkania?**

[Plan eksperymentu →](lab/next.pl.md) · [Dziennik pomiarów i ograniczenia badań](lab/measurements.pl.md)

---

Moim celem jest jak najwierniejsza symulacja naszej rzeczywistości. Dziś badam w tych dwóch światach wybrane zjawiska. Mogę zacząć od roku zero i patrzeć, jak z kolejnych decyzji powstaje przyszłość, której sam jeszcze nie znam.

A czasem, kiedy patrzę na te poruszające się kropki, wracam do pytania sprzed dziesięciu lat.

> **Co, jeśli pewnego dnia jeden z mieszkańców mojego świata też postanowi zbudować własny?**

[Dane World 0](lab/data/world0.csv) · [Dane World 1](lab/data/world1.csv) · [Porównanie prognoz](lab/data/intervals.csv)
