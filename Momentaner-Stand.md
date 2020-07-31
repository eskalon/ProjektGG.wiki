**Nachdem nun die technischen Grundlagen für das Projekt gelegt wurden, ist unser nächstes Ziel in einer iterativen Arbeitsweise die einzelnen Spielmechaniken einzubauen. Zeitgleich arbeiten wir daran, den Feature-Scope in seiner abschließenden Fassung auszuarbeiten.**

<br>

## Technische Grundlagen

Die technischen Grundlagen sind im Wesentlichen abgeschlossen und umfassen als wichtigste Punkte:
* Die komplette **Netzwerkarchitektur**, inklusive Lobby-System (durch das Spieler ein Spiel hosten und andere Spieler dann diesem beitreten können) und Synchronisation von Spieleraktionen (d.h. wenn ein Spieler eine Aktion durchführt, kann diese zu anderen Nutzern synchronisiert werden)
* Einen einfach zu verwendenden **3D-Renderer**, der auch die Interaktion mit 3D-Objekten auf dem Bildschirm erlaubt (wodurch mit den Gebäuden in der Stadt interagiert werden kann)
* Die **Entity-Datenstruktur** (d.h. wie das Spiel unter der Haube aufgebaut ist), inklusive Laden der Entities über JSON, was es auch den Nicht-Programmierern in unserem Team erlaubt, die relevanten Spielwerte anzupassen
* Die Grundlagen für das **Game-Processing**, d.h. wie der Update-Loop abläuft (mit variablen Geschwindigkeiten), in welchen Intervallen bestimmte Aufgaben erledigt werden und wie das ganze synchron zum Server abläuft

<br>

- [x] Grundlegende Application-Funktionen in Verbindung mit libGDX
   - [x] Screen Management
   - [x] Automatisches Asset-Loading
   - [x] Ein grundlegendes UI
- [x] Multiplayer
   - [x] Ein Lobby-System, inklusive Chat-Funktionalität
   - [x] Grundlagen der Netzwerksynchronisation über RMI
   - [x] Synchronisation des Game-Loops, auch mit verschiedenen Geschwindigkeiten
- [x] Ingame-Processing & Entities
   - [x] Die Entity-Datenstruktur
   - [x] JSON-Loading der Entities
   - [x] Update Ticks
   - [x] Grundlage des Game Processings in Systemen
- [x] Rendering, Sonstiges
   - [x] Ein einfach zu verwendender 3D-Renderer
   - [x] Interaktion mit den 3D-Objekten

<br>

## Ausgestaltung des Feature-Scopes

Bevor einige Funktionen vollständig implementiert werden können, ist es nötig, den entsprechenden Feature-Scope abschließend auszugestalten. Die meisten Listen liegen bereits in Entwurfs-Form vor, müssen allerdings an einigen Ecken noch abgerundet werden.

<br>

- [ ] Item-Liste:
   - [ ] Eine _abschließende_ Liste aller verfügbaren Items
   - [ ] Und ihrer Crafting-Rezepte (inklusive zuständiger Produktionsstätte)
   - [ ] Sowie der Marktstände, an denen sie ge- bzw. verkauft werden können
- [ ] Professions-Liste:
   - [ ] Eine _abschließende_ Liste aller Professionen **[WIP]**
   - [ ] Die Ausarbeitung der Professionsnamen (nach jeweiliger Stufe)
- [ ] Gebäude-Liste:
   - [ ] Eine _abschließende_ Liste aller Produktionsgebäude (inklusive Upgrade-Stufen)
- [x] Das Ämtersystem ausarbeiten
   - [x] Die Ämterhierarchie
   - [x] Die Privilegien für jedes Amt
- [ ] Die Sozialstatus fertig ausarbeiten **[WIP]**
- [ ] Das Hexerei-System fertig ausarbeiten

<br>

## Umsetzung der Spielmechanics

Die Spielmechanics umzusetzen ist der eigentliche Kern der Entwicklung von ProjektGG. Diese Umsetzung läuft Hand in Hand mit der Entwicklung des UIs, damit die implementierten Funktionen den Nutzern auch zugänglich gemacht werden können. Gleichwohl in der unten stehenden Liste bislang nur wenige Punkte abgehackt sind, ist u.a. durch die Umsetzung der Entity-Datenstruktur und die damit verbundenen "Denkarbeit" bereits in vielen Bereichen wichtige Vorarbeit geleistet worden, sodass eine Implementierung letztlich vielerorts nur noch von der Umsetzung der entsprechenden UI-Bereiche abhängt.  

<br>

### Schritt 1: Politik & Wirtschaft
In Arbeit sind zur Zeit zwei größere Themenbereiche, die jeweils beide einen zentralen Pfeiler des Gameplays repräsentieren: Die Item-, Produktions- und Handelsfunktionalität für den Wirtschafts-Aspekt des Spiels sowie die einzelnen Abstimmungs-Features im Rahmen des Politiksystems.

