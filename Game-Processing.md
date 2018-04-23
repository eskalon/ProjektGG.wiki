### Die `fixedUpdate()`-Methode
Die `fixedUpdate()`-Methode der `GameSession`-Klasse ist der Ort, an dem die Verarbeitung des Spiels stattfindet. Aufgerufen wird die Methode jeden Tick (= ein Verarbeitungsschritt), der bei normaler Spielgeschwindigkeit 1/10 Sekunden dauert.

<br>

### `ProcessingSystem`
[ProcessingSystems, #isProcessedContinuously(), Tick-Rate]

<br>

### `RoundEndSystem`
[WIP]

<br>

### Wie geht's weiter 
Weitere Informationen zur Umsetzung des Spiels sind u.a. hier zu finden:
* **[[Entity Handling:|Entity Handling]]** Wo und wie werden die einzelnen Game-Entities gehandhabt?
* **[[EventBus:|EventBus]]** Wie wird mit Callbacks umgegangen, v.a. wenn diese auf den Render-Thread zugreifen müssen?
* **[[Input-Events:|Input-Events|]]** Wie können Input-Events abgefangen und verarbeitet werden?