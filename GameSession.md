Die eigentliche Arbeit des Spiels läuft in den `GameSession`-Klassen ab. Die Mutterklasse `GameSession` wird von `SlaveSession` für den Clienten und von `AuthoritativeSession` für den Server erweitert.

### `GameSession`
Die `GameSession`-Klasse selbst hat drei Aufgaben: (a) das Updaten des Runden-Timers, (b) das Beinhalten des momentanen Spielstandes und (c) das Verarbeiten des Spiels.

Die `update()`-Methode ermittelt zuerst das Zeit-Delta seit dem letzten `update()`-Aufruf. Dieses Delta wird dann zur Lauf-Zeit der momentanen Runde (`currentRoundTime`) addiert. Anschließend wird überprüft, ob die Runde um ist, d.h. die Laufzeit der momentanen Runde größer als die Dauer einer Runde ist (`currentRoundTime >= ROUND_DURATION`). Ist das der Fall, so wird grundsätzlich _true_ zurückgegeben. Allerdings wird noch über ein Flag (`waitingForNextRound`) sichergestellt, dass _true_ nur einmal pro Runde zurückgegeben wird. Um das Flag zu resetten, muss die `startNextRound()`-Methode aufgerufen werden.
Ist die Runde noch nicht vorbei, so wird die vergangene Zeit zunächst in Ticks umgerechnet. Ticks sind die Zeiteinheiten nach denen ein Verarbeitungsschritt stattfindet. Bei normaler Spielgeschwindigkeit gibt es pro Sekunde 10 Ticks, d.h. die `fixedUpdate()`-Methode, in der die Verarbeitung des Spiels stattfindet, wird 10 mal pro Sekunde aufgerufen. Wie das Game Processing in der `fixedUpdate()`-Methode abläuft, wird im nächsten Eintrag näher beschrieben.

``` java
/**
 * Updates the game session. Returns true once, when a round is over. To
 * start the next round call {@link #startNextRound()}.
 * 
 * @return Whether the ingame day is over (8 minutes).
 */
public synchronized boolean update() {
	// Zeit-Delta ermitteln
	long currentTime = System.currentTimeMillis();
	long delta = currentTime - lastTime;
	lastTime = currentTime;

	// Rundenzeit hochzählen
	currentRoundTime += delta;

	if (currentRoundTime >= ROUND_DURATION) {
		// Runde zuende
		if (!waitingForNextRound) {
			waitingForNextRound = true;
			return true;
		}
	} else {
		// Runde läuft noch
		updateTime += delta;

		if (updateTime >= TICK_DURATION) {
			updateTime -= TICK_DURATION;
			currentTick++;
			fixedUpdate();
		}
	}

	return false;
}

/**
 * Called after a round ended to start the next round.
 */
protected synchronized void startNextRound() {
        // resets the round timer
	currentRound++;
	currentRoundTime = 0;
	lastTime = System.currentTimeMillis();
	waitingForNextRound = false;

	// resets the tick counter
	currentTick = 0;

	// [...]
}
```

Die update()-Methode der Sessions wird in der `render(float)`-Methode der `BaseGameScreen`-Klasse aufgerufen, d.h. solange ein Ingame-Screen angezeigt wird, wird die `GameSession` geupdated. Wenn eine Runde zuende ist, also `update()` _true_ zurückgibt, wird auf den RoundEnd-Screen umgeleitet.

Außerdem beinhaltet die `GameSession` noch die folgenden zwei Variablen:
```java
private GameSessionSetup setup;
private City city;
```
In diesen werden die (unveränderlichen) Eckdaten des Spiels (wie Karte und Schwierigkeit) und der momentane Stand der Stadt (welche Gebäude, Personen, Amtsträger gibt es) gespeichert.

<br>

