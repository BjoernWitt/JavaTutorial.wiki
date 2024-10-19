[Apache Maven](https://de.wikipedia.org/wiki/Apache_Maven) (kurz Maven) ist ein Build-Werkzeug, dass über die Kommandozeile gesteuert wird. Maven kann Programmiertexte, die man schreibt, in ausführbare Programme wandeln, indem Maven den Compiler anwendet. Maven erzeugt so aus Textdateien Binärdateien (oder Bibliotheken), die der Computer ausführen kann. Darüber hinaus besitzt Maven beispielsweise noch weitere sehr nützliche Funktionen zu einheitlichen Verwaltung von Projekten und Bibliotheken durch die Organisation der Zusammenstellung und Versionisierung von dieser Binärdateien.

### Allgemeine Hinweise und Tips
Der Kommandozeilenbefehl von Maven heißt `mvn`. Maven basiert auf zwei wesentlichen Konzepten: **Don't repeat yourself** und **Conventions over Configutation**. Mavenprojekte (,die häufig Javaprojekte sind,) werden in einer vorgegebenen Projektstruktur erstellt. 

**Achtung:** Maven benötigt die [Installation eines Java Development Kit ](https://github.com/BjoernWitt/JavaTutorial/wiki/99_01_HOW%E2%80%90TO:-Installation-Java-Runtime-Environment-(JRE)-und--das-Java-Development-Kit-(JDK)).

### Installation Schritt für Schritt
1. Herunterladen der Installationsdatei aus dem Internet: [Download Maven](https://maven.apache.org/download.cgi), Siehe: `Files` -> `Binary zip archive` -> `apache-maven-3.9.9-bin.zip` klicken
2. Nach dem Herunterladen sollte im Download-Ordner (`C:\Users\<Anwender>\Downloads`) die nachfolgend genannte Datei liegen: `apache-maven-3.9.9-bin.zip`
3. Das Zip-File kann dann an eine beliebige Stelle auf der Festplatte ausgepackt werden. Man muss sich aber den Speicherort merken. Mein Vorschlag ist den nachfolgenden Speicherort zu nutzen: `C:\Tools\runtime\maven`. 
4. Also Auspacken des Zip geht mit Mouseover über der Zip-Datei -> rechte Maustaste Kontext Menü -> Auswahl: `Alle Extrahieren...` -> Eingabe Ziel-Ordner: `C:\Tools\runtime\maven` -> Abschließend den Ordner `apache-maven-3.9.9` umbenennen in `3.9.9`.
5. Jetzt muss die Datei `mvn.exe` noch in die Pfadvariable des Betriebssystems hinterlegt werden, damit das System das Programm jederzeit finden kann.  Hierzu könnt müsst ihr in die `System -> Info` navigieren. Dort kommt ihr hin, indem ihr die Tastenkombination `Windows Taste + i Taste` drückt und links sen Punkt `System` auswählen. Falls `Info` dort nicht ausgewählt ist, müsst ihr es auswählen (ganz unten). In der Info-Übersicht auf `Erweiterte Systemeinstellungen` klicken. Dann klickt ihr (falls nicht schon ausgewählt) auf den Tab `Erweitert` und klickt den Button `Umgebungsvariablen`.
6. Im unteren Abschnitt klickt Ihr auf `Neu...` und vergebt den Namen `M2_HOME` als Variablennamen und als Wert der Variablen gebt ihr den Pfad eurer Java-Installation ein. Wenn Ihr die Empfehlung von oben übernommen habt ist dies: `C:\Tools\runtime\maven\3.9.9`. Dann `OK` klicken. 

![Maven1](https://github.com/user-attachments/assets/1f63fa50-9325-41f7-9054-cfb58f508d2f)

7. Im unteren Abschnitt muss dann der Eintrag MAVEN_HOME erscheinen. Anschließend wählt Ihr dann die Zeile `Path` aus und klickt den auf `Bearbeiten...`
 
![maven2](https://github.com/BjoernWitt/JavaTutorial/assets/141564453/fa81e645-4097-4f0b-8832-ade3bd6fc605)

8. In dem erscheinendem Fenster drückt Ihr `Neu...` und gebt in der darauf hin aktiven Zeile in der Tabelle den Wert `%MAVEN_HOME%\bin` ein. Dann klickt ihr auf `OK`. Und schließt alle weiteren zuvor geöffneten Fenster (`Umgebungsvariablen` + `Systemeigenschaften`) ebenfalls mit `OK`.

![maven3](https://github.com/BjoernWitt/JavaTutorial/assets/141564453/12feafdd-72ef-420a-8d29-56be5e994514)


9. Jetzt müssen wir noch testen, ob alles funktioniert hat. Dazu klicken wir `Window Taste + R Taste` und geben anschließend `cmd + ENTER` ein. Im neuen Fenster testen wir, ob das System die Befehle `mvn -v` über die Path-Variable erfolgreich auflösen kann:

![Maven4](https://github.com/user-attachments/assets/05bf7166-a12c-4728-adba-6229d736d44e)

10. Fertig, Maven ist jetzt erfolgreich installiert! :-)

