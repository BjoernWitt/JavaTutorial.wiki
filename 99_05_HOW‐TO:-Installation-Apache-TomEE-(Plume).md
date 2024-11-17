[Apache TomEE](https://de.wikipedia.org/wiki/Apache_TomEE) ist ein Apache Tomcat Servlet Container, der um Jakarta EE Komponenten erweitert ist. 

### Allgemeine Hinweise und Tips
Prinzipiell könnte man den "normalen" Apache Tomcat Servlet Container nutzen und Jakarta EE Bibliotheken als zusätzliche Bibliotheken hinzufügen. Allerdings erfordert dies eine Reihe von internen Einstellungen und Änderungen innerhalb des Tomcats, weshalb die direkte Nutzung von TomEE einfacher und zu empfehlen ist. In diesem How-To wird die Distribution "Plume" verwendet. In der [Vergleichsübersicht](https://tomee.apache.org/comparison.html) der Distributionen kann man mitgelieferten Inhalte einsehen. "Plume" liefert die Faces Implementierung von Mojarra und die JPA Implementierung Eclipse Link mit.

### Installation Schritt für Schritt
1. Herunterladen der Installationsdatei aus dem Internet: [Download TomEE (Plume)](https://www.apache.org/dyn/closer.cgi/tomee/tomee-10.0.0-M3/apache-tomee-10.0.0-M3-plume.zip), Downloadlink: `https://dlcdn.apache.org/tomee/tomee-10.0.0-M3/apache-tomee-10.0.0-M3-plume.zip` klicken
2. Nach dem Herunterladen sollte im Download-Ordner (`C:\Users\<Anwender>\Downloads`) die nachfolgend genannte Datei liegen: `apache-tomee-10.0.0-M3-plume.zip`
3. Das Zip-File kann dann an eine beliebige Stelle auf der Festplatte ausgepackt werden. Man muss sich aber den Speicherort merken. Mein Vorschlag ist den nachfolgenden Speicherort zu nutzen: `C:\Tools\server\apache\TomEE\`. 
4. Also Auspacken des Zip geht mit Mouseover über der Zip-Datei -> rechte Maustaste Kontext Menü -> Auswahl: `Alle Extrahieren...` -> Eingabe Ziel-Ordner: `C:\Tools\server\apache\TomEE\` -> Abschließend den Ordner `apache-tomee-plume-10.0.0-M3` umbenennen in `Plume-10.0.0-M3`.
5. Jetzt müssen wir noch testen, ob alles funktioniert hat. Dazu klicken wir `Window Taste + R Taste` und geben anschließend `cmd + ENTER` ein. Im neuen Fenster testen wir, ob der Server sich starten lässt. Geben Sie ein: `cd C:\Tools\server\apache\TomEE\Plume-10.0.0-M3\bin` + Enter und anschließend den Startbefehl: `catalina start`:
![CatalinaStart](https://github.com/user-attachments/assets/7fbeb5f4-7a32-434b-b477-000052d4e062)
6. Es erscheint ein neues eigenes CMD Fenster, das als Server Ausgabekonsole fungiert. Wir wollen jetzt aber unseren Browser benutzen und geben in der URL Zeile dort ein: `localhost:8080`:

    ![CatalinaSuccess](https://github.com/user-attachments/assets/e55802bf-3ba4-4bbb-8303-bcc9f953021b)

7. Wenn der Server sich wie auf dem Bild meldet war die Installation erfolgreich. Wir können den Server dann mit `catalina stop` wieder stoppen:
![CatalinaStop](https://github.com/user-attachments/assets/d00953e0-fdfb-4533-be0b-aefd2f8f868d)


