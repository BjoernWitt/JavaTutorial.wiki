[Apache Maven](https://de.wikipedia.org/wiki/Apache_Maven) (kurz Maven) ist ein Build-Werkzeug, dass über die Kommandozeile gesteuert wird. Maven kann Programmiertexte, die man schreibt, in ausführbare Programme wandeln, indem Maven den Compiler anwendet. Maven erzeugt so aus Textdateien Binärdateien (oder Bibliotheken), die der Computer ausführen kann. Darüber hinaus besitzt Maven beispielsweise noch weitere sehr nützliche Funktionen zu einheitlichen Verwaltung von Projekten und Bibliotheken durch die Organisation der Zusammenstellung und Versionisierung von dieser Binärdateien.

### Allgemeine Hinweise und Tips
Der Kommandozeilenbefehl von Maven heißt `mvn`. Maven basiert auf zwei wesentlichen Konzepten: **Don't repeat yourself** und **Konventions over Konfigutation**. Mavenprojekte (die häufig Javaprojekte sind) werden in einer vorgegebenen Projektstruktur erstellt. 

**Achtung:** Maven benötigt die [Installation eines Java Development Kit ](https://github.com/BjoernWitt/JavaTutorial/wiki/HOW%E2%80%90TO:-Installation-Java-Runtime-Environment-(JRE)-und--das-Java-Development-Kit-(JDK)).

### Installation Schritt für Schritt
1. Herunterladen der Installationsdatei aus dem Internet: [Download Maven](https://maven.apache.org/download.cgi), Siehe: `Files` -> `Binary zip archive` -> `apache-maven-3.9.4-bin.zip` klicken
2. Nach dem Herunterladen sollte im Download-Ordner (`C:\Users\<Anwender>\Downloads`) die nachfolgend genannte Datei liegen: `apache-maven-3.9.4-bin.zip`
3. Das Zip-File kann dann an eine beliebige Stelle auf der Festplatte ausgepackt werden. Man muss sich aber den Speicherort merken. Mein Vorschlag ist den nachfolgenden Speicherort zu nutzen: `C:\Tools\runtime\maven`. 
4. Also Auspacken des Zip geht mit Mouseover über der Zip-Datei -> rechte Maustaste Kontext Menü -> Auswahl: `Alle Extrahieren...` -> Eingabe Ziel-Ordner: `C:\Tools\runtime\maven` -> Abschließend den Ordner `apache-maven-3.9.4` umbenennen in `3.9.4`.
5. Jetzt muss die Datei `mvn.exe` noch in die Pfadvariable des Betriebssystems hinterlegt werden, damit das System das Programm jederzeit finden kann.  Hierzu könnt müsst ihr in die `System -> Info` navigieren. Dort kommt ihr hin, indem ihr die Tastenkombination `Windows Taste + i Taste` drückt. Falls `Info` dort nicht ausgewählt ist, müsst ihr es auswählen (ganz unten). In der Info-Übersicht auf `Erweiterte Systemeinstellungen` klicken. Dann klickt ihr (falls nicht schon ausgewählt) auf den Tab `Erweitert` und klickt den Button `Umgebungsvariablen`.
6. Im unteren Abschnitt klickt Ihr auf `Neu...` und vergebt den Namen `MAVEN_HOME` als Variablennamen und als Wert der Variablen gebt ihr den Pfad eurer Java-Installation ein. Wenn Ihr die Empfehlung von oben übernommen habt ist dies: `C:\Tools\runtime\maven\3.9.4`. Dann `OK` klicken. 

![maven1](https://github.com/BjoernWitt/JavaTutorial/assets/141564453/f46546e8-a5fc-4f15-9041-2dca48dc7180)

7. Im unteren Abschnitt muss dann der Eintrag MAVEN_HOME erscheinen. Anschließend wählt Ihr dann die Zeile `Path` aus und klickt den auf `Bearbeiten...`
 
![maven2](https://github.com/BjoernWitt/JavaTutorial/assets/141564453/0c77e476-c13f-4c1e-b1e8-68910728282b)

8. In dem erscheinendem Fenster drückt Ihr `Neu...` und gebt in der darauf hin aktiven Zeile in der Tabelle den Wert `%MAVEN_HOME%\bin` ein. Dann klickt ihr auf `OK`. Und schließt alle weiteren zuvor geöffneten Fenster (`Umgebungsvariablen` + `Systemeigenschaften`) ebenfalls mit `OK`.

![maven3](https://github.com/BjoernWitt/JavaTutorial/assets/141564453/770c468f-ea1c-4009-9393-d40ed8504ba9)

9. Jetzt müssen wir noch testen, ob alles funktioniert hat. Dazu klicken wir `Window Taste + R Taste` und geben anschließend `cmd + ENTER` ein. Im neuen Fenster testen wir, ob das System die Befehle `mvn -v` über die Path-Variable erfolgreich auflösen kann:

![maven4](https://github.com/BjoernWitt/JavaTutorial/assets/141564453/259ece17-d447-40be-9eee-c8564db68619)

10. Fertig, Maven ist jetzt erfolgreich installiert! :-)

