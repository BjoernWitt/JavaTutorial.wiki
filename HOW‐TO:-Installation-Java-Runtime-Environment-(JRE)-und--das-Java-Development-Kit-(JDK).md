Da wir auf Softwareentwicklung aus sind und die Laufzeitumgebung von Java (JRE) im Java Entwickler Baukasten (JDK) enthalten ist, werden wir den JDK installieren. Da die Versionen von Java rückwärtskompatibel sind, werden wir die (derzeit) aktuellste Version installieren. 

### Allgemeine Hinweise und Tips ###
* Die **JRE** wird benötigt, um Java Programme starten zu können. Es gibt in der Installation ein Programm, dass `java.exe` heißt und uns den Start von Java Programmen ermöglicht.
* Der **JDK** wird benötigt, um Java Programme zu erstellen (kompilieren). Es gibt in der Installation ein Programm, dass `javac.exe` heißt und uns das kompilieren von Java Programmen ermöglicht.

### Installation Schritt für Schritt ###

1. Herunterladen der Installationsdatei aus dem Internet: [OpenJDK 20](https://jdk.java.net/20/), Siehe: `Builds` -> `Windows/x64` -> `zip` klicken
2. Nach dem Herunterladen sollte im Download-Ordner (`C:\Users\<Anwender>\Downloads`) die nachfolgend genannte Datei liegen: `openjdk-20.0.2_windows-x64_bin.zip`
3. Das Zip-File kann dann an eine beliebige Stelle auf der Festplatte ausgepackt werden. Man muss sich aber den Speicherort merken. Mein Vorschlag ist den nachfolgenden Speicherort zu nutzen: `C:\Tools\runtime\java\openjdk`. 
4. Also Auspacken des Zip geht mit Mouseover über der Zip-Datei -> rechte Maustaste Kontext Menü -> Auswahl: `Alle Extrahieren...` -> Eingabe Ziel-Ordner: `C:\Tools\runtime\java\openjdk` -> Abschließend den Ordner `jdk-20.0.2` umbenennen in `20.0.2`.
5. Jetzt müssen die Dateien: `java.exe` und `javac.exe` noch in die Pfadvariable des Betriebssystems hinterlegt werden, damit das System diese Programme jederzeit finden kann. Hierzu könnt ihr die Tastenkombination `Windows Taste + i Taste` drücken und danach auf `Erweiterte Systemeinstellungen` klicken. Dann klickt ihr (falls nicht schon ausgewählt) auf den Tab `Erweitert` und klickt den Button `Umgebungsvariablen`.
6. Im unteren Abschnitt klickt Ihr auf `Neu...` und vergebt den Namen `JAVA_HOME` als Variablennamen und als Wert der Variablen gebt ihr den Pfad eurer Java-Installation ein. Wenn Ihr die Empfehlung von oben übernommen habt ist dies: `C:\Tools\runtime\java\openjdk\20.0.2`. Dann `OK` klicken. 

![Systemvariablen1](https://github.com/BjoernWitt/org.ogress.ee.archetype.Simple/assets/141564453/a679baf9-1d44-44e6-af63-a839417ae523)

7. Im unteren Abschnitt muss dann der Eintrag JAVA_HOME erscheinen. Anschließend wählt Ihr dann die Zeile `Path` aus und klickt den auf `Bearbeiten...`
 
![Systemvariablen2](https://github.com/BjoernWitt/org.ogress.ee.archetype.Simple/assets/141564453/ac599a89-1ffe-4f27-9ccd-f6bfe887a368)

8. In dem erscheinendem Fenster drückt Ihr `Neu...` und gebt in der darauf hin aktiven Zeile in der Tabelle den Wert `%JAVA_HOME%\bin` ein. Dann klickt ihr auf `OK`. Und schließt alle weiteren zuvor geöffneten Fenster (`Umgebungsvariablen` + `Systemeigenschaften`) ebenfalls mit `OK`.

![Systemvariablen3](https://github.com/BjoernWitt/org.ogress.ee.archetype.Simple/assets/141564453/1418e668-aea8-4ab2-8ff6-56bc861489d6)

9. Jetzt müssen wir noch testen, ob alles funktioniert hat. Dazu klicken wir `Window Taste + R Taste` und geben anschließend `cmd + ENTER` ein. Im neuen Fenster testen wir, ob das System die Befehle `javac -version` und `java -version` über die Path-Variable erfolgreich auflösen kann:

![Systemvariablen4](https://github.com/BjoernWitt/org.ogress.ee.archetype.Simple/assets/141564453/c583e572-9388-4a24-8737-3d45501417f2)

10. Fertig, das JDK ist jetzt erfolgreich installiert! :-)


