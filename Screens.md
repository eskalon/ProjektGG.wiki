Dieser Eintrag liefert einen groben Überblick über alle Screens, die in ProjektGG verwendet werden. 

<br>

### Die "Basis-Screens"
Diese Screens sind abstrakte Mutter-Klassen, die jeweils bestimmte Funktionalitäten implementieren und von den "richtigen" Screens erweitert werden.
* [**BaseScreen:**](https://github.com/eskalon/ProjektGG/blob/master/engine/src/main/java/de/gg/engine/ui/screens/BaseScreen.java) Die Mutterklasse aller in ProjektGG verwendeten Screens ist `BaseScreen`, der seinerseits von `LoadableScreen` erbt. Der BaseScreen kümmert sich um:
   * Automatisches Asset-Loading beim ersten Zeigen des Screens (InjectAssets)
   * Registrieren von [Input-Listenern](https://github.com/eskalon/ProjektGG/wiki/Input-Events)
   * Registrieren des [Event-Buses](https://github.com/eskalon/ProjektGG/wiki/EventBus)
* [**BaseUIScreen:**](https://github.com/eskalon/ProjektGG/blob/master/game/src/main/java/de/gg/game/ui/screens/BaseUIScreen.java) Dieser Screen ist die Mutterklasse für alle Screens, die ein Scene2D-UI verwenden. `BaseUIScreen` beinhaltet eine `Stage`, um deren Rendering sich automatisch gekümmert wird. Außerdem gibt es eine abstrakte `initUI()`-Methode, in der Kindklassen ihre UI-Komponenten einrichten können. Das alles führt dazu, dass simple UI-Screens, wie z.B. das Hauptmenu, nur die `initUI()`-Methode implementieren müssen, da das Rendern, etc. vom `BaseUIScreen` übernommen wird.
* [**BaseGameScreen:**](https://github.com/eskalon/ProjektGG/blob/master/game/src/main/java/de/gg/game/ui/screens/BaseGameScreen.java) Dieser Screen ist die Mutterklasse aller Ingame-Screens (s.u.) und erweitert selbst die `BaseUIScreen`-Klasse. Damit kümmert er sich um das UI der Spiel-Screens und ist außerdem noch dafür zuständig, die [[Spiel-Session|GameSession]] zu updaten und Chat-Events handzuhaben.
* **BaseLoadingScreen:** Dieser Screen implementiert die grundlegenden Funktionen eines Loading Screens. Klassen, die von ihm erben, können die zu ladenden Assets in der `initAssets()`-Methode zum `assetManager` hinzufügen. Der `BaseLoadingScreen` kümmert sich dann in seiner `render()`-Methode darum, den Asset-Manager zu updaten. Nach Ende des Ladens wird `onFinishedLoading()` aufgerufen.

<br>

### Alle Nicht-Game Screens
Diese Screens sind nicht Teil einer Spiel-Runde selbst (also nicht die Map, das Runden-Ende, etc.). Startpunkt des Spiels ist der `SplashScreen`.
* **CreditsScreen:** Dieser Screen zeigt die Credits an. Dazu lädt er die `CONTRIBUTORS.md`-Datei und rendert sie, nachdem er sie geparst hat.
* **LoadingScreen:** Dieser Screen lädt alle Assets für die Nicht-Ingame-Screens. Nach dem Laden wird der `MainMenuScreen` angezeigt.
* **LobbyCreationScreen:** Über diesen Screen kann eine Multiplayer-Lobby erstellt werden. Diese wird dann im `LobbyScreen` angezeigt.
* **LobbyScreen:** In diesem Screen wird eine Multiplayer-Lobby dargestellt. Sobald alle Spieler auf "Bereit" gedrückt haben, wird zum `GameLoadingScreen` (s.u.) gewechselt.
* **MainMenuScreen:** Dieser Screen stellt das Hautpmenu dar und verlinkt zu `ServerBrowserScreen`, `CreditsScreen` und `SettingsScreen`.
* **ServerBrowserScreen:** Dieser Screen zeigt eine Übersicht über alle verfügbaren Netzwerkspiele. Nach dem Beitritt zu einem Spiel wird der `LobbyScreen` angezeigt. Außerdem kann über einen Klick auf "Spiel erstellen" der `LobbyCreationScreen` angezeigt werden.
* **SettingsScreen:** In diesem Bildschirm lassen sich Keybinds, Lautstärke usw. anpassen
* **SplashScreen:** Dieser Screen wird als aller erstes gezeigt, und beinhaltet nur das eskalon-Logo. Nach ihm wird der `LoadingScreen` angezeigt.

<br>

### Die Ingame-Screens
Nachdem alle Spieler in einer Lobby auf bereit gedrückt haben, wechselt das Spiel zum `GameLoadingScreen`.
* **GameInHouseScreen:** Dieser Screen ist dafür zuständig, das Innere eines Hauses während eines Spiels darzustellen.
* **GameLoadingScreen:** Dieser Screen lädt alle Assets, nachdem eine Spiel-Partie gestartet wurde. Anschließend richtet er das Spiel auf dem Clienten (und sofern der Spieler Host ist auch auf dem Server) ein.
* **GameMapScreen:** Dieser Screen ist der Ingame-Hautpscreen, da er die Map rendert.
* **GameRoundendScreen:** Dieser Screen wird am Ende einer jeden ingame Runde angezeigt und gibt Informationen über das Rundenende (z.B. Lohnzahlungen, Steuern, verfügbare Aktionspunkte, etc.). Um von ihm wieder auf den `GameMapScreen` zu gelangen, müssen alle Spieler in einer Partie auf "Bereit" drücken. Stehen am Ende der Runde Abstimmungen aus, so wird stattdessen auf den `GameVoteScreen` weitergeleitet.
* **GameVoteScreen:** In diesem Bildschirm laufen Abstimmungen zu Beginn einer neuen Runde ab. Sobald die Abstimmungen beendet sind, beginnt die nächste Runde und es wird auf den `GameMapScreen` gewechselt.
<br>

### Wie geht's weiter?
Nachdem nun die Grundlagen der libGDX-Engine und ihrer Umsetzung in der `ProjektGG`- und den `Screen`-Klassen erläutert wurden, bietet sich als nächstes ein Überblick über die Handhabung der eigentlichen Spielmechanik über das Netzwerk an: Die [[Netzwerkarchitektur]]