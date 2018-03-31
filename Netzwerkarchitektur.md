### Die Netzwerkarchitektur
ProjektGG setzt auf eine zentralen Server, der eine autoritative Simulation des Spiels laufen lässt. Die einzelnen Clienten (Slaves) senden dann ihre Aktionen (bspw. ein Button-Klick im UI, durch den ein Haus angezündet werden soll) an den Server. Dieser prüft zunächst, ob die Aktion auch tatsächlich stattfinden kann (oder ob der Client nur aufgrund veralteter Informationen davon ausgegangen ist). Anschließend sendet er das Ergebnis der Aktion (bspw. eine "Ein Haus brennt"-Nachricht an alle Clienten.

Zur Kommunikation wird Remote Method Invocation (RMI) verwendet. Das bedeutet, dass der Server eine Methode auf dem Client aufrufen kann (und umgekehrt). Das erlaubt ein hohes Level an Abstraktion, ohne sich um das Versenden einzelner Pakete kümmern zu müssen, sowie einen durchgängig objektorientierten Programmierstil.

![](http://www-ti.informatik.uni-tuebingen.de/~csp/cs2007/aufgabe2/client-server.jpg)
> ###### Wie RMI angewendet aussieht. Quelle: [uni-tuebingen.de](http://www-ti.informatik.uni-tuebingen.de/~csp/cs2007/aufgabe2/client-server.jpg)

<br>

Die **technische Umsetzung** des RMI übernimmt dabei Kryonet:
Zunächst wird der auf einer Seite ein bestimmtes Objekt (`someListenerObject`) unter einer ID registriert:
 ```java
ObjectSpace objectSpace = new ObjectSpace();
objectSpace.register(42, someListenerObject); // das Objekt, das später fern-aufgerufen wird
objectSpace.addConnection(connection); // die Verbindung, über die das ganze stattfindet
```
Auf der anderen Seite kann dann ein "Stub" des Objekts abgerufen werden:
 ```java
SomeListenerClass someListener = ObjectSpace.getRemoteObject(connection, 42, SomeListenerClass.class);
```
Wird eine Methode des "Stubs" aufgerufen, so wird dieser Aufruf über das Netzwerk zum ursprünglichen Objekt übertragen:
 ```java
someListener.doSomething(123);
```

<br>

![](http://1.bp.blogspot.com/-NqRuxiH0V7Y/VEsViuq2dvI/AAAAAAAAAF8/g81d_vSpMF4/s1600/rmi.png)
> ###### Zuerst wird ein lokales Objekt in der RMIRegistry registriert; anschließend kann das Objekt auf der anderen Seite als "Stub" erhalten werden. Quelle: [sourcetricks.com](http://1.bp.blogspot.com/-NqRuxiH0V7Y/VEsViuq2dvI/AAAAAAAAAF8/g81d_vSpMF4/s1600/rmi.png)

<br>

### Die konkrete Umsetzung im Projekt
[WIP; GameSession als Timer, Sessions, NetworkHandler, Listener, GameServer]

<br>

### Wie geht's weiter 
Weitere Informationen zur Umsetzung des Spiels sind u.a. hier zu finden:
* **[[Entity Handling:|Entity Handling]]** Wo und wie werden die einzelnen Game-Entities gehandhabt?