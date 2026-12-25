# SYMBIOSIS

Niezależny projekt badawczy · Mieczysław Kusowski · [English](README.md)

**Co zostaje po jednym pokoleniu w decyzjach następnego?**

W projekcie SYMBIOSIS buduję symulacje świata, żeby obserwować, jak doświadczenie jednej osoby może zmienić życie kolejnych pokoleń. Zaczynam od roku zero. Śledzę, gdzie mieszkańcy szukają zasobów, czego uczą się od siebie i które z ich odkryć z czasem znikają.

W **World 0** mogę prześledzić losy grup przez tysiące lat. W **World 1** mogę zatrzymać się przy jednej decyzji i sprawdzić, co mieszkaniec wiedział, zanim ją podjął.

## Dziesięć lat od pytania do działającej symulacji świata

Dziesięć lat temu przyszło mi do głowy pewne pytanie.

**Gdybyśmy potrafili zbudować idealną symulację naszego świata, to czy ktoś inny też by tego nie potrafił? A co, jeśli ta historia się powtarza? Jeśli nas też ktoś zbudował?**

Przez lata to było moje „co, gdyby?”. Obserwowałem, jak ludzie uczą się od siebie, i zastanawiałem się, ile z tego, co dziś robimy, ma swój początek w doświadczeniu kogoś, kogo dawno już nie ma. Chciałem móc zobaczyć, jak to się wszystko zaczęło.

### Na czym utknąłem

Chciałem zacząć od roku zero i obserwować pokolenie po pokoleniu. Wyobraźmy sobie, że ktoś znajduje krótszą drogę do wody. Czy jego wnuki nadal będą nią chodzić, nawet jeśli nie będą miały pojęcia, kto ją odkrył?

Brakowało mi mocy obliczeniowej. Programy, do których miałem dostęp, były za wolne na skalę, jaką sobie wyobrażałem. Nawet gdybym miał szybszy komputer, pozostawał problem algorytmów. Jak zapisać to, co zapamiętał jeden mieszkaniec? Jak jego doświadczenie może wpłynąć na decyzję drugiego? Przez lata wracałem do tych pytań.

### Dwa lata temu zacząłem budować

Zacząłem od prostych symulacji. Mogłem już obserwować spotkanie dwóch mieszkańców. Potem chciałem wrócić w to samo miejsce sto lat później, odnaleźć drogę, którą szli, i cofnąć się w czasie, żeby sprawdzić, skąd znają ją inni. Potrzebowałem historii świata, którą da się prześledzić zarówno z perspektywy całej populacji, jak i jednego życia.

## Świat 0 · Działający prototyp

W laboratorium mogę wrócić do roku zero i zobaczyć **1024 mieszkańców w 16 wyraźnie oddzielonych grupach**. Potem przesuwam czas o 11 600 lat i patrzę na tę samą linię brzegową.

| Rok 0 | Rok 11 600 |
|:---:|:---:|
| ![Szesnaście skupisk na początku symulacji](world0-start.jpg) | ![Mieszkańcy rozproszeni na tej samej mapie](world0-11600.jpg) |
| 1024 mieszkańców · 16 grup założycielskich · 0 budowli | 1203 mieszkańców · 6 z 16 grup nadal reprezentowanych · 2738 budowli |

[Otwórz pełny widok laboratorium World 0 po angielsku](prototype.jpg)

Kolor oznacza pochodzenie ustalane w linii jednego rodzica. Po prawej widać, że mieszkańcy różnych grup żyją blisko siebie. Czy się od siebie uczyli? Z samej mapy tego nie wyczytam. W laboratorium mogę poszukać konkretnego śladu. Czy ktoś w kolejnym pokoleniu skopiował wcześniejszy projekt i coś według niego zbudował?

## Świat 1 · Od mapy do wspomnienia

Z tego pytania wyrósł World 1. Obie symulacje działają niezależnie, a każda ma własny zegar i historię. Kolejny obraz pochodzi z roku 796 w World 1.