### `SlaveSession `und `AuthoritativeSession`
Es gibt sowohl für den Server als auch für die Clienten jeweils eine eigene Child-Klasse der `GameSession`. Grund dafür ist, dass die Klasse des Servers die Spielwelt nach der Aktion eines Nutzers (bspw. "Zünde Haus X an") direkt anpasst (= _authoritative_), während der Client seine Spielwelt nur anpasst, nachdem der Server im das Ergebnis der Aktion ("Das Haus X brennt") mitgeteilt hat (= _slave_).
Umgesetzt wird das (wie schon im Eintrag zur [[Netzwerkarchitektur]] beschrieben) durch Remote Method Invocation, d.h. der jeweils eine Endpunkt ruft Methoden des jeweils anderen auf. Das läuft in ProjektGG über zwei Interfaces: `SlaveActionListener` und `AuthoritativeResultListener`.
Das erstere wird von der `AuthoritativeSession` implementiert und liegt damit auf der Serverseite. Es nimmt Aktionen der Nutzer (die hauptsächlich durch das UI vorgenommen werden) entgegen und verarbeitet diese:
```java
public interface SlaveActionListener {

	public boolean marrySomeone(short networkId, short personId);

}

public class AuthoritativeSession extends GameSession
		implements SlaveActionListener {
	@Override
	public boolean marrySomeone(short networkId, short spouseId) {
		// 1. Überprüfen, ob das überhaupt geht, nicht das der entsprechende Spieler nur aufgrund  
		// von veralteten Daten davon ausgeht oder gar schummelt
		// [...]

		// 2. Die Aktion lokal anwenden
		players.get(networkId).getPerson().setSpouse(city.getPersons(spouseId));
		city.getPersons(spouseId).setSpouse(players.get(networkId).getPerson());

		// 3. Die Aktion an die Clienten weitergeben
		// Das wird (a) in einem extra Thread erledigt und (b) in einer Utility-Klasse, die
		// eigenständig über alle Client-Verbindungen interiert.
		(new AuthoritativeResultListenerThread() {
			@Override
			protected void informListener(AuthoritativeResultListener resultListener) {
				resultListener.onPersonsMarried(players.get(networkId).getPerson().getId(), spouseId);
			}
		}).start();

		return true; // false wird oben zurückgeben, falls die Aktion gar nicht durchgeführt werden darf
		// der Client würde dann das UI neu laden, um die (hoffentlich mittlerweile empfangenen Daten) 
		// entsprechend anzuzeigen 
	}
}
```

Auf der Client-Seite kümmert sich ein `AuthoritativeResultListener`, der seinerseits von der `SlaveSession` implementiert wird, um das Ergebnis der Aktion:

```java
public class SlaveSession extends GameSession
		implements AuthoritativeResultListener {
	@Override
	public synchronized void onPersonsMarried(short person1Id, short person2Id) {
		city.getPersons(person1Id).setSpouse(city.getPersons(person2Id));
		city.getPersons(person2Id).setSpouse(city.getPersons(person1Id));
	}
}
```

Dass die Methode im `AuthoritativeResultListener` genau dasselbe tut, wie die Methode im `SlaveActionListener` ist aber nicht immer so. Anders wäre es beispielsweise bei einer Aktion "Haus anzünden":
1. Der Client C teilt dem Server mit, dass er Haus H anzünden möchte
2. Der Server prüft das (und bejaht es) und teilt anschließend allen Clienten mit, dass das Haus H brennt
3. In seiner `update(long)` prüft der Server nun die nächste Zeit, ob ein Haus brennt. Das bejaht er für H und teilt dementsprechend allen Clienten mit, dass das Haus H X Schaden nimmt.
4. Die Clienten andererseits prüfen das in ihrer `update(long)`-Methode hingegen _nicht_ (!), da die Entscheidungen vom Server getroffen werden und der Client als Slave letztlich nur die Ergebnisse des Servers umsetzt. Grund dafür ist folgendes:
Hätte ein weiterer Client D in letzter Sekunde das Haus gelöscht (bevor es fatalen Schaden genommen und damit zerstört worden wäre), hätte es sein können, dass er dies zwar dem Server mitteilt, dieser das auch bejaht, bei sich umsetzt und allen andere mitteilt – die anderen Clienten aber bei sich schon den Schaden angewendet haben und das Haus damit bei ihnen nicht mehr existiert.

<br>

**Die Faustregel ist hier: Wird ein Entity-Wert (bspw. das Geld eines Spielers) geändert, so geschieht das nur über RMI, geht also immer vom Server aus.**

<br>

### `GameServer` und `GameClient` 
Die beiden Klassen, die das tatsächliche Networking, also das Aufsetzen von Client und Server über Kryonet sowie den Verbindungsvorgang zwischen den beiden übernehmen, sind `GameServer` auf der Server-Seite und `GameClient` auf der Client-Seite. Diese beiden Klassen beinhalten auch die jeweilige `GameSession` und sind ihrerseits Variablen von `ProjektGG`.

<br>

### Wie geht's weiter 
Wie das Processing des Spiels innerhalb der `fixedUpdate()`-Methode abläuft, wird [[hier|Game Processing]] erläutert.