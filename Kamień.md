# Kamień

Zbudujemy scenę reprezentującą kamień. **Godot Engine** umożliwia budowanie scen, które implementują fizykę ciała stałego. Scena reprezentująca kamień będzie posiadała reprezentację graficzną (tekstura kamienia) oraz zdefiniowane kolizje. Dzięki temu **Gracz**, który także jest obiektem posiadającym zaimplementowaną fizykę, będzie kolidował z kamieniem.

Na scenie nasz kamień będzie wyglądał tak, jak poniżej.

![Kamień](https://github.com/jackflower/Acodemia_tutorials/blob/master/stones/stone.png)

Strukturę sceny opisuje poniższa struktura
* StaticBody2D (named Stone)
   * Sprite
   * CollisionShape2D


