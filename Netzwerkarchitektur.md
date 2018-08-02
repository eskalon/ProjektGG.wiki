### Die Netzwerkarchitektur
ProjektGG setzt auf eine zentralen Server, der eine _autoritative simulation_ des Spiels laufen lässt. Die einzelnen Clienten (_slaves_) senden dann ihre Aktionen (bspw. ein Button-Klick im UI, durch den ein Haus angezündet werden soll) an den Server. Dieser prüft zunächst, ob die Aktion auch tatsächlich stattfinden kann (oder ob der Client nur aufgrund veralteter Informationen davon ausgegangen ist). Anschließend sendet er das Ergebnis der Aktion (bspw. eine "Ein Haus brennt"-Nachricht an alle Clienten.

Zur Kommunikation wird _Remote Method Invocation_ ([RMI](https://de.wikipedia.org/wiki/Remote_Method_Invocation#Ablauf)) verwendet. Das bedeutet, dass der Server eine Methode auf dem Client aufrufen kann (und umgekehrt). Das erlaubt wiederum ein hohes Level an Abstraktion, da sich nicht um den Versand einzelner Pakete gekümmert werden muss, sowie einen durchgängig objektorientierten Programmierstil.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSBk6ENtk_uzQnzg5guKpQ3ZgGwXiSlMTCa1eRza8GV4WHor2jE1A)
> ###### Wie RMI angewendet aussieht. Quelle: [uni-tuebingen.de](http://www.ti.uni-tuebingen.de/fileadmin/assets/csp_ws0809/aufgabe2/aufgabe2a.pdf)

<br>

### Technische Umsetzung

Die technische Umsetzung des RMI übernimmt dabei [Kryonet](https://github.com/EsotericSoftware/kryonet/blob/master/README.md).

Zunächst wird **auf einer Seite** ein bestimmtes Objekt (`someListenerObject`) unter einer ID registriert:
 ```java
ObjectSpace objectSpace = new ObjectSpace();
objectSpace.register(42, someListenerObject); // das Objekt, das später (von der anderen Seite aus) fern-aufgerufen wird
objectSpace.addConnection(connection); // die Verbindung zur anderen Seite, über die das ganze stattfindet
```
**Auf der anderen Seite** kann dann ein _stub_ dieses Objekts abgerufen werden:
 ```java
SomeListenerClass someListener = ObjectSpace.getRemoteObject(connection, 42, SomeListenerClass.class);
```
Wird eine Methode des _stubs_ aufgerufen, so wird dieser Aufruf über das Netzwerk zum ursprünglichen Objekt übertragen:
 ```java
someListener.doSomething(123); // dieser Aufruf wird am ursprünglich registrierten Objekt fern-ausgeführt
```

<br>
<br>

![](http://1.bp.blogspot.com/-NqRuxiH0V7Y/VEsViuq2dvI/AAAAAAAAAF8/g81d_vSpMF4/s1600/rmi.png)
> ###### Zuerst wird ein lokales Objekt in der RMIRegistry registriert (rechts oben); anschließend kann das Objekt auf der anderen Seite als _stub_ erhalten werden (links oben). Quelle: [sourcetricks.com](http://1.bp.blogspot.com/-NqRuxiH0V7Y/VEsViuq2dvI/AAAAAAAAAF8/g81d_vSpMF4/s1600/rmi.png)

<br>

### Wie geht's weiter 
Einen Überblick dazu, wie eben diese Netzwerkarchitektur in ProjektGG dann tatsächlich umgesetzt ist, liefert der Eintrag zu den [[GameSessions|GameSession]].