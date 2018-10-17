### Zapisujemy scenę

Zanim przystąpimy do konfiguracji sceny zapiszemy ją. Z menu _Scena_ wybieramy _Zapisz Scenę_. Pamiętaj, aby zapisać scenę pod nazwą **Elixir** w folderze **elixir**.

### Scena Elixir - konfiguracja

![Scene Elixir](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_006.png)

Nasza scena jest poprawna ale nie została skonfigurowana. Każda scena w **Godot Engine** posiada węzeł główny. Dla naszej sceny jest to węzeł typu **Area2D**, który nazwaliśmy **Elixir**. Węzeł ten posiada dwa węzły potomne. Pierwszy z nich to węzeł odpowiadający za kolizję. Zajmiemy się nim na końcu procesu konfiguracji sceny.

Najpierw zajmiemy się węzłem **Sprite** - zaznaczmy węzeł Sprite. Po jego wskazaniu okno inspektor wyświetli cechy danego węzła, które będziemy mogli modyfikować. Wczytamy dla węzła **Sprite** grafikę, którą będziemy nazywali teksturą. Na poniższym zrzucie ekranowym widać zaznaczoną opcję.

![Inspector](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_007.png)

Rozwijamy listę, wybieramy _wczytaj_ i szukamy w naszym projekcie grafiki. Jest ona w folderze **_elixir_**. Jest to ten folder, który skopiowaliśmy z serwera. Wybieramy interesującą nas grafikę (buteleczka z miksturą). Nasza scena powinna wyświetlić grafikę.

![Scene Elixir](https://github.com/jackflower/Acodemia_tutorials/blob/master/graphics/graphics_008.png)
