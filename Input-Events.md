LibGDX verwendet das [`InputProcessor`](https://github.com/libgdx/libgdx/wiki/Event-handling#input-processor)-Interface um Input-Events mitzuteilen. In `DefaultInputProcessor` findet sich eine default Implementation, durch die eine implementierende Klasse ungenutzte Methoden gar nicht erst zu implementieren braucht. `InputProcessor` enthält die folgenden Methoden:

#### Für Tastendrücke:
   * **`#keyDown(int keycode)`:** Wird aufgerufen, wenn eine Taste (runter) gedrückt wird
   * **`#keyUp(int keycode)`:** Wird aufgerufen, wenn eine Taste losgelassen wird
   * `#keyTyped(char character)`: Wird aufgerufen, wenn der Unicode-Character, der von der gedrückten Taste repräsentiert  wird, von der Tastatur zum System gesandt wird

#### Für Mausaktionen:
* **`#touchDown(int screenX, int screenY, int pointer, int button)`:** Wird aufgerufen, wenn eine Maustaste (runter) gedrückt wird
* **`#touchUp(int screenX, int screenY, int pointer, int button)`:** Wird aufgerufen, wenn eine Maustaste losgelassen wird
* `#touchDragged(int screenX, int screenY, int pointer)`: Wird aufgerufen, wenn die Maus bewegt wird und gleichzeitig eine Maustaste gedrückt wird
* `#mouseMoved(int screenX, int screenY)`: Wird aufgerufen, wenn die Maus bewegt wird, ohne dass eine Maustaste gedrückt wird
* `#scrolled(int amount)`: Wird aufgerufen, wenn der Nutzer scrolled

<br>

Alle Methoden haben einen _boolean_-Return-Type, der angibt, ob das Input-Event verarbeitet wurde.

<br>

Um einen `InputProcessor` zu registrieren, muss in einem Screen `addInputProcessor(inputProcessor)` aufgerufen werden. Hinter der Kulisse agiert ein [Input-Multiplexer](https://github.com/libgdx/libgdx/wiki/Event-handling#inputmultiplexer), der ein Input-Event der Reihe nach den in ihm registrierten `InputProcessor`s übergibt, bis einer das Event verarbeitet (d.h. _true_ zurückgibt). Der `BaseScreen` kümmert sich automatisch darum, dass die `InputProcessor`s beim Anzeigen des Screens (`show()`) registriert und beim Verstecken des Screens (`hide()`) wieder unregistriert werden.

Um Input-Events auf dem UI handzuhaben, muss die entsprechende Scene2D-Stage als Listener registriert werden. Auch das geschieht automatisch in den `BaseUIScreens`.

Ein `InputProcessor`, der Tastendrücke abfangen möchte und dabei konfigurierbare Tastenbelegungen verwendet, kann das `SettableKeysProcessor`-Interface implementieren. Der `BaseScreen` sorgt dann dafür, dass dem `InputProcessor` über die `loadKeybinds(GameSettings)`-Methode des Interfaces jeweils die aktuellsten Spiel-Einstellungen mitgeteilt werden.

<br>

### Beispiele
* Zur grundlegenden Funktionsweise siehe [`GameInputMultiplexer`](https://github.com/eskalon/ProjektGG/blob/49652cb8d0d1456766ff25a8068681a0f48226f1/game/src/main/java/de/gg/game/input/ProjektGGInputMultiplexer.java)
* Als weiterführende, komplexere Beispiele bieten sich [`MapMovementInputController`](https://github.com/eskalon/ProjektGG/blob/49652cb8d0d1456766ff25a8068681a0f48226f1/game/src/main/java/de/gg/game/input/MapMovementInputController.java) und [`MapSelectionInputController`](https://github.com/eskalon/ProjektGG/blob/49652cb8d0d1456766ff25a8068681a0f48226f1/game/src/main/java/de/gg/game/input/MapSelectionInputController.java) an. Ersterer verwendet eine `update()`-Methode um mit einem Time-Delta die Input-Events kontinuierlich auf die Kamera zu übertragen, letzterer benötigt eine `update()`-Methode um Einfach- von Doppelklicks unterscheiden zu können und verwendet im Übrigen den `EventBus`, um seine Input-Events weiterzuleiten.