Dziś w obserwatorium World 1 widzę zmieniające się środowisko, kolejne pokolenia mieszkańców i ich indywidualne wspomnienia. Mieszkańcy szukają zasobów, wymieniają sygnały, uczą się i mają potomstwo. Mogę otworzyć zapis wybranego roku, wskazać kropkę na mapie i zajrzeć do pamięci konkretnego mieszkańca.

Czuję, że jestem bliżej niż kiedykolwiek tego, co wyobrażałem sobie dziesięć lat temu. Moim celem pozostaje jak najwierniejsza symulacja naszej rzeczywistości. Już dziś mogę przyglądać się temu, co najbardziej mnie w niej ciekawi.

**Co przechodzi z pokolenia na pokolenie, od roku zero aż po przyszłość, której jeszcze nie znam?**

![Świat w roku 796 i model poznawczy mieszkańca nr 37802](overview.jpg)

### Co widzi mieszkaniec nr 37802?

Na mapie powyżej biały okrąg wskazuje jedną z 9078 osób. Ja widzę cały świat. Mieszkaniec dostaje tylko pomiary z własnego pola i czterech sąsiednich. Nazwy kierunków i współrzędne widzę tylko ja.

![Pomiary z pięciu pól i wynik decyzji mieszkańca nr 37802](perception.jpg)

W ostatnim kroku roku 796 mieszkaniec pozostał na miejscu i zbierał zasoby. Przewidywał, że uzyska **9,8 jednostki energii**. Uzyskał **7**. Gdy następnym razem znajdzie się w podobnej sytuacji, czy ta różnica wpłynie na jego decyzję?

### Dwie osoby, ten sam rok

![Porównanie ośmiu cech zachowania mieszkańców nr 37802 i 30392](comparison.jpg)

Mieszkańcy **nr 37802** i **nr 30392** równie często wybierali eksplorację (12,5%). Różnili się jednak tym, jak często korzystali ze skojarzeń przy podejmowaniu decyzji (0% i 27,1%). Wykres opisuje zachowanie obu osób w symulacji. Żeby wyjaśnić różnicę, trzeba zajrzeć do historii ich doświadczeń.

### Zapis świata i pojedynczego mieszkańca

| Rok 796 | Liczba |
|---|---:|
| Aktywne kategorie w całej populacji | 69 872 |
| Próby uogólniania | 27 589 977 |
| Sygnały | 3 503 347 |
| Kategorie mieszkańca nr 37802 | 8 |
| Wspomnienia mieszkańca nr 37802 | 1293 |

Licznik prób mówi, jak często sprawdzano model. Żeby ocenić efekty uczenia się, trzeba porównać błędy prognoz. Zrzuty dokumentują jeden przebieg symulacji. Pytanie, czy podobne zjawiska zachodzą w ludzkich społecznościach, pozostaje otwarte.

## Jeden sygnał, dwie historie

Dwaj mieszkańcy idą tą samą drogą. Czy jeden nauczył się jej od drugiego? A może niezależnie znaleźli to samo źródło pożywienia? Na mapie obie historie mogą wyglądać identycznie.

Kolejny eksperyment zacząłbym od zapisu świata tuż przed wysłaniem sygnału. W jednej wersji sygnał dociera do odbiorcy. W drugiej przepada. Porównałbym następną trasę odbiorcy, a później sprawdził, gdzie osiedlają się kolejne pokolenia. Powtórzenie eksperymentu w różnych populacjach pozwoliłoby ocenić, jak często różnica się utrzymuje.

**Po ilu pokoleniach wciąż dałoby się wykryć ślad tego jednego spotkania?**

A czasem, kiedy patrzę na te poruszające się kropki, wracam do pierwszego pytania. Co, jeśli kiedyś ktoś w tym świecie zacznie się zastanawiać, czy potrafiłby zbudować własny świat?
