# Kamień

Zbudujemy scenę reprezentującą kamień. **Godot Engine** umożliwia budowanie scen, które implementują fizykę ciała stałego. Scena reprezentująca kamień będzie posiadała reprezentację graficzną (tekstura kamienia) oraz zdefiniowaną kolizję. Dzięki temu **Gracz**, który także jest obiektem posiadającym zaimplementowaną fizykę, będzie kolidował z kamieniem.

Na scenie nasz kamień będzie wyglądał tak, jak poniżej.

![Kamień](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/stone.png)

Scenę opisuje poniższa struktura
* StaticBody2D (named Stone)
   * Sprite
   * CollisionPolygon2D

Warto na tym etapie projektu zaznaczyć, że projektant gry - programista, sam decyduje jaki rodzaj kolizji ma zastosować. Kamień posiada nieregularny kształt. Warto zatem zdefiniować dla takiego kształtu kolizję, która składa się z połączonych liniami punktów.

Im jest ich więcej tym kolizja jest dokładniejsza. Należy jednak pamiętać, że ich ilość to w konsekwencji więcej operacji, którą wykonuje procesor.

Jeśli graficzną reprezentację sceny - _**Sprite**-, można otoczyć figurą zdefiniowaną w środowisku **Godot Engine** (okrąg, prostokąt, inne) - warto to zastosować. Idea doboru kolizji to cel jaki chcemy osiągnąć. Pamiętaj, że dokładność to koszt operacji arytmetycznych komputera, na którym będzie uruchamiana nasza gra. Jeśli tworzymy grę, która docelowo może być uruchomiana na urządzeniach mobilnych (telefony, tablety) - grafika, kolizje oraz pozostałe składowe programu muszą być prawidłowo zbilansowane.

# Budujemy scenę
Sposób budowania i konfiguracji sceny **Kamień** przedstawiony jest w kolejnych krokach:

1. Z menu **Scena** wybieramy **Nowa scena**. 

![Nowa scena](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_001.png)

2. Pojawi się okno nowej sceny, którą będziemy tworzyli. Każda nowa scena na początku jest pusta.

![Pusta scena](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_002.png)

3. Dodajemy węzeł główny - **StaticBody2D** wybierając znak **+**

![Dodajemy węzeł główny sceny](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_003.png)

4. W oknie, które się pojawi musimy wybrać węzeł **StaticBody2D**. Najprościej w polu **_Szukaj_**: wpisać początkowe frazy słowa "_**StaticBody2D**_" - wyszukiwarka znajdzie interesujący nas węzeł.

![Wybrany węzeł](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_004.png)

5. Zaznaczmy węzeł StaticBody2D i wybieramy _**Utwórz**_. Do sceny, do węzła głównego został dodany węzeł typu **StaticBody2D**.

6. Nasza scena posiada węzeł główny (_**StaticBody2D**_).

![Wybrany węzeł](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_005.png)

7. Dodamy do węzła głównego sceny węzeł potomny typu **Sprite**. Wybieramy ikonę **+**.

![Wybrany węzeł](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_006.png)

8. Wyszukujemy węzeł **Sprite** i wybieramy _**Utwórz**_.

![Wybrany węzeł](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_007.png)

9. Do sceny, do jej węzła głównego został dodany _**Sprite**_

![Wybrany węzeł](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_008.png)

10. Kolejnym węzłem, który dodamy do sceny (do jej węzła głównego), będzie węzeł odpowiedzialny za kolizję - _**CollisionPolygon2D**_.

![Wybrany węzeł](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_009.png)

11. Po wybraniu tego węzła nasza scena powinna posiadać następującą strukturę.

![Wybrany węzeł](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_010.png)

12. Zmienimy teraz nazwę dla węzła głównego na bardziej intuicyjną. Należy wskazać węzeł _**StaticBody2D**_, kliknąć dwa razy na jej nazwie i wpisać nową nazwę _**Stone**_.

![Wybrany węzeł](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_011.png)

# Zapisujemy scenę
Wybieramy z menu **Scena** opcję **Zapisz scenę**.

![Wybrany węzeł](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_012.png)

## Uwaga
Zapiszemy naszą scenę w taki sposób, aby wszystkie jej składowe znalazły się w osobny folderze, któremu nadamy nazwę _**stone**_. Dzięki temu kopiując taki folder będziemy mogli wykorzystać raz przygotowaną scenę wielokrotnie. Łatwiejsze będzie też udostępniania sceny innym Użytkownikom używającym środowiska **Godot Engine** na zajęciach w ramach projektu [Acodemia](https://www.acodemia.pl/).

Po wybraniu z menu _**Zapisz scenę**_ należy najpierw wybrać opcję, za pomocą którego utworzymy folder. Przedstawia to poniższy zrzut ekranowy.

![Wybrany węzeł](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_013.png)

Wybieramy **Utwórz katalog**, nadajemy mu nazwę _**stone**_ i zatwierdzamy przyciskiem _**OK**_.

![Wybrany węzeł](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/graphisc_014.png)

Następnie zapisujemy naszą scenę. Zostawiamy nazwę taką samą na nazwa węzła głównego czyli _**Stone**_

#### Wskazówka
Warto przy projektowaniu i programowaniu ustalić zasady nazewnictwa obiektów wchodzących w skład projektu.
Folder (katalog) nosi nazwę _**stone**_, Scena nazywa się _**Stone**_, a plik z grafiką - teksturą _**stone.png**_.























 







