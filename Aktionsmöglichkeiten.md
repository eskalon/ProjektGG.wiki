Jeder Spieler bekommt pro Runde eine bestimmte Anzahl an AP, mit denen er verschiedene Aktionen ausführen kann. Manche Aktionen erfordern auch Geld anstelle von AP.

### Aktionen über das Charaktermenu
* Mögliche Ehepartner anzeigen: Liefert eine Liste aller möglichen Ehepartner, nach verschiedenen Faktoren sortierbar

### Aktionen im eigenen Haus
* **Bespitzelung:** Deckt [[Straftaten|Gesetze und Steuern]] des anderen Spielers auf
* Verbesserung der eigenen **[[Fähigkeiten|Spieler]]**
* **Bestechung:** Zeitlich begrenzter Beliebtheits-Buff; evtl. auch konkreter Stimmenkauf möglich
* **Erpressung:** Geldzahlung gegen die Geheimhaltung bestimmter Informationen

### Fremdes Haus
* **Besuchen:** Ein freundliches Gespräch unter Spielern, bei dem die eine oder andere Information den Besitzer wechseln sowie eine Beziehung dauerhaft verbessert werden kann

### Andere Orte
* Handel am **[[Marktplatz]]** sowie direkt in den Betrieben; beim Handeln können gefälschte Gewichte eingesetzt werden, um die Gewinnmarge zu erhöhen
* Bewerbung zu um und Ausführung von [[Ämtern|Amtsübersicht]] im **Ratshaus**
* Halten einer Rede auf dem **Marktplatz**: Verbessert die Beziehung zu den anderen Stadtbewohnern
* Schmähgedichte ans **Schwarze Brett** heften
* Beichte in der **Kirche**

### Zwielichtiges Eck
Verbrecherbanden können angeheuert werden gewisse unlautere Aktionen auszuführen:
* **Verprügeln**
* **Gift- bzw. Brandanschlag**

### Aktionen mit anderen Charakteren
Um andere Charaktere von etwas zu überzeugen bzw. damit Nichtspieler-Charaktere eine bestimmte Entscheidung treffen, muss folgende Bedingung erfüllt sein:
`Grundbeliebtheit + temporäre Beliebtheitsmodifikatoren + Drohungswert + Ansehen + Stat-Modifier + NPC-Trait-Modifier + Eigennutzen + temporärer Rundenmodifier > 0`

* **Grundbeliebtheit:** Beeinflusst durch (a) Ähnlichen Eigenschaften, (b) Verwandtschaftsgrad
* **[[Temporäre Beliebtheitsmodifikatoren:|Spieler]]** Bestechung, Amtswahl, etc.
* **Drohungswert:** Der Drohungswert berechnet sich aus den gefundenen Beweisen, die ein Spieler über den anderen Charakter besitzt
* **[[Ansehen:|Spieler]]** u.a. momentanes Amt und richtige Amtsentscheidungen
* **Stat-Modifier:** Bei selbst vorgebrachten Angeboten(bzw. allem was mündlich abläuft) Auswirkungen der Rhetorik-Fähigkeit
* **PC-Trait-Modifier:** Jeder NPC hat einen [[Trait|Spieler]] inne, der jeweils bestimmte Entscheidungen beeinflusst
* **Eigennutzen:** Welchen Nutzen der Charakter selbst aus der Aktion zieht: frei gewordenes Amt, unliebsamer Konkurrent ausgeschaltet, Straffälligkeit
* **Temporärer Rundenmodifier:** Jede Runde wird ein Zufallsmodifier pro Charakter-Charakter-Beziehung "ausgewürfelt"; Umsetzung über Seid aus `characterId1`, `characterId2` und `roundCount`