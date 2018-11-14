# Animacja


>####  „Bohater błądził po krainie okrytej mrokiem. Głód i zmęczenie powodowały, że jego podświadomość pełna była pełna czarnych myśli. Widoczne wokół szkielety świadczyły, że wokół kryło się niebezpieczeństwo. Pod kośćmi szkieletów, dało się zauważyć groźnie mrugające oczy. Pewnie duchy poległych w tej mrocznej krainie, dają znać Bohaterowi, że znalazł się w niebezpieczeństwie…”

Animacji to technika filmowa polegająca na ożywianiu statycznych obrazów. W grach komputerowych animację stosuje się od bardzo dawna. Dzięki temu, świat gier komputerowych jest barwny, ciekawy, przypominający otaczający nas świat, lub kreujący inne, magiczne światy.

W tym opracowaniu zajmiemy się utworzeniem sceny, która będzie reprezentować szkielet.

![Animowany szkielet](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_01.png)

Aby uatrakcyjnić projektowaną scenę, pośród kości szkieletu umieścimy "mrugające" oczka duszka. Dzięki temu, umieszczając szkielety na scenie głównej, ożywimy naszą grę, nadamy jej pożądany charakter, klimat. Wszystkie te zabiegi, pozornie drobne, decydują, że Gra będzie atrakcyjna, ze smakiem i klimatem.

Projektując grę, jej sceny, możemy tworzyć animacje, które odwzorowują drzewa - animacja gdy wieje wieje wiatr. Źródła, z których bije woda - animacja oraz wiele, wiele innych rozwiązań. Wyobraźnia zawsze podpowie nam coś ciekawego.

Po raz pierwszy wykorzystamy w tej scenie animację. Godot Engine udostępnia wiele rozwiązań, które bazują na animacji. Jako pierwszy sposób, wykorzystamy gotowy komponent (węzeł), jaki dostarcza nam _**Godot Engine**_ - **AnimatedSprite**.

### Uwaga
Wcześniej, przed utworzeniem sceny utwórz w swoim projekcie folder i nadaj mu nazwę _**Skeleton**_. Następnie umieść w nim grafikę - osiem plików graficznych w formacie PNG, które możesz pobrać z serwera na zajęciach projektu [Acodemia](https://www.acodemia.pl/), lub pod poniższym linkiem [Szkielet - atlas tekstur](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_atlas.png).
Pamiętaj, aby umieścić w folderze _**Skeleton**_ osiem plików w formacie PNG (osiem klatek animacji).

![warrior_skeleton_01.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_01.png) _warrior_skeleton_01.png_

![warrior_skeleton_02.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_02.png) _warrior_skeleton_02.png_

![warrior_skeleton_03.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_03.png) _warrior_skeleton_03.png_

![warrior_skeleton_04.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_04.png) _warrior_skeleton_04.png_

![warrior_skeleton_05.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_05.png) _warrior_skeleton_05.png_

![warrior_skeleton_06.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_06.png) _warrior_skeleton_06.png_

![warrior_skeleton_07.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_07.png) _warrior_skeleton_07.png_

![warrior_skeleton_08.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_08.png) _warrior_skeleton_08.png_





Wybierz z menu utworzenie nowej sceny. Dodaj do sceny jej składowe. Jej strukturę odwzorowuje poniższy zapis:

* StaticBody2D (named Skeleton)
   * AnimatedSprite
   * CollisionPolygon2D

Poniżej zrzut ekranowy, na którym jest struktura sceny.

![Skeleton - scena](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/skeleton_graphics_01.png)


Zapisujemy scenę do fo