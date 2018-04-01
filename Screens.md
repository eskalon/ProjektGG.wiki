Dieser Eintrag liefert einen Überblick über alle Screens, die in ProjektGG verwendet werden.

### Die "Basis-Screens"
* [**BaseScreen:**](https://github.com/eskalon/ProjektGG/blob/master/core/src/de/gg/screen/BaseScreen.java) Mutterklasse aller in ProjektGG verwendeten Screens ist `BaseScreen`. Grund dafür ist, dass `BaseScreen` zusammen mit der `ProjektGG`-Klasse automatisch dafür sorgt, dass Assets, die mit der `@Asset`-Annotation markiert sind, beim ersten Zeigen des Screens geladen werden.
* [**BaseUIScreen:**](https://github.com/eskalon/ProjektGG/blob/master/core/src/de/gg/screen/BaseUIScreen.java) Das hier ist die Mutterklasse für alle Screens, die ein Scene2D-UI verwenden. `BaseUIScreen` erstellt beinhaltet eine `Stage`, um deren Rendering sich automatisch gekümmert wird. Außerdem gibt es eine abstrakte `initUI()`-Methode, in der Kindklassen ihre UI-Komponenten einrichten können. Das alles führt dazu, dass simple UI-Screens wie z.B. das Hauptmenu, nur die `initUI()`-Methode implementieren müssen, da das Rendern, etc. vom `BaseUIScreen` übernommen wird.

* **BaseGameScreen:** Dieser Screen ist die Mutterklasse aller Ingame-Screens und erweitert selbst die `BaseUIScreen`-Klasse. Damit kümmert er sich um das UI der Spiel-Screens und ist außerdem noch dafür zuständig, die [[Spiel-Session|GameSession]] zu updaten und Chat-Events handzuhaben.
* **BaseLoadingScreen:** Dieser Screen implementiert die grundlegenden Funktionen eines Loading Screens.

### Die richtigen Screens
* **GameInHouseScreen:** Dieser Screen ist dafür zuständig, das Innere eines Hauses während eines Spiels darzustellen.
* **GameLoadingScreen:** Dieser Screen lädt alle Assets, nachdem eine Spiel-Partie gestartet wurde.
* **GameMapScreen:** Dieser Screen ist der Ingame-Hautpscreen, da er die Map rendert.
* **GameRoundendScreen:** Dieser Screen wird am Ende einer jeden ingame Runde angezeigt und gibt Informationen über das Rundenende (z.B. Lohnzahlungen, Steuern, verfügbare Aktionspunkte, etc.).
* **LoadingScreen:** Dieser Screen lädt alle Assets für die Nicht-Ingame-Screens. Nach dem Laden wird der `MainMenuScreen` angezeigt.
* **LobbyCreationScreen:** Über diesen Screen kann eine Multiplayer-Lobby erstellt werden.
* **LobbyScreen:** In diesem Screen wird eine Multiplayer-Lobby dargestellt.
* **MainMenuScreen:** Dieser Screen stellt das Hautpmenu dar.
* **ServerBrowserScreen:** Dieser Screen zeigt eine Übersicht über alle verfügbaren Netzwerkspiele.
* **SplashScreen:** Dieser Screen wird als aller erstes gezeigt, und beinhaltet nur den Schriftzug "ProjektGG". Nach ihm wird der `LoadingScreen` angezeigt.

### Wie geht's weiter?
Nachdem nun die Grundlagen der libGDX-Engine und ihrer Umsetzung in der `ProjektGG`- und den `Screen`-Klassen erläutert wurden, bietet sich als nächstes ein Überblick über die Handhabung der eigentlichen Spielmechanik über das Netzwerk an: Die [[Netzwerkarchitektur]]