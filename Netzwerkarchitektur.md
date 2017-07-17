ProjektGG verwendet eine Lockstep-Architektur, wie sie meist in Real-Time-Strategiespielen Anwendung findet. Die Auswirkungen dieses Ansatzes sind, dass das Spiel jede Aktion eines Spielers (über den Server) an alle Mitspieler verteilt, die dann auf ihrem System diese Aktionen ausführen. Damit alle Systeme synchron laufen, läuft das Spiel in festen Turns ab (momentan 200 ms lang), an deren Anfang jeweils die Aktionen aller anderen Spieler aus diesem Turn ausgeführt werden. Dazu muss jedes Spiel jeweils warten, bis es die Aktionen aller anderen Spieler erhalten hat. 

Um einem zu großen Gefühl der Unresponsiveness entgegenzuwirken und auch Spieler mit höherer Latenz zu unterstützen, werden Aktionen immer erst zwei Turns in der Zukunft ausgeführt. D.h. das Spiel hat über einen Turn Zeit, seine Aktionen an den Server zu senden und die Aktionen aller Spieler (inklusive des eigenen) zurückgesendet zu bekommen. Das Spiel rendert so gerade Turn 100, sendet seine Aktion aber so ab, dass sie erst in Turn 102 ausgeführt wird.

![](http://www.gamasutra.com/features/20010322/terrano_01.jpg)


### Weiterführende Links:

* [Die Inspiration für unseren Ansatz und die Quelle des Bildes](http://www.gamasutra.com/view/feature/131503/1500_archers_on_a_288_network_.php)