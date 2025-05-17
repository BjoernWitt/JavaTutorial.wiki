Die Firma [Payara Services Ltd nutzt die Glassfish Open-Source-Version als Upstream-Projekt](https://de.wikipedia.org/wiki/GlassFish) für ihren eigenen Open-Source-Payara Server. 

### Allgemeine Hinweise und Tips
Der Payara Server, bzw. die Payara Platform, basiert auf der früheren Technologie vom GlassFish Server. GlassFish war früher ein Open Source Projekt mit Unterstützung von Sun und seit 2010 von Oracle. Payara ist Teil seit 2014 Teil der Eclipse Foundation geworden. In diesem How-To wird die kostenfreie Distribution "Community Edition" verwendet. Payara bietet eine [Vergleichsübersicht](https://blog.payara.fish/wildfly-vs-jboss-vs-payara) an, in der man die Einsatzszenarien mit anderen Enterprise Servern vergleichen kann.

### Installation Schritt für Schritt
1. Herunterladen der Installationsdatei aus dem Internet: [Download Payara](https://www.payara.fish/downloads/payara-platform-community-edition/), etwas herunterscrollen und den Downloadbutton hinter der Versionbeschreibung: `Payara Server 6.2025.5 (Full)` klicken
2. Nach dem Herunterladen sollte im Download-Ordner (`C:\Users\<Anwender>\Downloads`) die nachfolgend genannte Datei liegen: `payara-6.2025.5.zip`
3. Das Zip-File kann dann an eine beliebige Stelle auf der Festplatte ausgepackt werden. Man muss sich aber den Speicherort merken. Mein Vorschlag ist den nachfolgenden Speicherort zu nutzen: `C:\Tools\server\payara\`. 
4. Also Auspacken des Zip geht mit Mouseover über der Zip-Datei -> rechte Maustaste Kontext Menü -> Auswahl: `Alle Extrahieren...` -> Eingabe Ziel-Ordner: `C:\Tools\server\payara\`. 
5. Jetzt müssen wir noch testen, ob alles funktioniert hat. Dazu klicken wir `Window Taste + R Taste` und geben anschließend `cmd + ENTER` ein. Im neuen Fenster testen wir, ob der Server sich starten lässt. Geben Sie ein: `cd C:\Tools\server\payara\payara6\bin` + Enter und anschließend den Startbefehl: `asadmin start-domain`:

![startPayara](https://github.com/user-attachments/assets/bb896459-93d1-4f35-8116-3e206a22e2b2)

6. Wir wollen jetzt unseren Browser benutzen um den Server zu rufen und geben in der URL Zeile vom Browser ein: `localhost:8080`:

![callPayara](https://github.com/user-attachments/assets/6b88ea3a-0ef3-418b-8d9d-089f6afe360b)

7. Wenn der Server sich wie auf dem Bild meldet war die Installation erfolgreich. Wir können den Server dann mit `asadmin stop-domain` wieder stoppen:

![stopPayara](https://github.com/user-attachments/assets/eed6d50d-b9c7-400a-b5d7-a0616a2ea36c)


