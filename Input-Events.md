LibGDX verwendet das `InputProcessor`-Interface um Input-Events mitzuteilen. In `DefaultInputProcessor` findet sich eine default Implementation, durch die eine implementierende Klasse ungenutzte Methoden gar nicht erst zu implementieren braucht.

* **`#keyDown(int keycode)`:** Wird aufgerufen, wenn eine Taste (runter) gedrückt wird
* **`#keyUp(int keycode)`:** Wird aufgerufen, wenn eine Taste losgelassen wird
* `#keyTyped(char character)`: Wird aufgerufen, wenn der Unicode-Character, der von der gedrückten Taste repräsentiert  wird, von der Tastatur zum System gesandt wird
* **`#touchDown(int screenX, int screenY, int pointer, int button)`:** Wird aufgerufen, wenn eine Maustaste (runter) gedrückt wird
* **`#touchUp(int screenX, int screenY, int pointer, int button)`:** Wird aufgerufen, wenn eine Maustaste losgelassen wird
* `#touchDragged(int screenX, int screenY, int pointer)`: Wird aufgerufen, wenn die Maus bewegt wird und gleichzeitig eine Maustaste gedrückt wird
* `#mouseMoved(int screenX, int screenY)`: Wird aufgerufen, wenn die Maus bewegt wird, ohne dass eine Maustaste gedrückt wird
* `#scrolled(int amount)`: Wird aufgerufen, wenn der Nutzer scrolled

Alle Methoden haben einen _boolean_ Return-Type, der angibt, ob das Input-Event verarbeitet wurde.

<br>

Um einen `InputProcessor` zu registrieren, muss in einem Screen `game.getInputMultiplexer().addProcessor(inputProcessor)` aufgerufen werden. Hinter der Kulisse agiert ein Input-Multiplexer, der ein Input-Event der Reihe nach den in ihm registrierten `InputProcessor` übergibt, bis einer das Event verarbeitet (d.h. _true_ zurückgibt). Wieder entfernt werden kann ein Processor entweder über `game.getInputMultiplexer().removeProcessor(inputProcessor)` oder zusammen mit allen anderen registrierten über `game.getInputMultiplexer().removeInputProcessors()`.

Um Input-Events auf dem UI handzuhaben, muss die entsprechende Scene2D-Stage als Listener registriert werden. Das geschieht in `BaseUIScreens` automatisch in `show()`.

<br>

### Beispiele
* Zur grundlegenden Funktionsweise siehe [`GameInputMultiplexer`](https://github.com/eskalon/ProjektGG/blob/master/core/src/de/gg/input/GameInputMultiplexer.java)
* Als weiterführende Beispiele bieten sich [`MapMovementInputController`](https://github.com/eskalon/ProjektGG/blob/master/core/src/de/gg/input/MapMovementInputController.java) und [`MapSelectionInputController`](https://github.com/eskalon/ProjektGG/blob/master/core/src/de/gg/input/MapSelectionInputController.java) an. Ersterer verwendet eine `update()`-Methode um mit einem Time-Delta die Input-Events direkt auf die Kamera zu übertragen, letzterer benötigt eine `update()`-Methode um Einfach- von Doppelklicks unterscheiden zu können und verwendet im Übrigen den EventBus, um seine Input-Events weiterzuleiten.