- [ ] Ämter **[WIP]**
   - [ ] Abstimmungen **[WIP]**
      - [x] Abwahlen
      - [ ] Neubesetzung von Ämtern **[WIP]**
      - [ ] Erlass von Gesetzen und Dekreten **[WIP]**
   - [ ] Sonstige Ämterprivilegien
- [ ] Steuer-System, als erste Umsetzung der Gesetze **[WIP]**
- [ ] Umsetzung der Produktionsfunktionalität
   - [ ] Die Produktion von Gütern in den Betrieben 
   - [ ] Das Einstellen von Mitarbeitern
   - [ ] Das Lagern von Gütern
   - [ ] Umsetzung des Karren-Transports
- [ ] Darauf aufbauend: Umsetzung der Marktsimulation
- [ ] Spieler-Inventar & Benutzung von dazu geeigneten Items (Amulette, Tränke, etc.)

<br>

### Schritt 2: Gebäude & Interaktion
Anschließend sollen der Bau und die Verbesserung von Gebäuden sowie die wesentlichen (Charakter-)Interaktionsmöglichkeiten (inkl. der Straftaten) umgesetzt werden.

- [ ] Bau von Häusern
- [ ] Verbesserung von Gebäuden (Nächste Ausbaustufe sowie kleinere Verbesserungen wie Diebstahlschutz, etc.)
- [ ] Umsetzung der grundlegenden In-House-Funktionen (Skill-Verbesserung, Meistergrad-Upgrade, etc.)
- [ ] Charakter-Interaktionsmöglichkeiten (Heiraten, Bestechen, etc.)
- [ ] Passend zu den einzelnen Aktionsmöglichkeiten das Skill-System umsetzen
- [ ] Straftatensystem
   - [ ] Verüben der einzelnen Straftaten
   - [ ] Insb. auch durch das Anheuern von Schlägern
   - [ ] Bespitzelungssystem
   - [ ] Gerichtsverhandlungen (auf dem Abstimmungssystem aufbauend, s.o.)
   - [ ] Ablass-Kauf
- [ ] Sozialstatus
   - [ ] Erlangen/Verleihen des Status **[WIP]**
   - [ ] SO-Privilegien

<br>

### Zeitgleich 
Die im folgenden aufgeführten Features arbeiten eng mit den obigen Punkten zusammen. Daher werden sie während des gesamten Entwicklungsprozesses in einer iterativen Arbeitsweise stets den bereits implementierten Gameplay-Funktionen entsprechend erweitert.

- [ ] KI für _Charaktere_ (nicht nicht-menschliche _Spieler_!) **[WIP]**
   - [ ] Die einzelnen Handlungsmöglichkeiten der Charaktere implementieren **[WIP]**
   - [x] Das Abstimmungsverhalten umsetzen
   - [ ] Die Entscheidungen der Charaktere (stärker) über Traits beeinflussen
- [ ] World Gen  **[WIP]**
   - [ ] Spieler  **[WIP]**
   - [x] Charaktere
   - [ ] Gebäude **[WIP]**
- [ ] Charakter-Gesundheit
   - [x] Alterung & Tod
   - [ ] Erb-Mechanics

<br>

### Sonstiges
Im Anschluss an die Implementierung der obigen Features wird sich unser Fokus auf die Verbesserung und Verfeinerung des bereits Umgesetzten, entsprechend dem während der Play-Tests erhaltenen Feedback, sowie auf die nachfolgenden Funktionen richten:

- [ ] Basic-KI für nicht-menschliche _Spieler_ (siehe dazu [gdx-ai](https://github.com/libgdx/gdx-ai)), wodurch auch der Singleplayer einen (Wieder-)Spiel-Wert erhält
- [ ] Ausgestaltung der Religionen:
   - [ ] Religiöser Einfluss auf die Direktiven des Landes-Kabinetts
   - [ ] Beeinflussung der kirchlichen Würdenträger -> "Gefallens-System"
   - [ ] Konvertieren
- [ ] Die Zünfte als weitere "Alternative" zur weltlichen Ämterlaufbahn
- [ ] Das Hexerei-System -> Items und Status-Effekte
- [ ] Ruf-Interaktionsmöglichkeiten, u.a. Schmähgedichte und Reden halten

<br>

## Assets

Im Gleichlauf zur restlichen Entwicklung wird an den Assets und damit hauptsächlich den 3D-Modellen für die Stadt gearbeitet.

<br>

- [ ] Modelle der Wohnhäuser-Stufen **[WIP]**
- [ ] Modelle der öffentlichen Gebäude:
   - [ ] Rathaus **[WIP]**
   - [ ] Marktplatz
   - [ ] Gefängis
   - [ ] Zunfthaus 
   - [ ] Finsteres Eck in der Stadt
- [ ] Modelle der Produktionsgebäude
- [ ] Die Item-Texturen
- [ ] Verschiedene City Props, insb. viele Bäume (für den Wald)
- [ ] Ein vollständiger UI-Skin **[WIP]**