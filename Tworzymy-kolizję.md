### Kolizja
Obok węzła _CollisionPolygon2D_ widoczna jest ikona z wykrzyknikiem. Takie ostrzeżenie informuje projektanta, że kolizja nie została zdefiniowana. Teraz właśnie zajmiemy się jej zdefiniowaniem.
Musimy zaznaczyć (narysować ) obszar, wokół grafiki _Sprite_ naszej sceny. W ten sposób scena **Elixir** będzie mogła reagować na każde zdarzenie związane w wejściem w jej obszar innego obiektu. Może to być na przykład Gracz, który wkroczył na obszar sceny **Elixir**.

***

Wyobraź sobie sytuację, gdy na scenie mamy umieszczone ampułki z magicznym eliksirem. Gracz, zbierając je, może regenerować życie. Wchodząc postacią Gracza na ampułkę z eliksirem następuje _**kolizja**_. Wtedy uruchamiany jest specjalny skrypt, który dodaje Graczowi punkty życia, a ampułka z eliksirem znika ze sceny. Taki właśnie mechanizm chcemy zaprojektować.

***

![Scene Elixir](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_010.png)

### Edytujemy kolizję

Zaznaczamy węzeł _CollisionPolygon2D_

![Kolizja](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_003.png)

Musimy teraz za pomocą myszy obrysować grafikę ampułki. Klikając stawiamy punkty kontrolne, które będą połączone liniami. Istotne jest aby pierwszy punkt, połączyć z ostatnim.

Za pierwszym razem może to być trudne. Ale za kolejnym będzie coraz łatwiejsze. **Godot Engine** dostarcza wiele pomocnych funkcji. Będziemy je stopniowo poznawali.

Poniżej zrzut ekranowy, na którym został zaznaczony przykładowy obszar kolizji.

![Obszar kolizji](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_011.png)

Na zajęciach **Acodemii** nauczymy się precyzyjnie zaznaczać kolizje.

Jeśli poprawnie utworzysz kolizję - **zapisz scenę**. Pamiętaj, że każdą czynność możesz powtarzać. W miarę upływu czasu będziesz miał większe doświadczenie i to, co na początku wydaje Ci się trudne, po czasie uznasz za opanowane i proste.
