### Magiczny eliksir
1. Uruchom Godot Engine
2. Wybierz opcję **Importuj** i przejdź do lokalizacji, w której zapisany jest Twój projekt,
wczytaj swój projekt
3. Z menu _Scena_ wybierz _Nowa scena_.

![Zrzut ekranu](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_002.png)

Do projektu została dodana nowa, pusta scena. Uzupełnimy scenę o węzły, które będą jej składowymi. Węzły (składowej sceny) dodajemy posługując się ikoną ze znakiem "+".

![Dodawanie węzła to sceny](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_009.png)

Na liście, w wyświetlonym oknie widać wszystkie węzły. Są one pogrupowane zgodnie z ich przeznaczeniem. Widzimy ich typy oraz reprezentujące je ikony. **Godot Engine** posiada szereg gotowych rozwiązań. Każdy typ węzła ma inne przeznaczenie. Dodaj do sceny wymienione poniżej węzły. Dla ułatwienia przedstawiono ich graficzną reprezentację. Musisz odszukać na liście gotowych typów, te węzły które chcesz dodać do sceny. Najprościej wpisać w poje _Szukaj_ nazwę, lub jej początkowe litery, a lista automatycznie znajdzie węzeł, który chcemy dodać.

![Dodawanie węzła](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_016.png)

1. dodaj do sceny węzeł główny typu **Area2D**,

   ![Area2D](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_005.png)

2. zmień nazwę dodanego węzła na **Elixir**,
3. dodaj do węzła głównego **Elixir**, węzeł reprezentujący obszar kolizji (wybierz _CollisionPolygon2D_),

   ![CollisionPolygon2D](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_003.png)

4. Dodaje do węzła głównego **Elixir** kolejny węzeł Sprite (wybierz _Sprite_),

   ![Sprite](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_004.png)

Tak powinna wyglądać prawidłowo zaprojektowana scena:

![Scene Elixir](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_006.png)

Sceny posiadają określoną strukturę. Mówimy, że scena ma węzeł główny, od którego odchodzą węzły potomne. Taka struktura w informatyce nosi nazwę drzewa. Wyobraź sobie drzewo odwrócone do góry nogami, które posiada główny korzeń, od którego wyrastają gałęzie.
***
Docelowo, na dalszym etapie nauki programowania w środowisku **Godot Enginie**, będziemy posługiwali się zapisem uproszczonym. Naszą scenę **Elixir** zapisalibyśmy następująco:

Area2D (named Elixir)
* CollisionPolygon2D
* Sprite