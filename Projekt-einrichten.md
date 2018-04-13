Dieser Eintrag beschreibt, wie das Projekt von Github geclont und in Eclipse eingerichtet werden kann.

<br>

## Einen SSH-Key einrichten
Das Repository auf Github wird über SSH geclont. Dazu muss ein lokaler SSH-Key im eigenen Github-Account hinterlegt werden. Sofern dies bereits für vorige Projekte erledigt wurde, kann dieser Schritt übersprungen werden.

### Den SSH-Key lokal generieren
1. Unter `Window` > `Preferences` > `General` > `Network Connections` > `SSH2` den Tab `Key Management` auswählen
2. Über die Schaltfläche `Generate RSA Key...` einen neuen RSA-Schlüssel generieren.
3. In die `Passphrase` und `Confirm passphrase`-Felder ein Passwort für den Schlüssel eingeben. Dieses Passwort muss in Zukunft immer eingegeben werden, wenn mit dem Origin Repo (also dem Repo auf Github) interagiert werden soll.
4. Den öffentlichen Schlüssel aus dem großen Textfeld kopieren
5. Den privaten Schlüssel über die Schaltfläche `Save Private Key...` lokal speichern.

### Den SSH-Key im Github-Account hinterlegen
1. Die Einstellungen des eigenen Github-Accounts aufrufen ([github.com/settings/profile](https://github.com/settings/profile))
2. Den Menupunkt `SSH and GPG keys` auswählen
3. Rechts oben auf den `New SSH Key`-Button klicken
4. Im nun erscheinenden Formular einen aussagekräftigen Namen für den Key (bspw. "PC XYZ – Eclipse") vergeben und den eben kopierten öffentlichen Schlüssel in das untere Feld einfügen.
5. Den Schlüssel mit einem Klick auf `Add SSH key` speichern.

<br>

## Das Projekt in Eclipse importieren
### Ein lokales Repository einrichten
1. Über `Window` > `Show View` > `Other...` > `Git` > `Git Repositories` die _Git Repositories_-Ansicht anzeigen
2. In diesem Fenster auf das _Clone a git repository..._-Icon (am grünen Pfeil erkennbar) drücken 
3. Folgenden String in das URI-Feld kopieren: `git@github.com:eskalon/ProjektGG.git`. Dadurch wird das ProjektGG-Repo über SSH geclont.
4. In der _Branch Selection_, die über einen Klick auf `Next` erscheint, einen Haken vor `master` setzen. Dadurch wird der master-Branch des Repositories geclont. Auf `Next` klicken.
5. Im nun erscheinenden _Local Destination_-Dialog ein lokales Verzeichnis für den Git-Klon auswählen. Unten im _Configuration_-Teil als _Remote name_ `orgin` eingeben. Auf `Finish` klicken.

### Das Projekt importieren
1. Nun unter `File` > `Import...` > `Gradle` > `Existing Gradle Project` auswählen. [Gradle](https://gradle.org/) ist das Build Tool, über das ProjektGG seine Abhängigkeiten handhabt und auch gepackt wird.
2. Sofern die Willkommens-Seite der Gradle-Integration erscheint, diese mit einem Klick auf `Next` überspringen
3. Als _Project root direcotry_ den Ordner auswählen, in den vorhin das Github-Repo geclont wurde. Auf `Next` klicken.
4. Die Einstellungen im Options-Dialog können unverändert belassen werden. Sie bestimmen leidglich welche Gradle-Installation verwendet werden soll. Auf `Next` klicken.
5. Warten bis die Projekt Struktur erkannt wurde. Fall der Gradle Dämon verwendet wird muss ggf. eine Firewall-Freigabe erfolgen. Anschließend auf `Finish` drücken. Nun sollten im Package-Explorer drei neue Projekte erschienen sein, das **Root-Projekt** für das Spiel, das **Core-Projekt** für den eigentlichen Spiel-Code und das **Desktop-Projekt**, welches den Desktop-Launcher, also die Klasse über die das Spiel auf Desktopgeräten gestartet wird, enthält. 
6. Falls Eclipse keine lokale Java 9-Laufzeitumgebung bekannt ist, muss diese noch eingerichtet werden.

### Java 9-Laufzeitumgebung einrichten
1. Zunächst muss die Java 9-Laufzeitumgebung installiert werden. Diese kann [hier](http://www.oracle.com/technetwork/java/javase/downloads/jre9-downloads-3848532.html) heruntergeladen werden.
2. Unter `Window` > `Preferences` > `Java` > `Installed JREs` über `Add...` die JRE hinzufügen.
3. Dazu zunächst _Standard VM_ auswählen und anschließend unter _Java Home_ das Installationsverzeichnis von der JRE angeben (bspw. "C:\Program Files\Java\jre-9.0.4"). `Finish` klicken.
4. Abschließend auf den `Apply and Close`-Button rechts unten drücken.

<br>

## Das Projekt starten
1. Um das Projekt zu starten, muss zunächst auf das _ProjektGG-desktop_-Projekt geklickt werden. Dann kann die Anwendung mit einem Klick auf den Run-Button gestartet werden.
![Das Run-Icon in Eclipse](https://i.stack.imgur.com/3EKdV.png)
2. Beim ersten Start fragt Elipse nach der richtigen Main-Klasse. Hier muss _DesktopLauncher_ ausgewählt werden.
3. Ferner muss noch die _Run Configuration_ angepasst werden. Dazu nach einem Rechtsklick auf das _ProjektGG-desktop_-Projekt `Run As` > `Run Configurations...` auswählen.
4. Nun muss im _Arguments_-Tab das richtige _Working directory_ ausgewählt werden. Das klappt durch einen Klick auf `Other` > `Workspace...` > `ProjektGG-core` > `assets`.