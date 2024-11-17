Die Eclipse IDE bringt eine eigene Laufzeitumgebung und einen eigenen Compiler mit. Dies bedeutet, dass man mit der IDE nach der Installation sofort loslegen kann, ohne weitere Installationen durchzuführen.

## Allgemeine Hinweise und Tips
Damit die zu erstellende Anwendung auch zentral in einem kontinuierlichen Integrationsprozess erstellt (kompiliert) werden kann, muss sie nach den Vorgaben eines dedizierten Compilers programmiert werden, der auch zentral verfügbar ist. Da Eclipse ohne separate Änderung den internen Compiler und die interne Laufzeitumgebung anwenden und diese zentral nicht verfügbar ist, muss die Verwendung eines gemeinsamen dedizierten Compilers in Eclipse separat konfiguriert werden. Es müssen nachfolgende die Komponenten installiert sein, um mit diesem How-To arbeiten zu können:
* [Installiere Java Development Kit (JDK)](https://github.com/BjoernWitt/JavaTutorial/wiki/99_01_HOW%E2%80%90TO:-Installation-Java-Runtime-Environment-(JRE)-und--das-Java-Development-Kit-(JDK)) 
* [Installiere Eclipse IDE](https://github.com/BjoernWitt/JavaTutorial/wiki/99_02_HOW%E2%80%90TO:-Install-Eclipse-IDE)

## Installation Schritt für Schritt
1. Starten der Eclipse IDE (Ausführen: `C:\Tools\ide\eclipse\jee_2024_09\eclipse.exe`).
2. Nachdem Eclipse gestartet ist öffnet man das Menü: `Window` -> `Preferences`

![EclipseOpenPreferences](https://github.com/user-attachments/assets/110b191f-136a-4c95-a792-6e04f6335aae)

3. In den Preference weiter auswählen: `Java` -> `Installed JREs` und dort den Button `Add...` klicken:

![EclipseExternalComiler](https://github.com/user-attachments/assets/9916f18d-63e9-46e6-9d04-491fed9ca252)

4. Festlegen, dass eine Virtuelle Umgebung konfiguriert werden soll:

![EclipseExternalComilerAuswahlVM](https://github.com/user-attachments/assets/0a2d6317-0cfc-4558-ad76-634240a545e4)

5. Dann den Installationsort des OpenJDKs eingeben: `C:\Tools\runtime\java\openjdk\23.0.0` 

![EclipseExternalComilerAuswahlJDK](https://github.com/user-attachments/assets/5eb15cc2-9a0e-4714-947b-74f8651627c4)

6. Abschließend jetzt noch die neu konfigurierte JVM/JDK als aktive Komponente im Eclipse aktivieren. Abschließen der Konfiguration durch `Apply and Close`.

![EclipseExternalComilerAuswahlApply](https://github.com/user-attachments/assets/a4464f82-b6c6-4faa-bce1-7fa53e49a9c7)

