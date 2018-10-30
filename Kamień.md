# Kamień

Zbudujemy scenę reprezentującą kamień. **Godot Engine** umożliwia budowanie scen, które implementują fizykę ciała stałego. Scena reprezentująca kamień będzie posiadała reprezentację graficzną (tekstura kamienia) oraz zdefiniowane kolizje. Dzięki temu **Gracz**, który także jest obiektem posiadającym zaimplementowaną fizykę, będzie kolidował z kamieniem.

Na scenie nasz kamień będzie wyglądał tak, jak poniżej.

![Kamień](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/stone.png)

Strukturę sceny opisuje poniższa struktura
* StaticBody2D (named Stone)
   * Sprite
   * CollisionPolygon2D

Warto na tym etapie projektu zaznaczyć, że projektant gry - programista sam decyduje jaki rodzaj kolizji ma posiadać obiekt (kamień). Nasz kamień posiada nieregularny kształt. Warto zatem zdefiniować dla takiego kształtu kolizję, która składa się z połączonych liniami punktów. Im jest ich więcej tym kolizja jest dokładniejsza. Należy jednak pamiętać, że ich ilość to w konsekwencji więcej operacji, którą wykonuje procesor.
Jeśli graficzną reprezentację obiektu (Sprite) można otoczyć (kolizją) figurą zdefiniowaną w Godot Engine (okrąg, prostokąt, inne), warto to zastosować. Idea doboru kolizji to cel jaki chcemy osiągnąć. Pamiętaj, że dokładność to koszt operacji arytmetycznych komputera, na którym będzie uruchamiana nasza gra. Jeśli tworzymy grę, która docelowo może być uruchomiana na urządzeniach mobilnych (telefony, tablety) - grafika, kolizje oraz pozostałe składowe programu muszą być prawidłowo zbilansowane.

# Budujemy scenę
Sposób budowania i konfiguracji sceny **Kamień** przedstawiony jest w kolejnych krokach postępowania:

1. Z menu **Scena** wybieramy **Nowa scena**. 

![Nowa scena](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_001.png)

2. Pojawi się okno nowej sceny, którą będziemy tworzyli. Każda nowa scena na początku jest pusta.

![Pusta scena](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_002.png)

3. Dodajemy węzeł główny - **StaticBody2D** wybierając znak **+**

![Dodajemy węzeł główny sceny](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_003.png)

4. W oknie, które się pojawi musimy wybrać węzeł **StaticBody2D**. Najprościej w polu **_Szukaj_**: wpisać początkowe frazy słowa "_**StaticBody2D**_" - wyszukiwarka znajdzie interesujący nas węzeł.

![Wybrany węzeł](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_004.png)

5. Zaznaczmy węzeł StaticBody2D i wybieramy _**Utwórz**_.






 







