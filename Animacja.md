# Animacja


>####  „Bohater błądził po krainie okrytej mrokiem. Głód i zmęczenie powodowały, że jego podświadomość pełna była pełna czarnych myśli. Widoczne wokół szkielety świadczyły, że wokół kryło się niebezpieczeństwo. Pod kośćmi szkieletów, dało się zauważyć groźnie mrugające oczy. Pewnie duchy poległych w tej mrocznej krainie, dają znać Bohaterowi, że znalazł się w niebezpieczeństwie…”

Animacji to technika filmowa polegająca na ożywianiu statycznych obrazów. W grach komputerowych animację stosuje się od bardzo dawna. Dzięki temu, świat gier komputerowych jest barwny, ciekawy, przypominający otaczający nas świat, lub kreujący inne, magiczne światy.

W tym opracowaniu zajmiemy się utworzeniem sceny, która będzie reprezentować szkielet. Urozmaicimy scenę dodając prostą animację.

![Animowany szkielet](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_01.png)

Pośród kości szkieletu umieścimy "mrugające" oczka duszka. Dzięki temu, ożywimy naszą grę. Nadamy jej pożądany charakter. Scena ma być ciemna, mroczna, wzbudzać grozę, napięcie. Wszystkie te zabiegi, pozornie drobne, decydują, że Gra będzie atrakcyjna, ze smakiem i klimatem.
Korony drzew mogą się poruszać, dzięki czemu mamy wrażenie, że wiele wiatr. Animacja strumienia wody w źródełku powoduje, że Gracz chce napić się wody. Wyobraźnia jest nieograniczona.

_**Godot Engine**_ udostępnia wiele rozwiązań, które bazują na animacji. Jako pierwszy sposób, wykorzystamy gotowy komponent (węzeł), jaki dostarcza nam środowisko - **AnimatedSprite**.

### Uwaga
Wcześniej, przed utworzeniem sceny utwórz w swoim projekcie folder i nadaj mu nazwę _**Skeleton**_. Następnie umieść w nim grafikę - osiem plików graficznych w formacie PNG, które możesz pobrać z serwera na zajęciach projektu [Acodemia](https://www.acodemia.pl/), jak to widać pod poniższym linkiem [Szkielet - atlas tekstur](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_atlas.png).
Pamiętaj, aby umieścić w folderze _**Skeleton**_ osiem plików w formacie PNG (osiem klatek animacji).
Można także, pozostając na tej stronie, zaznaczając poniższe pliki graficzne, wybrać opcję _Zapisz obraz jako..._.

![warrior_skeleton_01.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_01.png) _warrior_skeleton_01.png_

![warrior_skeleton_02.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_02.png) _warrior_skeleton_02.png_

![warrior_skeleton_03.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_03.png) _warrior_skeleton_03.png_

![warrior_skeleton_04.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_04.png) _warrior_skeleton_04.png_

![warrior_skeleton_05.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_05.png) _warrior_skeleton_05.png_

![warrior_skeleton_06.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_06.png) _warrior_skeleton_06.png_

![warrior_skeleton_07.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_07.png) _warrior_skeleton_07.png_

![warrior_skeleton_08.png](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/warrior_skeleton_08.png) _warrior_skeleton_08.png_
