# Konfiguracja komponentu AnimatedSprite

Wybierz z menu utworzenie nowej sceny. Dodaj do sceny jej składowe. Jej strukturę odwzorowuje poniższy zapis:

* StaticBody2D (named Skeleton)
   * AnimatedSprite
   * CollisionPolygon2D

oraz zrzut ekranowy, na którym jest zobrazowana struktura sceny.

![Skeleton - scena](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/skeleton_graphics_01.png)


Zapisz scenę wfolderze, w którym znajdują się pliki w formacie PNG z poszczególnymi klatkami animacji. Zatwierdź nazwę - _**Skeleton.tscn**_

Zajmiemy się teraz konfiguracją węzła **AnimatedSprite**.
Zaznaczamy ten węzeł sceny i w _Inspektorze_ dla opcji _Frames_ wybieramy _Nowy SpriteFrames_ - czyli określimy jakie klatki animacji (pliki graficzne PNG), umieścimy w węźle _**AnimatedSprite**_.

![Skeleton - inspektor](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/skeleton_graphics_02.png)

Gdy ponownie wskażemy w _Inspektorze_ tę opcję

![Skeleton - inspektor](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/skeleton_graphics_03.png)

pojawi się panel zarządzania animacją dla węzła _**AnimatedSprite**_ - _SpriteFrames_.

![Skeleton - inspektor](https://github.com/jackflower/Acodemia_tutorials/blob/master/skeleton/skeleton_graphics_04.png)
